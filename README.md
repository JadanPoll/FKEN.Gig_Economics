# Information Economy
Everytime I discover something, not from my own efforts and endeavors but it be told to me, forced down my ears or overheard I take it I have made a grave and critical error in my personal efforts in knowing.possibilities, the known unknowns and the unknown unknowns. A consolidation of things before i happen to “hear it by ear”. 




A single-file, browser-based **opportunity navigator**: discover gigs, jobs, freelance work, and resale opportunities; compare what is actually known; and use a ChatGPT conversation as the portable record.

**[Open the dashboard (GitHack)](https://raw.githack.com/JadanPoll/FKEN.Gig_Economics/main/index.html)** · [Read `index.html`](index.html)

## How to use it

1. Enter a query and location. Open relevant source searches (Craigslist gigs/jobs, Indeed, Upwork, Freelancer via web search, eBay, Facebook Marketplace, or wider web search).
2. Add opportunities you find, including the original source URL, compensation when explicitly known, and evidence/notes. **No live listing aggregation is claimed.**
3. Click **Copy for ChatGPT** and paste the resulting prompt + snapshot into your conversation. Ask ChatGPT to compare, prioritize, identify missing evidence, or propose additional search routes.
4. Paste ChatGPT's returned JSON into **Import JSON**. The interface renders an overall interpretation and per-opportunity assessments. Import can merge by ID or URL or replace the whole session.
5. Before refreshing or leaving, **Copy snapshot JSON** and keep the latest snapshot in your chat. The dashboard does not write to a database or browser local storage.

A snapshot contains `schema: "gig_economics.snapshot"`, `version: 1`, search criteria, an `interpretation` section, and an `opportunities` array. To import one item from a future Tampermonkey userscript, you can paste a single JSON object with at least `title` and `source`; an array of such objects is also accepted.

Example **format only**, not an actual listing:

```json
{
  "schema": "gig_economics.snapshot",
  "version": 1,
  "search": {"query": "electronics repair", "location": "San Francisco, CA", "craigslist_region": "sfbay"},
  "interpretation": {"summary": "", "next_queries": [], "tradeoffs": []},
  "opportunities": []
}
```

## Why this architecture

- **Static HTML:** immediately usable without Vercel, a database, API keys, or server setup.
- **Chat-backed state:** JSON is explicit, inspectable, diffable, portable, and interpretable by an AI assistant; the user controls import/export.
- **Source fidelity:** direct marketplace links and hand-entered/imported evidence; no claim that unknown pay or availability is known.
- **Userscript-ready contract:** browser scripts can eventually collect permitted listing data and output one opportunity object, which this page already accepts.
- **Optional later layers:** a userscript for contextual capture, an agent/MCP integration for source searching, and only then a backend if automated monitoring or sync justifies it.

## Boundaries

GitHack serves static HTML; it does not bypass cross-origin restrictions or provide scheduled background collection. Sites may require their own accounts, and the user must comply with platform rules. The dashboard makes no network requests for imported listing data. Its working state is intentionally session-only; **a ChatGPT chat is a convenient exchange channel, not a transactional database**. Keep and re-import the latest complete snapshot to avoid losing or accidentally reverting work.

This is an initial working prototype, not a claim that each marketplace's current search endpoint or access policy will remain stable.

## Opportunity ecosystem research

Explore [Research.md](Research.md) for the flattened `Discovery.*` and `Agency.*` namespaces, or [ecosystems.json](ecosystems.json) for the machine-readable navigation manifest. The source registries are research seeds, separate from the existing dashboard snapshot; they are not live listings.
