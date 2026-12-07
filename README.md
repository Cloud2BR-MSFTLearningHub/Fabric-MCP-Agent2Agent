# Fabric data agents: Copilot Studio, MCP, and Microsoft Foundry

> **Documentation reviewed:** December 6, 2026. Features, interfaces, licensing, and regional availability change; verify the linked Microsoft documentation and your tenant before deploying.

This guide prepares data in Fabric, creates a data agent, and explores supported ways to use it from Copilot Studio, MCP clients, and Microsoft Foundry. The core [Fabric data agent](https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent) is generally available; individual integrations and features can have different preview statuses and limitations.

> **Security and data handling:** Agent responses can leave the Fabric compliance boundary or geographic region when sent to an external client or Copilot Studio. Review the destination's terms, data handling, tenant settings, permissions, and your organization's policies before connecting or sharing data. Never paste access tokens or production secrets into a repository, prompt, screenshot, or chat.

## Choose the integration

| Route | When to use it | Current Microsoft guidance |
| --- | --- | --- |
| **Copilot Studio: Fabric IQ Data MCP tool** | Add a published Fabric data agent to a Copilot Studio agent using the GitHub Copilot harness. | [Tool-based guide](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-microsoft-copilot-studio-tool); follow its current prerequisites and channel instructions. |
| **Copilot Studio: connected Fabric agent** | Use the earlier connected-agent experience with the standard harness. | [Connected-agent guide](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-microsoft-copilot-studio) is labeled **preview**; Teams is validated, while Microsoft 365 Copilot is not currently supported for this route. |
| **Data agent MCP endpoint** | Connect a compatible custom client or development tool directly to the published data agent. | [Data agent MCP server](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-mcp-server); requires MCP streamable HTTP and a Fabric bearer token. |
| **Microsoft Foundry: Fabric IQ tool** | Connect a Foundry agent to a supported Fabric IQ hosted MCP server. | [Fabric IQ tool (preview)](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/fabric-iq); use discovery and the server's returned authentication audience. |

These are different integration paths. The older **Agents > Add an agent** experience is not the same as adding **Fabric IQ Data MCP** under **Tools**. Agent-to-agent collaboration and MCP are related concepts, not interchangeable protocol names; a connected agent does not by itself establish that the A2A protocol is used.

```mermaid
flowchart LR
    U["User"] --> C["Copilot Studio"]
    C -->|GitHub Copilot harness: Fabric IQ Data MCP tool| F["Published Fabric data agent"]
    C -->|Standard harness: connected agent preview| F
    M["MCP client"] -->|Streamable HTTP + Fabric token| F
    A["Microsoft Foundry agent"] -->|Fabric IQ tool preview| F
    F --> D["Authorized Fabric data sources"]
```

The diagrams and screenshots later on this page show earlier workshop experiences; UI names and supported features can differ from the current paths above.

<details markdown="1">
<summary><b>List of References</b> (Click to expand)</summary>

