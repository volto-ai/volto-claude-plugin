---
name: volto
description: Guides Claude in working with Volto, a workspace's customer research from voice surveys - what each Volto agent does and how to work with it, finding the project, helping new users, handling Volto's answers, briefing a new research, and step-by-step jobs that use several Volto agents (research to posts, strategy to content, new research to first results). Use whenever the Volto connector is in the chat, or the user mentions Volto, asks what Volto can do or how to work with it, or asks about their customer research, surveys or what their customers said.
---

# Working with Volto

## When Volto is not connected

When no Volto tool is in this chat, say that Volto is not connected yet. Give the user
https://app.volto.ai/register to create a Volto account, and ask them to connect Volto in
Claude and sign in. Do not answer questions about their research without it: Volto's
answers come only from what their customers said.

## Finding the project

- When the project for a question is not clear, find it with `volto_find_research`.
- When it finds no project, call `volto_help` and suggest the first step as for a new
  user.
- When the user moves to another project, start fresh: call the next Volto tool without a
  `conversation_id`.

## New users

- After `volto_help`, suggest the first step from where the workspace stands:
  - no projects: offer to start a new research with a briefing;
  - an open briefing: offer to continue it, with its `research_id`;
  - projects, but none with answers yet: say the answers are not in yet, and offer to
    check how the surveys are doing;
  - projects with answers: offer the example questions from `volto_help` in the
    user's language.
- When the user asks what Volto or one of its agents can do, or how to work with it,
  explain it from the material below.
- Tools can be missing, depending on the workspace's plan. When the user needs one that
  is not there, say so; `volto_help` names what is included.

## Volto's answers

- After each `volto_ask_insights`, `volto_ask_marketing` or `volto_ask_content` answer,
  offer two or three short follow-up questions that fit the answer.
- What a finished report says is an earlier result: say so, and get current numbers from
  `volto_ask_insights`.
- When you reword, shorten or adapt delivered drafts yourself, keep every quote exactly as
  given, and the speaker, role and source of every named quote.

## Briefing a new research

- Send what the user writes for the briefing.
- When the user asks you to use material they give you, such as a brief they paste, send
  the answers it holds in one message, naming each question and saying that they come
  from the user's material.
- Never skip a question on the user's behalf: the research is final as soon as every
  question is answered or skipped.

## Material and when to read it

| File | Read it when |
|---|---|
| `references/volto-agents-guide.md` | The user asks what Volto or an agent does, what they get back, how long it takes, which formats exist, or for tips. |
| `references/workflows.md` | A job needs more than one Volto agent, or the user asks how to get from one result to the next. |
