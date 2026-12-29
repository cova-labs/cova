**English** · [Polski](./KNOWLEDGE.pl.md)

# General knowledge and private project memory

[Full guide](../README.md) · [Discussion](https://github.com/cova-labs/cova/discussions)

## Where should your AI look for knowledge?

According to the project owner, the working collection contained **28,594,354 entries** as of December 29, 2026. That total includes lessons, examples, and other materials. Several entries may describe the same problem. The size of the collection alone tells us little about how many distinct, independently verified solutions it contains.

We’re expanding our coverage of programming, e-commerce, analytics, SEO, Google Ads, Meta Ads, and other topics. We also look for research findings, changes to documentation, and reports of problems that surfaced after new releases. We need to know which version the advice applied to and under what conditions it worked.

## How can a code sample help with your project?

*A software development example.* You’re building an online store that receives inventory updates from several wholesalers. On Friday, a bug returns after a fix to the import process. A product that sold out in the morning shows up as available again that evening. Every report of a successful import is accurate.

The first example in the knowledge base shows how to avoid processing the same message twice. The assistant should check whether that’s even the problem. Here, the messages are different. The older one arrived last.

### What the store’s project memory adds

One wholesaler records the time of the stock count. Another records the time it sent the batch. A conversation from two months ago reveals that after an outage, the second wholesaler sends delayed data with a fresh timestamp. The rule “use the latest entry” leaves the bug in place.

The agent should look for an example that fits how each supplier identifies successive changes. If it can’t reliably reconstruct the order, it should hold the disputed update and explain what’s missing.

> **A lesson worth keeping.** The next time you change the import process, test duplicates, delays, and corrections to earlier stock levels separately. Each case involves the same product, but each may call for a different decision.

Before proposing its own fix, the agent must check the version, its rights to use the example, and whether the example fits the project. Finding code doesn’t give the agent permission to run it.

[Back to COVA](../README.md)
