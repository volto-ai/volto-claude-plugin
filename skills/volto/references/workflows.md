# Workflows with several steps

Each workflow names the steps in the order the user takes them. How each tool is
called is in the connector's own instructions.

## From a question to a post

1. If the user wants to see first what the research says, ask the Insights agent about
   the topic in the user's own words.
2. Ask the Content agent for the post. It asks what the content is for, offers insights
   beyond the obvious with their numbers to pick from, and then writes the drafts, each
   with its evidence.
3. Shorten, reword or adapt the drafts in Claude. Numbers, quotes and the names of
   quoted people stay exactly as delivered.

## From a strategy to content

1. Ask the Strategy agent the decision question: where to focus, how to position, where
   the potential is, or what to stop.
2. When the user wants content for that strategy, hand the strategy to the Content agent
   together with the user's request.
3. Adapt the drafts in Claude as above.

## A post on a news topic

1. The user names a news topic, which the Content agent finds on the web, or pastes a
   news article or agency report in full.
2. The news gives the facts and the quotes of named people and may lead the post. The
   research gives the post its angle.

## A new research from the user's material

1. The user shares what they have about the project in Claude: files, notes, earlier
   messages.
2. The Briefing agent starts the research. Claude answers the setup questions that the
   material already answers, says that the answers come from it, and leaves the rest
   open. The Briefing agent then asks the user the open questions one at a time.
3. When every setup question is answered or skipped, the research is final.
4. The Survey agent writes and creates a survey for the research and returns its link,
   QR code and embed code to share.
5. The Survey agent also reports how the survey is doing: people who took part, answers
   recorded, relevant answers.
6. Once answers are in, the Insights agent can analyse them.

## What is already known before a new study

1. Ask the Knowledge agent, for example whether a topic was ever asked about, which
   project fits, or what earlier reports found.
2. If a project covers it, ask the Insights agent for current numbers from that project.
3. If nothing covers it, start a new research (see above).
