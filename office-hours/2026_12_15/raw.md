# December 15th Office Hours Resources

## Recording

https://www.youtube.com/watch?v=42aHUV6tWFM

## Links from open tabs

https://blog.github.com/changelog/2026-12-15-github-noodles-in-technical-preview/
https://code.visualstudio.com/updates/v1_151#_image-generation-in-copilot-is-generally-available
https://openai.com/index/introducing-gpt-6-3-astra/#technical-drawing
https://developers.openai.com/api/docs/guides/persistent-reasoning
https://openai.com/index/meet-skydive/
https://chatgpt.com/codex/open-app?source=login&app_brand=chatgpt
https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt
https://instinct.com/
https://techcommunity.microsoft.com/category/azure-ai-foundry/blog/azure-ai-foundry-blog
https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/knowledge-graphs-in-foundry-iq-improve-evidence-recall-with-fewer-tokens/4573663
https://learn.microsoft.com/en-us/azure/foundry/concepts/ai-red-teaming-agent
https://github.com/microsoft/ignite26-BRK300-building-agentic-retrieval-from-diy-to-foundry-iq/blob/main/python/diy-complexity-routing/main.py
https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-microsoft-decision
https://pamelafox.org/talks/
https://github.com/microsoft/ignite26-PREL42
https://github.com/microsoft/ignite26-LAB673/blob/main/src/notebooks/02-entities-and-graphs.ipynb
https://github.com/Azure-Samples/azure-search-python-samples/blob/main/earnings-topic-intelligence/earnings_topic_intelligence.ipynb
https://techcommunity.microsoft.com/
https://techcommunity.microsoft.com/category/azure/blog/azuredevcommunityblog
https://learn.microsoft.com/en-us/fabric/graph/gql-graph-types#define-edge-types-and-families

## Discord chat paste

Justin Trantham [flowdevs ISV] [FLOW],  — 11:07 AM
Ur still clicking with Sky drive out!
I'm kidding lol
ram — 11:10 AM
Codex is desktop app to code 
Justin Trantham [flowdevs ISV] [FLOW],  — 11:11 AM
This is hot off the press too https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt
OpenAI Help Center
Bringing Chat and Work together in ChatGPT | OpenAI Help Center
You can now go from a quick question to building a site, creating slides, or getting things done on the web, all in the same conversation.
Image
For The Puppies — 11:11 AM
Same as claude desktop with projects and chat. claude chat is the chatgpt part and claude code/cli is the codex of openai. Pretty sure i got it right 😛
Krishna — 11:12 AM
yes only for pro now
For The Puppies — 11:13 AM
Oh wait skydive is only for the 100? Dear god gracious these products are getting out of hand if you are paying them yourself and especially if you live in a non high paying country.
And the 100 most likely gets the poopy version as well
CYBER DIGITS INC. — 11:13 AM
@CYBER DIGITS INC.
pablocotan — 11:16 AM
Given the limit of hours per week, and that it is not an expert on anything, I do not think that people will change their way of intreracting with a computer as they presented.

It is a fast computer use with interaction. But can't it be done with even combining local small models and the cloud?
It causes an impression, but will not revolutionize the way of working, agents do.
Pamela FoxRole icon, Microsoft — 11:18 AM
https://openai.com/index/introducing-gpt-6-3-astra
OpenAI
Introducing GPT‑6.3 Astra
We’re introducing GPT‑6.3 Astra, our new flagship model for your hardest work.
Introducing GPT‑6.3 Astra
https://developers.openai.com/api/docs/guides/tools-video-understanding
OpenAI Developers
Video understanding | OpenAI API
Analyze an uploaded video or supply frames from your application. Learn how the model selects video segments and estimate the cost of a request.
Video understanding | OpenAI API
pablocotan — 11:23 AM
Skydive:
Pro 100: 5 hours/week
Pro 200: 10 hours/week
Pro 500 (Default): 25 hours/week
Pro 500 (Fastest): 2.7 hours/week
Business Premium: 5 hours/week

