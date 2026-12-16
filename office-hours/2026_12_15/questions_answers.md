# December 15, 2026 Office Hours Q&A

## Discussion: OpenAI Skydive and the chat/work/code modes in AI apps

📹 [0:20](https://youtube.com/watch?v=42aHUV6tWFM&t=20)

OpenAI released [Skydive](https://openai.com/index/meet-skydive/), a real-time computer-use experience, in the ChatGPT app for macOS. It is currently rolling out only to Pro users. Usage is capped: participants reported limits ranging from 2.7 to 25 hours per week, depending on the plan and mode. Pamela did not try it because she didn't want to pay $100 a month just to test a new product. She asked anyone with access to share their experience.

The ChatGPT desktop app is now the umbrella application, with separate chat and Codex modes. OpenAI also announced [bringing chat and work together in ChatGPT](https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt), which moves agentic work capabilities into the main chat experience. Other AI apps follow similar patterns:

* **Microsoft Copilot** has home and code experiences, and home has both chat and cowork modes.
* **Claude desktop** has chat and code modes. Instead of a dedicated work mode, it relies on connectors, apps, and projects. It also offers Claude Duet, a proactive agent that costs $500.

Chat, work, and code seem to be the three common modalities, and every company is still figuring out the right UI to separate them. Pamela finds the number of options confusing and hopes the experiences become more unified.

## Discussion: First impressions of GPT-6.3 Astra

📹 [6:46](https://youtube.com/watch?v=42aHUV6tWFM&t=406)

[GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) is OpenAI's new flagship model. It ranks highly on the usual benchmarks, including the Artificial Analysis Intelligence Index, Terminal Bench, and Frontier Code, though Fable 5.2 beats it in a few places. Pamela switched to it from Opus 5.5 this week and has found it very good. Gemini 4 Neon, released in the last few weeks, also has good reviews, but she hasn't tried it yet.

The announcement also highlights physical engineering, especially CAD work for 3D printers and laser cutters. Its demos also show games and floor-plan-based design.

### What's new in the API: video, audio, and persistent reasoning

📹 [17:50](https://youtube.com/watch?v=42aHUV6tWFM&t=1070)

The OpenAI API adds several built-in capabilities:

* **[Video understanding](https://developers.openai.com/api/docs/guides/tools-video-understanding):** Analyze an uploaded video, preferably uploaded through the Files API, or supply frames from your application.
* **Audio understanding:** It works best for short audio files under about 20 minutes. Split longer recordings, such as hour-long talks, into chunks.
* **[Persistent reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning):** Instead of setting a reasoning effort, you let the model reason persistently with a 24-hour deadline (currently the only option). You also give it a clock tool so it can check how much time is left. This lets the model check its work and explore alternatives. It requires significant code changes, and it is available in Codex but not yet in GitHub Copilot.

[GPT-6.3 Astra is also available in Microsoft Foundry](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure?pivots=azure-openai#gpt-63), but at launch Foundry accepts only text and image input, not audio or video. [Persistent reasoning](https://learn.microsoft.com/azure/foundry/openai/how-to/reasoning#persistent-reasoning-experimental) is supported as an experimental feature in the Responses API.

## Will voice-driven computer use like Skydive change how people work?

📹 [10:06](https://youtube.com/watch?v=42aHUV6tWFM&t=606)

One participant argued that Skydive is impressive fast computer use but won't change how people work, and that local small models combined with cloud models could do the same thing. Much of the current progress is about making AI consumer-friendly rather than about new technical capabilities. New interfaces also improve accessibility. For example, someone holding a baby can't use their hands and needs voice. Pamela had a baby on her lap for about four years. During that time, even Copilot autocomplete was a huge help. For people without hands-free options, voice-driven agents can be a game changer.

### Should developers build assistants or connectors?

📹 [11:54](https://youtube.com/watch?v=42aHUV6tWFM&t=714)

The current trend is "super agents": easy-to-use assistants that just work, so you don't have to worry about them breaking or about wiring them up to data. Examples include OpenAI's Skydive, Muse, Grok, and Copilot's autopilot. Pamela uses [Instinct](https://instinct.com/) through an iMessage thread. It is connected to her Google Calendar and Gmail and handles household scheduling and reminders. As a developer she could build something similar, but it's valuable that it simply works.

For developers, this means the opportunity is often in building connectors rather than agents. If you build an MCP server, people can bring their favorite agent to your data. The likely consumer ecosystem is that everyone has a favorite assistant agent, connected to many MCP servers, skills, and plugins. Inside enterprises, teams will probably still build company-specific agents and interfaces.

### Do the usage limits prevent people from changing their habits?

📹 [14:48](https://youtube.com/watch?v=42aHUV6tWFM&t=888)

A participant pointed out that a few hours a week isn't enough to change how people use a computer. Building a habit does take more time. Still, Pamela has never used voice AI for five straight hours, and the limit is enough to find out whether voice interaction works for you. Talking to a computer still feels strange to her, so practice helps.

### Was the Skydive demo sped up?

📹 [15:31](https://youtube.com/watch?v=42aHUV6tWFM&t=931)

Some participants suspected the demo was sped up or used fast mode or a dedicated server. Demo videos are sometimes sped up, and it's better to show the real speed. Keynote demos often use special demo modes or fake data because of the pressure to look polished, and because something like bad conference Wi-Fi can break a live demo. Pamela is torn about this, but she prefers not to work on keynotes for that reason.

### How does an agent know what to do without constantly asking for instructions?

📹 [19:44](https://youtube.com/watch?v=42aHUV6tWFM&t=1184)

An agent is only useful if it's connected to the data you care about. Pamela uses the agents with the best connections to her data. Her GitHub Copilot setup connects to Work IQ, Gmail, Twitter, and GitHub. Instinct connects to Gmail and Google Calendar, which run most of her personal life. Adoption depends on two things together: capable, user-friendly agents with features like automations, background tasks, scheduled jobs, and memory, and connections to the places where your data lives. ChatGPT supports MCP and plugins, so it can connect to many sources. At Ignite, many demos showed ChatGPT connected to Microsoft MCP offerings.

## How do you secure which data a RAG chatbot can retrieve from databases and PDFs?

📹 [21:44](https://youtube.com/watch?v=42aHUV6tWFM&t=1304)

Never enforce security in the system prompt. The right approach depends on what kind of security you need.

If the goal is to restrict which users can see which data, respect access control lists:

1. Store ACLs in the index itself, using Entra object IDs and Entra group IDs rather than names.
2. Get the user's Entra ID or OAuth token.
3. Run a filtered search that returns only documents the user is allowed to see.

This is built into Foundry IQ (Azure AI Search), and you can apply the same idea in any retrieval system. Pamela covered identity-aware retrieval in her [Ignite talks](https://pamelafox.org/talks/).

### How do you keep a domain-specific chatbot from going off topic?

📹 [30:28](https://youtube.com/watch?v=42aHUV6tWFM&t=1828)

The follow-up referred to people tricking a Chipotle ordering chatbot into writing Python code. That's a different problem from data access control. How strictly to enforce it depends on how much harm off-topic answers cause. An ordering bot writing Python is mostly just funny.

For this kind of boundary, a well-written system prompt can be enough, but you have to red team it:

* Run the [AI Red Teaming Agent](https://learn.microsoft.com/azure/foundry/concepts/ai-red-teaming-agent), which uses an adversarial LLM, against your agent ([cloud setup instructions](https://learn.microsoft.com/azure/foundry/how-to/develop/run-ai-red-teaming-cloud?tabs=python)). Its built-in risk categories focus mostly on unsafe content such as violence. The "prohibited actions" category is mostly about disallowed tool use, so it isn't really an off-topic check. However, red teaming scans often reveal when an agent goes off script.
* Build a custom evaluation for off-topic behavior. Ask your coding agent to generate adversarial prompts that try to trick your agent into going off topic, then test against them.

Intent-based routing before retrieval is another option. If you add a router, use a fast decision model, such as Microsoft Decision One or the OpenAI decisions API. For an example, see the [complexity router from the Ignite BRK300 session](https://github.com/microsoft/ignite26-BRK300-building-agentic-retrieval-from-diy-to-foundry-iq/blob/main/python/diy-complexity-routing/main.py). Any router needs tuning: you'll adjust its prompt and confidence threshold. Either way you need evals, so start by evaluating a prompt-only approach. Then decide whether adding a router would make you more confident.

### Which decision model should you use for routing?

📹 [37:33](https://youtube.com/watch?v=42aHUV6tWFM&t=2253)

[Microsoft Decision One](https://learn.microsoft.com/azure/foundry/foundry-models/how-to/use-foundry-models-microsoft-decision) (now at version 1.1) is good for routing because it's fast. It has a smaller context window and is text-only. Pamela assumes these limits still apply, but they may be changing. The OpenAI decisions API has a million-token context window and is multimodal.

## Where's the line between Foundry IQ knowledge graphs and Fabric IQ?

📹 [24:03](https://youtube.com/watch?v=42aHUV6tWFM&t=1443)

The line is blurring, but the general guidance is that [Foundry IQ knowledge graphs](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/knowledge-graphs-in-foundry-iq-improve-evidence-recall-with-fewer-tokens/4573663) are for unstructured data. Foundry IQ supports two kinds of graphs:

* **Entity relationship graphs** use an ontology and help you zoom in on specific questions, especially counting and other quantified questions. If you've already built a Fabric IQ ontology, you can bring it to Foundry IQ because it uses a common format. Pamela thinks the format is RDF.
* **Topic graphs** help you zoom out to answer broader, thematic questions.

Foundry IQ's document ingestion pipelines are optimized and tested for documents. Keep structured business data from sources like a lakehouse or Azure SQL in relational form in Fabric. If you also have documents such as PDFs, PowerPoints, Word files, Markdown, or HTML, and you want retrieval over them, add Foundry IQ. You *can* bring structured relational data into Foundry IQ, but there is little benefit unless the fields contain large amounts of text that you want to treat as unstructured data. For rows of integers, floats, and short strings, Foundry IQ is probably overkill.

### Should data extracted from documents stay in Foundry IQ or move to Fabric?

📹 [28:19](https://youtube.com/watch?v=42aHUV6tWFM&t=1699)

Yes, keep data where it is most at home: data extracted from documents in Foundry IQ, and structured business data in Fabric. The two can connect in both directions, with preview features:

* A Foundry IQ knowledge base can add a [Fabric data agent](https://learn.microsoft.com/azure/search/agentic-knowledge-source-how-to-fabric-data-agent) or a [Fabric ontology](https://learn.microsoft.com/azure/search/agentic-knowledge-source-how-to-fabric-ontology) as a knowledge source.
* A Fabric data agent can [connect to a Foundry IQ index](https://learn.microsoft.com/fabric/data-science/data-agent-ai-search-index), which is an index rather than a knowledge base. This lets the agent combine unstructured content with structured sources. The data agent still needs at least one structured source, such as a warehouse, lakehouse, semantic model, KQL database, mirrored database, or ontology.

## Can GQL queries in Foundry IQ filter on relationship properties?

📹 [29:02](https://youtube.com/watch?v=42aHUV6tWFM&t=1742)

Both Foundry IQ and Fabric now support graph queries on entities with GQL. [Fabric graphs](https://learn.microsoft.com/fabric/graph/gql-graph-types#define-edge-types-and-families) can attach values directly to a relationship. For example, a `workAt` edge between `Person` and `Company` can carry a `workFrom` year, so each of Amira's jobs keeps its own start year:

```mermaid
flowchart LR
    A["Amira (Person)"] -- "workAt<br/>workFrom: 2018" --> C1["Contoso (Company)"]
    A -- "workAt<br/>workFrom: 2021" --> C2["Fabrikam (Company)"]
```

A query can then filter on the edge with `job.workFrom`.

Foundry IQ can only query on built-in edge properties. Its GQL queries can filter edges on built-in properties like `predicate` and `confidence`, but not on user-defined edge properties like `workFrom`. This is an explicit limitation of the query engine. To work around it, model the relationship as its own entity, as shown below. A participant asked about this limitation during the session, and Pamela asked a colleague on the Foundry IQ team.

### How does Foundry IQ represent properties as edges?

📹 [35:14](https://youtube.com/watch?v=42aHUV6tWFM&t=2114)

An [entity graph](https://learn.microsoft.com/azure/search/agentic-knowledge-source-how-to-entity-graph#query-the-graph-directly-with-gql) is stored in a Foundry IQ search index, where each document is one edge. Some edges connect an entity to another entity (relationships), and others connect an entity to a property value.

A property stored as an edge still describes an entity, not a relationship. For example, suppose Amira worked at two companies, and you store her start year as a property edge. **This doesn't work**, because the index ends up with records like these (simplified; the stored predicate for a property is prefixed, such as `prop:workFrom`):

| Subject | Predicate | Object |
| --- | --- | --- |
| Amira | worksFor | Contoso |
| Amira | worksFor | Fabrikam |
| Amira | workFrom | 2021 |

The `workFrom` edge points from Amira, not from either `worksFor` edge, so you can't tell which job started in 2021.

**Instead**, model the relationship as an entity, so each of Amira's jobs gets its own start year. (This is a common ontology pattern; see the [W3C note on relations with additional attributes](https://www.w3.org/TR/swbp-n-aryRelations/#useCase1).) Make `Employment` an ontology class linked by `hasEmployment` (`Person` to `Employment`) and `atCompany` (`Employment` to `Company`), with `workFrom` as an `xsd:integer` datatype property on `Employment`. The index then holds documents like these (again simplified):

| Subject | Predicate | Object |
| --- | --- | --- |
| Amira | hasEmployment | Job 1 |
| Job 1 | atCompany | Contoso |
| Job 1 | workFrom | 2018 |
| Amira | hasEmployment | Job 2 |
| Job 2 | atCompany | Fabrikam |
| Job 2 | workFrom | 2021 |

Now each start year belongs to a specific job:

```mermaid
flowchart LR
    A["Amira (Person)"] -- "hasEmployment" --> J1["Job 1 (Employment)<br/>workFrom: 2018"]
    A -- "hasEmployment" --> J2["Job 2 (Employment)<br/>workFrom: 2021"]
    J1 -- "atCompany" --> C1["Contoso (Company)"]
    J2 -- "atCompany" --> C2["Fabrikam (Company)"]
```

Then filter on the employment node:

```gql
MATCH (p:Person)-[h]->(job:Employment)-[a]->(c:Company)
WHERE h.predicate = 'hasEmployment'
  AND a.predicate = 'atCompany'
  AND job.workFrom >= 2020
RETURN p.name AS person, c.name AS company, job.workFrom AS workFrom
LIMIT 100
```

This pattern was worked out after the session. The Foundry IQ team confirmed that the query engine supports numeric filtering on the intermediate node of a two-hop traversal like this one.

The biggest caveat is extraction at indexing time, not querying. The default extraction prompt only emits triples where both endpoints appear verbatim in the source text. So a sentence like "Amira joined Contoso in 2018" won't necessarily produce a distinct `Employment` entity just because the ontology defines one. This works best when the source data explicitly identifies each employment record with a unique ID. If you need exact results and extraction doesn't reliably capture these records, run the filter in Fabric Graph or against the structured source of record, and use Foundry IQ for the supporting passages.

### Demo: Reading graph edges in a Foundry IQ index

📹 [42:57](https://youtube.com/watch?v=42aHUV6tWFM&t=2577)

The Foundry IQ indexes from the Microsoft IQ lab show how edges are stored. Each record has a subject, a predicate, and an object, plus metadata such as edge confidence. In the topic graph, predicates include properties like title and description, and relationships like "has subtopic" that link a parent topic to a child topic. The entity graph includes relationships like "made from." The graph doesn't live in a graph database but in a Foundry IQ index. Records that share a subject or object ID share a node, and that's how rows become a graph.

For GQL examples, see the [entities and graphs notebook from Ignite LAB673](https://github.com/microsoft/ignite26-LAB673/blob/main/src/notebooks/02-entities-and-graphs.ipynb) and the [earnings topic intelligence notebook](https://github.com/Azure-Samples/azure-search-python-samples/blob/main/earnings-topic-intelligence/earnings_topic_intelligence.ipynb). The earnings notebook uses a topic graph. It traverses `HasSubTopic` and sorts by `child.proportion`, but `proportion` is stored as a property of the child node, not of the `HasSubTopic` edge. So it shows a node property stored as a link to a value, not a value attached to a relationship. A participant shared a recent article on [how knowledge graphs work in Foundry IQ](https://baeke.info/2026/11/20/how-knowledge-graphs-work-in-foundry-iq/). An upcoming livestream series on knowledge graphs for agents will cover GQL basics, topic graphs, and entity graphs in depth.

## Is there guidance on connecting agents like GitHub Copilot to Microsoft IQ?

📹 [45:24](https://youtube.com/watch?v=42aHUV6tWFM&t=2724)

Start with the [Microsoft IQ pre-day workshop from Ignite](https://github.com/microsoft/ignite26-PREL42/tree/main/src). It covers both approaches:

* **Connecting GitHub Copilot** to Microsoft IQ sources over MCP, which is the main focus of the workshop.
* **Building and deploying Microsoft Agent Framework agents**, one connected to Foundry IQ and another connected to Work IQ. These agents show OAuth identity passthrough, which is the tricky part of connecting agents to user-scoped data.

This came up during GitHub Copilot Day, which was happening at the same time as office hours. Most labs, workshops, and talks now show how to connect GitHub Copilot to whatever gets built, usually over MCP. The emphasis has shifted from building new agents from scratch with Agent Framework to connecting existing agents. That's the trend Pamela has been seeing, but she doesn't have a good signal for how many people still build their own agents. Let her know if you want more content on building agents.

## Discussion: Copilot Fusion, decision models, image generation, and GitHub Noodles

📹 [47:57](https://youtube.com/watch?v=42aHUV6tWFM&t=2877)

Most of this week's news is about GitHub Copilot:

* [Copilot Fusion is generally available](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/). Pamela doesn't use it because she prefers to pick her favorite models.
* [The Copilot SDK and CLI support decision models](https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/), so you can call them from the SDK or with a decision argument in the CLI.
* [Image generation in Copilot is generally available in VS Code 1.151](https://code.visualstudio.com/updates/v1_151#_image-generation-in-copilot-is-generally-available), so you don't need to deploy a separate image generation model. Pamela generates images all the time with MAI.
* [GitHub Noodles is in technical preview](https://blog.github.com/changelog/2026-12-15-github-noodles-in-technical-preview/) with a waitlist. It aims to give teams a better way to track what agents are working on beyond the code itself, such as logs. Pamela's colleagues have been using it as a dumping ground, and she plans to try it.

### Why use the VS Code agents window?

📹 [49:30](https://youtube.com/watch?v=42aHUV6tWFM&t=2970)

VS Code increasingly recommends the agents window, and Pamela now uses it for everything. It's similar to the Copilot app, with a sidebar of all your repos so you can easily switch between them while agents work. You still get the VS Code editor for small manual edits. The latest VS Code releases include many updates to it.

## Announcement: Blog post on MCP Apps in the GitHub Copilot app

📹 [50:59](https://youtube.com/watch?v=42aHUV6tWFM&t=3059)

The [GitHub Copilot app now enables MCP Apps by default](https://github.com/github/app/releases/tag/v1.8.0), so MCP servers can return interactive UIs that render right inside the chat. The blog post [Interactive MCP Apps, now in the GitHub Copilot app](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/interactive-mcp-apps-now-in-the-github-copilot-app/4582202) covers:

* Popular MCP servers that already return MCP Apps, such as the GitHub, Sentry, Figma, and X MCP servers.
* Building your own MCP Apps in Python with FastMCP, using custom HTML, Prefab components, or generative UI.
* Tools for checking MCP App support and conformance, such as MCPJam's [caniuse.dev](https://caniuse.dev/) compatibility matrix and Alpic's [MCP Apps conformance dashboard](https://alpic-ai.github.io/mcp-app-conformance/).
* Tips for MCP App development.

Pamela also gave a talk on the topic: [I Built an MCP Server for My Closet | MCP Apps, Explained](https://www.youtube.com/watch?v=inaQ6_VU6rc).
