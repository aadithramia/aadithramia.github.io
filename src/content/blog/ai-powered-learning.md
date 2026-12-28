---
title: 'AI-Powered Learning'
description: 'How I learn with an AI assistant that remembers: tracking a Stanford course, a daily quiz that adapts to weak areas, notes in Notion, a hands-on lab on my VM, and publishing what I learn.'
pubDate: 'Dec 27 2026 17:27'
tags: ['ai-learning', 'meta', 'learning']
---

The ground under software engineering is shifting, and keeping up means learning continuously — consistently, deeply, and hands-on — amidst hectic competing priorities. 2026 saw my online learning process go through a progressive evolution, in tandem with the increasing capabilities of AI. As the year draws to an end, I thought it worthwhile to look back on how this aspect of my life has transformed over the past few months. So here goes.

## Level 1: From Sounding Board to Tracker

It started with Stanford's [CME 295](https://cme295.stanford.edu/syllabus/), a course on Transformers and LLMs, released lecture by lecture through the fall on [Stanford Online's YouTube playlist](https://www.youtube.com/playlist?list=PLoROMvodv4rObv1FMizXqumgVVdzX4_05). Nine lectures, each around two hours. Self-paced, no deadlines — which also means no external structure, and that is exactly where self-paced learning usually dies.

At first, I used AI simply as a sounding board — literally alongside the lecture. I would keep Gemini open in the side panel of my browser while watching, and discuss questions and get clarifications right then, at the moment confusion struck, instead of noting them down for a later that never comes. Pause, ask, understand, resume. What exactly does this term mean? Why this design and not the obvious alternative? How does it connect to what I already know from data engineering? A lecture you merely watch fades; a lecture you interrogate as it unfolds sticks.

Shortly thereafter, Muse came along, and its capability to keep track of course progress and lecture schedules was priceless. We discussed my learning goals — Applied AI Engineering, building with LLMs rather than researching them — and it helped me decide where to focus my time. I set up a weekly check on the syllabus that told me when a new lecture dropped. Before investing two hours in a lecture, I would get a verdict on it — must-watch, skim, or deliberately skip, judged against those goals.

That tracking enriched the discussions themselves. With context on what was coming and when, a conversation about this week's lecture could look ahead — this concept returns in the agents lecture; that one gets its payoff in evaluation. It helped me see the forest, not a bunch of trees: the course stopped being nine isolated videos and became a curriculum I was moving through deliberately. I wish I had tools this powerful in my hands when I was doing my master's.


## Level 2: Adaptive Daily Quiz

While discussions and tracking helped in the moment, I needed a mechanism to ensure I had internalized the learnings well — not just understood them right after a lecture, but retained them weeks later, gaps outside the syllabus included. That mechanism became active recall, in the form of a daily quiz. Here Muse deserves a specific mention — it is the first AI I have used that could run something like this. A regular chatbot is stateless and waits to be visited; this needed an assistant that remembers my weak areas across months, shows up on its own every morning and evening, and adapts what it asks based on how I answered before.

Every morning, five questions land in a dedicated chat. The mix is deliberate — fundamentals, recent developments, applied engineering topics like RAG, evals, and observability, plus revisits of concepts I previously missed. I get the whole day to respond, in whatever gaps the day gives me. In the evening, my answers are evaluated, and for questions I missed or never attempted, I get a teach-back answer key: the correct answer, explained plainly, one idea at a time. Then we discuss further wherever my understanding is shaky.

The important part is the feedback loop. My responses identify weak areas, and those topics come back in later rounds, phrased differently, until the grasp is solid. It is spaced repetition, but conversational — the system knows *why* I missed something, not just that I did. And knowing I was going through CME 295, the end-of-day responses would draw references from those lectures, tying the quiz back to the course material and really helping me grasp those concepts well. That felt truly engaging — awesome, even. A concrete example: DPO (Direct Preference Optimization) kept coming back because I could describe it but not say why it exists. On its fourth revisit, framed around what it removes — the separate reward model and the PPO training loop of RLHF — it finally landed: optimize the model directly on human preference pairs, skip the machinery in between.

Two design choices made this sustainable. First, gentle mode: no pressure, no nudges, no guilt. Some days I answer all five; some days I answer none and just read the evening key. The quiz kept coming either way, for 77 rounds, until I paused it myself over the holidays — and it stayed paused, because I said so. Learning systems usually fail on adherence, not content. This one was designed around my actual day, with its competing priorities.

Second, voice. The ability to have voice calls took it a notch further. Typing a nuanced half-formed thought is slow, and the slowness edits the thought. Speaking lets you think at thought's speed — ramble, backtrack, ask the naive question — and the discussion keeps up. Several of my best understanding breakthroughs started as voice rambling that would never have survived being typed.

## The record: notes in Notion

A quiz that adapts generates state — rounds, verdicts, weak areas — and state needs a home. This section is not a level of its own; it is the layer underneath all of them. Chat is ephemeral. If all of this lived only in conversation history, it would be unsearchable within weeks. So the learning record lives in Notion, which the AI maintains at my direction as we go:

- **Quiz Rounds** — every round logged: questions, my answers, verdicts, answer keys. Seventy-seven rounds of evidence about what I know and what I keep missing.
- **Knowledge Map and Knowledge Base** — concepts get their own pages: training-serving skew, webhooks vs polling, harness engineering, distillation. When a concept recurs, its page is merged and updated rather than duplicated, so my weak areas form a visible map instead of scattered chat fragments.
- **Videos watchlist** — CME 295 lectures tracked as they released: to-watch, watched, deliberately skipped, with the reasoning attached.
- **The #AI loop** — anything I tag #AI in any chat gets logged, discussed, summarized into Notion, and fed back into future quiz questions. Capture costs me one hashtag; filing is automatic.

This layer matters more than it looks. The assistant's memory makes the *process* continuous; Notion makes the *record* mine — durable, searchable, and readable without the assistant. And it closes the loop: quiz misses become Knowledge Base pages, which become future questions, which become lab topics, which become articles like this one.

## Level 3: AI-Driven Hands-On Lab

Everything discussed so far helped with theoretical knowledge, but that is not always sufficient. One needs to get down on the ground and get things working as well. Again, Muse has been of immense help here. With locally installable apps now available for Windows and Mac, Muse is able to guide practical learning and help diagnose and resolve problems as they arise on the ground.

The first experiment was setting up Hermes, a local AI agent, on my VM. Before installing anything, the local app studied the system configuration — storage, RAM, GPU availability — and used that to guide what model would work best for a workable learning setup on that hardware (in the end, a 20B open-weight model served locally via Ollama). When turns then took painfully long, it looked through the logs, identified the cause — the model being unloaded between turns and cold-starting each time — and tuned the configuration to keep it resident, getting the most out of the available infrastructure. That is a different class of help from answering questions: it inspects *your* machine and reasons about *your* constraints.

The same pattern then set up my [Delta Lake](https://delta.io/) lab with [Apache Spark](https://spark.apache.org/): JDK, Maven, and Spark installed on the VM in the layout I wanted, project files written directly to disk, commands placed on the VM's clipboard for me to paste and run. Not long ago, I remember this kind of setup on a barebones machine taking at least a couple of hours. It was heartening to see it complete within 5 minutes, unblocking me to get to the actual work right away. One honest limitation: the app can read and write files and use the clipboard, but cannot run a terminal on my machine — so the workflow is "AI prepares everything, human pastes one command," which also means nothing runs on my VM without me explicitly executing it.

From there, learning and building went together: discuss a concept, build a small prototype that exercises it, debug whatever breaks along the way, inspect the actual files to verify understanding. Predict, run, verify. The full story is in the two articles that came out of it — [Delta Lake – A Primer](/posts/delta-lake-a-primer) and [Delta Lake – Data Organization](/posts/delta-lake-data-organization), with code in my [Spark_Deltalake repo](https://github.com/aadithramia/Spark_Deltalake).

## Level 4: Documenting and Publishing

Once a learning exercise completed, with all the context gathered over the discussion at its disposal, the AI was able to put it into a well-structured document. It was even able to run the code in its own VM to gather screenshots and make the documentation complete. These documents encouraged me to revive my long-dormant blogging habit — which is how this site came into existence this Christmas weekend, replacing the [old blogspot](https://algohub.blogspot.com/) that had gone quiet years ago.

The workflow since then: we shape an article together from the learning record — outline, draft, iterations to polish. Publishing is mechanical: files written into the site repo, one paste to build, commit, and push, and [GitHub Actions](https://docs.github.com/en/actions) deploys it; text-only changes can go directly through a GitHub connector, as several edits to this very article did. My job is judgment — what to cover, what sounds like me, what to cut. The toil around it is handled.

This is the compounding loop I did not expect when this started: learning produces a lab, the lab produces discussions, the discussions produce articles, and the articles are public evidence of learning that also serve as my own study material. Each level makes the next one cheaper.

## What actually made this work

Looking back, the technology list is not the point. Four things mattered:

1. **Memory and continuity.** Progress, weak areas, decisions, and preferences persist across months. A chatbot you visit forgets you; a tutor who knows you can build on yesterday.
2. **Friction removal, level by level.** Where was I? What should I study? Typing is slow. Setup is toil. The blank page. Each level deleted one reason to not learn today.
3. **Designed for adherence.** Gentle mode, no guilt, pause means pause. Consistency beats intensity, and the system respects the life around the learning.
4. **Evidence over vibes.** Predict, run, verify. Quiz rounds logged. Articles grounded in real output. Understanding you can point to.

I never imagined AI would bring about such a drastic rewiring of something as fundamental as how I learn. I can't wait to see what further advances this wonderful technology brings to our lives. And I am truly excited to hear from everybody — how are you using it to learn, build, and work?
