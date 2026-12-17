# Jobs with several steps

Each job names its steps in the order the user takes them. Use it to plan the job with
the user and to explain how to get from one result to the next. How each tool is called
is in the tool's own description.

## Contents

- From a new research to its first results
- Before a new study
- From a question to a post
- From a strategy to content

## From a new research to its first results

1. **Briefing** (`volto_ask_briefing`): start the research and answer its questions
   with the user until the research is final.
2. **Survey** (`volto_ask_survey`): create the research's survey. It comes back with its
   link, QR code and embed code to share with customers.
3. **How the survey is doing** (`volto_get_surveys`): people who started and finished,
   answers recorded and relevant.
4. **Insights** (`volto_ask_insights`): once answers are in, ask what customers said.

## Before a new study

1. **Knowledge** (`volto_ask_knowledge`): check whether the topic was ever asked about,
   which project fits, or what earlier reports found.
2. If a project covers it: **Insights** (`volto_ask_insights`) for current numbers from
   that project.
3. If nothing covers it: start a new research, as above.

## From a question to a post

1. If the user wants to see first what the research says: **Insights**
   (`volto_ask_insights`) on the topic, in the user's own words.
2. **Content** (`volto_ask_content`) for the post, or a news post on a topic the user
   names or an article they paste.
3. Shorten, reword or adapt the drafts in Claude.

## From a strategy to content

1. **Marketing** (`volto_ask_marketing`): the decision question, such as where to
   focus, how to position, where the potential is, or what to stop.
2. When the user wants content for that strategy: **Content** (`volto_ask_content`)
   with the strategy and the user's request.
