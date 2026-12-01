---
title: "Process your PDFs for scalable search and analytics with BigQuery document AI"
source: "Google Cloud Blog"
category: "人工智能"
score: 76
published: "2026-12-02T01:00:00+08:00"
link: "https://cloud.google.com/blog/products/data-analytics/document-intelligence-in-bigquery-with-parse-chunk-and-search/"
tags: ["BigQuery", "文档解析", "RAG"]
---

# Process your PDFs for scalable search and analytics with BigQuery document AI

BigQuery 支持用标准 SQL 解析、切分 PDF 并做向量检索，构建端到端 RAG 与文档分析流水线。

[阅读原文](https://cloud.google.com/blog/products/data-analytics/document-intelligence-in-bigquery-with-parse-chunk-and-search/)

## 内容

You can now build an end-to-end retrieval-augmented generation and document analytics pipeline over complex PDFs and documents in BigQuery using standard SQL. By combining layout-aware document parsing and chunking, background vector maintenance in autonomous embedding tables, and natural-language retrieval, you can turn raw files from Google Cloud Storage into searchable, analytics-ready tables that join directly with your structured business data.

### **Why PDF and document parsing is the bottleneck for enterprise RAG**

Enterprises store critical knowledge inside millions of unstructured PDFs and documents, including annual financial reports, supplier contracts, clinical protocols, and equipment manuals. Bringing those documents into a retrieval-augmented generation workflow to ground your agent or extract structured metrics usually requires stitching together a complex, multi-system pipeline outside your data warehouse:

* **Brittle text splitting breaks document context:** Simple character or token splitters cut right through multi-column layouts, section headers, and financial tables. Separating table headers from rows or headings from paragraphs degrades vector embedding quality and retrieval accuracy.
* **Repeated multimodal calls drive up latency and cost:** Sending entire 100-page filings to a multimodal model for every analytical question fetches the binary file and bills input tokens repeatedly, while general vision prompts can drop rows on dense tables or lack verifiable bounding-box coordinates for compliance audits.
* **External pipelines add operational overhead:** Extracting layout structure usually requires deploying separate Python workers, managing optical character recognition processors, and orchestrating custom jobs to re-ingest text chunks into your database.
* **Unstructured chunks become isolated from structured data:** Standalone vector databases isolate document passages from core analytical data, making cross-table joins difficult.

To solve these challenges, two native document intelligence functions are now generally available in BigQuery: document chunking([AI.CHUNK\_DOCUMENT](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-chunk-document)) and document layout parsing([AI.PARSE\_DOCUMENT](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-parse-document)). Paired with autonomous embedding generation([AI.EMBED](https://cloud.google.com/bigquery/docs/autonomous-embedding-generation)) and semantic search ([AI.SEARCH](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-search)), these functions let you parse, chunk, embed, search, and join unstructured documents at scale using GoogleSQL.

### **What BigQuery document intelligence functions do and why they stand out**

Both functions bring the [Document AI layout parser](https://cloud.google.com/document-ai/docs/layout-parse-chunk) directly into BigQuery so you can process unstructured documents based on visual layout and hierarchy rather than raw character counts.

* **Layout-aware chunking powered by Document AI:** The document chunking function analyzes titles, headings, sections, paragraphs, lists, and tables to split files into semantically coherent passages. Instead of cutting text at arbitrary character counts, it preserves context across structural boundaries and records the starting and ending page numbers for every chunk. You can also tune the target maximum chunk size up to 2,000 tokens, with a default of 1,000 tokens.
* **Fine-grained layout extraction and visual grounding:** When you need element-level control before chunking or prompting, the document parsing function extracts every title, heading, paragraph, list item, image, page header, page footer, and table into a native BigQuery JSON structure. It converts complex tables with merged cells into structured HTML and captures the page number and normalized bounding-box coordinates for every block.
* **Automated processor management with no idle fees:** You do not need to manually create, train, or manage Document AI processors. When you run either function, BigQuery automatically provisions a single layout parser processor in your project and reuses it across queries. You only pay standard Document AI per-page processing rates and BigQuery slot usage, with no idle holding fee.
* **Direct Cloud Storage ingestion with end-user credentials:** For rapid prototyping and batch ingestion, you can pass a Cloud Storage URI path or wildcard pattern directly into your query. BigQuery authenticates using your end-user credentials by default, so you can start parsing or chunking files immediately without setting up external connections first.
* **Built to scale across massive document repositories:** As your workload grows from a few dozen PDFs and documents to millions of files, both functions scale with BigQuery's distributed execution engine. They accept Cloud Storage URIs, object tables, standard tables containing object references, or directory listing subqueries, and capture file-level parsing errors per row without failing your entire multi-terabyte query.
* **Designed to join unstructured and structured data:** Because your parsed blocks and document chunks land in standard BigQuery tables alongside Cloud Storage object metadata, you can immediately join extracted document content with your structured business tables in a single query.

### **When to use document chunking vs. document layout parsing**

Both functions use the same underlying Document AI layout parser, and you can use them independently or together depending on your workload:

* **Use document chunking for turnkey RAG and semantic search:** Reach for the chunking table-valued function when your goal is to split documents into context-rich text passages for vector embedding, semantic retrieval, and question answering in a single step.
* **Use document layout parsing for pre-filtering, table extraction, visual citations, and redaction:** Reach for the scalar parsing function when you want to parse large documents once and filter by page range, section type, or keyword in SQL before paying generative model token costs. It is also ideal when you need to isolate HTML tables for structured extraction, highlight exact bounding boxes in a frontend user interface, or mask sensitive personal information in text blocks before passing them to a language model.
* **Chain both functions to parse once and chunk later:** If you run multiple analytical workflows over the same document corpus, you can materialize the full hierarchical layout tree once with the parsing function and pass that stored column directly into the chunking function later without calling the Document AI processor a second time.

|  |  |  |
| --- | --- | --- |
| **Capability** | **AI.CHUNK\_DOCUMENT** | **AI.PARSE\_DOCUMENT** |
| **Function type** | Table-valued function returning one row per chunk | Scalar function returning one JSON object per document |
| **Primary use cases** | Turnkey RAG ingestion, autonomous embeddings, and semantic search with AI.SEARCH | Parse-once SQL pre-filtering, HTML table extraction, visual bounding-box citations, and PII redaction |
| **Input sources** | Cloud Storage URI, object table, ObjectRef query, or raw-docai output from AI.PARSE\_DOCUMENT | Cloud Storage URI or ObjectRef value |
| **Key output fields** | chunk\_id, start\_page, end\_page, content, status, uri, size, updated, ref | metadata.schema, errors, and blocks array containing id, type, content, page\_number, and bbox |
| **Table handling** | Keeps table content grouped with surrounding section headings inside text chunks | Emits each table block as structured HTML preserving row and column spans |

### **Build a serverless RAG pipeline in three SQL steps**

Let's walk through how you can build a complete RAG retrieval pipeline over a bucket of PDF annual reports in three SQL statements.

### **Step 1: Create an autonomous embedding table**

First, create a BigQuery table to store your document chunks and configure an autonomous embedding column. Defining a generated embedding column tells BigQuery to automatically compute and maintain vector embeddings in the background whenever new chunks arrive.

You can use the built-in Gemma embedding model so that your text stays inside BigQuery and embeddings are computed using BigQuery slots, or you can point to a Gemini platform embedding endpoint.

code\_block
:   <ListValue: [StructValue([('code', "CREATE SCHEMA IF NOT EXISTS rag\_demo;\r\n\r\n\r\nCREATE TABLE rag\_demo.doc\_chunks (\r\n uri STRING, -- source PDF in Cloud Storage\r\n chunk\_id INT64,\r\n start\_page INT64,\r\n end\_page INT64,\r\n content STRING, -- extracted chunk text\r\n -- BigQuery fills in and maintains this column in the background\r\n content\_embedding STRUCT<result ARRAY<FLOAT64>, status STRING>\r\n GENERATED ALWAYS AS (\r\n AI.EMBED(content, model => 'embeddinggemma-300m')\r\n -- Or use a Gemini platform endpoint:\r\n -- AI.EMBED(content, connection\_id => 'us.my\_connection',\r\n -- endpoint => 'text-embedding-005')\r\n ) STORED OPTIONS (asynchronous = TRUE)\r\n);"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fd83c0fe810>)])]>

### **Step 2: Ingest PDF chunks with AI.CHUNK\_DOCUMENT and EUC**

Next, parse your PDFs and insert the layout-aware chunks into your table. By passing a Cloud Storage wildcard URI directly to the chunking function, BigQuery authenticates with your end-user credentials, runs the Document AI layout parser across every matching PDF, and writes the structured chunks into your table.

Filtering for rows with an empty status string keeps only the chunks that parsed cleanly, while BigQuery's background service begins populating the embedding column automatically.

code\_block
:   <ListValue: [StructValue([('code', "INSERT INTO rag\_demo.doc\_chunks (uri, chunk\_id, start\_page, end\_page, content)\r\nSELECT uri, chunk\_id, start\_page, end\_page, content\r\nFROM AI.CHUNK\_DOCUMENT(\r\n 'gs://my-bucket/annual-reports/\*.pdf',\r\n chunk\_size => 500 -- optional; default is 1000 tokens\r\n)\r\nWHERE status = ''; -- keep only chunks that parsed without errors"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fd83c0ff910>)])]>

### **Step 3: Fetch related chunks with AI.SEARCH**

Once your chunks are ingested and embedded, you do not need to write nested embedding subqueries to search them. Pass your table, the source text column name, and a natural-language question directly into the search function.

`BigQuery automatically embeds your search query using the same model configured on the table and returns the most relevant document chunks along with their source URI and page boundaries.`

code\_block
:   <ListValue: [StructValue([('code', "SELECT\r\n base.uri,\r\n base.start\_page,\r\n base.end\_page,\r\n base.content,\r\n distance\r\nFROM AI.SEARCH(\r\n TABLE rag\_demo.doc\_chunks,\r\n 'content', -- column that has a generated embedding\r\n 'What were the main drivers of revenue growth in 2025?',\r\n top\_k => 5\r\n)\r\nORDER BY distance;"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fd83c0fd8d0>)])]>

### **Bonus: Join unstructured document chunks with structured tables**

Because your PDF chunks and embeddings live inside BigQuery alongside your operational data, you can combine semantic search with relational analytics in one query.

For example, if you have a structured table of company metadata and financial metrics, you can join it directly with your semantic search results to filter or enrich your retrieved PDF passages, or pass the combined context into a generative function to synthesize a grounded answer:

code\_block
:   <ListValue: [StructValue([('code', "SELECT\r\n f.company\_name,\r\n f.ticker,\r\n f.fiscal\_year\_revenue\_usd,\r\n search\_results.base.uri,\r\n search\_results.base.start\_page,\r\n search\_results.base.end\_page,\r\n search\_results.base.content,\r\n search\_results.distance\r\nFROM AI.SEARCH(\r\n TABLE rag\_demo.doc\_chunks,\r\n 'content',\r\n 'What were the main drivers of revenue growth in 2025?',\r\n top\_k => 10\r\n) AS search\_results\r\nJOIN rag\_demo.company\_financials AS f\r\n ON search\_results.base.uri = f.report\_gcs\_uri\r\nWHERE f.sector = 'Technology'\r\nORDER BY search\_results.distance;"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fd83c0ffa90>)])]>

### **Go further: Parse document layout, extract tables, and reuse parsed output**

When your workflow requires inspecting individual layout blocks, extracting structured rows from dense tables, or surfacing bounding-box coordinates before running downstream analytics, you can use the document parsing function directly.

### **Filter layout blocks by page and element type**

Instead of sending an entire 200-page filing to a generative model, you can parse the document layout once into a BigQuery table and use standard SQL to isolate specific pages and block types. Each block in the default layout schema includes its sequential identifier, block type, text or HTML table content, page number, and normalized bounding box.

code\_block
:   <ListValue: [StructValue([('code', "-- Parse PDFs into structured JSON and filter for headings and tables on pages 1 to 5\r\nWITH parsed\_docs AS (\r\n SELECT\r\n uri,\r\n AI.PARSE\_DOCUMENT(ref) AS parsed\_doc\r\n FROM\r\n OBJ.LIST('gs://my-bucket/annual-reports/\*.pdf')\r\n)\r\nSELECT\r\n uri,\r\n INT64(block.id) AS block\_id,\r\n INT64(block.page\_number) AS page\_num,\r\n STRING(block.type) AS block\_type,\r\n STRING(block.content) AS block\_content,\r\n block.bbox AS bounding\_box\r\nFROM\r\n parsed\_docs,\r\n UNNEST(JSON\_QUERY\_ARRAY(parsed\_doc.blocks)) AS block\r\nWHERE\r\n STRING(block.type) IN ('heading', 'table')\r\n AND INT64(block.page\_number) BETWEEN 1 AND 5;"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fd83c0ff110>)])]>

### **Extract structured columns from parsed HTML tables**

Annual reports, invoices, and clinical trial summaries often contain complex tables with merged cells where general multimodal prompts can misalign columns. Because the layout parser emits each table block as structured HTML that preserves row and column spans, you can filter specifically for table blocks and pass that compact HTML into a generative extraction query to produce typed BigQuery columns with lower token usage:

code\_block
:   <ListValue: [StructValue([('code', "-- Isolate parsed HTML tables and extract strongly typed financial columns\r\nWITH parsed\_financial\_reports AS (\r\n SELECT\r\n uri,\r\n AI.PARSE\_DOCUMENT(ref) AS parsed\_doc\r\n FROM\r\n OBJ.LIST('gs://my-bucket/financial-reports/\*.pdf')\r\n),\r\ntable\_blocks AS (\r\n SELECT\r\n uri,\r\n INT64(block.page\_number) AS page\_num,\r\n STRING(block.content) AS table\_html\r\n FROM\r\n parsed\_financial\_reports,\r\n UNNEST(JSON\_QUERY\_ARRAY(parsed\_doc.blocks)) AS block\r\n WHERE\r\n STRING(block.type) = 'table'\r\n)\r\nSELECT\r\n uri,\r\n page\_num,\r\n AI.GENERATE(\r\n CONCAT('Extract quarterly revenue figures from this HTML table: ', table\_html),\r\n output\_schema => 'fiscal\_quarter STRING, revenue\_millions FLOAT64, yoy\_growth\_pct FLOAT64'\r\n ).\* EXCEPT (full\_response, status)\r\nFROM\r\n table\_blocks;"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fd83c0fd950>)])]>

### **Get started today**

With native document layout parsing, structure-aware chunking, autonomous embedding generation, and semantic search, you can go from raw PDFs and documents in Cloud Storage to production-scale retrieval and structured analytics in minutes, using the SQL skills your team already has.

* Read the [AI.CHUNK\_DOCUMENT reference documentation](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-chunk-document) and [AI.PARSE\_DOCUMENT reference documentation](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-parse-document) to explore all supported input sources, authentication options, and output schemas.
* Learn how to configure [autonomous embedding generation](https://cloud.google.com/bigquery/docs/autonomous-embedding-generation) and query tables with [AI.SEARCH](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-search).
* Follow the step-by-step tutorial on [parsing PDFs in a RAG pipeline](https://cloud.google.com/bigquery/docs/rag-pipeline-pdf) and learn more about the [Document AI layout parser](https://cloud.google.com/document-ai/docs/layout-parse-chunk) to try it in your own BigQuery project.
