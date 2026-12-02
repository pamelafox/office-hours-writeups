# December 1, 2026 Office Hours Q&A

## Announcement: Microsoft Retriever 1 speeds up agentic retrieval in Foundry IQ

📹 [0:36](https://youtube.com/watch?v=ABrMFGcDU8k&t=36)

[Microsoft Retriever 1](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/microsoft-retriever-1-brings-sub-second-agentic-retrieval-to-foundry-iq/4573431) is a fine-tuned small language model that is only available inside Foundry IQ. It was built to improve the agentic retrieval engine behind knowledge bases. Previously, knowledge bases could use an LLM for query planning: decomposing the user's question and sending queries in parallel. That worked, but LLMs are slow, so every search became slow.

Retriever 1 has two jobs:

* **Query rewriting:** It turns user input into a single search query.
* **Deciding what to do next:** After it sees the results, it chooses one of three trained responses. It can finish and return the evidence, escalate to a more powerful LLM, or write a new query and search again.

To use it, select the Retriever 1 model in a knowledge base, with either the minimal or the auto option. If you call the search client directly, set the query type to `agentic` to run a small agentic loop powered by Retriever 1.

Retriever 1 is also worth using when your own agent calls search. An agent can do its own agentic retrieval with a search tool, but it uses its own large model to do so. Letting Foundry IQ run retrieval with its own much faster model saves both tokens and time. For the [Ignite breakout on agentic retrieval](https://github.com/microsoft/ignite26-BRK300-building-agentic-retrieval-from-diy-to-foundry-iq), Pamela built her own agentic retrieval loop in Python. She hadn't realized how much slower it would be than Foundry IQ until the comparison.

### How many parameters does Retriever 1 have, and how fast is it?

📹 [3:02](https://youtube.com/watch?v=ABrMFGcDU8k&t=182)

Microsoft hasn't documented which small language model was fine-tuned or how many parameters it has. In the breakout comparison, an LLM (GPT-5.5) took about 4 seconds for the retrieval step and Retriever 1 took about 0.2 seconds. That is about as fast as a typical search query, and in one comparison Retriever 1 was faster than the search itself. It is also inexpensive.

## Discussion: Knowledge graphs in Foundry IQ

📹 [7:16](https://youtube.com/watch?v=ABrMFGcDU8k&t=436)

Even with Retriever 1, classic RAG struggles with some questions:

* **Quantification questions** such as "How many farms contributed cacao?" RAG can't guarantee that it found every relevant chunk.
* **Broad, thematic questions** that cut across the whole corpus.

Foundry IQ added [two kinds of knowledge graphs](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/knowledge-graphs-in-foundry-iq-improve-evidence-recall-with-fewer-tokens/4573663) to help. They build on each other in some ways, but you can use one without the other:

* **Entity graphs** store entity relationship triples (subject, predicate, object) that an LLM extracts from your documents based on an ontology. You can query them with GQL.
* **Topic graphs** are inspired by GraphRAG. They cluster your content into topics and subtopics based on embeddings, which helps with thematic searches. This is the first production version of GraphRAG-style retrieval on the platform.

The blog post lists the kinds of questions these features help with: negative claims, counting and calculating, source tracing, patterns and outliers, shared connections, and gaps and differences. Most questions don't need entities, but these kinds do.

You can deploy the [graph-enhanced Foundry IQ lab](https://github.com/microsoft/ignite26-LAB673) to your own Azure subscription and run the Python notebooks yourself. The [Ignite breakout on Foundry IQ knowledge graphs](https://ignite.microsoft.com/en-US/sessions/BRK307) also has a recording.

### Entity graphs and ontologies

📹 [9:29](https://youtube.com/watch?v=ABrMFGcDU8k&t=569)

Entity extraction requires an ontology. Foundry IQ provides an agent skill (a plugin for coding agents like GitHub Copilot) that looks at your data and helps you build one. With the ontology in place, an entity extractor runs in the ingestion pipeline: an LLM reads every document and extracts the entities that match the ontology.

This process is expensive. Building the ontology requires looking at all your data, and extraction runs an LLM on every document. Start with a subset of your documents and expand only if the results justify it. The feature is in preview, and the team is looking for feedback.

The graph is stored as a separate search index whose fields are subject, predicate, and object. Each record also has provenance: the chunk ID and source document it was extracted from, so every relationship can be cited. You end up with your standard chunk index plus the graph index.

You can query the graph index two ways:

* **Directly with GQL:** GQL is similar to Cypher and is used in several products. It looks somewhat like SQL but is designed for graph relationships.
* **With natural language (more common):** The knowledge base translates the user input into GQL, runs it against the graph index, and returns results with chunk IDs for citations.

## How do the graph features in different Microsoft products compare, and which should be used for what?

📹 [15:10](https://youtube.com/watch?v=ABrMFGcDU8k&t=910)

There isn't a blog post comparing them yet. Pamela said it would be a good one to write. The main distinction is the shape of your data:

* **Foundry IQ knowledge graphs** build a graph from unstructured documents, such as a pile of PDFs. Entity extraction is a built-in skill in the ingestion pipeline, and the graph works with full hybrid search alongside your other document searches.
* **Fabric IQ graph** works on top of relational data that is already connected through Fabric.
* **PostgreSQL** can run the Apache AGE graph extension with Cypher queries if your data already lives there as relational data.

The Fabric IQ and Foundry IQ features overlap. If you already have a Fabric IQ ontology, you can bring it to Foundry IQ entity creation, because Foundry IQ accepts both OWL files and the format Fabric IQ uses. That lets you reuse one ontology for your relational business data in Fabric and your unstructured documents in Foundry IQ. The two teams will likely discuss more overlap.

The ontology is the hardest part. You can create it with the Foundry IQ plugin, with other tools, or with a domain expert. Its quality decides which entities get extracted and which queries can be answered, so a poor ontology has large downstream effects. Pamela is concerned that it will be hard to get ontologies right: there is a risk of overfitting the ontology to your sample queries so it can't answer the many other queries you'll get. Make sure it at least covers the questions users ask most often.

## Discussion: Topic graphs and diversified search

📹 [19:20](https://youtube.com/watch?v=ABrMFGcDU8k&t=1160)

The topic graph is inspired by GraphRAG's [global search](https://microsoft.github.io/graphrag/query/global_search/). A clustering algorithm groups the document chunks into clusters, then groups those into broader clusters. Today the graph is two levels deep: topics and subtopics.

* Each subtopic has a **centroid**: the vector at the center of the embeddings of all its chunks, rather than the embedding of any single chunk.
* Clustering is based purely on vector similarity, with no text involved.
* After clustering, an LLM samples chunks from each topic and subtopic to generate descriptive labels such as "chocolate quality" or "chocolate sales."

The result is what Foundry IQ calls a "topic site map." You can think of it as a table of contents: the hierarchy of topics in your search index.

### Diversified search

📹 [21:41](https://youtube.com/watch?v=ABrMFGcDU8k&t=1301)

Foundry IQ currently uses the topic graph for diversified search. A normal vector search ranks results by cosine similarity, so the top results tend to come from the same cluster. Diversified search round-robins across clusters instead, taking the closest result from each one.

This helps with broad questions, because vector search can otherwise get stuck in one very specific semantic space. The trade-off is that the most similar results may really have been the most relevant ones. A narrow search often works better without diversification, while thematic searches benefit from it.

To use it, attach the topic graph to the knowledge base and tell the query to use it. The diversity factor controls how much the search round-robins across topics. The default is 0.2, and you can set any value from 0 to 1 based on the kinds of questions you expect. The [lab's topics notebook](https://github.com/microsoft/ignite26-LAB673/blob/main/src/notebooks/03-topics.ipynb) shows the Python code.

### Is diversified search part of Microsoft Agent Framework?

📹 [25:02](https://youtube.com/watch?v=ABrMFGcDU8k&t=1502)

No. Diversified search is built into Foundry IQ, which is the new name for Azure AI Search. Anything you see labeled Foundry IQ is Azure AI Search. The lab code uses the `azure-search-documents` Python package, which hasn't been renamed, and queries the service with that SDK. No agent framework is needed.

## How does Work IQ fit in with Foundry IQ and Fabric IQ?

📹 [25:55](https://youtube.com/watch?v=ABrMFGcDU8k&t=1555)

Work IQ provides agentic retrieval over specific data sources: Microsoft 365 data (through Microsoft Graph), Dynamics 365, and Power Platform apps. If your data already lives in one of those places, start with Work IQ and check whether it retrieves well enough. Move the data elsewhere only if you need to:

* **Foundry IQ** is a good fit for unstructured data such as documents. For example, some teams index SharePoint documents with Foundry IQ instead of accessing them through Work IQ. Pamela gave an Ignite talk about SharePoint in Foundry IQ.
* **Fabric IQ** is a good fit for big data already stored in Fabric. The Fabric data agent can generate GQL from natural language and query a graph model, which makes the most sense on top of data that is already in Fabric.

## Discussion: Comparing costs across the IQs

📹 [29:26](https://youtube.com/watch?v=ABrMFGcDU8k&t=1766)

The Ignite session [How Microsoft IQ shapes the cost of enterprise AI](https://ignite.microsoft.com/en-US/sessions/1787856619788001EmTv-1791588337631001CRrL) compares the cost models:

* **Foundry IQ** now has both serverless (consumption-based) and provisioned pricing. With provisioned pricing, you pay a base cost plus charges for how much is indexed and how much you query.
* **Fabric IQ** requires buying Fabric capacity, which gives it the highest bar to entry. Graph features realistically need at least an F16, and more realistically an F64 for production. That is about $8,000 per month according to [Fabric pricing](https://azure.microsoft.com/pricing/details/microsoft-fabric/). Pamela has run labs on an F16, but just barely, because the graph engine takes time to build its resources. With a lot of data already in Fabric, the cost may be reasonable.
* **Web IQ** is now much cheaper, about $7 per 1,000 calls, and purely usage-based. It is the most straightforward choice: use it for public web data.
* **Work IQ** consumes Copilot credits based on query complexity.

The session's sample estimate showed Fabric IQ as the most expensive. Pamela thought the Foundry IQ estimate could have been lower with serverless pricing.

### What do F16 and F64 mean?

📹 [33:11](https://youtube.com/watch?v=ABrMFGcDU8k&t=1991)

They are Fabric capacity SKUs: the amount of compute allocated to you. Without enough capacity, graph queries and building the graph engine take too long.

## How can a voice agent read back PII for confirmation if the PII is masked from the model?

📹 [33:48](https://youtube.com/watch?v=ABrMFGcDU8k&t=2028)

Krishna is building a voice agent that collects PII and calls backend APIs. One API response needs to be read back to the caller for confirmation, but if the PII is masked, the agent doesn't know what to read.

Two approaches came up:

* **Keep the LLM out of the read-back.** Much PII is numeric, so it doesn't need an LLM to read aloud. Send it to a basic text-to-speech engine, even an open-source Python package. Pause the agent at the point where it says it will read the value, play the generated audio, then let the agent resume. Pamela wasn't sure how easy this would be in practice.
* **Reconsider where masking is needed.** Decide whether the model really can't see the data. Foundry models have strong [data privacy commitments](https://learn.microsoft.com/azure/foundry/responsible-ai/openai/data-privacy): prompts and data aren't used for training. Often the bigger risk is logs. Good practice includes having humans review conversation logs to improve the system, and that is where PII can leak. When Pamela worked on a chatbot, she masked usernames and emails before reading logs, but still had to read conversations. You might let the agent see the PII but mask it in logs and anything downstream.

Start by asking what the masking is for and where it matters most.

## Announcement: Evals for AI Engineers book

📹 [37:35](https://youtube.com/watch?v=ABrMFGcDU8k&t=2255)

[Evals for AI Engineers](https://www.amazon.com/dp/B0GTYQTYDP/) by Shreya and Hamel is a good read for anyone interested in evals. Pamela found it easier to read than many LLM books, with more of a data science angle. It uses PII masking as an example of a guardrail.

## Announcement: Web IQ updates from Ignite

📹 [38:26](https://youtube.com/watch?v=ABrMFGcDU8k&t=2306)

[Web IQ got several updates at Ignite](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/whats-new-with-web-iq-ignite-2026-edition/4574183):

* An **auto mode** fans out to the right domains automatically, similar to Foundry IQ's auto mode.
* New **verticals**: weather, places, and vetted health data. Commerce is in private preview.
* It's now much easier to create a Web IQ resource in Azure.
* **Zero query logging** is available on request, which matters when queries may contain PII.

Web IQ also has an MCP server. Pamela keeps it enabled in her coding agent to give it better web search than the default.

## Discussion: New MAI models

📹 [40:08](https://youtube.com/watch?v=ABrMFGcDU8k&t=2408)

Microsoft released the [MAI Code 2 and MAI Code 2 Flash](https://microsoft.ai/news/introducing-mai-code-2-and-mai-code-2-flash/) coding models. Pamela hadn't tried them yet. She mostly uses Opus 5.5, and increasingly Copilot Fusion, which is now the default in GitHub Copilot.

### Demo: Generating images in an MCP app with MAI-Image 2.7

📹 [40:35](https://youtube.com/watch?v=ABrMFGcDU8k&t=2435)

Pamela is building an MCP server that returns MCP apps and images. It searches with Foundry IQ, fetches images from Blob Storage, and uses the MAI-Image 2.7 model to generate new images. The resulting MCP app renders inside GitHub Copilot. She also tried generating images from a photo of herself, but those looked a little weird.

## Announcement: Claude adds skills and tasks to MCP

📹 [42:05](https://youtube.com/watch?v=ABrMFGcDU8k&t=2525)

[Claude added support for skills and tasks in MCP](https://x.com/ClaudeDevs/status/2125289794871963935). GitHub Copilot already supports both, and Work IQ uses tasks: a Work IQ query to review Outlook emails starts an MCP task in the background and returns an agent ID for retrieving results. With the most popular clients supporting both, MCP server authors can seriously consider adding skills and tasks.

## Announcement: Google Workspace MCP servers

📹 [42:52](https://youtube.com/watch?v=ABrMFGcDU8k&t=2572)

Google is launching [MCP servers for Google Workspace](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html). They'll become the default on February 1, and other access methods apparently won't be allowed. Pamela will need to move her own Gmail access over.

## Do skills produce different quality results with different models, and how do you keep them optimized?

📹 [43:15](https://youtube.com/watch?v=ABrMFGcDU8k&t=2595)

Yes, result quality varies across models. That's why Pamela usually picks one model and sticks with it, usually Opus 5.5, though her news roundup automation specifies GPT-5.6 Sol. When a promising new model comes out, she runs her skills (such as the office hours write-up skill) with both models and compares the outputs side by side. That's hard to judge because LLM output sounds convincingly good. She tests the write-up skill most often because writing quality varies the most across models.

Most of Pamela's skills are personal, so she just chooses a model. Skills for everyone are harder:

* Test them with the most popular models. The Foundry IQ team asked the VS Code team which models are most popular so they could test their plugin with those.
* Any change to improve results for one model means rerunning evals for all of them.
* Evaluation is hard for MCP servers and skills because people use them in so many configurations.

For her [MCP tool schema evals](https://blog.pamelafox.org/2026/03/do-stricter-mcp-tool-schemas-increase.html#eval-setup), Pamela used an objective metric and varied the model, the reasoning effort, and the agent framework (Pydantic AI vs. the Copilot SDK), which is similar to comparing harnesses like GitHub Copilot and Claude Code. The interesting part was seeing what changed and what didn't. The same approach applies to skills.

Pablo noted in chat that the models in those evals already look very old. The eval work was only done last year, but it feels like forever. The Evals book has the same problem, since it was written around the GPT-4o era.

### Where are the office hours skills?

📹 [47:22](https://youtube.com/watch?v=ABrMFGcDU8k&t=2842)

All the skills for office hours, including the write-up skill, are in the [office-hours-writeups repository](https://github.com/pamelafox/office-hours-writeups) under [`.agents/skills`](https://github.com/pamelafox/office-hours-writeups/tree/main/.agents/skills).

## Announcement: GitHub Copilot evals

📹 [47:50](https://youtube.com/watch?v=ABrMFGcDU8k&t=2870)

The new [github/evals](https://github.com/github/evals) project creates, runs, and compares tests for GitHub Copilot skills, custom agents, and tools, and saves the results. It includes a VS Code extension. It comes from John, who does a lot of work with skills. Pamela hasn't tried it yet but plans to.

## Are there plans for another multi-week series?

📹 [50:13](https://youtube.com/watch?v=ABrMFGcDU8k&t=3013)

Pamela is considering two series, possibly starting in January:

* **Foundry IQ**, because there is so much new functionality, and people have asked her to redo some of her Ignite talks.
* **MCP**, because the previous MCP series was a year ago, and there is a lot new: apps, skills, tasks, and events.

Krishna voted for MCP in chat.

## Announcement: Microsoft Entra supports CIMD for MCP auth

📹 [50:59](https://youtube.com/watch?v=ABrMFGcDU8k&t=3059)

Microsoft Entra added preview support for [Client ID Metadata Documents (CIMD)](https://learn.microsoft.com/entra/agent-id/manage-client-id-metadata-document-clients), which MCP authorization needs. This should make it possible to build MCP servers with Entra auth the proper way.

## What's new in Microsoft Foundry from Ignite?

📹 [51:30](https://youtube.com/watch?v=ABrMFGcDU8k&t=3090)

Nick Brady's [What's new in Microsoft Foundry: Ignite 2026](https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-ignite-2026/) post covers everything announced, including the Foundry IQ updates. Follow Nick Brady for Foundry news, since he writes a summary post after each major event.
