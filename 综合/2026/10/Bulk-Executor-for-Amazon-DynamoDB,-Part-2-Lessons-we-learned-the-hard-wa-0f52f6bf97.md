---
title: "Bulk Executor for Amazon DynamoDB, Part 2: Lessons we learned the hard way"
source: "AWS Architecture Blog"
category: "综合"
score: 68
published: "2026-10-13T22:23:33+08:00"
link: "https://aws.amazon.com/blogs/architecture/bulk-executor-for-amazon-dynamodb-part-2-lessons-we-learned-the-hard-way/"
tags: ["DynamoDB", "Bulk Executor", "AWS Glue"]
---

# Bulk Executor for Amazon DynamoDB, Part 2: Lessons we learned the hard way

AWS分享DynamoDB批量执行工具Bulk Executor的设计取舍与实现经验。

[阅读原文](https://aws.amazon.com/blogs/architecture/bulk-executor-for-amazon-dynamodb-part-2-lessons-we-learned-the-hard-way/)

## 内容

In the [Introducing open source Bulk Executor for Amazon DynamoDB](https://aws.amazon.com/blogs/database/introducing-open-source-bulk-executor-for-amazon-dynamodb/) blog post, you learned about the purpose and usage of the *Bulk Executor* tool. In this Part 2 post, we share the story of how we built it: the design tradeoffs, surprises, gotchas, and eventual workarounds. Think of it as your travel guide for working with Amazon DynamoDB and AWS Glue.

## Design requirements

*Bulk Executor* is a project designed to run actions in bulk against many or all items in a table. For example you can mass delete old items or compare two tables for equality.

Three core requirements shaped most of the decisions that follow: running a bulk command should feel like a local script (real-time output, interruptible with `^C`), it should scale to hundreds of parallel workers without the user managing infrastructure, and it should be straightforward to add new commands without tight coupling to the framework.

## Selecting AWS Glue

We selected AWS Glue to drive the parallel execution. It’s a serverless service where you submit *jobs* that get distributed across *workers* (compute instances), each running *tasks* in parallel. For more information, see [Key topics in Apache Spark](https://docs.aws.amazon.com/prescriptive-guidance/latest/tuning-aws-glue-for-apache-spark/key-topics-apache-spark.html). Our command-line client starts a job and AWS Glue handles distributing the work across potentially hundreds of workers.

We also considered Amazon Simple Queue Service (Amazon SQS) with AWS Lambda, AWS Fargate, Amazon EMR, and Ray. We decided to use AWS Glue because it gave us both serverless parallelism and a built-in DynamoDB connector, so we got much of the hard stuff at no cost. The following short code sample shows how to read or write items:

```
# Read from DynamoDB into a Spark DataFrame
dataframe = (
    spark.read
    .format("dynamodb")
    .option("dynamodb.input.tableName", "source")
    .option("dynamodb.throughput.read", "40000")
    .option("dynamodb.consistentRead", "false")
    .load()
)

# Write to DynamoDB from a Spark DataFrame
(
    dataframe.write
    .format("dynamodb")
    .option("dynamodb.output.tableName", "sink")
    .option("dynamodb.throughput.write", "40000")
    .option("dynamodb.item.size.check.enabled", "true")
    .save()
)
```

The Spark DataFrame gave us the built-in capabilities that we needed. Specifically:

* A [where/filter](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.filter.html#pyspark.sql.DataFrame.filter) that accepts a Spark SQL condition to filter the data.
* An [orderBy](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.orderBy.html) that sorts the data.
* A [limit](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.limit.html) that controls the number of items.

On the back of these capabilities, we built the `find` command as our first command with its `--where`, `--orderby`, and `--limit` parameters requiring almost no coding on our part. If you want to print the 100 most recent undelivered orders, you can issue a bulk command like this:

```
./bulk find --table orders --where "status = 'undelivered'" --orderby timestamp desc --limit 100
```

The `count` command uses the same code but counts the items instead of printing them. The `delete` command does the same, but after finding the items runs parallel batch delete calls to remove them.

One downside of the Spark connector is that it doesn’t fully represent the source table data types. It simplifies the data and, for example, makes no distinction between a string set and a list of strings.

## Estimating costs

When working against large tables, we wanted to give a cost estimate before starting the work. Predicting the future is always hard. Here’s how we did it.

For reads, we look at the table’s metadata (updated approximately every 6 hours, so beware a table that you recently loaded can read as smaller than it really is) to learn its recent size and calculate the read request units necessary for a full scan. For on-demand tables the math is straightforward: call the Pricing API to get the cost per million read request units for the region, multiply, done.

For provisioned mode, cost depends on the provisioned level, auto scaling headroom, and job duration, making estimation harder. Our heuristic is to take two-thirds of the on-demand price (divide by 1.5). The reasoning: a table provisioned at 100 percent utilization costs about 30 percent of the equivalent on-demand throughput. However, 100 percent is rarely achievable in practice. At 50 percent utilization, the cost is about 60 percent. We use 67 percent because it’s better to quote a little high.

For the `delete` command, write costs depend on how many items match, which we don’t know until after scanning. So `delete` calculates pricing in two phases: first the read cost estimate up front, then after finding the matches, the write cost based on the size of the deletion set.

For the `fill` command, which mass loads synthetic data according to a custom generator, we first generate some sample items to know the approximate size of the items, then price accordingly.

We don’t estimate AWS Glue Data Processing Unit (DPU) costs for two reasons. First, knowing how much compute will be required can’t be done simply. Second, we observed that for large jobs, DPU costs tend to be a small fraction of the DynamoDB costs. This makes sense, because an AWS Glue worker running at a small hourly cost can drive a huge amount of database activity. For small jobs, DPU is a larger fraction because of the overhead of getting things started, but the absolute dollars are low. You can specify `--XWaitForDPU` to see actual DPU costs reported after execution.

Every `--X` parameter is a parameter to the Bulk Executor itself, as opposed to the command being run. We modeled this after the Java Virtual Machine convention.

## Job termination (^C)

We needed a way for the caller to terminate processing, for example if the pricing estimate comes back higher than expected. Pressing `^C` stops the client Python script immediately but leaves the AWS Glue job running until its timeout.

We solved this by having the Python code catch the interrupt signal programmatically. An interrupt handler sees the `^C` and sets an *interrupted* flag. This flag gets noticed by a watcher loop that’s always running. Usually it’s watching for things like AWS Glue state changes. But when it sees the interrupt, it actively directs the AWS Glue job to stop before proceeding with a clean exit of the client-side program. Now one `^C` cleanly stops both sides.

## Mandating point-in-time recovery (PITR)

A command like `delete` has the potential to delete more than anticipated. We made the design choice to require point-in-time recovery (PITR) to be enabled on any table receiving a mutating command. That way if your `--where` clause doesn’t do exactly what you wanted, you have a way to roll back.

This is one reason we built out the `revert-export` command to undo writes in place based on a PITR-driven incremental export. See our previous blog post [“Recover from accidental DynamoDB changes using Bulk Executor”](https://aws.amazon.com/blogs/database/recover-from-accidental-dynamodb-changes-using-bulk-executor/).

## Watching execution (CloudWatch Live Tail)

In our first version, the client polled Amazon CloudWatch Logs for AWS Glue worker output. This was inefficient and meant output appeared delayed and in chunks. Switching to [Amazon CloudWatch Live Tail](https://aws.amazon.com/blogs/mt/announcing-live-tail-feature-for-amazon-cloudwatch-logs/) let job output stream to the client in near real-time.

This introduced a problem: when `find` returned only a small number of matches things worked fine, but with large result sets we got incomplete output. The root cause: Live Tail displays [at most 500 events per second](https://docs.aws.amazon.com/cli/latest/reference/logs/start-live-tail.html). Beyond that, it streams only a sample of matching events.

Our solution was to write large output (from `find` or `diff`) to an Amazon Simple Storage Service (Amazon S3) bucket and only stream the first 10 results to the terminal, plus a link to the full data set.

Live Tail had two more surprises. Events can arrive out of order, so we built a reordering layer. Also, AWS Glue jobs can complete before their final log events appear in CloudWatch (there are a few seconds of propagation delay), so we couldn’t stop listening the moment the job stopped. We implemented a “microwave popcorn monitor”: stop listening only after a few seconds of silence.

## Fast and useful error handling

When an AWS Glue task hits an error, it logs an exception and by default the stack trace goes into the logs for the client to see. If the error is in only one task, that’s manageable, if a bit verbose. But if it’s something that hits every task (like a bad `--where` clause), you get hundreds of identical stack traces flooding the terminal. We addressed this with four patterns.

On the client side, each command validates parameters before starting the AWS Glue job. A typo gets caught locally without AWS Glue ever spinning up.

Inside AWS Glue, we create an `error_accumulator` that’s a [Spark accumulator](https://spark.apache.org/docs/latest/api/python/reference/api/pyspark.Accumulator.html). Instead of letting exceptions propagate up from tasks en masse, each task adds its exception to the accumulator. The Spark driver then extracts the first error and prints only that: one clean message instead of hundreds of duplicates, followed by a graceful job shutdown.

Continuously, on the client side, the Live Tail stream of events goes through a pattern matcher looking for error patterns that will never self-resolve (like `AccessDeniedException`, `ModuleNotFoundError`, `OutOfMemoryError`) and can trigger an immediate job stop rather than letting every task fail with the same error.

Also, to prevent “scary” stack traces for something as simple as a typo in a `--where` clause, we use a special app-specific exception type that a command can choose to throw when wanting to give an error and not a stack trace. Only developer-type errors should generate stack traces.

It took a while but we developed an approach to error handling that we liked: catch errors as quickly as possible, simplify them down to show the user only what’s necessary, and have the final line of each execution indicate if the job succeeded or failed (and why). We also added color coding (red for errors, yellow for warnings) to make issues easier to spot.

## DynamoDB connector compared to direct access

The AWS Glue connector reads and writes DataFrames, but it has no way to delete items. For the `delete` command we had no choice but to make direct DynamoDB API calls. The command logic uses the connector to first find the matching items (giving a DataFrame), then iterates over the items to perform deletes using batch writes. Here’s a simplified version:

```
def delete_partition(partition, table_name, keys):
    table = dynamodb_resource.Table(table_name)
    with table.batch_writer() as batch:
        for record in partition:
            item = json.loads(record)
            key = {k: item[k] for k in keys}
            batch.delete_item(Key=key)

# Distribute deletes across workers
records.toJSON().foreachPartition(
    lambda partition: delete_partition(partition, table_name, keys)
)
```

Each Spark partition gets a slice of the matching items, and `foreachPartition()` runs the delete function in parallel across workers. The `batch_writer()` handles batching the individual deletes into efficient `batch_write_item` calls under the hood.

We built `fill` and `load-export` to write items directly by using `batch_writer` also, instead of constructing a DataFrame.

This pattern of going direct worked so well that it inspired us to rethink how we approached the first commands we wrote. We built a `scancount` command to explore whether counting could be faster without the connector.

The answer: consistently faster, because of less overhead. The connector-based `count` has to load every item into the AWS Glue context to then filter them and count what survived the filter. With `scancount`, we use DynamoDB [segmented scan](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Scan.html) with push-down predicates and `Select: COUNT` so nothing comes out of the database except the count itself with the filter already having been applied. Each worker scans its own segment of the table in parallel:

```
def _count(table_name, index_name, filter_expression,
             segment, total_segments, total_matched_accumulator, error_accumulator):
    table = dynamodb_resource.Table(table_name)

    scan_kwargs = {
        "Select": "COUNT",
        "Segment": segment,
        "TotalSegments": total_segments
    }
    if index_name:
        scan_kwargs["IndexName"] = index_name
    if filter_expression:
        scan_kwargs["FilterExpression"] = filter_expression

    # Error handling code removed
    local_count = 0
    while True:
        response = table.scan(**scan_kwargs)
        local_count += response.get("Count", 0)
        if "LastEvaluatedKey" not in response:
            break
        scan_kwargs["ExclusiveStartKey"] = response["LastEvaluatedKey"]

    total_matched_accumulator.add(local_count)
    return local_count

parallelize_count = 100
rdd = spark_context.parallelize(range(parallelize_count), parallelize_count)
rdd.foreach(lambda worker_id: _count(table_name, index_name,
    filter_expression, worker_id, parallelize_count,
    total_matched_accumulator, error_accumulator))
```

The tradeoff: `scancount` accepts a raw `--filter-expression` instead of the higher-level `--where` Spark SQL syntax, since there’s no DataFrame involved.

The code for `diff` and `copy` also does direct reads instead of using the connector. With these commands, it wasn’t for speed but to make sure they keep perfect data type fidelity.

A side note on `diff`: it was important for each task to write its subset of output directly to its own Amazon S3 object, without ever centralizing the output back to the driver, which would not scale.

## Rate limiting

The connector provides built-in rate limiting. However, for our commands making direct API calls (such as `delete`, `fill`, `copy`, and `scancount`), there’s no rate limiting. With enough AWS Glue workers running loops unconstrained, it usually generates unwanted throttles.

We built a distributed rate limiter that coordinates across all workers. The approach is described in detail in Rate-limiting calls to Amazon DynamoDB using Python Boto3, [Part 1](https://aws.amazon.com/blogs/database/rate-limiting-calls-to-amazon-dynamodb-using-python-boto3-part-1/) and [Part 2: Distributed Coordination](https://aws.amazon.com/blogs/database/rate-limiting-calls-to-amazon-dynamodb-using-python-boto3-part-2-distributed-coordination/).

Users control this with `--XMaxReadRate` and `--XMaxWriteRate` parameters. If unspecified, we investigate the environment to infer the appropriate rates based on account and table settings and quotas.

Recently, we added a feature to issue a (yellow) warning if the max read or write rate won’t allow the work to complete within the `--XTimeout` (which defaults to one hour). Better to warn the user early: if even the maximum rate can’t finish within the timeout, the user can restart with a higher rate or a longer timeout.

## Building a library of commands

We started with the idea that commands should be straightforward to drop in, like new Unix commands. The loose coupling has paid off in contributions from outside the original core team. So far we’ve seen:

* The [diff command](https://aws.amazon.com/blogs/database/efficiently-compare-items-across-two-amazon-dynamodb-tables/) contributed by Chris Gillespie.
* The `sql` command contributed by John Terhune.
* The `load` command contributed by Arjan Schaaf.
* The [load-export](https://aws.amazon.com/blogs/database/filter-transform-and-load-your-dynamodb-table-exports-using-aws-glue/) and [revert-export](https://aws.amazon.com/blogs/database/recover-from-accidental-dynamodb-changes-using-bulk-executor/) commands contributed by Ruskin Dantra.

Each command is its own Python module loaded by name. The contract is lightweight: export a `run(job, spark_context, glue_context, parsed_args)` function and use the shared conventions (the `error_accumulator` for exceptions, the distributed rate limiter for DynamoDB calls, and a shared library to help with cost estimates).

## Upgrading to new AWS Glue versions, with the help of AI

A few months ago, we migrated from AWS Glue 4 to [AWS Glue 5](https://aws.amazon.com/blogs/big-data/introducing-aws-glue-5-0-for-apache-spark/). The benefits: faster job startup and a new DynamoDB connector that loads directly into a DataFrame (the old connector required a DynamicFrame intermediate step, adding overhead and complexity).

The migration also gave us a chance to measure the new connector against the old one. We used AI tooling to generate a suite of stress tests comparing both connectors under AWS Glue 5, varying table sizes and read/write patterns. The AI ran these tests for hours, collected the results, and produced a comparison report that gave us the confidence the upgrade was worthwhile.

This migration had been on our backlog for a while and we kept postponing it. With AI handling the test generation and execution, we finished it in one interactive working session.

Since then we’ve upgraded to [AWS Glue 6](https://aws.amazon.com/blogs/big-data/introducing-aws-glue-6-0-for-apache-spark/), this time to capture the 30 percent lower costs for DPU-hours.

## Implementing an AI linter

We noticed some things are hard to test using either unit tests or end-to-end tests. For example, we have some data that exists in three places in three different formats, and we want to make sure those three definitions do not drift apart.

First, we have a README that explains some aspects of security. You can either let us generate a new AWS Glue job role for you, or you can pass in your own custom role by name. It explains, in English prose, the minimum AWS Identity and Access Management (IAM) permissions required by the AWS Glue job role if you create your own. That’s one definition.

The second definition is that when we create the role, we attach the right set of permissions on the role. The third definition is that when you provide the role we check the role’s effective permissions (partly through the IAM policy simulator and partly by reading its attached policies) to confirm that you’ve given the role the proper minimum. This follows the principle that we should error out early here if not, instead of on first execution.

It would be a bad and subtle bug if, as the permissions requirements change, any of the three differently-formatted statements of the same core facts diverge. It’s not easy to compare English prose with role-creating logic with IAM-checking logic.

Our solution was to create an AI linter. It’s a [folder in the project](https://github.com/awslabs/amazon-dynamodb-tools/tree/main/tools/bulk_executor/ai_lint) with a README that defines the linter behavior and a subfolder with a set of rules each held as a markdown file. When desired, we can ask AI to run the linting. No coding required.

Other rules we have say that every command (including commands in the future) should impose rate limiting, whether through the connector or Python library. That’s not easy to test, but easy for AI to reason about. Another rule is every command with large output must write the output to Amazon S3 (following a particular location selection convention) and output to the terminal a bounded preview with a link.

Any false alarms are only informative to us as a development team, and we can refine the rules to remove them. Of course, AI authored the markdown files themselves too.

## Conclusion

None of the problems we solved were individually massive. They were all little things: Live Tail sampling events, `^C` not reaching the remote job, error messages repeating hundreds of times, not knowing costs in advance, unbounded read and write rates. But each one made the tool frustrating to use until we fixed it. If you’re building your own tooling on AWS Glue, we hope these solutions save you some discovery time. We also hope our experience using AI for long-running or hard-to-run tests gives you some ideas.

The project is open source on [GitHub](https://github.com/awslabs/amazon-dynamodb-tools/tree/main/tools/bulk_executor) and we welcome contributions. Now that you’ve seen the internals, you have everything you need to write your own commands. Write the `run()` function and rely on the harness for the rest. If you think it’s generally useful, send us a pull request!

---

## About the authors
