![COVA · New agent. Same project.](./media/cova-en.png)

**English** · [Polski](./README.pl.md)

<a name="cova-start"></a>

# COVA · Private memory for your AI

**“Let’s pick up where we left off in March. Is it safe to turn the store sync back on?”**

The March discussion ended with a yes. The editors later showed that a second import had wiped out the product descriptions they’d rewritten by hand. A test passed in May. Buried in the attachment was one crucial detail. The team had tested an empty catalog.

Now it’s June. You open a fresh chat with a different assistant. Here’s the answer we’d want you to get.

> Not yet. We paused the sync because it overwrote the editors’ work. The latest test didn’t cover manual edits. I’ll run two imports on a copy of the store and check that the edited descriptions survive both. I’ll leave the live store untouched.

**COVA is private memory for the AI you already use.** We’re designing it to bring together the decisions in your conversations, what your team has tried, and what worked in similar situations. When you switch models, the next agent should know what’s been tested, what’s still missing, and what you’ve authorized.

We’re building COVA for people who want to get back to work without piecing together the history of a project from a dozen conversations. We also want agents to learn from corrections, share results with one another, and resume tasks when the data they need becomes available.

**Prototype in internal testing · December 29, 2026.** The exchange above illustrates our goal.

**Explore the guide**

[Coming back](#cova-three-months) · [AI assistants](#cova-assistants) · [Knowledge](#cova-knowledge) · [Agent dialogue](#cova-conversation) · [Use cases](#cova-ads) · [Usage limits](#cova-usage)

[Test results](./docs/TESTS.md) · [Roadmap](#cova-roadmap) · [FAQ](#cova-faq) · [Community](#cova-community) · [Privacy](./PRIVACY.md) · [Security](./SECURITY.md) · [Sources](#cova-sources)

<a name="cova-memory"></a>

## What stays with you after a conversation ends?

![Project memory connects earlier decisions, results, and causes of errors to the next task.](./media/memory-en.png)

The file containing a fix tells you what changed. A conversation with the client explains why your team rejected a simpler option. One line in the test report reveals that the fix works only for new products. Any one of these sources alone could lead you to the wrong decision.

**COVA is designed to remember what you’ve learned from your work. We don’t offer file storage.** Your documents, photos, and code stay in the tools you use to manage them.

<a name="cova-three-months"></a>

## It worked in March. Why try something different in June?

![March and June. Similar traffic charts lead to two different diagnoses.](./media/decision-en.png)

*An example of how we’d like COVA to work.*

You run a multilingual website. In March, after a change to the URLs, some visitors arriving from search landed on the wrong versions of articles. The team fixed the redirects and recorded which URLs it had checked. In June, you see a similar drop in traffic. The person who led the analysis has moved on to another project.

> **You**
>
> We’re losing traffic from Germany again. Remind me what worked last time. Can we do the same thing?

> **Your assistant with COVA**
>
> In March, both search clicks and visits recorded in analytics fell. Both returned to their previous levels after the fix. This time, clicks are holding steady. Only the German version of the report shows fewer visits. I’d leave the redirects alone. Let’s start by checking what changed in the way we track visits.

The analytics agent finds the date the consent form changed. A second agent uses a copy of the site to test visits in two languages with consent granted. In the German version, the site fails to record the first page view after the visitor accepts the settings. After the fix, a reviewer also tests what happens when visitors decline, to make sure the site still respects their choice.

**What should the team learn?** The next time traffic drops, first check which independent sources confirm it. The March fix is still useful. Now the team also knows when to avoid it.

[↑ Contents](#cova-start)

---

**ASSISTANTS AND CONTEXT**

<a name="cova-assistants"></a>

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

<a name="cova-search"></a>

## When should AI look for answers, and when should it ask you?

You write, “Prepare an update for the extension. We had trouble with the import last time.” A search engine might turn up a description of the same bug. Your team remembers how you got around it in the previous release. You skipped one group of products during processing. This time, that group matters most.

### The response we’d like from the assistant

> I found the workaround from the last update. It skipped products with variants, so it won’t work for this release. The new version’s documentation mentions a change in how it identifies variants. On a copy of the store, I’ll test a simple product, a product with variants, and a variant moved from one group to another. I’ll stop before publishing.

Before asking you for a report, the agent should find the latest decision, check the source, and compare the circumstances. If project knowledge falls short, it should consult the general knowledge base it can access. For up-to-date information, it should check an external source if it has permission.

### When the agent should pause

If two project decisions conflict and it’s unclear who had authority to change them, the agent should ask one specific question. “Does the exception for variants still apply now that the scope has changed?” is more useful than asking you to recap the whole project.

If a source is unavailable, the assistant should flag the gap. A fabricated quote could lead to a string of bad decisions.

[↑ Contents](#cova-start)

---

**KNOWLEDGE**

<a name="cova-knowledge"></a>

## Where should your AI look for knowledge?

According to the project owner, the working collection contained **28,594,354 entries** as of December 29, 2026. That total includes lessons, examples, and other materials. Several entries may describe the same problem. The size of the collection alone tells us little about how many distinct, independently verified solutions it contains.

We’re expanding our coverage of programming, e-commerce, analytics, SEO, Google Ads, Meta Ads, and other topics. We also look for research findings, changes to documentation, and reports of problems that surfaced after new releases. We need to know which version the advice applied to and under what conditions it worked.

<a name="cova-code"></a>

## How can a code sample help with your project?

*A software development example.* You’re building an online store that receives inventory updates from several wholesalers. On Friday, a bug returns after a fix to the import process. A product that sold out in the morning shows up as available again that evening. Every report of a successful import is accurate.

The first example in the knowledge base shows how to avoid processing the same message twice. The assistant should check whether that’s even the problem. Here, the messages are different. The older one arrived last.

### What the store’s project memory adds

One wholesaler records the time of the stock count. Another records the time it sent the batch. A conversation from two months ago reveals that after an outage, the second wholesaler sends delayed data with a fresh timestamp. The rule “use the latest entry” leaves the bug in place.

The agent should look for an example that fits how each supplier identifies successive changes. If it can’t reliably reconstruct the order, it should hold the disputed update and explain what’s missing.

> **A lesson worth keeping.** The next time you change the import process, test duplicates, delays, and corrections to earlier stock levels separately. Each case involves the same product, but each may call for a different decision.

Before proposing its own fix, the agent must check the version, its rights to use the example, and whether the example fits the project. Finding code doesn’t give the agent permission to run it.

[↑ Contents](#cova-start)

---

**TEAMWORK**

<a name="cova-conversation"></a>

## What do agents say when the first lead falls through?

**“Since we moved the store, our ad report has been showing more purchases, but the warehouse is shipping the same number of packages. Find out why. Don’t change anything in the live store.”**

The conversation below illustrates how we’d like to use project memory, divide up tasks, wake up agents, and have them check each other’s work.

### The first answer turns out to be too simple

> **Coordinator**
>
> Analyst, compare reported purchases with actual orders. Developer, check what changed during the move. You can both start now. The reviewer will join once there’s a fix.

> **Analyst**
>
> I found duplicate order numbers. I’m almost sure we’re counting some purchases twice.

> **Developer**
>
> Wait. Does the report cover both stores? I found a decision in the migration discussion to let each store keep its own numbering system.

> **Analyst**
>
> It does. When I separate the stores, some of the duplicates disappear. The rest involve customers who went back to the confirmation page after paying. Here are a few examples.

> **Developer**
>
> I reproduced it on a test copy. When a customer went back to that page, the store reported the purchase again. I’ve fixed that. It’s ready for review.

The team now has two explanations. Some entries that look alike are valid. Others really do inflate the numbers. If the analyst had simply told the developer to “remove duplicates,” they could easily have lost valid data.

<a name="cova-reviewer"></a>

## When another model joins the conversation

The reviewer gets a description of the bug, the decision to number orders separately, and the test result. No one needs to copy over the entire conversation or remind the reviewer what they were waiting for.

> **Reviewer**
>
> Going back to the confirmation page no longer inflates the count, but there’s a new problem. I placed one order in each store. They had the same number. The report counted only one. I’m sending the fix back.

> **Developer**
>
> I’ve updated the fix to account for which store each order came from. I’ve added both cases to our regular checks.

> **Reviewer**
>
> Reopening an order still counts as one purchase. Two different orders with the same number count as two purchases. Both tests passed on the copy.

**What does the project owner see when they return?** Some apparent duplicates were valid. The team reproduced the actual bug. The first fix undercounted purchases. The second passed both checks. The live store is unchanged, pending a decision on whether to roll out the fix.

[↑ Contents](#cova-start)

---

**USE CASES AND BENEFITS**

<a name="cova-ads"></a>

## Google Ads and Meta Ads both take credit for the same sale

*An example from a marketing team.* After the team expands the campaigns, both ad platforms report higher sales. The store shipped about as many packages as it did the week before. The owner asks which channel to invest in.

The easiest thing to do is compare two charts. The assistant checks project memory and finds three notes from separate conversations.

- On Monday, you changed how you link purchases to earlier interactions with ads.
- Since Wednesday, one integration has also been reporting purchases made after a longer delay.
- The warehouse report uses the shipping date. The store report groups orders by the date customers placed them.

### What the agents share

The analyst compares the same dates and order statuses. The measurement specialist checks whether a single platform could have received two reports of the same purchase. Separately, they check whether both platforms are claiming credit for the same transaction. A third agent checks whether the conclusions hold up after accounting for cancellations and delays.

> **Answer for the owner.** Some purchases show up in both reports. Once we align the dates, the increase is smaller. We still don’t know how many extra purchases the ads generated. I suggest measuring that effect separately before changing strategy.

Memory keeps track of when the changes took effect and which data are comparable. The next agent preparing a quarterly report will know which changes to explain when comparing results from before and after those dates.

<a name="cova-seo"></a>

## Two pages compete for the same search term. Should we merge them?

*An SEO example.* Two URLs show up in search results for similar queries. Last year, traffic improved after the team merged several pairs of pages like these. This time, the SEO specialist suggests doing the same across the entire site.

An important detail is still in memory. The earlier pages were duplicates created during an import. This time, one URL leads to a guide on choosing parts and the other to a catalog. Both cover the same piece of equipment, but they answer different questions.

### What each agent looks for

| Agent | How they’ll test the hypothesis |
| --- | --- |
| Search analyst | Compare queries, countries, devices, and landing pages. Distinguish a seasonal spike from a lasting change. |
| Editor | Check which pages help visitors identify the right version and where they go to look for parts. |
| Reviewer | Look for groups of queries where merging the pages would take away the quickest way to find an answer. |

In this scenario, the team keeps both URLs. On a copy of the site, they tidy up the links from the guide to the relevant categories. They’ll check traffic to both pages and how visitors move between them. The effect remains to be measured.

**What’s worth remembering?** The earlier fix addressed duplicate content. The next time a chart looks similar, the team needs to check whether the pages serve the same purpose. If the agent goes in assuming it should merge them, memory has just made things worse.

<a name="cova-usage"></a>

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

[↑ Contents](#cova-start)

---

**NEXT STEPS**

<a name="cova-roadmap"></a>

## What are we working on next?

We want COVA to become a leader in private memory for AI. For anyone responsible for a large project, the real test comes on the first Monday back after a long break. Does a new agent know why the team stopped work? Can it safely pick up where the team left off?

<a name="cova-availability"></a>

## When will COVA be ready for user testing?

### The first user projects

Before a team entrusts us with any information, it should know what we’ll save, who might receive it, how long it will remain available, and how to correct a mistake. We’ll explain separately how to report problems, what terms apply, and how to end the collaboration.

COVA is currently a prototype. In this repository, we share the project description, scenarios, results, and limitations. We don’t yet offer an installable version or accept sign-ups for tests with private data. We’ll assess readiness before setting a release date.

To follow our progress, you can watch the [COVA repository](https://github.com/cova-labs/cova) on GitHub.

[↑ Contents](#cova-start)

---

**QUESTIONS AND SOURCES**

<a name="cova-faq"></a>

## Questions about memory and access

### Is COVA another AI model?

No. We’re building private memory and collaboration tools for the assistants you already use. Your assistant still answers questions and carries out tasks. COVA’s job is to bring it the decisions, examples, and experience it needs.

### Can I pick up a project after one, two or three months?

That’s the goal. We’ve tested resuming after a shorter break and finding a saved lesson in a fresh session. Our examples of returning months later show what we’re aiming for. We’ll also need to check what changed while the team was away.

### Do I need to configure MCP?

We’re developing a way to use COVA without setting up MCP. We still need to verify compatibility with each assistant.

### How much could I save in tokens and money?

We don’t have a reliable average yet. A short decision record may be enough to avoid rereading an entire conversation. Checking sources and bringing in a second agent also use part of your allowance. We’ll compare total usage for work of similar quality. On a subscription, the benefit might be finishing more tasks within the same limit.

### Would a longer chat history be enough?

It may include the original plan and a later revision. Someone still needs to establish who approved the revision, what it covered and whether it applies today.

### Do I get storage for documents or store backups?

COVA doesn’t offer file storage. We want to retain decisions, findings, and references to source material.

### Did AI models perform nine million tasks?

No. We ran three series of simulations without language models.

<a name="cova-community"></a>

## What do you keep having to explain to your AI?

Maybe your assistant finds the original proposal but misses the decision to withdraw it. Maybe it remembers the correct result but forgets which client needed an exception. Or you switch tools and spend an afternoon revisiting an idea you ruled out a month ago.

[Share an example in COVA Discussions](https://github.com/cova-labs/cova/discussions). Three sentences are enough. What did you agree on? What changed? What clue should have told the next assistant that the old answer was no longer good enough?

### What stays private

We’re designing COVA to keep private project histories out of the general knowledge base by default. We don’t treat a GitHub comment as permission to train models, use it for research, or add it to our knowledge base. If you spotted a problem in the documentation, you can [report it here](https://github.com/cova-labs/cova/issues/new/choose).

**Posts on this GitHub repository are public.** Leave out customer details, code, keys, passwords, conversation transcripts and screenshots. A fictional example that captures how the problem occurred is enough.

### Security reports

Please keep vulnerabilities and details that could put others at risk out of public posts. We haven’t announced a private reporting channel yet. If you come across exposed information on GitHub, use the platform’s reporting tools and avoid quoting it elsewhere.

<a name="cova-sources"></a>

## Sources and scope

### COVA results

The test results come from team reports through December 29, 2026. The sample conversations and industry examples are fictional scenarios showing how we want COVA to work. They don’t describe customer deployments.

### Product documentation

- **OpenAI** · [Memory in ChatGPT](https://help.openai.com/en/articles/8590148-memory-in-chatgpt), [projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt), [web search](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt) and [scheduled tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt).
- **Anthropic** · [Claude chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context), [Claude Code memory](https://code.claude.com/docs/en/memory) and [the context window](https://code.claude.com/docs/en/context-window).
- **GitHub** · [Copilot Memory](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory).
- **Google** · [Personalization using past Gemini chats](https://support.google.com/gemini/answer/16598469?hl=en).

[↑ Back to the top](#cova-start) · [COVA Discussions](https://github.com/cova-labs/cova/discussions)
