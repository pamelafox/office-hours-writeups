[00:00] Welcome everyone to our weekly office
[00:03] hours on December 1st. We're going to
[00:05] cover things that happened in the last
[00:07] few weeks uh especially at Ignite uh
[00:10] because we haven't had any office hours
[00:12] since then. Uh at Ignite I did quite a
[00:15] few sessions. You can see here I did uh
[00:18] a lab all about Microsoft IQ. I did a
[00:20] breakout on Foundry IQ. I did another
[00:23] breakout on Foundry IQ. And I did a lab
[00:26] specifically on Foundry IQ. So I worked
[00:28] quite a bit on the Foundry IQ stuff. So
[00:30] that is what I want to start off with
[00:33] talking about today.
[00:36] Uh so the first blog post I linked to is
[00:40] about this new model. This is Microsoft
[00:43] Retriever 1. It is a fine-tuned model
[00:46] that's only for use inside Foundry IQ.
[00:48] That's the only way you'll have access
[00:49] to it. And they designed it specifically
[00:52] to improve their agentic retrieval
[00:55] engine, their knowledge bases. um
[00:57] because you know before they had this
[00:58] knowledge base that you could bring an
[01:00] LM to it and an LM could do query
[01:02] decomposition and you know uh send
[01:04] queries in parallel but the thing about
[01:05] that is an LM is very slow and so it
[01:08] would make all your searches quite quite
[01:10] slow if you use that um and you know
[01:13] they realize they don't need a full LM
[01:15] for most of this so they fine-tuned
[01:18] uh oh you don't now you don't see my
[01:20] sharing [laughter] thank you
[01:24] thank you thank you thank you all All
[01:25] right. This is what happens when we take
[01:27] a break. I just forget everything.
[01:30] All right. Now you should see it. Okay.
[01:33] All right. [laughter]
[01:37] Okay. All right. So, um, yeah. So, with
[01:42] this fine-tuned model, uh, they can use
[01:44] this for the agentic uh, retrieval
[01:47] inside knowledge bases and just inside
[01:49] search generally. And this fine-tuned
[01:52] model has two jobs. It can do query
[01:54] rewriting. So rewriting, you know, a
[01:56] user input into a a single query, not
[01:58] multiple queries, just a single query.
[02:00] And then when it gets back the results,
[02:02] it can decide what to do next. And it
[02:04] has three options that it's been trained
[02:06] to respond with. It can either finish
[02:08] and return the evidence. It can escalate
[02:10] if it thinks it needs a more powerful
[02:12] LLM, or it can decide to search again.
[02:14] So it'll come up with a new query and
[02:16] search again. Um, so, so yeah, so if you
[02:20] use this Microsoft Retriever one, you're
[02:22] generally going to get better results
[02:24] and very fast. Like basically this
[02:26] Retriever model one model, it's a
[02:28] fine-tuned small language model and it's
[02:30] just super duper fast.
[02:37] Still not sharing. Uh, do other folks
[02:39] see it? And and as for Mercury 3, I
[02:41] don't know what Mercury 3 is. Um,
[02:46] I see the sharing here. Show my screen
[02:50] share. Yes, we can see. So, Pablo, you
[02:52] may want to restart
[02:54] because Discord is showing the sharing.
[03:00] Um,
[03:02] do I know how many params Retriever one
[03:04] has and how quickly it generates output?
[03:06] It's really fast. Let me see if we have
[03:08] the
[03:10] um let me see. Let me open I'll open up
[03:13] my slides from the uh lab because we had
[03:17] some good slides in there. Um
[03:21] actually I can open up my breakout
[03:22] slides. Those are probably
[03:25] um brick 300. Okay,
[03:30] I think these are the slides. Okay, so
[03:33] Microsoft Retriever one. Okay, so we did
[03:37] this breakout where it compared like you
[03:39] know what would happen if I just you
[03:41] know basically did my own injector
[03:42] retrieval use an LLM and usually an LM
[03:44] takes like you know with GBD55 here it
[03:46] was taking like 4 seconds Microsoft
[03:48] Retriever one 0.2 two seconds, right? So
[03:51] that is just, you know, that's really
[03:54] fast. That's actually the same speed as,
[03:58] you know, a typical
[04:00] um search query would take, right? You
[04:02] can actually see in this one, the
[04:04] retriever one is faster than the search
[04:06] itself, right? Um, as for how many
[04:08] parameters it has, they're not
[04:11] documenting what small language model
[04:13] they fine-tune, but you know, it's it's
[04:15] a small language model, the kind that
[04:17] you you know that, you know, a lot of
[04:19] times when people fine-tune models,
[04:20] there's like common models that they
[04:22] fine-tune. Um, [laughter] so I I don't I
[04:24] can't I actually don't know how many
[04:26] parameters was in that particular model.
[04:27] Um, but it is um, you know, a small
[04:30] language model. Um,
[04:33] so yeah, so as you can see it, you know,
[04:35] it's about, you know, 0.2 2 seconds. Um
[04:39] and uh you know so it's very fast and
[04:43] you know generally the um you know the
[04:46] it improves search performance quite a
[04:48] bit. Um,
[04:51] and uh, you know that this is like even
[04:55] if you're using search with your own
[04:57] agent, it's still better to Microsoft
[04:59] retriever one be doing the internal like
[05:01] agentic retrieval because if you're
[05:04] relying So they did this comparison here
[05:05] where they, you know, basically just
[05:07] built a a standard agent using GP61 soul
[05:09] and they give it access to a search tool
[05:11] because of course if you have an agent,
[05:12] an agent itself can do a gentic
[05:14] retrieval, but that means it's going to
[05:16] use its own big giant model to do that.
[05:19] So if you're, you know, if you can take
[05:22] advantage of Foundry IQ having its own
[05:25] agentric retrieval engine with its own
[05:26] model that's much much faster, then uh,
[05:29] you know, you end up saving a lot of
[05:31] tokens and time.
[05:34] Uh, so
[05:36] yeah, so generally just uh much faster.
[05:39] So there's two ways that you can
[05:40] basically um use this like one is if
[05:43] you're using knowledge basis you just
[05:46] say that you want to use the retriever
[05:48] one model and then it'll you know it'll
[05:51] use that uh there um and you can either
[05:53] use it with minimal or auto or the
[05:55] really if you're um if you're just using
[05:59] the search
[06:02] uh d right like searchclient. search,
[06:05] you can actually just change query type
[06:07] to agentic and that will just do a
[06:09] little agentic loop inside using
[06:12] retriever one.
[06:15] Um, so yeah, it's just it's really fast,
[06:18] right? Um, it's really cheap. Um,
[06:22] so we're pretty excited about this. Um,
[06:26] we think this is going to be a really
[06:27] big big win for for people. Um and the
[06:33] funny thing is that you know we did this
[06:34] comparison where I built my own you know
[06:37] I I used Python to build my own uh you
[06:40] know aentric retrieval approach right so
[06:42] you know this is what it looked like for
[06:43] mine and I didn't you know I didn't
[06:46] realize how much slower mine would be
[06:49] compared to Foundry IQ once we did the
[06:52] comparison. So, uh, yeah, definitely
[06:56] try out Microsoft Retriever 1 if you are
[06:59] using Foundry IQ and, uh, I think you'll
[07:03] find that it really speeds up the
[07:06] agendic retrieval there. Okay, so that
[07:09] was Microsoft Retriever 1. The other
[07:12] thing that was big, is Pablo here? Is
[07:14] Pablo? Yeah, Pablo's here. Okay, great.
[07:16] Because knowledge graphs. So this was
[07:18] the other big thing um that FoundryQ
[07:22] added is knowledge graphs and it's two
[07:24] different kinds of knowledge graphs
[07:26] actually. So let me open up our
[07:29] slides for this one
[07:33] uh from the lab.
[07:36] uh you know so
[07:38] you know so we do have you know foundry
[07:40] IQ got Microsoft ret one so it's good
[07:43] but it still can't answer all the
[07:45] questions right so there's still
[07:47] questions it can't answer uh like you
[07:49] know like quantifications questions you
[07:51] know this one this is for a chocolate
[07:53] scenario how many farms contributed
[07:54] cacao you know how many is really hard
[07:57] to answer with rag because you don't
[07:59] have a guarantee that you're you're
[08:01] finding everything um and then you know
[08:04] kind of just broader questions, thematic
[08:06] questions. Those could be hard to
[08:07] answer. So, Foundry IQ added these
[08:13] uh two different kinds of knowledge
[08:15] graph features and um they're actually
[08:18] pretty different though they do build on
[08:20] each other in ways. Um but you might use
[08:22] one and and not the other. So, one
[08:24] feature is entities. So basically you
[08:27] know entity relationship triples like
[08:29] it's so you're saying you know this you
[08:31] know this subject you know subject
[08:33] predicate object right um and uh you
[08:37] know it's based off an ontology and
[08:39] extracting from all your documents so
[08:41] you know basically you're running an LLM
[08:43] on all your documents and extracting out
[08:45] these entities and then once you have
[08:46] them and you put them in a search index
[08:48] you can actually use uh GQL to query
[08:53] those. The other one is the topic graph
[08:56] and this is actually this is based on
[08:58] graph rag and we've talked about graph
[09:01] rag a lot here in the past and there's
[09:03] always been questions about when we were
[09:04] going to have you know production graph
[09:06] frag. So this is the you know the first
[09:08] attempt at uh production graph rag I
[09:11] would say. So this one is clustering
[09:15] making these clusters of topics and
[09:17] subtopics based off of your embeddings
[09:21] and um and that makes it uh so that you
[09:24] can do these more thematic searches.
[09:29] Uh so we can you know dig into this a
[09:31] little bit more right so with the uh
[09:34] entities and ontologies. So this one you
[09:37] do need to have an ontology that um you
[09:40] know it's going to extract the entities
[09:42] based off of. Uh what Foundry IQ has
[09:45] done is they've made an agent skill like
[09:47] a plug-in for your coding agent like
[09:49] GitHub copilot that will help you to
[09:52] build the anttology. So it'll you know
[09:54] look at your data and build an ontology
[09:56] based off of that. Um and then once it
[09:59] has the ontology then it can set up an
[10:02] entity extractor in the data ingestion
[10:04] pipeline. Right. So in the data
[10:05] injection pipeline you'd have this
[10:06] entity extractor that would run on every
[10:08] document that would look at the ontology
[10:10] and then extract out all the entities.
[10:12] Uh so this is a kind of a expensive
[10:15] process because first you need the
[10:17] ontology. So you need to be able to look
[10:18] at all the data to get the ontology and
[10:21] then you know second you need an LLM
[10:23] that's running on every single document
[10:26] that's checking to see um you know what
[10:29] possible entities it can extract from
[10:31] each of those documents. Uh so the you
[10:34] know since this is kind of a big slow
[10:37] process the recommendation is to start
[10:38] with like a subset of your documents and
[10:40] try it out and you know see if it makes
[10:43] sense to to broaden it more. Uh this is
[10:46] preview of course because this is brand
[10:48] new and you know they're looking for
[10:50] feedback on it.
[10:53] Uh so once what do we store in the graph
[10:56] index right? So in the graph index
[10:58] basically there's fields right? So it is
[11:00] a search index but it this one has
[11:02] fields of subject, predicate and object
[11:04] and you know the values are different
[11:06] for each of the you know records in the
[11:08] search index and they each have a a
[11:10] provenence meaning uh the citation right
[11:13] to say like okay this entity you know
[11:16] relationship that we pulled out here
[11:18] came from this chunk right so you could
[11:20] see okay it came from this PDF um and
[11:23] it'll actually point at a specific chunk
[11:25] ID right so you could trace back you
[11:27] could have a citation for every single
[11:31] you know uh entity relationship triple
[11:35] uh so yeah so you're end you're going to
[11:38] have multiple indexes right you'll have
[11:39] your main index which has the chunks
[11:41] that's the standard index that you'd
[11:42] have with you know with the foundry IQ
[11:45] and then you'd have your uh you know
[11:47] your actual graph index that would have
[11:50] this subject predicate objects
[11:53] [snorts] now once you have that graph
[11:56] index then you can um you know then you
[11:59] can query it and you can directly run
[12:01] GQL queries if you want and this is this
[12:04] specific syntax here it's similar to
[12:06] cipher um and it's used in a few
[12:10] products now uh so you can see it says
[12:13] oh I'm looking to see like who
[12:14] contributed to this lot blah blah blah
[12:16] right so this is like a you know looks
[12:18] similar to SQL but it's for doing these
[12:20] graph relationships and you'd actually
[12:21] get back these graph rows here or what
[12:25] you're more likely to do is to just ask
[12:28] in natural language, right? You get a
[12:30] user input and then the knowledge base
[12:33] will turn that user input into GQL, send
[12:36] the GQL to the graph search index and
[12:40] then get back the results with the uh
[12:43] chunk ID so you can have citations.
[12:47] So that is entities and relations. I see
[12:51] some folks are typing curious to see if
[12:55] there's any questions.
[12:57] uh specifically on that. Let me also
[13:00] link to the uh lab repo where we went
[13:03] through this because if you want you can
[13:04] deploy this on your own as your
[13:07] subscription and uh you can go through
[13:12] the notebooks yourself and see see how
[13:17] it works. Um
[13:22] right so you can you can run the queries
[13:26] right so you can directly run queries
[13:30] or you can ask these questions from the
[13:32] knowledge base so all the python is in
[13:35] here um if you want to look through that
[13:42] all right
[13:44] see if there's any questions
[13:52] I see I see two people typing now.
[13:55] See if there's anything else I can
[13:56] mention about it. Did I post the blog
[13:58] post here? Oh, let me post a blog post
[14:00] about this one too.
[14:03] Uh so here is
[14:06] the blog post about graphs which has
[14:09] more you know interesting things. So
[14:11] here's what like then there's a whole
[14:13] breakout about this too. Um, so the
[14:15] breakout, if you want to check out the
[14:17] breakout, it is, let me get it,
[14:22] this one. And the recording is available
[14:25] for the breakout here, too.
[14:28] See if it'll let me paste this. Here we
[14:31] go.
[14:39] Um
[14:40] so what's interesting here is they
[14:42] really called out um the kinds of
[14:45] questions that
[14:47] um you know these things can can help
[14:49] with right so uh negative claims
[14:52] counting and calculating source tracing
[14:55] patterns and outliers shared connections
[14:58] gaps and differences right so you know
[15:01] these these you don't need entities for
[15:04] every question but for certain kinds the
[15:06] questions it is really helpful.
[15:10] So Pablo's question is is there any blog
[15:11] or article explaining the differences of
[15:13] the different graphs that now Microsoft
[15:14] officers in different products and their
[15:16] recommended applications?
[15:18] Uh I think the big other graph is
[15:21] fabric's
[15:23] uh graph right fabric IQ graph and uh
[15:27] and then I guess also with Postgress you
[15:29] could be running the um A on it the
[15:32] Apache graph engine with cipher. Um so I
[15:38] would say the difference here is that
[15:41] this is really about building a graph
[15:42] based on unstructured data right based
[15:45] on documents. Uh if your if your data is
[15:48] already relational, it's already
[15:49] structured, then you're probably going
[15:51] to want to use like you know with
[15:52] Postgress, you could use the Apache
[15:54] graph extension. Um with fabric IQ, you
[15:57] could be using graph on top of the
[15:59] relational data if it's connected via
[16:01] fabric. Um so I would say the big
[16:04] advantage here is, you know, that it's
[16:06] about taking unstructured documents. Uh
[16:09] so if you've got a bunch of you know
[16:10] PDFs and you want to try to reason about
[16:13] like to turn that into a graph structure
[16:16] then that would be where it would make
[16:18] sense to use this because you know it's
[16:20] got the you know built-in um you know
[16:23] ability to to have this as part of the
[16:26] ingestion pipeline. there's like a a
[16:27] skill for it, the entity extraction
[16:29] skill and um you know and it it it
[16:34] supports like the full hybrid search and
[16:36] it can be combined with your other kind
[16:37] of searches on uh on your documents.
[16:43] Uh so that that's what I would say. Um
[16:46] it's a good question and probably that's
[16:48] would be a blog that we should write. Um
[16:51] you can also if you do have a fabric IQ
[16:53] ontology you can bring that to this
[16:55] Foundry IQ um entity creation process
[16:58] because they they support the same
[17:00] format right so the example I have here
[17:03] the ontology is in an owl file um but uh
[17:09] but you can also bring the there's
[17:11] another format that fabric IQ uses for
[17:13] their ontology and you can bring that as
[17:16] well um so if it helps to reuse the same
[17:19] onto ontology across them. Um, and
[17:22] because maybe you're using the ontology
[17:23] in fabric with, you know, business data,
[17:26] relational data. Um, but then you maybe
[17:28] you want to use the same ontology with
[17:30] your uh unstructured data, right? Let me
[17:32] just show you the the owl file here. Uh,
[17:35] you could bring you could bring that
[17:37] ontology to Foundry IQ, right? So,
[17:38] there's some overlap there. Um,
[17:42] the Fabric IQ and Foundry IQ team will
[17:44] probably, you know, be chatting more
[17:46] about other forms of overlap. Uh but you
[17:49] can see this is what an ontology uh file
[17:52] looks like. You know, you've got all
[17:53] your entities and then you've got um
[17:57] properties and relationships. Um so
[18:03] you can either use the Foundry IQ plugin
[18:05] to make that ontology, you could make it
[18:07] somewhere else, you could, you know,
[18:09] make it with a domain expert. That's
[18:10] going to be the hardest part because
[18:11] basically your ontology, you know, you
[18:13] really want to get that ontology right
[18:15] because that's going to decide what
[18:17] entities get extracted and what queries
[18:19] you're going to be able to answer,
[18:20] right? So, you know, if you if you do a
[18:24] poor job on the ontology, that has like
[18:26] a lot of downstream effects. So, um, and
[18:28] that's also my concern with, um,
[18:32] uh, with, uh, this this feature is that,
[18:36] you know, there's a it's I think it's
[18:38] going to be hard to get the ontology
[18:40] right. So, it' be interesting to see if
[18:41] people come up with ontologies that are
[18:45] good enough to be able to answer, you
[18:47] know, a wide range of queries. um
[18:50] because I think there's a a risk of kind
[18:52] of overfitting your ontology to your
[18:55] sample queries and then it not being
[18:57] able to answer the you know many other
[18:58] kinds of queries you might get in. So um
[19:01] you know hopefully there's just like
[19:02] standard kinds of questions that people
[19:04] are asking all the time and then you can
[19:05] make sure that you can at least be
[19:08] answering those questions. Uh but I you
[19:11] know I I think it's hard to come up with
[19:13] an ontology that's necessarily going to
[19:14] be answer every question.
[19:20] So that is the ontology graph. Um
[19:23] there's also the topic graph. So let's
[19:25] look at that because that's another
[19:27] option. And this is the this is actually
[19:29] the one that is inspired by uh graph
[19:32] rag. If you remember the graph rag
[19:35] um this one global search,
[19:39] right? Yeah, this is and they even used
[19:41] to use similar terms here. Um so what we
[19:46] do is you know we have the document
[19:47] chunks and then they apply a clustering
[19:49] algorithm and the clustering algorithm
[19:52] makes clusters and then it makes you
[19:54] know broader clusters of the clusters
[19:55] and so you end up with currently it's
[19:58] only goes two levels deep. So you have
[20:00] topics and then subtopics
[20:03] and each of the subtopics has a centrid
[20:05] and that centrid is the vector embedding
[20:08] at the center of the chunk. So it isn't
[20:09] like a vector embedding that directly
[20:11] corresponds to any one chunk. It is the
[20:13] center of all the vector embeddings of
[20:15] the chunks associated with that
[20:17] subtopic. Right? Um so these embeddings
[20:20] are based purely on the vector math.
[20:22] Right? The vector similarity of these
[20:25] chunks. they don't when they're when the
[20:27] clustering algorithm is working it's not
[20:29] looking at anything you know it's not
[20:30] looking at text it is just looking at
[20:33] vector embeddings uh and then once it
[20:37] makes all those broad topics and
[20:39] subtopics then it uses an LLM to sample
[20:43] the chunks that are in that the topics
[20:47] and the you know the subtopics in order
[20:50] to describe them right because it is
[20:52] helpful for us to be able to you know
[20:53] see these descriptions
[20:55] So the LLM will go through, it'll sample
[20:57] the chunks and say, "Oh, okay. It looks
[20:58] like this subtopic is about, you know,
[21:01] chocolate quality. Uh, this one's about
[21:03] chocolate sales, right?" So, it's
[21:06] finding those labels after the fact. Uh,
[21:09] and then you end up having what's called
[21:10] a site map. They call this the topic
[21:12] site map. I don't really like that term
[21:14] that much, but that's what they came up
[21:15] with. Uh, you can also think of as a
[21:17] table of contents. That's a lot of times
[21:18] how we describe it, right? So this is
[21:20] like the table of contents the na you
[21:22] know the hierarchy of topics within your
[21:25] uh search index right um and you know
[21:29] you end up having this this graph that
[21:31] has this hierarchy that describes
[21:34] um you know describes the all the the
[21:38] topics here.
[21:41] Um so once we have that then the
[21:45] question is how do we actually use that?
[21:47] Um so the way they're currently found is
[21:50] using it now is for something called
[21:51] diversified search. So the idea here is
[21:54] that normally when we do a vector search
[21:57] and we get back results, you know, we
[21:59] rank them by cosine similarity, right?
[22:01] And when you rank by cosine similarity,
[22:03] you know, typically you're going to find
[22:05] all the results that are within, you
[22:08] know, the same cluster, right? Because
[22:09] you're ranking by cosine similarity and
[22:10] so you find everything that's in there,
[22:12] right? Um if you force it to be
[22:15] diversified
[22:17] then when you have this topic graph
[22:19] it'll actually like roundroin more
[22:21] across the different clusters and say
[22:23] okay you know what's the closest from
[22:24] this cluster what's the closest from
[22:25] this cluster what's close from this one
[22:27] right and so you can see that you end up
[22:29] getting a more diverse uh set of results
[22:32] in terms of the similarity score um and
[22:36] you know that can be helpful when the
[22:38] queries are broader right because
[22:40] there's this risk of of vectors is that
[22:42] you kind of can get too stuck in this
[22:44] very specific um kind of semantic
[22:48] conceptual space. Um whereas if you
[22:50] diversify then you know you have a
[22:52] greater chance of of finding um you know
[22:56] things that are related um but aren't
[22:59] necessarily like all right next to each
[23:00] other. Um but then of course there's a
[23:02] risk that you know maybe those were
[23:04] truly the most relevant runs, right? So
[23:05] for narrow for narrow searches like a
[23:08] lot of times this is actually really
[23:09] good but for more thematic searches then
[23:11] diversified is is good. So um so yeah so
[23:15] that's where so when you're actually
[23:17] searching a knowledge base you can
[23:18] decide um exactly how diverse you want
[23:23] your your queries to be how diversified
[23:25] you want them to be. Um so here
[23:28] uh when we search it
[23:32] okay so we have that right um
[23:37] so basically when you search you're
[23:39] going to say vectorized query filter
[23:43] seeing where we do diverse diverse
[23:47] uh
[23:52] okay so we ask for diverse so when
[23:55] you're searching you'll tell it to use
[23:57] the um the query topic graph. So that's
[24:00] how it knows it's going to use that
[24:02] topic graph. So you basically you know
[24:04] you've attached that topic graph to the
[24:06] knowledge base and then um and then it
[24:10] can decide
[24:13] uh to use it. I'm just seeing where is
[24:16] our diverse kind diverse diverse oh yeah
[24:20] diversity factor. Okay. So, there's this
[24:22] factor you can set diversity factor.
[24:25] Um, so we're setting diversity factor.
[24:29] Oh, probably in Python. Here we go.
[24:31] Okay. This is what I was looking for.
[24:33] Okay. So, when you set this diversity
[24:35] factor, you're deciding how diversified
[24:38] the search should be, like how much it
[24:39] should roundroin across different topics
[24:41] in the topic graph. And you know, they
[24:44] they have like kind of a default
[24:46] diversity factor, but you could increase
[24:47] or decrease um depending on what kind of
[24:51] questions um you know, you think you're
[24:53] going to get, right? Um the default is
[24:56] 0.2. Uh but you could go anywhere from
[24:59] zero to one.
[25:02] Yeah. So, as Nomi said, diversity gives
[25:04] you breath in search. Uh and Nambdi
[25:07] asked, is this Microsoft Asian
[25:08] framework? No. So, this is all founder
[25:10] IQ. You can see and Foundry IQ is the
[25:12] same thing as Azure AI search. So it is
[25:14] now officially renamed. Um so you'll see
[25:17] when you search for Azure AI search,
[25:19] you'll see that everything now says
[25:20] Foundry IQ. Um so whenever I see Foundry
[25:23] IQ, just think Azure AI search. Um so
[25:27] this is all built into Foundry IQ. Um so
[25:31] you can see everything we're doing is
[25:33] from the well it's the Azure search
[25:35] documents Python package because they
[25:38] haven't renamed that. Um but it is all
[25:40] Foundry IQ Azure AI search. Uh so we
[25:43] didn't have to use uh like an agent
[25:46] framework here. This is all just you
[25:48] know using their SDK to to query.
[25:55] Um and then Pablo says okay I understand
[25:59] we have graph and work IQ. F IQ not
[26:01] found IQ. Um I guess I I don't think of
[26:05] work IQ. I mean, I guess work IQ has
[26:07] graph and that it has like the Microsoft
[26:08] graph API. Um, I think of that as being
[26:11] like pretty specific data, right? If you
[26:13] need access to Microsoft Graph data, 365
[26:16] data, then you know, you should use Work
[26:18] IQ. I did actually I was just working on
[26:21] a slide about work IQ just for this. Um,
[26:26] let me open up that one because
[26:29] it might be helpful just to compare
[26:31] them. Um, yeah, I think this will be
[26:35] useful.
[26:39] This one.
[26:46] Okay,
[26:48] this is for Frontier Tour. Okay, so we
[26:50] have,
[26:52] you know, we have these four IQs.
[26:55] Oh, there's actually a different one
[26:57] that had the the new one I wanted to
[26:58] show you. All right.
[27:02] Okay. Um, work IQ. Okay. So, we have
[27:08] to with work IQ.
[27:12] All right. So, work IQ. This is how I
[27:14] think of work IQ, right? Is that it
[27:16] basically, you know, it's um aentric
[27:19] retrieval but on top of very specific
[27:21] data, right? So, it's on top of the
[27:22] Microsoft 365 data and it's also now on
[27:25] top of the Dynamics 365 um which I guess
[27:28] is like a CRM and Power Platform apps,
[27:31] right? Um so basically if your data is
[27:34] already in one of these places then you
[27:37] know you should be using work IQ to
[27:39] access it unless for some reason like
[27:42] work IQ is really not um you know
[27:46] working well for you for some reason.
[27:48] You know we the other talk that I did
[27:51] give at Ignite was about SharePoint
[27:53] inside Foundry IQ. So you know
[27:55] SharePoint is one of the examples where
[27:57] SharePoint is unstructured documents
[27:59] right like you store all you stuff all
[28:01] your documents in SharePoint and so you
[28:03] can access that via work IQ but for some
[28:06] people they do want to actually use
[28:08] Foundry IQ to index SharePoint instead.
[28:11] Um and so you know you can do that if
[28:15] you want. Um, but I think generally what
[28:17] you want to do is if if your data is in
[28:19] these places, you want to start off with
[28:22] trying to use work IQ
[28:24] and seeing if it does a good enough job
[28:27] getting the data. Um, and then, you
[28:30] know, only consider
[28:32] um, you know, bringing that data into a
[28:36] different place if you know, if you're
[28:38] if you need it, right? Um, so you could
[28:41] bring into Foundry IQ is a good spot if
[28:42] it's an unstructured data uh like
[28:45] documents and then you know fabric IQ is
[28:49] good if it's you know it's basically
[28:50] like big data um you know the kind of
[28:54] things you're you'd be storing in fabric
[28:56] here because then in fabric we do have
[28:59] the fabric data agent and it can also as
[29:01] you can see it can do NL to GQL as well
[29:04] right so it's kind of similar where it
[29:06] can do query generation do GQL and a
[29:08] graph model Um, but this makes most
[29:10] sense when you know it's going on top of
[29:14] data that's being stored in fabric
[29:15] already.
[29:23] Um,
[29:26] uh, so just see cost applications.
[29:31] There was also a talk um at Ignite
[29:37] about the
[29:42] um finance uh PHOPS as we call it um
[29:48] Sonia. Oh, she did a lot of ones, but
[29:50] let me try find it.
[29:53] Okay, so she gave a talk that had some
[29:56] of the cost notes to it. I don't Let me
[29:59] see what the slides ended up looking
[30:00] like. If we have the slides here.
[30:04] Um,
[30:06] download slides. Okay, let's see what
[30:09] they ended up showing in the slides. I
[30:12] only I saw like early versions of this
[30:14] one. Um, the hidden costs. Okay. Blah
[30:17] blah blah.
[30:23] Okay.
[30:27] So they were kind of looking at um this
[30:30] this slide here compares the kind of
[30:32] costs across the IQs, right? Um so
[30:37] Foundry IQ
[30:40] uh you know you're you're paying well so
[30:42] Foundry IQ actually has two cost models
[30:44] now both serverless and provisioned. So
[30:48] the serverless is basically you know
[30:49] consumption based uh and then the
[30:51] provisioned you have that base cost
[30:53] right um and you're you know you're
[30:55] paying for stuff like how much is in the
[30:56] index and and how much you're querying
[30:59] fabric IQ you know that you need to have
[31:01] the SKS and so you know you have to buy
[31:03] that capacity and the capacity can be
[31:05] expensive um so fabric IQ to me has like
[31:08] the highest bar to getting started
[31:10] because to do a lot of this stuff
[31:12] honestly to do graph with fabric IQ you
[31:14] need like at least an F-16 but more
[31:16] realistically an F64.
[31:19] Um, and if you look at the pricing
[31:22] for that, an F64
[31:24] is a kind of a lot. Um, okay. So, it is
[31:28] $8,000 per month, right? So, Fabric has,
[31:31] I would say, like a high high financial
[31:34] bar to entering like so, you know, I
[31:37] think what if you have a lot of data in
[31:38] there, then it makes sense. Like 8,000
[31:40] wouldn't necessarily be that much. Um,
[31:42] but I think yeah, to really use the the
[31:44] graph stuff in there because the graph
[31:45] engine takes time to to build the
[31:47] resources. I've been able to use F-16
[31:50] for our labs, but just barely. And
[31:52] everyone I talked to says you should
[31:54] have at least F64 for production, right?
[31:57] So, I think basically with FA Fabric IQ,
[31:59] you're looking at a base price of 8,000
[32:02] a month. Um,
[32:05] uh, web IQ that is now a lot cheaper, $7
[32:08] per what, a thousand calls. Um, and
[32:12] that's just purely usage based. I think
[32:14] web IQ is the most straightforward one
[32:15] because basically if it's public data on
[32:17] the web, you're going to use web IQ,
[32:19] right? So I don't think there's as many
[32:20] questions about that. And then we have
[32:22] work IQ and that uses up co-pilot
[32:23] credits, right? And that is based off of
[32:26] how complex the queries are.
[32:29] Let's see if they covered anything else
[32:30] here. Optimize HQ.
[32:33] Um
[32:36] so they have some tips there
[32:42] about controlling the the meters. Okay.
[32:46] Uh yeah. So they kind of did like an
[32:48] estimate here. Um
[32:51] fabric IQ is the most expensive here
[32:54] as I would have expected. Um I think
[32:58] that the Foundry IQ could have been
[32:59] cheaper if they'd used serverless. Um
[33:01] but you know they they picked a you know
[33:03] for all of these they had to pick an
[33:05] estimate pick a capacity.
[33:08] Um so that's a little
[33:11] oh sorry what is let me sorry uh let me
[33:14] link to the pricing for fabric. These
[33:17] are capacities. So it's kind of
[33:18] basically like how much um server
[33:21] capacity they're allocating to you. like
[33:23] it's your compute and if you don't have
[33:25] enough compute then you know it it'll
[33:28] take like too long to run the graph
[33:30] queries and build the the graph engine
[33:32] and all that stuff.
[33:35] Um
[33:38] let's see let me link to this session
[33:40] too. That's where I got the slides from.
[33:48] All right let's see Krishna had a
[33:50] question. You want to build a voice AI
[33:54] agent. A user calls in, agent responds
[33:56] and answers questions based on back and
[33:57] API responses.
[33:59] Um, the agent is supposed to collect PII
[34:02] of a user to perform certain action on
[34:04] the path. Um, you can use guardrails for
[34:06] models to mask PIA data. But in one of
[34:09] the API responses, the agent has to read
[34:11] back the info to user for confirmation.
[34:14] So if you mask the user detail details,
[34:16] how does the AI agent know what to read?
[34:19] H. [laughter]
[34:20] [gasps]
[34:22] Uh
[34:23] gosh, that's a good question. If the
[34:25] agent has to read back the information,
[34:28] I mean, what you could do is not use the
[34:31] agent for that. I mean, it's I wonder if
[34:33] you could have it um because you could
[34:37] use like a because the information is
[34:39] going to be like numbers like maybe like
[34:41] if it was a number then you could use
[34:43] the most basic voice texttovoice
[34:45] technology in the world for that, right?
[34:47] So you could use you can like maybe use
[34:50] a different if you're very concerned
[34:52] about keeping it out of the um you know
[34:54] out of the make sure the LM could never
[34:57] ever see it. Then you could send it to
[35:01] you know a different text to speech like
[35:03] even just an open source you know Python
[35:06] package and then basically you'd have to
[35:10] pause the agent at the point where it's
[35:13] like like I am going to read off the
[35:15] number for you to confirm. pause and
[35:18] then emit that generated one and then
[35:22] you know tell the agent can resume. I
[35:24] don't know how easy that's going to be
[35:26] in practice. Um but it does seem to me
[35:29] that a lot of PIA data is probably
[35:31] numeric and so you really don't need
[35:33] fancy LLMs to read off numeric data. Um
[35:37] that'd be one approach. The other
[35:38] approach is to consider like you know do
[35:40] you do you need to mask the data or is
[35:43] it okay to send it? you know, certainly
[35:45] for um foundry models, we have pretty
[35:48] good um privacy
[35:51] uh policies, right? Where we're not um
[35:54] you know, we're not looking at the data.
[35:57] Um
[35:58] you know, your prompts and your data are
[36:00] not available, they're not used, they're
[36:02] not used to train, blah blah blah,
[36:04] right? Um,
[36:07] so you know, you I think you just have
[36:09] to decide on what you're okay with um,
[36:13] sending your LM. Um, the thing I worry
[36:16] more about is actually what ends up in
[36:18] the logs, right? Because a lot of times
[36:19] we do want to log out everything in
[36:23] order to debug our, you
[36:28] logs a lot of times, right? Because a
[36:30] lot of times it's good practice to have
[36:31] humans look at the logs to make sure the
[36:33] systems are using. But now like humans
[36:35] are looking at these conversations. Um
[36:37] you know like when I worked on a chatbot
[36:40] uh you know it felt really weird to be
[36:42] looking uh at the logs. Um I of course
[36:45] masked out people's usernames, emails,
[36:48] all that stuff. So I wouldn't know
[36:50] necessarily like you know what a
[36:52] conversation corresponded to. Um but I
[36:55] was still you know like reading these
[36:56] conversations and I had to in order to
[36:58] improve the the chatbot. Um, so, uh, you
[37:03] know, so you might decide that you're
[37:05] okay with the agent having access to the
[37:07] PII, but maybe what you don't want is to
[37:10] have that PIA data, you know, show up in
[37:13] in the logs um, and get picked up by any
[37:17] downstream things, right? And so that
[37:18] might be where you mask it instead. Um,
[37:22] so yeah, I I would just consider, you
[37:24] know, what is the purpose of your PII
[37:27] masking? Um what are your you know what
[37:30] is most like where's the most important
[37:32] to do that masking.
[37:35] Cool. On that note I do that just
[37:37] reminded me um
[37:40] that there's a good book I'm reading
[37:43] right now. This one. Here we go.
[37:47] Um so we talk about evals a lot. This is
[37:50] from the evals gurus Shrea and Jamel. So
[37:53] they wrote a book. It's a very um easy,
[37:57] you know, I found it to be an easy read
[37:59] so far, easier than some of the LLM
[38:02] books I've read. Um it's got a more data
[38:04] science. So, if you're interested in
[38:07] evals, uh then check out this book. Um
[38:12] and you reminded me because they do talk
[38:14] about PII masking here as an example
[38:16] actually of um a guardrail that you
[38:18] might have.
[38:21] So yeah, check out check out that book.
[38:26] Uh, okay. What else? Uh, let's see. Um,
[38:32] also at Ignite, uh, Webiq got a lot of,
[38:37] uh, updates. Uh, they now have this auto
[38:39] mode that automatically fans out to the
[38:41] right domains. Plus, they added more
[38:44] verticals. So, I really think if you
[38:46] want access to web data, WebQ is a
[38:48] really good fit. Um, they've got weather
[38:50] now, they've got places, they've got
[38:52] health. So, it's like health data that's
[38:54] vetted, which is cool. Um, so yeah, and
[38:58] now it's much easier to create a web IQ
[39:00] resource in Azure. Um,
[39:04] it we we used it for our labs.
[39:08] Um, they made their own auto, you know,
[39:10] kind of similar to what we did for
[39:12] Foundry IQ. Uh, we've got the weather,
[39:15] places, commerce is in private preview.
[39:17] Um excited about that [laughter] one
[39:19] personally. Um
[39:22] and uh yeah. Oh, zero query logging. On
[39:25] that note of PII, right? Um you can
[39:29] request to have that. Uh so yeah, you
[39:32] should definitely check out WebQ.
[39:35] Um and I just actually even had it added
[39:38] to let's see, I do it because it's it's
[39:41] got an MCP server. So a lot of times I
[39:43] just have it enabled, right? It's a web
[39:45] IQ server. Whoop. Don't copy my key. All
[39:48] right. Um, but you can see there that,
[39:52] you know, I can configure that and that
[39:54] way just my agent has a more powerful
[39:58] way of searching the web than the
[39:59] default the default way of searching the
[40:02] web.
[40:04] Uh,
[40:08] what else? Um, let's see. We added a new
[40:11] MAI code model. Have not used it.
[40:15] [laughter]
[40:16] Um, I'm still an Opus 55 user. I have
[40:19] been using Fusion more, Copilot Fusion
[40:21] more because we've we've um basically
[40:23] made that the default now in GitHub
[40:25] copilot. Um,
[40:28] but um but yeah, you could check out MI
[40:32] code too. Um, what I am using right now
[40:35] is actually the new MI model. So I'm
[40:39] working on this um MCP server that
[40:43] returns MCP apps and images and so it
[40:46] actually uses
[40:48] MAI image 2.7 as the way of generating
[40:52] images. So, for example,
[40:55] uh let's see.
[40:57] Does this have it? Okay. Uh
[41:03] let me find
[41:08] Yeah. Yeah. Yeah. Okay. Uh oh, there we
[41:11] go. Okay. Right. So this is like an MCP
[41:13] app that gets returned and these are
[41:16] coming from actually from um it uses
[41:19] Foundry IQ to search and then it gets
[41:20] the images from blob storage and then I
[41:23] told it to generate an image. So this is
[41:26] an image generated using the MAI image
[41:29] 2.7 model and then it gets rendered
[41:32] inside um GitHub copilot here.
[41:38] Uh, so I think there's some cool stuff
[41:39] you can do with, you know, with these
[41:42] new models. Here's another one where it
[41:44] generated. Um, I also had it generate p
[41:47] versions based on a picture of me, but
[41:49] those looked a little weird.
[41:54] H, okay, what else?
[42:00] Decision one.
[42:05] Uh there's also um you know in MCP land
[42:10] claude added support for skills and
[42:12] tasks. So that's exciting because GitHub
[42:14] copilot has support for both of those as
[42:16] well. Uh work IQ actually uses task. I
[42:18] just saw that in a work IQ query, right?
[42:21] So uh for this one it says um you know
[42:25] review my Outlook emails and it says MCV
[42:28] task started in background with agent
[42:29] ID. You know use read agent to check SAS
[42:32] or retrieve results. Um, so we've got
[42:34] support for skills and tasks in GitHub
[42:37] Copilot and now we've got that in Cloud
[42:39] 2. So if you are building MCP servers,
[42:42] then I think you can start seriously
[42:43] considering adding skills and tasks to
[42:46] them. Um, because we're seeing the most
[42:48] popular clients add support for both of
[42:50] those.
[42:52] And then on MC note, Google has
[42:54] launching a new MCP server for Google
[42:56] Workspace. It's going to be the default
[42:58] February 1st and you won't be allowed to
[43:00] use other ways apparently. So, um, you
[43:03] know, uh, I know I'm using a different
[43:06] way of accessing my Gmail right now. Uh,
[43:09] so I'll have to move over to the Google
[43:10] Workspace MCP server soon.
[43:15] Uh, so Pablo will ask, "Do you notice
[43:16] with your skills different results
[43:18] quality with different models? If that's
[43:20] the case, what do you do to keep them
[43:22] optimized? Would that affect the uh,
[43:24] model router?" Uh, yeah, there's
[43:26] definitely different result quality.
[43:28] That's why I tend to just, you know,
[43:31] pick a model and stick with it. That's
[43:33] why I'm usually with Opus 55. And you
[43:35] can see like, oh, I think like my
[43:37] automation, like the one that does the
[43:38] news roundup, I think that I tell it
[43:41] which model. Oh, so this one's using 56
[43:44] soul right now. Okay. So, I must have
[43:46] made this a while ago. Um, yeah. Yeah.
[43:48] So, normally what I do uh is I'll you
[43:52] know if a new model comes out um I'll do
[43:55] a comparison with the new model with my
[43:57] skills like um you know like this uh
[44:01] this write up right so every week after
[44:04] office hours I have it uh a model use a
[44:08] skill in order to write up our
[44:11] transcript here. And so if there is a
[44:14] new model that I think might be better
[44:16] then I will run that both models uh and
[44:22] I'll just you know just compare them
[44:24] side by side and it's kind of hard to
[44:27] decide because you know LM sound
[44:29] convincingly good so it's it can be hard
[44:31] to decide which one I like better. Um
[44:33] but yeah I'll just run them run them
[44:35] side by side and then decide if I want
[44:37] to switch over. I mean a lot of my
[44:39] skills are just personal for me. If
[44:41] you're trying to build skills for
[44:43] everyone to use, then um you know, you
[44:45] want to like think what the most popular
[44:47] models are. For example, with Foundry IQ
[44:49] with their plug-in,
[44:51] um that is for anyone to use with any
[44:53] coding agent. And so they actually um
[44:56] they asked the VS Code team like, "Hey,
[44:58] what are the most popular models?"
[44:59] Because then they wanted to test their
[45:02] skill with the most popular models that
[45:03] people are using, right? So if you are
[45:05] building a skill for anyone to use um
[45:08] then yeah it makes sense to evaluate it
[45:11] with different uh different models and
[45:14] just see uh and it's going to be hard
[45:17] because you want it to work well for all
[45:18] of them and so if you make a change in
[45:21] order to improve the results in one
[45:23] you're going to have to rerun the evals
[45:25] for all of them. So I think evaling eval
[45:28] you know is um is hard for MCP servers
[45:32] because there's so many different people
[45:33] ways people are you know using them
[45:35] right like when I did that um
[45:38] I did that talk about
[45:45] uh schemas
[45:50] this one um oh let me find the blog post
[45:53] version of it
[45:58] Uh this one.
[46:01] Okay. Yeah. So when I did the evals for
[46:03] this testing different like MC tool
[46:06] schema be similar for skills
[46:09] um you know but you need a way to
[46:11] evaluate it like an objective way to
[46:13] evaluate it. So I tested with different
[46:14] models at the time you know the models
[46:16] were a lot older way back. So I did with
[46:19] different models and then I also did it
[46:20] with different reasoning efforts because
[46:22] people vary that and then I did it with
[46:27] different agent frameworks. So I
[46:28] compared uh pantic guy versus copilotus
[46:31] cases be similar to comparing different
[46:32] harnesses like the github copilot
[46:34] harness versus the cloud code harness.
[46:38] And uh yeah, it was really interesting
[46:40] to see, you know, what you know, what
[46:43] wasn't affected by the changes and then
[46:45] what was. Um
[46:48] uh so I think it's valuable if you're
[46:50] making skills for many people to use.
[46:53] All mo all of my skills are pretty much
[46:56] just me using them. Um so that makes it
[46:58] easy for me. I just decide which model I
[47:00] want to use. Um, but if you're making
[47:02] for other people,
[47:05] I know it's so hard to look at old like
[47:08] that is one problem with the Evals book
[47:09] is that it was written around the GB
[47:11] like 40 time and I'm like, "Oh, not
[47:14] GB40."
[47:16] But it wasn't really five years ago. It
[47:18] was last year just to clarify,
[47:20] [laughter]
[47:20] but I know it seems forever. Um, but
[47:22] yeah, the and all my skills for the
[47:24] office hours are uh here, right? So, you
[47:27] can see there's quite a few. Um, this is
[47:30] the one that I test the uh, no, the one
[47:33] I test the most often is the write up
[47:35] one because that's the one where, you
[47:38] know, I want good writing. Um, and
[47:42] that's where we have the most variation
[47:43] in LMS is in writing output.
[47:50] Uh, but also, oh, I wanted to mention
[47:52] there is this new co-pilot evouse. I
[47:55] have not tested this yet, but we should
[47:58] check this out. some time. I'll try and
[48:00] find an excuse for this. Um, so this,
[48:04] yeah, this is what we should use because
[48:06] create, run, and compare test for your
[48:07] GitHub copy skills, custom agents, NT
[48:09] tools, turn into an eval, check the
[48:10] output, and keep the result. So, this
[48:13] seems perfect. Um, I only Oh, and this
[48:15] is from John. John is very clever. He
[48:17] does lots of stuff. Um, that makes
[48:19] sense. So,
[48:21] uh, let's see. GitHub copi VS Code. Oh,
[48:26] so there's like an extension for it.
[48:29] create your first eval.
[48:32] Here's the check.
[48:34] Eval run.
[48:37] Okay. So,
[48:41] yeah, I would I would check this out
[48:43] because John has specifically John was
[48:46] actually helping me we with another
[48:48] skill um yesterday. So he does a lot
[48:52] with skills.
[48:55] Uh because I was just working on an easy
[48:56] D skill of mine, too.
[49:01] All right.
[49:04] Okay. All right. So, we are at time now.
[49:09] Sorry for all the issues getting started
[49:11] today. Um I think next week I'm going to
[49:15] be on a plane during office hours. Um,
[49:20] and I can't move it because I'm also
[49:21] doing an MCP workshop on the Monday. So,
[49:25] if you want to join for an MCP workshop,
[49:28] uh, that'll be Monday
[49:31] 9:00 a.m. to 12:00 p.m. as part of Pi
[49:34] Ladies Con. Um, I think I think anyone
[49:37] can join Pi Ladies Con. Um,
[49:42] and uh, yeah, and that'll be building an
[49:45] MP server. And I told it we're I said
[49:48] we're going to use skills. Um so that
[49:51] should be fun. Um wonder if we can add
[49:53] evals to it. Um but yeah, that's
[49:56] basically if you've just never written
[49:58] an MC server before, that's what we'll
[49:59] do. Uh so I'll probably have to cancel
[50:02] off hours next week again because I'm
[50:04] going to Seattle for Frontier Tour.
[50:08] Um but uh yeah.
[50:13] All right. And I plan to do any series.
[50:15] Yeah, that's a good question. I was just
[50:17] thinking about that today. I'm I think
[50:20] in January
[50:21] I was thinking of doing a Foundry IQ
[50:23] series because there is all this cool
[50:25] new Foundry stuff. Um and people have
[50:28] asked me to, you know, reive some of
[50:31] those talks. Um so that' be like
[50:34] January. I could also do like a full MCP
[50:36] series. I'd love to do another MCP
[50:38] series. So, I think those would be the
[50:41] two things that I would consider doing
[50:44] for the next series. Um, because I did
[50:47] an MP series last year, but of course
[50:49] that was a whole year ago and there's
[50:50] just so much stuff now with, you know,
[50:53] apps and skills and tasks and events and
[50:55] oh, this is really important if you're
[50:57] building MCP.
[50:59] Uh Microsoft Entra has added preview
[51:03] support for CMID
[51:07] and that is what we need for MC O. So
[51:09] that should mean we can start building
[51:11] MC servers with Entra and doing it the
[51:14] proper way. So I want an excuse to try
[51:16] that too. Okay. So you're voting for
[51:18] MCP, please. Okay.
[51:20] Yeah, I think that'd be super super fun
[51:22] because there's so much so much new
[51:25] stuff to talk about for MCP.
[51:30] uh for the new foundry stuff. Um I
[51:33] linked to a bunch of the blog post
[51:35] there. There's also let's see I didn't
[51:37] go through any of this stuff. Let's see.
[51:39] Usually Nick Brady is this the Nick?
[51:42] Yeah. So Nick Brady's post. So if you're
[51:44] talking about Foundry generally
[51:46] Microsoft Foundry then Nick Brady is the
[51:48] one to follow and he always does you
[51:51] know like a sum up blog post here. Um,
[51:55] oh, and I think that even Oh, it even
[51:56] mentions the Foundry IQ stuff. So, yeah.
[51:58] Uh, this one links to everything. It
[52:00] looks like
[52:02] I should really read this actually.
[52:03] There's quite a lot in here. [laughter]
[52:06] [gasps]
[52:07] Um, yeah. So, take a look at that. There
[52:11] is a ton. There's a ton in that post.
[52:16] All right, everyone.
[52:18] Thanks for coming.
[52:20] Have a good day. Bye.