That limits does not allow people to change the way they interact with a computer. It is half a day  per week for the pro subs, that not many people have. 
I also wonder if they used the fast-mode in their demo ( even less usage)
hutauf — 11:25 AM
I've seen other people try it, I am pretty sure openai uses fast mode or like having a dedicated server just for their demo
Krishna — 11:26 AM
can you talk little about implementing a secure RAG bots? Data lives in databases and pdf's. Trying to keep the chatbot in the context of our intended boundaries, system prompt is just not sufficient enough i guess. can implementing intent based routing helps to answer the topics it intended only and avoid everything else. I know you built lot of demos in RAG based system, really appreciate if you share more insights or any sources to learn more and checklists for production systems.
pablocotan — 11:26 AM
And what about the knowledge we need the agent to have? If we do not have chatgpt totally integrated in our work, then the agent would clock and move, but ask all the time us what to do.
Pamela FoxRole icon, Microsoft — 11:28 AM
https://developers.openai.com/api/docs/guides/persistent-reasoning
OpenAI Developers
Persistent reasoning | OpenAI API
Use persistent reasoning in the Responses API to research a question, steer the model as it works, and manage the reasoning deadline.
Persistent reasoning | OpenAI API
mpjjonker — 11:32 AM
With the introduction of knowledge graphs (entities and topics) where do you see the line between analytics in Foundry and Analytics in Fabric?
I understood that we can even use the ontology from fabric inside Foundry?!
IzzyAcademy — 11:35 AM
It looks like the GQL queries in Foundry IQ Knowledge Graphs for Entities does not support properties on the relationship between entities. Only on the entity. How do we handle scenarios if we need to filter based on relationship properties like you would with Fabric graphs?
mpjjonker — 11:36 AM
So keep your extracted data inside Foundry and not export those data into Fabric?
Krishna — 11:36 AM
thanks for the foundry IQ answer, the security boundary i'm referring is for example few months back we saw people abusing chipotle chatbot to answer the questions about writing a python code before it places order. just curious  if we have intent based routing, before retrieval to understand the user question and see whether it is allowed to answer or it.
mpjjonker — 11:36 AM
👍
Ok thanks for unblurring the line
Pamela FoxRole icon, Microsoft — 11:40 AM
https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/run-ai-red-teaming-cloud?tabs=python
Run AI Red Teaming Agent in the cloud (Microsoft Foundry SDK) - Mic...
This article provides instructions on how to use the AI Red Teaming Agent to run an automated scan in the cloud of a Generative AI application with the Microsoft Foundry SDK.
Run AI Red Teaming Agent in the cloud (Microsoft Foundry SDK) - Mic...
IzzyAcademy — 11:45 AM
Thank you Pamela
Bernhard Merkle — 11:45 AM
think here is a up to date article about KG and foundry IQ 
https://baeke.info/2026/11/20/how-knowledge-graphs-work-in-foundry-iq/
baeke.info
How knowledge graphs work in Foundry IQ
Ask a RAG system "How many projects has Amira worked on?" and it will often get the count wrong.
How knowledge graphs work in Foundry IQ
Krishna — 11:46 AM
thanks for suggestions, can you share the ignite url where you implemented decision model
Pamela FoxRole icon, Microsoft — 11:46 AM
https://github.com/microsoft/ignite26-BRK300-building-agentic-retrieval-from-diy-to-foundry-iq/blob/main/python/diy-complexity-routing/main.py
GitHub
ignite26-BRK300-building-agentic-retrieval-from-diy-to-foundry-iq/p...
Contribute to microsoft/ignite26-BRK300-building-agentic-retrieval-from-diy-to-foundry-iq development by creating an account on GitHub.
ignite26-BRK300-building-agentic-retrieval-from-diy-to-foundry-iq/p...
https://github.com/microsoft/ignite26-LAB673/blob/main/src/notebooks/02-entities-and-graphs.ipynb
GitHub
ignite26-LAB673/src/notebooks/02-entities-and-graphs.ipynb at main ...
Contribute to microsoft/ignite26-LAB673 development by creating an account on GitHub.
Contribute to microsoft/ignite26-LAB673 development by creating an account on GitHub.
https://github.com/Azure-Samples/azure-search-python-samples/blob/main/earnings-topic-intelligence/earnings_topic_intelligence.ipynb
GitHub
azure-search-python-samples/earnings-topic-intelligence/earnings_to...
Azure Search Python sample code. Contribute to Azure-Samples/azure-search-python-samples development by creating an account on GitHub.
azure-search-python-samples/earnings-topic-intelligence/earnings_to...
Bernhard Merkle — 11:51 AM
I think he means the graph does not live in a graph DB but in a search index. Two documents with the same subject_id or object_id share a node, and that is how rows become a graph
pablocotan — 11:53 AM
Does it make sense to have a series on today's github-copilot-day suggestions and tools?
Perhaps as a complete project creating an app that integrates agents connected to MS-IQ?
Is too mch?

