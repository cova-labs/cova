**English** · [Polski](./USE_CASES.pl.md)

# COVA in practice

[Full guide](../README.md) · [Discussion](https://github.com/cova-labs/cova/discussions)

## It worked in March. Why try something different in June?

![March and June. Similar traffic charts lead to two different diagnoses.](../media/decision-en.png)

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

## How can a code sample help with your project?

*A software development example.* You’re building an online store that receives inventory updates from several wholesalers. On Friday, a bug returns after a fix to the import process. A product that sold out in the morning shows up as available again that evening. Every report of a successful import is accurate.

The first example in the knowledge base shows how to avoid processing the same message twice. The assistant should check whether that’s even the problem. Here, the messages are different. The older one arrived last.

### What the store’s project memory adds

One wholesaler records the time of the stock count. Another records the time it sent the batch. A conversation from two months ago reveals that after an outage, the second wholesaler sends delayed data with a fresh timestamp. The rule “use the latest entry” leaves the bug in place.

The agent should look for an example that fits how each supplier identifies successive changes. If it can’t reliably reconstruct the order, it should hold the disputed update and explain what’s missing.

> **A lesson worth keeping.** The next time you change the import process, test duplicates, delays, and corrections to earlier stock levels separately. Each case involves the same product, but each may call for a different decision.

Before proposing its own fix, the agent must check the version, its rights to use the example, and whether the example fits the project. Finding code doesn’t give the agent permission to run it.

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

[Back to COVA](../README.md)
