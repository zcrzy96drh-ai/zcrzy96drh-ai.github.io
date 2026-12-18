---
title: "I Put a Group of AIs in One Chat Room, and It Took Two Months Before They Learned to Wrap Up"
date: "2026-12-16"
draft: false
summary: "On the first night, the chat produced eight messages and seven of them were blank. Two months later the same group would concede an error, revise a position, and correct one another's arithmetic. This is how it was asked into existence, one question at a time."
ShowToc: true
---

At 8:19 p.m. on 6 August, the log on screen read as follows:

```
user_proxy (to manager): Who are you? Tell me the name of your large model.
--------------------------------------------------------------------------------
Next speaker: user_proxy
user_proxy (to manager):
--------------------------------------------------------------------------------
Next speaker: user_proxy
user_proxy (to manager):
--------------------------------------------------------------------------------
Next speaker: user_proxy
```

There were four more rounds, identical, which I will not reproduce. The log ended with these two lines:

```
>>>>>>>> TERMINATING RUN (9332a8da-7b93-4167-acb0-9b6d2dedeb2c): Maximum rounds (8) reached
[server] GroupChat ended: 8 messages
```

I asked one question and the chat ran eight rounds by itself. Of the eight messages, the first was my question and the remaining seven were blank. No one spoke; no one responded. The moderator named the same member every round, and that member stood up and sat down again each time. That is what a group chat looks like on its first night.

## I

Before this version, the platform looked different: three roles in the room, with different names and different roles, but all sharing a single model and a single endpoint underneath. Whoever spoke, the voice was the same model's.

That day I typed a sentence to the AI assistant beside me that changed the direction of the work:

> "Not three agents—several. Every large model I give you should be able to join this group chat."

That sentence stops there in the record, with nothing following. It later became the starting point of the whole project. After the change, any model speaking the OpenAI-compatible protocol could join; each called its own endpoint, and each spoke under its own name and avatar. A few days later I saw a row of avatars light up on screen at the same time.

A few days ago I sent another message into the room:

> "Introduce yourselves, each of you."

One said:

> Skilled at general problem analysis and reasoning; tends to clarify the boundaries of a problem before offering an actionable conclusion.

Another said:

> Skilled at general problem analysis and long-text comprehension; tends to decompose complex problems before offering structured advice.

A third said:

> Skilled at general problem analysis and multi-turn dialogue; focuses on offering the most probable solution when information is incomplete, while maintaining independent verification of facts.

The moderator closed the introductions on their behalf:

> "[Conclusion] This round consisted of member introductions. The positions are highly convergent; all take general problem analysis and reasoning as a core capability, with differences mainly in handling style and emphasis."

{{< figure src="/images/multi-agent-article/01-chat.png" caption="Six models in one discussion: 'Introduce yourselves, each of you'" >}}

## II

6 August was not over yet. Twenty minutes later, at 8:37, I rephrased the question and sent it into the room:

> "Tell me which large model you are."

The health check ran first. Then errors began scrolling up the screen:

```
[server] ❌ Doubao API unavailable: Error code: 404 - {'error': {'code': 'InvalidEndpointOrModel.NotFound', 'message': 'The model or endpoint doubao-pro-32k...'}}
[server] ❌ Kimi API unavailable: Error code: 404 - {'error': {'message': 'Not found the model moonshot-v1-8k or Permission denied', ...}}
[server] ❌ Spark API unavailable: Connection error.
```

Doubao and Kimi could not find their endpoints, and Spark would not connect at all. Testing one by one, only two could speak. Each said one sentence and named itself. After the second finished, an extra line appeared:

```
[Discussion ended]
```

The introductions stopped there and the group chat closed. It had named itself and, in doing so, ended the conversation. The moderator recognised those four characters and terminated the discussion on the spot.

{{< figure src="/images/multi-agent-article/02-api-check.png" caption="API connectivity check: three of six models failing" >}}

## III

For the chat to survive, four things had to be solved: who speaks first, who is speaking, how each vendor's endpoint is connected, and when to wrap up. Each one began as a visible symptom on screen, followed by a change to one thing.

**Who speaks first.** A room needs a moderator; someone has to decide who opens and when the discussion is over. I framed the requirement like this: each session has a moderator, chosen by the user, defaulting to DeepSeek if none is chosen; the moderator both participates in the discussion and closes it. The AI wrote that responsibility into the system prompt, and a dropdown appeared on screen.

**Who is speaking.** Take turns. Each model gets one turn, so every model has a chance to speak. The order is not left to the models to compete for; there is a function in the program that picks the next speaker, and I replaced it with an implementation that rotates by seat. The name after "Next speaker" on screen began advancing one model at a time.

**Each vendor's endpoint.** With the errors of 6 August, my first assumption was that the code was wrong. So I stripped the call down to a raw HTTP request, bypassing all framework code, and tested again—the result was unchanged. What remained on screen that day was a comparison table:

```
Direct HTTP test (bypassing all AutoGen code):

deepseek  ✅ OK    → call correct
doubao     ❌ 404  → endpoint ep-20241220... expired (created in December, may be retired)
moonshot   ❌ 404  → API key lacks permission for moonshot-v1-8k
qwen       ✅ OK   → call correct
wenxin     ❌ 401  → Baidu Qianfan's OpenAI-compatible endpoint path may differ
hunyuan    ❌ 401  → API key incorrect (Tencent returns "incorrect API key")
```

Not one line was a code problem. Expired endpoints, permissions not enabled, unrecognised paths, invalid keys—the faults lay entirely with the vendors' own endpoints. After this table, the platform gave each model its own separate endpoint configuration, so whoever had a problem, that problem could be fixed in isolation.

{{< figure src="/images/multi-agent-article/03-add-model.png" caption="Adding a model: separate configuration for each vendor" >}}

**When to wrap up.** The four characters [discussion ended] had been written into the prompt long before, and the moderator had been taught to use them. One evening, staring at the log, I found that no one ever checked for them: the moderator said the four characters, the rotation function ignored them, and named the next speaker anyway. The conclusion in the record that day was brief:

> "1. [Discussion ended] is not working—the rotation function does not check for this signal and continues."

The fix was equally brief: have the selection function look first at whether the previous message contains those four characters.

> "The speaker-selection function now checks whether the previous message contains [discussion ended]—once detected, the group chat terminates immediately."

After the change, in the next session, the moderator said its closing line and the chat actually stopped.

## IV

This software was written by AI. More precisely, it was written by me together with an AI assistant. I do not write code; my part was making requirements, answering questions, and accepting results.

The requirements accumulated through question and answer. The AI first listed the questions it was unsure about: should a customer's session data be exportable back? should a replica have a licensing status page? I answered one by one, and it wrote the answers into the requirements document with numbers. The document eventually ran to several dozen items, each backed by one such exchange.

The code was written by AI; what I wrote was acceptance. With each revision I had it run the tests, looked at the results and asked why, and sent it back to be redone if I was not satisfied. Each time a feature landed in the interface, the version number in the startup banner changed: from v1.0 to v2.0, then v2.1, v2.2, v3.1. For more than two months, the version number was the only progress bar I had.

The whole collaboration was archived. Every development conversation could be exported and stored; the folder held twenty-one of them, along with a progress sheet with one line per item, ticked off when done. In retrospect those records are themselves a map of the development: what changed on which day, why, and what was on screen at the time are all traceable.

A further layer of verification came from another AI. In the middle and later stages I handed the code to an independent external agent for a full review, and went through its report item by item. What was correct, I fixed; some issues had already been addressed elsewhere; and one turned out on re-examination to be a misreading by the reviewer. A report is a reference, not a decree—the person who makes the final call has to be present.

What I gained over two months had little to do with code. It was in making requirements of an AI, and in verifying an AI's conclusions. The same assistant, asked differently, produces wildly different results; and every passage and every table it produces is worth running once by hand to check. This platform was asked into existence, one sentence at a time.

## V

A few evenings ago I sent this question into the room again:

> "If a standard domestic cat blinked continuously and without interruption, what is the longest time it could take to consume the total water content of all its cells through tear loss alone?"

The first member to give a figure said around ten days, with the calculation fully laid out. The next went back and recomputed, pointing out that a division was wrong and the time should be six days. The member that had been called on opened its second turn by acknowledging the error:

> "First, an acknowledgment: 2.6 L ÷ 2.5 μL = 1.04 million blinks, ÷ 120 per minute ≈ 8,667 minutes ≈ 6.0 days. My earlier figure of 9.6 days was an arithmetic error; the corrections from Wenxin and Moonshot stand."

The discussion then changed direction: someone observed that tears remove only free water, while more than ten per cent of cellular water is bound and cannot be removed by tears at all. After a round of this, the member that had first rushed to give a figure revised its position:

> "Revised answer: if 'maximum' corresponds to a net loss rate approaching zero, then the time has no finite upper bound. But the bound-water constraint raised by Moonshot is more decisive—roughly 10–15% of cellular water cannot be removed by tears under physiological conditions at all, which means the premise of 'the total water content of all cells' cannot be satisfied. The strict answer is that the task cannot be completed, rather than a finite or infinite time."

The moderator closed:

> "[Conclusion]
>
> Holding strictly to the premise of 'the total water content of all cells', the process cannot be completed and there is no finite 'maximum time'; if only freely mobile water is counted and the net loss per blink is allowed to approach zero, then the time has no finite upper bound and tends to infinity."

I exported it to the archive and closed the laptop. Before the screen went dark, I glanced one last time at the name the platform had given the session itself: "Cat blinking to deplete body fluid—theoretical".