Today, they oriented more on the SW-fabric with different agents. Also github review agent, automations, noddles, etc.
It is more showing a way of working. I do not mean code. Who codes still ;)? 
pierred7274 [OLMA],  — 11:54 AM
Yes, I would be interested
Pamela FoxRole icon, Microsoft — 11:56 AM
https://github.com/microsoft/ignite26-PREL42/tree/main/src
GitHub
ignite26-PREL42/src at main · microsoft/ignite26-PREL42
Contribute to microsoft/ignite26-PREL42 development by creating an account on GitHub.
ignite26-PREL42/src at main · microsoft/ignite26-PREL42
pierred7274 [OLMA],  — 11:56 AM
I need to get reacquainted with copilot, using it with data analysis for R and Python
Pamela FoxRole icon, Microsoft — 11:57 AM
https://blog.github.com/changelog/2026-12-15-github-noodles-in-technical-preview/
The GitHub Blog
GitHub Noodles is in technical preview
GitHub became the system of record for code through commits, pull requests, reviews, and checks. Those primitives gave teams a shared way to trust software together.
GitHub Noodles is in technical preview
pierred7274 [OLMA],  — 11:57 AM
Plus it’s popular with Positron as well as VSCode
Pamela FoxRole icon, Microsoft — 11:58 AM
https://code.visualstudio.com/updates/v1_151#_image-generation-in-copilot-is-generally-available
Visual Studio Code 1.151
Learn what's new in Visual Studio Code 1.151
Visual Studio Code 1.151
https://www.youtube.com/watch?v=inaQ6_VU6rc
YouTube
FastMCP
I Built an MCP Server for My Closet | MCP Apps, Explained
Image
pierred7274 [OLMA],  — 12:00 PM
Thank you! Many platforms have a lot of features, much to learn
mpjjonker — 12:00 PM
✨
For The Puppies — 12:00 PM
share your blog please 🙂
pablocotan — 12:00 PM
Feliz navidad
Bernhard Merkle — 12:01 PM
so much new stuff to learn, wow 🙂
Pamela FoxRole icon, Microsoft — 12:01 PM
https://techcommunity.microsoft.com/category/azure/blog/azuredevcommunityblog

## Weekly news round-up

News published December 2–15, 2026.

### 🏢 Microsoft / GitHub

* [GitHub Copilot app enables MCP Apps by default](https://github.com/github/app/releases/tag/v1.8.0)
* [GPT-6.3 Astra is generally available in GitHub Copilot](https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/)
* [Copilot Fusion reaches general availability](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)
* [Copilot can test apps on a cloud desktop](https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option/)
* [Copilot previews programmatic tool calling](https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/)
* [Copilot SDK previews decision models](https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/)
* [Copilot SDK adds server-to-server authentication](https://blog.github.com/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/)
* [VS Code 1.151: Copilot image generation is generally available](https://code.visualstudio.com/updates/v1_151#_image-generation-in-copilot-is-generally-available)
* [GitHub’s package firewall adds PyPI support](https://blog.github.com/changelog/2026-12-14-package-firewall-now-supports-pypi-packages/)
* [GitHub Noodles enters invite-only preview](https://blog.github.com/changelog/2026-12-15-github-noodles-in-technical-preview/)
* [Brad Smith calls for mandatory AI safety evaluations](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/)
* [Mustafa Suleyman proposes limits on frontier AI training](https://microsoft.ai/news/governments-must-now-define-the-safe-frontier-of-ai-development/)

### 🌐 Industry

* [OpenAI releases GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)
* [OpenAI brings Skydive to ChatGPT for macOS](https://openai.com/index/meet-skydive/)
* [PyCon US 2027 registration opens](https://us.pycon.org/2027/attend/information/)
* [Pydantic launches its AI Model Registry](https://pydantic.dev/models/)
* [Claude Code previews MCP events](https://code.claude.com/docs/en/mcp#mcp-events)
* [Postman adds Skills over MCP](https://x.com/Infoxicador/status/2131043431178809741)
* [Which AI clients support MCP events?](https://caniuse.dev/)

### 👩‍💻 What I've Been Up To

* [Seattle Frontier Tour lab: Microsoft IQ](https://github.com/microsoft/frontiertour27-ILL344-turning-data-into-agent-ready-knowledge-with-microsoft-iq)
* [Copilot community call: What’s new in Foundry IQ](https://www.youtube.com/watch?v=82GJ5S4DbxU&t=862s)
* [PyLadiesCon workshop: Build your first MCP server in Python](https://www.youtube.com/watch?v=4Meenyw1rDw)
* [FastMCP Meetup: Multimodal MCP servers with images and apps](https://www.youtube.com/watch?v=inaQ6_VU6rc)

### 📅 Upcoming Events

| Date | Event | Location |
| --- | --- | --- |
| Tuesdays, 11 AM PT | [Python + AI Office Hours](https://aka.ms/pythonai/oh/links) | Online |
| Dec 17 | [Durable Pydantic AI Agents](https://pydantic.dev/events/durable-agents-pydantic-ai-azure-durable-task) | Online |
| Jan 19, 2027 | [MCP Connect SF](https://luma.com/mcp-connect-sf) | San Francisco |
| Jun 9–10, 2027 | [Microsoft Build](https://build.microsoft.com/) | San Francisco |
