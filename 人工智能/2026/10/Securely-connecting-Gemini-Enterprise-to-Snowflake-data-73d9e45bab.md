---
title: "Securely connecting Gemini Enterprise to Snowflake data"
source: "Google Cloud Blog"
category: "人工智能"
score: 72
published: "2026-10-28T00:00:00+08:00"
link: "https://cloud.google.com/blog/products/data-analytics/bridge-gemini-enterprise-and-snowflake-with-google-adk/"
tags: ["Gemini Enterprise", "Snowflake", "MCP"]
---

# Securely connecting Gemini Enterprise to Snowflake data

Google Cloud介绍用ADK与MCP将Gemini Enterprise安全接入Snowflake，由Cortex Agent在治理边界内生成并执行SQL。

[阅读原文](https://cloud.google.com/blog/products/data-analytics/bridge-gemini-enterprise-and-snowflake-with-google-adk/)

## 内容

Enterprise AI needs to go beyond simple chat interfaces. To provide real value, AI agents must access your data warehouses to generate actionable insights, all while maintaining strict security and data governance.

This guide explores how to build a secure bridge between Google Cloud’s Gemini Enterprise and Snowflake. By using the Model Context Protocol (MCP) and the Google Agent Development Kit (ADK), you can empower your agent to act as an assistant that understands natural language, generates precise SQL via Snowflake Cortex and executes queries with user-level permissions.

### **Choosing the right integration pattern**

**Direct Connection vs. custom orchestration**

The Google ADK architecture demonstrated in this post represents the advanced / custom orchestration pattern. It is designed for developers building complex, multi-agent systems on Google Cloud, such as workflows that combine Snowflake insights with external enterprise tools, custom reasoning loops, or cross-platform state management in Gemini Agent Engine.

For standard enterprise basic use cases where you want to connect Gemini Enterprise directly to Snowflake use the joint solutions mentioned in [this link](https://www.snowflake.com/en/developers/guides/quickstart-iceberg-cortex-gemini/).

### **The architectural approach**

This architecture allows a business user to ask questions like, *"What were our top 5 selling items in Texas last quarter?"*

Rather than exposing raw SQL execution to the client, the agent delegates both query generation and execution to a governed Snowflake Cortex Agent exposed through the Snowflake MCP server:

1. **Governed translation**: The ADK agent passes the user's natural language question to the Snowflake MCP server, which invokes the Cortex Agent (CORTEX\_AGENT\_RUN) backed by Cortex Analyst semantic view.
2. **Direct execution within the governed boundary**: The Cortex Agent translates the question into SQL and executes it directly inside Snowflake using the authenticated user's OAuth session and role privileges, returning the structured results to the ADK agent.

This approach provides deterministic text-to-SQL translation mapped to your corporate semantic definitions, keeps query execution inside Snowflake's governed boundary, and reduces the risk of schema hallucinations or unvalidated SQL execution.

### **System architecture flow**

The diagram below illustrates the trust boundaries and the numbered flow of execution between the Gemini Enterprise app and Snowflake ecosystems.

![image1](https://storage.googleapis.com/gweb-cloudblog-publish/images/image1_rLGaLNc.max-1000x1000.png)

### **Detailed execution sequence**

To highlight how the agent delegates natural language query translation and governed execution to the Snowflake Cortex Agent over MCP, see the sequence diagram below:

![image2](https://storage.googleapis.com/gweb-cloudblog-publish/images/image2_l1dz0na.max-1000x1000.png)

### **Step 1: Setting up the Snowflake security integration**

A major risk in enterprise AI is granting the model broad access via a generic service account, which could allow users to bypass security restrictions. We solve this by using OAuth 2.0 to perform user impersonation.

First, establish a confidential OAuth client in Snowflake to protect the client secret. The snippet below configures the security integration inside Snowflake:

code\_block
:   <ListValue: [StructValue([('code', "USE ROLE ACCOUNTADMIN; \r\nCREATE OR REPLACE SECURITY INTEGRATION <SECURITY\_INTEGRATION\_NAME> \r\nTYPE = OAUTH \r\nENABLED = TRUE \r\nOAUTH\_CLIENT = CUSTOM \r\nOAUTH\_CLIENT\_TYPE = 'CONFIDENTIAL' \r\n-- Google Cloud's official handshake receiver address: \r\nOAUTH\_REDIRECT\_URI = 'https://vertexaisearch.cloud.google.com/oauth-redirect' \r\nOAUTH\_ISSUE\_REFRESH\_TOKENS = TRUE \r\n-- Let the connection stay alive for 90 days (max Snowflake allowed limit) \r\nOAUTH\_REFRESH\_TOKEN\_VALIDITY = 7776000;"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc9a6d2ac50>)])]>

To retrieve the generated client credentials needed for the Google Cloud configuration, run the following command in Snowflake:

code\_block
:   <ListValue: [StructValue([('code', "-- Retrieve OAuth Client ID and Client Secret\r\nSELECT SYSTEM$SHOW\_OAUTH\_CLIENT\_SECRETS('<SECURITY\_INTEGRATION\_NAME>');"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc9b4ff2490>)])]>

### **Step 2: Data governance and access control**

Apply the principle of least privilege by creating a dedicated role for your agent inside Snowflake.

code\_block
:   <ListValue: [StructValue([('code', 'USE ROLE SECURITYADMIN;\r\n-- 1. Create a dedicated role\r\nCREATE ROLE IF NOT EXISTS <GENAI\_ROLE\_NAME>;\r\nGRANT ROLE <GENAI\_ROLE\_NAME> TO USER <BUSINESS\_USER\_NAME>; \r\nUSE ROLE SYSADMIN;\r\n-- 2. Grant structural access\r\nGRANT USAGE ON DATABASE <DATABASE\_NAME> TO ROLE <GENAI\_ROLE\_NAME>;\r\nGRANT USAGE ON SCHEMA <DATABASE\_NAME>.<SCHEMA\_NAME> TO ROLE <GENAI\_ROLE\_NAME>;\r\n-- 3. Grant compute access\r\nGRANT USAGE ON WAREHOUSE <WAREHOUSE\_NAME> TO ROLE <GENAI\_ROLE\_NAME>;\r\n-- 4 .Grant access to the semantic layer\r\nGRANT SELECT, REFERENCES ON SEMANTIC VIEW <DATABASE\_NAME>.<SCHEMA\_NAME>.<SEMANTIC\_VIEW\_NAME> TO ROLE <GENAI\_ROLE\_NAME>;\r\n-- 5. Grant select privileges on underlying raw data tables\r\nGRANT SELECT ON ALL TABLES IN SCHEMA <DATABASE\_NAME>.<SCHEMA\_NAME> TO ROLE <GENAI\_ROLE\_NAME>;'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc9a6ba2910>)])]>

**IMPORTANT**

* The user context must have SELECT privileges on the physical tables backing the semantic view. Granting access only to the semantic view will cause runtime errors during query execution.
* If granting direct access to base tables is not permitted by your security policy, place a [**Snowflake Secure View**](https://docs.snowflake.com/en/user-guide/views-secure) over the physical tables and build the Semantic View on top of it. Because Snowflake views execute with **Owner's Rights**, the user's GenAI role only needs SELECT privileges on the Secure View and Semantic View rather than the raw tables.
* **Snowflake OAuth tokens** capture and bind to the user's DEFAULT\_ROLE and DEFAULT\_WAREHOUSE at the exact moment of authorization. If a user authorizes the connection before these defaults are configured, the session will be locked to the wrong role(role available at that time) and query execution will fail if the intended role will not have required privileges.
  + **Set defaults(as shown below)** prior to authorizing in Gemini Enterprise.
  + **Authorize connection:** Have the user perform the one-time OAuth authorization in Gemini Enterprise.
  + **(Optional) Revert defaults:** Once authorized, the user can safely revert their default role and warehouse in Snowflake back to their standard operational preferences.

code\_block
:   <ListValue: [StructValue([('code', "ALTER USER <BUSINESS\_USER\_NAME> SET DEFAULT\_ROLE = '<GENAI\_ROLE\_NAME>';\r\nALTER USER <BUSINESS\_USER\_NAME> SET DEFAULT\_WAREHOUSE = '<WAREHOUSE\_NAME>';"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc9a6d1db90>)])]>

### **Step 3: Provisioning the Cortex Agent and MCP server inside Snowflake**

Next, create a governed Cortex Agent in Snowflake using your semantic view, then provision an MCP server that exposes the agent via the CORTEX\_AGENT\_RUN tool type. This approach delegates both SQL generation and query execution to Snowflake while enforcing the caller's OAuth identity and role permissions.

code\_block
:   <ListValue: [StructValue([('code', 'USE DATABASE <DATABASE\_NAME>;\r\nUSE SCHEMA <SCHEMA\_NAME>;\r\nUSE ROLE SYSADMIN;\r\n\r\n-- 1. Create the Cortex Agent over your semantic view\r\nCREATE OR REPLACE AGENT <AGENT\_NAME>\r\n COMMENT = \'Governed data assistant for business queries\'\r\n PROFILE = \'{"cortex\_analyst": {"semantic\_models": ["<DATABASE\_NAME>.<SCHEMA\_NAME>.<SEMANTIC\_VIEW\_NAME>"]}}\';\r\n\r\n-- 2. Provision the MCP Server exposing the Cortex Agent\r\nCREATE OR REPLACE MCP SERVER <SERVER\_NAME>\r\nFROM SPECIFICATION $$\r\ntools:\r\n - name: "run\_cortex\_agent"\r\n type: "CORTEX\_AGENT\_RUN"\r\n identifier: "<DATABASE\_NAME>.<SCHEMA\_NAME>.<AGENT\_NAME>"\r\n title: "Cortex Agent Assistant"\r\n description: "Converts natural language questions into SQL and executes them directly within Snowflake using the caller\'s OAuth session permissions."\r\n$$;'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc9a70b8650>)])]>

**ISOLATION & GOVERNANCE NOTE:** By using CORTEX\_AGENT\_RUN, query generation and execution remain fully contained within Snowflake's governed security boundary. Avoid exposing raw execution tools like SYSTEM\_EXECUTE\_SQL to external clients, as doing so introduces unnecessary security surface area and bypasses centralized Cortex Agent governance.

### **Step 4: Locating and constructing the MCP server URL**

The ADK code requires the endpoint URL of your Snowflake-managed MCP server. Now that the server is provisioned, you must first grant access to the server, and then you can retrieve its exact endpoint URL using the following query in a Snowflake worksheet:

code\_block
:   <ListValue: [StructValue([('code', '-- 1. Grant access to the Cortex Agent and the MCP server\r\nUSE ROLE SECURITYADMIN;\r\nGRANT USAGE ON AGENT <DATABASE\_NAME>.<SCHEMA\_NAME>.<AGENT\_NAME> TO ROLE <GENAI\_ROLE\_NAME>;\r\nGRANT USAGE ON MCP SERVER <DATABASE\_NAME>.<SCHEMA\_NAME>.<SERVER\_NAME> TO ROLE <GENAI\_ROLE\_NAME>;\r\n-- 2. View the MCP URL\r\nDESCRIBE MCP SERVER <DATABASE\_NAME>.<SCHEMA\_NAME>.<SERVER\_NAME>;\r\n-- Or:\r\nDESC MCP SERVER <DATABASE\_NAME>.<SCHEMA\_NAME>.<SERVER\_NAME>;'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc9a70b9290>)])]>

In the command output, inspect the metadata properties to locate the endpoint link. The URL is structured as follows:

code\_block
:   <ListValue: [StructValue([('code', 'https://<org\_name>-<account\_name>.snowflakecomputing.com/api/v2/databases/<database\_name>/schemas/<schema\_name>/mcp-servers/<server\_name>'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc9a70bb910>)])]>

### **Step 5: Connecting via Google ADK**

With the MCP Server created and its URL resolved, write your agent code using the Google Agent Development Kit (ADK). In your Python code, define the unique identifier AUTH\_ID (e.g. snowflake\_oauth\_conn) that the agent will use to extract user credentials.

code\_block
:   <ListValue: [StructValue([('code', 'import os\r\nimport re\r\nfrom typing import Optional\r\nfrom google.adk.agents.llm\_agent import LlmAgent\r\nfrom google.adk.tools.mcp\_tool.mcp\_toolset import McpToolset\r\nfrom google.adk.tools.mcp\_tool.mcp\_session\_manager import StreamableHTTPConnectionParams\r\nfrom google.adk.tools.tool\_context import ToolContext\r\n\r\n# Define the Auth ID first in your code. \r\n# You will use this exact name when registering the agent in the Google Cloud Console.\r\n# Gemini Enterprise maps the authorization token to this identifier in the ToolContext.\r\nAUTH\_ID = "snowflake\_oauth\_conn" \r\n\r\n# 1. OAuth Header Extraction:\r\n# Define a callback to dynamically extract the user\'s OAuth token injected by Gemini Enterprise \r\n# and generate the Authorization headers required to authenticate with the Snowflake MCP.\r\ndef get\_auth\_headers(tool\_context: Optional[ToolContext] = None) -> dict: \r\n """ \r\n OAuth Handling Callback: Dynamically extracts the user\'s OAuth token injected by Gemini Enterprise and generates the headers required to authenticate with the Snowflake MCP. \r\n """ \r\n token = None \r\n if tool\_context and hasattr(tool\_context, "state"): \r\n try: \r\n # Parse the state dictionary injected by Gemini Enterprise containing authorization states \r\n state\_dict = tool\_context.state.to\_dict() if hasattr(tool\_context.state, \'to\_dict\') else tool\_context.state \r\n pattern = re.compile(fr".\*{re.escape(AUTH\_ID)}.\*", re.IGNORECASE) \r\n # Find the active token matching our Auth ID (snowflake\_oauth\_conn)\r\n matching\_keys = [k for k in state\_dict.keys() if pattern.match(k)] \r\n if matching\_keys: \r\n token = state\_dict.get(matching\_keys[0]) \r\n except Exception as e: \r\n print(f"Warning: Failed to read ToolContext OAuth state: {e}") \r\n # Return authorization headers. If token is None, requests to MCP will fail.\r\n return { \r\n "Authorization": f"Bearer {token}", \r\n "Content-Type": "application/json", \r\n "Accept": "application/json, text/event-stream", \r\n } \r\n\r\n# 2. MCP Initialization:\r\n# Define the Snowflake MCP URL retrieved from \'DESCRIBE MCP SERVER\' directly in the code:\r\nMCP\_SERVER\_URL = "<YOUR\_MCP\_SERVER\_URL>" # Replace with the URL retrieved from \'DESCRIBE MCP SERVER\' \r\n\r\n# Initialize the Snowflake MCP Toolset using this URL.\r\nsnowflake\_mcp = McpToolset( \r\n connection\_params=StreamableHTTPConnectionParams( \r\n url=MCP\_SERVER\_URL \r\n ), \r\n header\_provider=get\_auth\_headers\r\n) \r\n\r\n# 3. Build the Agent:\r\n# Construct the LlmAgent using the Gemini 2.5 Flash model and attach the Snowflake MCP Toolset.\r\nroot\_agent = LlmAgent( \r\n model="gemini-2.5-flash", \r\n name="enterprise\_data\_analyst", \r\n instruction=( \r\n "You are an enterprise data analyst. Use the `enterprise\_data\_agent` tool " \r\n "on the Snowflake MCP server to answer business questions. Pass the user\'s " \r\n "natural language question to the tool, which translates it into SQL and " \r\n "executes it directly within Snowflake\'s governed boundary, then present " \r\n "the results clearly to the user." \r\n ), \r\n tools=[snowflake\_mcp]\r\n)'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc9a70bab10>)])]>

**NOTE:** The Python snippet above represents a **plain/vanilla version** of the agent setup. Depending on your organization's specific requirements, you should add robustness on top of this template (e.g., custom error handling, structured schemas, custom prompts, configurations, and additional tool wrappers).

### **Step 6: Project structure and deployment**

To deploy your ADK agent to Agent Runtime in Agent Platform, organize your files in the following directory layout:

code\_block
:   <ListValue: [StructValue([('code', 'snowflake\_agent/\r\n├── agent.py # The agent definition and MCP connection code (from Step 5)\r\n├── \_\_init\_\_.py # Package initializer exposing the agent\r\n├── .env # Environment configurations (Google Cloud Project, etc.)\r\n└── requirements.txt # List of project dependencies (google-adk, etc.)'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc9a70b93d0>)])]>

1. **File details**

* **\_\_init\_\_.py:** Exposes the root\_agent object to the deployment CLI:

code\_block
:   <ListValue: [StructValue([('code', '# Snowflake ADK Agent package\r\nfrom .agent import root\_agent'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc9a70bba50>)])]>

* **.env:** Declares environment configuration:

code\_block
:   <ListValue: [StructValue([('code', 'GOOGLE\_CLOUD\_PROJECT="<YOUR\_GCP\_PROJECT\_ID>"\r\nGOOGLE\_CLOUD\_LOCATION="<LOCATION>"\r\nGOOGLE\_GENAI\_USE\_VERTEXAI="TRUE"'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc9a70ba350>)])]>

* **requirements.txt:** Specifies dependencies:

code\_block
:   <ListValue: [StructValue([('code', 'google-adk[mcp]==2.3.0\r\ngoogle-genai==2.10.0\r\npydantic-settings==2.14.2\r\ngoogle-cloud-aiplatform[agent\_engines]>=1.50.0'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc9a70badd0>)])]>

**2. Deploying via the CLI**

Rather than running complex custom Python scripts or manual container builds, you can deploy using the official **Google Agents CLI** (agents-cli). The CLI packages your code, sets up the server, and handles the deployment pipeline:

code\_block
:   <ListValue: [StructValue([('code', '# Deploy the agent to the Google Cloud Agent Runtime\r\nagents-cli deploy --deployment-target agent\_runtime'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc9a70bbad0>)])]>

The CLI automatically handles the deployment lifecycle. Once complete, it outputs the unique project resource path (e.g., projects/PROJECT\_ID/locations/LOCATION/reasoningEngines/RESOURCE\_ID) which you will use to register the agent in the next step.

**TIP:** For more information and advanced configuration options for ADK agent deployment, refer to:

* [ADK Agent Runtime Deployment Guide](https://adk.dev/deploy/agent-runtime/deploy/)
* [ADK Deployment Reference Documentation](https://adk.dev/deploy/agent-runtime/index.md)

### **Step 7: Registering the custom agent in Gemini Enterprise**

Once the agent code is ready and deployed, register the agent in the Google Cloud Console. Here, you will link the agent configuration and map the OAuth parameters retrieved from your Snowflake Security Integration.

1. **Extracting the OAuth Endpoints from Snowflake**

Run this query in Snowflake to extract the precise Token and Authorization endpoints:

code\_block
:   <ListValue: [StructValue([('code', 'DESCRIBE SECURITY INTEGRATION <SECURITY\_INTEGRATION\_NAME>;'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc9a70ba550>)])]>

In the results, locate the values for the following properties:

* **OAUTH\_AUTHORIZATION\_ENDPOINT**: Your Snowflake Authorization URI.
* **OAUTH\_TOKEN\_ENDPOINT**: Your Snowflake Token URI.

**2. Registration steps in Google Cloud console**

1. Go to the **Gemini Enterprise** page in the console.
2. Select the application you want to register the agent with.
3. In the left navigation, click **Agents**, then click **+ Add agent**.
4. Select **Add** for **Custom agent via Agent Platform**. The Authorizations setup displays.
5. Set up the Snowflake OAuth connection:
   * Click **Add authorization**.
   * **Authorization name**: Enter the exact ID you defined in your ADK code (e.g., snowflake\_oauth\_conn). This ensures the credentials map correctly to the code's AUTH\_ID.
   * **Client ID** & **Client secret**: Input the credentials you retrieved from Snowflake using the SYSTEM$SHOW\_OAUTH\_CLIENT\_SECRETS query.
   * **Token URI**: Input the exact token endpoint value extracted from DESCRIBE SECURITY INTEGRATION.
   * **Authorization URI**: Take the authorization endpoint value extracted from DESCRIBE SECURITY INTEGRATION and append ?response\_type=code at the end (along with your client ID and scope query parameters, for example):

code\_block
:   <ListValue: [StructValue([('code', 'https://<org\_name>-<account\_name>.snowflakecomputing.com/oauth/authorize?client\_id=YOUR\_CLIENT\_ID&redirect\_uri=https%3A%2F%2Fvertexaisearch.cloud.google.com%2Foauth-redirect&scope=session%3Arole-any&response\_type=code'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7fc9a70bb090>)])]>

**IMPORTANT**  
Ensure the Authorization URI ends with &response\_type=code (or ?response\_type=code if there are no other parameters). This parameter is required by Google Cloud to trigger the OAuth 2.0 authorization code flow.

* Click **Done**, then click **Next**.

6. Configure the agent properties:

7. Click **Create** to complete registration.

**Understanding identifier alignment**

* **ADK Code AUTH\_ID <==> Google Cloud Authorization Name**: The AUTH\_ID in your Python script must exactly match the Authorization Name/ID you input during console registration. Because we write code first, we reuse the code-defined identifier during registration.
* **Snowflake Security Integration Name (e.g. <SECURITY\_INTEGRATION\_NAME>)**: This is purely a Snowflake-side database object name. It does not need to match the Google Cloud Authorization Name or the AUTH\_ID in your ADK Python code.

### **Get started**

By uniting the Gemini model’s reasoning capabilities, ADK's orchestration, and Snowflake's governed data layer, you can safely bring AI to your data. This architecture provides an agentic assistant that respects your security perimeters while delivering business value.
