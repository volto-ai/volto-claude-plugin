# Volto for Claude

Volto holds your company's customer research: research projects, the voice surveys your
customers answered, and finished reports. This plugin brings Volto into Claude.

## What it does

- **Connects the Volto connector**, so Claude can ask Volto's agents about your research:
  what customers said and how many, which groups differ and why, strategic
  recommendations, content drafts built on the findings, new research and surveys.
- **Adds the `volto` skill**, which tells Claude how to work with Volto: finding the right
  project, helping new users, handling Volto's answers and questions, briefing a new
  research, and the order of steps for jobs that use several Volto agents.

## How to use it

Add the plugin in Claude, then sign in to your Volto workspace when Claude asks you to
connect Volto. Then ask in your own words, for example "What can Volto do for me?" or
"What do our customers like most?".

## What data it sends

The skill contains only instructions for Claude and sends no data. The connector sends
the questions and requests you make through it to Volto (`https://mcp.volto.ai/mcp`),
which answers from your own workspace's research. Using it requires a Volto workspace.

## License

Proprietary. See [LICENSE](LICENSE).
