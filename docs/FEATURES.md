**English** · [Polski](./FEATURES.pl.md)

# Memory, search, and working across models

[Full guide](../README.md) · [Discussion](https://github.com/cova-labs/cova/discussions)

## What stays with you after a conversation ends?

![Project memory connects earlier decisions, results, and causes of errors to the next task.](../media/memory-en.png)

The file containing a fix tells you what changed. A conversation with the client explains why your team rejected a simpler option. One line in the test report reveals that the fix works only for new products. Any one of these sources alone could lead you to the wrong decision.

**COVA is designed to remember what you’ve learned from your work. We don’t offer file storage.** Your documents, photos, and code stay in the tools you use to manage them.

## What can today’s assistants do, and what do we want to add?

Many tools already have memory, search across sources, and let you revisit earlier conversations. Those features are worth using. Teams often run into trouble when they make a decision in one tool, verify the result in another, and hand the work to someone else the next day.

| Tool | What’s available today | What we want COVA to make possible |
| --- | --- | --- |
| ChatGPT | Memory, chat history, project context, and web search. | Link a decision to a later test in another tool. If the test disproves an assumption, the next agent should know. |
| Claude | Search across past chats and memory within a project, with the right settings. | Share a specific decision and its current scope with another authorized person. |
| Claude Code | Project instructions, automatic memory, and summaries of long sessions. | Preserve why a fix was rejected and when to try again, even if someone else takes over. |
| GitHub Copilot | Repository memory and the ability to verify selected findings against the code. | Account for decisions made outside the code, such as the editors’ decision to exempt manual changes. |
| Gemini | In supported configurations, it can use earlier chats to personalize replies. | Carry over the specific decisions a team needs while respecting the author’s privacy. |

Available features vary by product, settings, and account. The right column describes our plans. Listing a product here doesn’t mean we already offer an integration with it. Links to the documentation appear at the end.

## When should AI look for answers, and when should it ask you?

You write, “Prepare an update for the extension. We had trouble with the import last time.” A search engine might turn up a description of the same bug. Your team remembers how you got around it in the previous release. You skipped one group of products during processing. This time, that group matters most.

### The response we’d like from the assistant

> I found the workaround from the last update. It skipped products with variants, so it won’t work for this release. The new version’s documentation mentions a change in how it identifies variants. On a copy of the store, I’ll test a simple product, a product with variants, and a variant moved from one group to another. I’ll stop before publishing.

Before asking you for a report, the agent should find the latest decision, check the source, and compare the circumstances. If project knowledge falls short, it should consult the general knowledge base it can access. For up-to-date information, it should check an external source if it has permission.

### When the agent should pause

If two project decisions conflict and it’s unclear who had authority to change them, the agent should ask one specific question. “Does the exception for variants still apply now that the scope has changed?” is more useful than asking you to recap the whole project.

If a source is unavailable, the assistant should flag the gap. A fabricated quote could lead to a string of bad decisions.

## How can you save time and do more within your AI usage limits?

You’ve spent weeks discussing a project. The next agent needs to answer just one question. Now that the import process has changed, is it safe for the editorial team to edit descriptions again?

In the system we envision, the latest decision, the reason for the hold, the test result, and a reference to a specific example should be enough to get started. If the agent spots a contradiction, it can dig deeper. A routine follow-up shouldn’t require it to analyze every earlier version of the report.

| Potential savings | What to factor into the comparison |
| --- | --- |
| Less copying and pasting from old conversations | The cost of finding and verifying the right passage. |
| Fewer repeat tests | The time it takes to check whether an earlier test still applies to the current version. |
| Waking up only the person or agent needed | The cost of oversight, handing off the result, and checking it. |
| Catching a mistake sooner | The cost of the reviewer’s time and of investigating false alarms. |

**We care about the cost of getting a task done right.** With a subscription, you might finish more tasks before hitting your usage limit. With metered usage, we want to measure total usage across all agents. For a short task, a second check could cost more than it saves.

We’re developing a way to use COVA without having to configure MCP yourself. That choice alone doesn’t guarantee any particular token savings. We’ll measure them on comparable tasks, including revisions and the time people put in.

## Sources and scope

### COVA results

The test results come from team reports through December 29, 2026. The sample conversations and industry examples are fictional scenarios showing how we want COVA to work. They don’t describe customer deployments.

### Product documentation

- **OpenAI** · [Memory in ChatGPT](https://help.openai.com/en/articles/8590148-memory-in-chatgpt), [projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt), [web search](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt) and [scheduled tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt).
- **Anthropic** · [Claude chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context), [Claude Code memory](https://code.claude.com/docs/en/memory) and [the context window](https://code.claude.com/docs/en/context-window).
- **GitHub** · [Copilot Memory](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory).
- **Google** · [Personalization using past Gemini chats](https://support.google.com/gemini/answer/16598469?hl=en).

[Back to COVA](../README.md)
