---
title: "How to stay in flow state while working augmented by AI?"
slug: how-to-stay-in-flow-state-while-working-augmented-by-ai
source: 1c1dda0bf8bb1b
version: 1
date: 2026-12-05T17:54:04.631Z
updated: 2026-12-05T17:54:04.631Z
aliases: ["How to stay in flow state while working augmented by AI?"]
---
Flow requirements
1. Clear goals. You know what you're trying to do at each moment, not just the end result.
2. Immediate feedback. You can tell right away whether what you're doing is working (tests pass, the sentence reads well, the note sounds right).
3. Challenge-skill balance. The task is slightly beyond your current ability, roughly 4% harder than what's comfortable. Too easy leads to boredom; too hard leads to anxiety.
4. Full attention on one task. No context-switching, notifications, or open loops pulling at you.
5. A sense of control. You feel capable of handling what comes up.
6. Intrinsic interest. You care about the activity itself, not only the reward.

Working with AI seem the complete opposite of flow in all regards

1. You dont know what you are trying to do at each moment, because you are not doing it.

2. There is no immediate feedback, its an async flow

3. There is no real challenge, because you are not excersising your own skills.

4.Split attention

5. Out of your immediate control, you give control to AI while you wait

6. You care mostly about the end result.

Flow + AI patterms

1. 80/20:  80% In flow then AI finishes the 20% polish. Move to next task while AI polish

- pseudocode then code
- write then fix errors
- draw then cleanup

This is the closest to the current worflows, main difference is owning the task and only relying on AI as a polish step

2. Ambient AI: work in task, AI helps in the background, without intervining in the current focus

- pseudocode focus, ai converts previous pseudocodes in code
- write, ai fixes prev paragraphs 
- draw AI cleans or colors

Takes advantage of AI to make things faster, without removing focus. Main challenge, how to avoid conflicts with AI: i am working in X, AI is fixing Y, I need to switch to Y. Some possibilities: locks to avoid conflict, marks to notify AI what it can touch. Thia may work on larger units (eg files) hard for it to work on smaller units (eg lines).

Prototype I can build: Workstreams editor allow locking or marking files, ambient aware copilot session that knows it needs to polish and its restrictions 

3. Parallel words: task in focus, AI offers alternatives in parallel, adapting to the shape of task output, ready for comparison at the end

- code,  alternative designs
- write, alternative formats, phrasings, ideas
- draw, variations

Seems like an interesting concept beyond flow, agent implements N alternatives and displays all

4. Derive and apply: task in focus,  AI derives and applies examples of task

- write list of ideas,  AI produces examples for each
- code a module, AI drives usage examples,  tests

5. Constraints: specify constraints, restrictions, rules, external shape, AI implements 

- write tests, AI writes algorithm
- write API and usage, AI writes implementation 
- specify rules for a poem, AI writes

It's this a flow pattern? If AI starts implementing while i am constraining is there value on the wasted intermediate steps. 

6. Constraints + parallel worlds: specify Constraints,  AI implements N versions that satisfy constraints

- rules, N poems
- API, N implementations
