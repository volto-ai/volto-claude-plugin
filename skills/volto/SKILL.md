---
name: volto
description: How to get the most out of Volto in Claude - what Volto can do, which Volto agent fits a job, how to phrase requests, and step-by-step workflows that go from customer research to strategy, content, a new research or a survey. Use whenever the user mentions Volto, their customer research, surveys or what their customers said, asks what Volto can do, how to use it or for tips, or plans a job with several steps such as turning research into posts, a strategy or a new survey, even when they do not name Volto.
---

# Working with Volto

Volto holds a workspace's customer research: research projects, the voice surveys
customers answered, and finished reports. Every Volto agent answers from those answers
only, never from general knowledge.

The Volto connector's own instructions say how to call each tool. This skill is about
the user: what they can ask, which agent fits, in what order, and what they get back.
Where the two seem to differ on how to call a tool, follow the connector.

## When the user is new or asks what Volto can do

Call `volto_help`, with the project when it is known. It returns the agents this
workspace has, example questions built from the project's own groups and topics, short
tips, and the agents the workspace's plan does not include.

Explain it in the user's language and in plain product terms: what they can ask and
what comes back. Offer the examples as questions they can send right away. When an
agent they need is not included, say so: the workspace can ask Volto to add it.

## Which agent for which job

| The user wants | Volto agent | What comes back |
|---|---|---|
| What customers said, how many, quotes, which groups differ, why | Insights | An answer with counts, shares, group comparisons tested for chance, quotes and the limits of the data. Takes up to a few minutes. |
| What the research already covers: was X ever asked, which project fits, what a project set out to learn, what reports found | Knowledge | An answer with its sources. Takes up to a minute. Does not count people. |
| Where to focus, how to position, where the potential is, what to prioritise or stop | Strategy (`volto_help` lists it as Marketing agent) | Recommendations, each with its reasons from the customers' answers. |
| Content to publish: blog, social posts, stories, newsletter, news posts | Content | First asks what the content is for, then offers insights to pick from, then drafts with their evidence. |
| A new research, or to finish or change the setup of a draft one | Briefing | Asks the setup questions one at a time and stores the answers. Creates data in Volto. |
| A survey for an existing research, changes to its questions, how surveys are doing | Survey | The survey created at once, with link, QR code and embed code; or the numbers of a survey. Creates data in Volto. |
| To read a finished report | Reports (no agent) | The report as text, each chart as a table of its numbers. |

A finished report is an earlier result. For current numbers, ask the Insights agent,
also when a report covers the topic.

## Tips to share with the user

- Name the research project once. Follow-up questions in the same chat keep the context.
- Ask one question at a time, in your own words. An agent asks back when a question is unclear.
- Every number comes with its base, for example "12 of 40", because it is counted from your customers' answers.
- An analysis can take a few minutes. When it is still running, ask "show the result" a moment later.
- For content, say what it is for if you already know it (goal, occasion, channel, audience, tone). If not, the Content agent asks.
- A news topic or a pasted article can be the hook of a post. Paste the article in full.
- Drafts can be shortened, reworded or adapted to another channel right here in Claude. Numbers, quotes and the names of quoted people stay exactly as delivered.
- When you start a new research, your own files and earlier messages in Claude can answer many of the setup questions.

## Workflows with several steps

For jobs that use more than one agent, read `references/workflows.md`. It covers:
from a question to a post, from a strategy to content, a post on a news topic, a new
research from the user's material, and checking what is already known before a new
study.

## Material and when to read it

| File | Read it when |
|---|---|
| `references/workflows.md` | The job needs more than one agent, or the user asks "how do I get from X to Y". |
| `references/insights.md` | The user asks how to get good answers from their data, what an answer contains, or how reports relate to new analyses. |
| `references/strategy.md` | The user asks what the Strategy agent can decide or how to use a strategy afterwards. |
| `references/content.md` | The user wants content and asks how it works, which formats exist, or how to change drafts. |
| `references/research-setup.md` | The user wants to start a research or a survey, or asks how surveys are doing. |