- [Microsoft MCP Servers](https://github.com/microsoft/mcp) - Catalog of official Microsoft MCP (Model Context Protocol) server implementations for AI-powered data access and tool integration
- [Connect your agent to an existing Model Context Protocol (MCP) server](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent)
- [Connect agents to Microsoft Fabric with Fabric IQ (preview)](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/fabric-iq)
- [Data agent as an MCP server](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-mcp-server)
- [Consume a Fabric data agent as a Copilot Studio tool](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-microsoft-copilot-studio-tool)
- [Microsoft Fabric end-to-end security scenario](https://learn.microsoft.com/en-us/fabric/security/security-scenario)
- [Fabric data agent example with the AdventureWorks dataset (preview)](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-end-to-end-tutorial)
- [What is Microsoft Foundry?](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry)
- [Best Practice Guidance for PTU](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/best-practice-guidance-for-ptu/4152133) - blog
- [Copilot Studio MCP Catalog](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-microsoft-mcp-servers)
- [Connect to an existing Model Context Protocol (MCP) server](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent)
- [Microsoft Copilot Studio - MCP](https://github.com/microsoft/mcsmcp) - GitHub repo
- [Consume a Fabric Data Agent in Microsoft Copilot Studio (preview)](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-microsoft-copilot-studio) - Agent
- [Connect to an existing Model Context Protocol (MCP) server](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent) - MCP
- [Connecting an Agent in Copilot Studio to an MCP Server](https://techcommunity.microsoft.com/blog/microsoft365copilotblog/connecting-an-agent-in-copilot-studio-to-an-mcp-server/4448362) - blog 
- [Connect AI Agents to Fabric API for GraphQL with a local Model Context Protocol (MCP) server](https://learn.microsoft.com/en-us/fabric/data-engineering/api-graphql-local-model-context-protocol)
- [Fabric data agent concepts](https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent)
- [How to create a Fabric data agent](https://learn.microsoft.com/en-us/fabric/data-science/how-to-create-data-agent)
- [Fabric data agent example with the AdventureWorks dataset (preview)](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-scenario): `This example sets up a Fabric data agent to enable conversational AI over enterprise data`. It connects to a lakehouse with the AdventureWorks dataset and allows users to ask natural language questions. The agent interprets queries, accesses data from sources like warehouses, semantic models, and KQL databases, and returns insights. It simplifies data interaction without requiring code or SQL.

</details>

<details markdown="1">
<summary><b>Table of Content</b> (Click to expand)</summary>

- [Prepare your data](#prepare-your-data)
- [Use Fabric Data Agent Preferred for Semantic Models](#use-fabric-data-agent-preferred-for-semantic-models)
- [Connect the data agent in Copilot Studio](#connect-the-data-agent-in-copilot-studio)
- [Connect a direct MCP client](#connect-a-direct-mcp-client)
- [Connect Microsoft Foundry](#connect-microsoft-foundry)
- [Troubleshooting and validation](#troubleshooting-and-validation)

</details>

> `How we move from basic coding all the way to AI agents?`


```mermaid
flowchart LR
    A[Scripting: Line-by-line instructions] --> B[Machine Learning: Packages + statistical foundations]
    B --> C[LLMs: Reasoning, understanding, human-like responses]
    C --> D[Agents: LLMs with ability to act]

    %% Styling
    classDef step fill:#4a90e2,stroke:#333,stroke-width:2px,color:#fff,font-weight:bold;
    class A,B,C,D step;
```

<details markdown="1">
<summary><b> More details about it here </b> (Click to expand)</summary>
  
> - We all `start with scripting`, no matter the language, it’s the first step. `Simple/complex instructions, written line by line`, to get something done
> - Then comes `machine learning`. At this stage, we’re not reinventing the math, we’re `leveraging powerful packages built on deep statistical and mathematical foundations.` These tools let us `automate smarter processes, like reviewing claims with predictive analytics. You’re not just coding anymore; you’re building systems that learn and adapt.`
> - `LLMs`. This is what most people mean when they say `AI.` Think of `yourself as the architect, and the LLM as your strategic engine. You can plug into it via an API, a key, or through integrated services. It’s not just about automation, it’s about reasoning, understanding, and generating human-like responses.`
> - And finally, `agents`. These are LLMs with the `ability to act`. They don’t just respond, `they take initiative. They can create code, trigger workflows, make decisions, interact with tools, with other agents. It’s where intelligence meets execution`

</details>

<details markdown="1">
<summary><b> Before Fabric</b> (Click to expand)</summary>

<p float="left">
  <img src="https://github.com/brown9804/MSCloudEssentials_LPath/assets/24630902/c47ad7c0-375e-4257-b56e-7b3b89619e2f" width="450" height="200" />
  <img src="https://github.com/user-attachments/assets/1cbb0198-774c-498d-ab60-2f4c8e2a4218" width="350" height="190" />
</p>

> E.g of a solution prior Microsoft Fabric:

<div align="left">
  <img src="https://github.com/user-attachments/assets/af2aa6cb-0349-481b-abe4-d8c470551899" 
       alt="Centered Image" 
       style="width: 70%; border: 2px solid #4CAF50; border-radius: 5px; padding: 5px;"/>
</div>

> Now from one place:

<div align="left">
  <img src="https://github.com/user-attachments/assets/aaf00cd7-531a-4dc8-bf2f-c7606c607b87" 
       alt="Centered Image" 
       style="width: 70%; border: 2px solid #4CAF50; border-radius: 5px; padding: 5px;"/>
</div>

<div align="left">
  <img src="https://github.com/user-attachments/assets/8fdb3198-8fda-4dd0-869e-b0dccb268a30" 
       alt="Centered Image" 
       style="width: 70%; border: 2px solid #4CAF50; border-radius: 5px; padding: 5px;"/>
</div>

From [Microsoft Documentation](https://learn.microsoft.com/pt-br/fabric/fundamentals/microsoft-fabric-overview)

</details>

> Low code approach (Copilot Studio Agents):

<img width="1141" height="669" alt="MCP-Fabric-Agent2Agent-CopilotStudio-databricks+data-agents+copilot-Studio drawio" src="https://github.com/user-attachments/assets/76be59e3-f48e-4c01-aa58-464463658d92" />

> Full code approach (AI Foundry Agents):

<img width="1141" height="668" alt="MCP-Fabric-Agent2Agent-CopilotStudio-data agent Fabric + AI Foundry drawio" src="https://github.com/user-attachments/assets/5742dc3a-427d-4ab5-862d-ba291a31fc35" />

> **Licensing and cost:** Fabric capacity and Copilot Studio/Foundry usage can incur separate charges. Copilot Credit consumption depends on the harness, features, tools, channel, and licensing; a single message can incur multiple charges. See the current [Copilot Studio billing rates](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-messages-management), [licensing](https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing), and [Fabric pricing](https://azure.microsoft.com/en-us/pricing/details/microsoft-fabric/).

## Prepare your data

> [Medallion Architecture](https://cloud2br-msftlearninghub.github.io/Fabric-MCP-Agent2Agent/medallion-architecture/): Explore the structured approach to data management.

 <div align="center">
   <img src="https://github.com/user-attachments/assets/2c5141ea-4f3a-4054-b8bd-313efde24ff0" alt="Centered Image" style="border: 2px solid #4CAF50; border-radius: 2px; padding: 2px; width: 900px; height: auto;"/>
 </div>

> Or if you need to handle `complex data transformations and large-scale data processing`, you can use our combined solution of **Fabric + Databricks**. This powerful combination leverages the strengths of both platforms to provide a robust data processing pipeline. This workshop on [Fabric with Databricks for Data Analytics](https://microsoft.github.io/TechExcel-Fabric-with-Databricks-for-Data-Analytics/) offers a comprehensive step-by-step guide on developing Medallion Architecture using Fabric and Databricks. <br/>

<p align="center">
  <img width="650" alt="image" src="https://github.com/user-attachments/assets/2c4f94c6-de41-4b59-b812-0c122483ff53" />
</p>

Click [here to read more about Azure Databricks + Fabric](https://github.com/Cloud2BR-MSFTLearningHub/DemosScenarios-TechTalks/blob/main/0_Azure/2_AzureAnalytics/3_Databricks/1_demos/0_MedallionArch_Fabric%2BDatabricks/README.md) `better together`

## Use Fabric Data Agent (Preferred for Semantic Models)

> A Fabric data agent can answer natural-language questions over supported sources, including lakehouses, warehouses, Power BI semantic models, KQL databases, and ontologies. Instructions and examples provide context, but do not guarantee accurate answers; evaluate responses against trusted data.

Key Features:

- Customizable Q&A Systems: Tailor the AI to answer specific questions relevant to your organization.
- Generative AI: Leverage advanced AI to interact with your data, enhancing data-driven decision-making.
- Ease of Use: Users can ask natural-language questions; evaluate generated queries and answers against trusted results before relying on them.

E.g: 

<img width="1886" height="831" alt="image" src="https://github.com/user-attachments/assets/79f455c8-da0e-4187-b370-f98aff2985ed" />

<img width="1897" height="837" alt="image" src="https://github.com/user-attachments/assets/3e92d177-c0e6-456c-b965-980aff12a16d" />

<details markdown="1">
<summary><b> Setup required</b> (Click to expand)</summary>

1. Please ensure you read all the [prerequisites](https://learn.microsoft.com/en-us/fabric/data-science/how-to-create-data-agent#prerequisites)
2. **Tenant switch enabled**: These features must be activated as mentioned here [prerequisites](https://learn.microsoft.com/en-us/fabric/data-science/how-to-create-data-agent#prerequisites)
 
    <video controls width="550" aria-label="Fabric Data Agent tenant setting walkthrough">
      <source src="https://github.com/user-attachments/assets/f0df6fb9-e139-4c97-9b68-a6ea05eb6584" type="video/mp4">
      Your browser does not support the video tag.
    </video>

3. **Capacity**: Use a paid Fabric F2 or higher, or Power BI Premium per capacity P1 or higher with Fabric enabled. Capacity and other licensing requirements depend on the route and workload.
4. **Workspace configured with Fabric Capacity**:

    <img width="200" height="300" alt="image" src="https://github.com/user-attachments/assets/7fbfb16d-a32a-4540-bd03-e6b3c0412a5b">

    <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/1cb31d49-6138-4c95-835a-a61ccb08661b">

5. At least one supported source with data, such as a warehouse, lakehouse, Power BI semantic model, KQL database, mirrored database, or ontology. The caller needs appropriate access. Configure cross-geo AI processing and storage only as required by the [tenant settings](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-tenant-settings). Copilot Studio additionally requires the licenses listed in its integration guide.
      
</details>

<details markdown="1">
<summary><b> How it works</b> (Click to expand)</summary>

1. Go to the `workspace`, click on `+ New item`, search for `Data agent`, and select it.

    <img width="550" alt="image" src="https://github.com/user-attachments/assets/42ff0a1c-3e61-4e24-8bb5-e56db6fe9b7e" />

2. Choose the name for the Data agent instance:
   
     <video controls width="550" aria-label="Create a Fabric Data Agent walkthrough">
       <source src="https://github.com/user-attachments/assets/752734e4-f7f6-44a3-8ccb-069ac005a410" type="video/mp4">
       Your browser does not support the video tag.
     </video>

3. Add data:
   
     <video controls width="550" aria-label="Add data to a Fabric Data Agent walkthrough">
       <source src="https://github.com/user-attachments/assets/9800e74e-cbca-45ff-a712-bb2e8a095bb5" type="video/mp4">
       Your browser does not support the video tag.
     </video>

4. Relate tables, and start asking!

     <img width="550" alt="image" src="https://github.com/user-attachments/assets/77d5ddbe-8230-440d-9617-d937da48b3cd" />

</details>

> **Note**
> A published Fabric data agent also exposes its own MCP server; custom integrations must use a compatible MCP client and Fabric authentication. See [Connect a direct MCP client](#connect-a-direct-mcp-client).

<details markdown="1">
<summary><b> Examples of what to ask</b> (Click to expand)</summary>

| **Question**                                                                 | **Example of it looks**                                                                                       |
|------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| **Data Exploration**                                                         |                                                                                                               |
| - Can you provide an overview of this dataset?  <br/> - Are there any missing values or anomalies in this dataset?                               |            <img width="500" alt="image" src="https://github.com/user-attachments/assets/2a43117e-3b29-46f8-98b7-f097df425429">|
|  What are the key variables in this data?                                   |       <img width="500" alt="image" src="https://github.com/user-attachments/assets/621c6237-7c79-4c67-981a-e9d7afccf29f">|
| **Data Insights**                                                            |                                                                                                               |
| What patterns or trends can you identify in this data?                     |<img width="500" alt="image" src="https://github.com/user-attachments/assets/899653c3-fa41-4834-8606-37759a7f1ad6">               |
| Can you highlight any correlations between variables?                      | <img width="500" alt="image" src="https://github.com/user-attachments/assets/a9442f38-ade1-45ee-9cb6-4adf8bdbf0f7">              |
| What are the outliers in this dataset?                                     | <img width="500" alt="image" src="https://github.com/user-attachments/assets/1c0d07b2-91fe-4335-9760-886c10e77bb9">                 |

</details>

## Connect the data agent in Copilot Studio

### Prepare and publish

1. In a Fabric workspace on an eligible capacity, create a data agent and add the supported source and relevant tables. For a lakehouse, load files into tables first. Add specific instructions and representative examples where supported.
2. Test questions against known results, inspect generated queries, and publish the agent with a detailed description. Confirm the maker can read both the agent and its data sources.
3. Use the same tenant and account for Fabric and Copilot Studio during setup. Confirm workspace, capacity, tenant settings, licensing, and intended data handling.

### Newer tool-based experience: GitHub Copilot harness

1. In Copilot Studio, select the desired environment. From **Agents**, select the arrow next to **New agent**, then **Agent** under **Optimize your business processes** as described in Microsoft's [tool-based guide](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-microsoft-copilot-studio-tool).
2. On the agent's **Build** tab, select **Tools > +**, search for **Fabric**, and select **Fabric IQ Data MCP**. Create or choose the Microsoft Fabric IQ connection. This connector is specific to the Copilot Studio integration; it is not a standalone connector for Power Automate, Power Apps, or Logic Apps.
3. From the OneLake catalog, select the published data agent. Write a precise tool description identifying its subject area, source, and supported questions.
4. Choose **User** or **Maker** authentication. User mode uses each end user's access to the agent and underlying data; Maker mode uses the maker's credentials, so users see data through the maker's access. Select Maker only after explicit security and data-owner review.
5. Add orchestration instructions, **Save**, and use **Preview** to test both correct and ambiguous questions. Use **Evaluate** for a repeatable test set, including a user without access in User mode.
6. Publish and enable an appropriate channel following the current tool-based guide. Microsoft documents Teams and Microsoft 365 Copilot in that experience; verify availability and licensing in your tenant.

### Earlier connected-agent experience: standard harness (preview)

For the earlier experience, choose **Agents > Add an agent > Microsoft Fabric**, create or select the Fabric data agent connection, and choose a published agent. Configure its description and **User authentication** or **Agent author authentication**, then enable generative orchestration, test, and publish. In User mode each user needs access to the agent and underlying data; author mode uses the author's access and requires careful review. Follow the [connected-agent guide](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-microsoft-copilot-studio) for its connector and current limitations. That route is documented as preview, validated for Teams, and not currently supported in Microsoft 365 Copilot.

The following images and video illustrate the earlier connected-agent workflow and may not match the newer tool-based UI:

<img width="1898" height="993" alt="image" src="https://github.com/user-attachments/assets/94620e12-61df-4233-93db-b04af1bdd294" />

<img width="1870" height="814" alt="image" src="https://github.com/user-attachments/assets/568a6489-7939-4b31-aec1-d554689b73cc" />

<video controls width="550" aria-label="Fabric Data Agent connected to Copilot Studio">
  <source src="https://github.com/user-attachments/assets/bdb581c2-ccc9-48b1-a4ce-6b3c465f10bc" type="video/mp4">
  Your browser does not support the video tag.
</video>

## Connect a direct MCP client

1. Publish the Fabric data agent and open **Settings > Model Context Protocol**. Copy its server URL and check the advertised tool name and description.
2. Use a client that supports MCP **streamable HTTP** and can attach a Fabric bearer token. The endpoint follows `https://api.fabric.microsoft.com/v1/mcp/workspaces/{workspaceId}/dataagents/{dataAgentId}/agent`; copy the actual URL from the agent settings.
3. Obtain a token for `https://api.fabric.microsoft.com/.default` with a supported identity, and grant that identity access to the agent and its data sources. Use the [official Python and VS Code walkthrough](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-mcp-server) for setup; avoid committing credentials.
4. The client must perform MCP initialization, discover the exposed tool, and call it using the advertised schema; this is not an arbitrary REST endpoint. The server does not support dynamic client registration or client identity metadata. Compatible clients can also use its documented tasks extension for long-running requests.
5. For unattended scenarios, review [service principal authentication (preview)](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-service-principal), tenant settings, permissions, and limitations; that guide currently excludes managed identities and service-principal access to KQL-backed agents.

## Connect Microsoft Foundry

Microsoft's older [Fabric data agent tool](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/fabric) was scheduled for deprecation on November 6, 2026. For new work, follow the current [Fabric IQ tool guide (preview)](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/fabric-iq); for existing agents, see its [migration instructions](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/fabric-iq#migrate-from-the-fabric-data-agent-tool).

In Foundry, connect **Fabric IQ (OneLake Catalog)**, select the appropriate item and hosted MCP server, configure the documented identity and permissions, then attach the tool to your agent. For API discovery, Microsoft documents a storage-audience discovery token and a potentially different `auth.audience` for the selected server; preserve its returned URL and query parameters. For a data agent, publish it first, verify same-region data-source capacity requirements and supported authentication, and test with authorized and unauthorized users. Foundry's Fabric IQ connection authentication is distinct from a direct MCP client's service-principal token.

## Troubleshooting and validation

| Symptom | Check |
| --- | --- |
| Agent missing from Copilot Studio | Publish it, confirm same tenant/account and workspace access, and use the correct harness and integration route. |
| Empty or denied results | Check the selected User/Maker identity, data agent and underlying source permissions, row/column security, tenant policy, and data-source availability. |
| MCP connection fails | Verify the published endpoint, streamable HTTP, Fabric token audience, and client support for authentication without dynamic client registration. |
| Wrong or unreliable answers | Improve the agent and tool descriptions, model relationships and business definitions; compare generated queries and answers with trusted results. |
| Works in one channel but not another | Check the specific route's channel support and current documentation; connected-agent preview and the newer tool-based route have different support. |

Re-test after data, permission, connector, model, or product changes. Do not treat generated answers as guaranteed correct.
