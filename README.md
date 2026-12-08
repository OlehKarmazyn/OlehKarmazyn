# Oleh Karmazyn

**AI & Product Engineer · Full-stack**

I build products with AI agents that can work for days on their own and check each other before merge.

June to December 2026: **1,340 merged tasks, only 5 rolled back, 42,000+ automated tests.**

The product code is private, so this page shows how I work.

## How I ship with agents

<picture><source media="(prefers-color-scheme: dark)" srcset="agents-dark.svg"><img src="agents-light.svg" width="100%" alt="Brief, build, break, merge. If the checking agent finds a defect, the task goes back to build. If it holds up, it is merged."></picture>

- **No agent grades its own work.** The one that checks never wrote the code.
- **The checker's job is to break the result.** On Corlecti Map it caught 443 defects before merge.
- **The rules live in code.** Strict TypeScript and 20 custom ESLint rules: auth on every route, access only to your own data, safe SQL.
- **Evals pick the model.** 3 frontier models, 108 trials, one blind judge. The best pass rate per dollar went to production.
- **I decide what gets built and why,** and I make the final call.

## What I work on

### [Corlecti Map](https://map.corlecti.com)

A knowledge graph where you and your AI agents work on the same canvas. Every AI change is logged and can be rolled back.

- **Open to any AI assistant:** MCP server with ~50 tools, OAuth with PKCE, hashed tokens.
- **Hardened for production:** SSRF protection, per-route CSP, rate limiting, auth checked on every route.
- **Self-hosted end to end:** my own Linux servers behind Cloudflare (WAF, DDoS protection), with the origin closed to everything else.
- **Ready to fail:** nightly cross-server backups with tested restores, uptime alerting.
- **Part of a bigger system:** one of 5 production systems under one sign-in, with Stripe billing.

`Next.js` `Postgres` `pgvector` `MCP` `Stripe` `Docker` `Cloudflare`

### Visual Activity, at Visualnet

A 10-year-old platform that cultural centers run on: classes, instructors, payments, analytics.

- **Rebuilt while running:** took it over with no docs and re-architected it without breaking production.
- **From days to minutes:** an agent-driven workflow takes a ticket from Asana to deploy.
- **Mobile app end to end:** a new API layer and the React Native client.

`PHP` `Symfony` `React Native` `CI/CD`

## Live numbers

My AI usage, updated from my own logs and drawn by Corlecti Map.

<a href="https://map.corlecti.com/p/8THW5lF7XKLI"><picture><source media="(prefers-color-scheme: dark)" srcset="https://map.corlecti.com/p/8THW5lF7XKLI/card.svg?theme=dark&amp;block=cb79db8f-b075-4036-b86a-7e965874fa64"><img src="https://map.corlecti.com/p/8THW5lF7XKLI/card.svg?theme=light&amp;block=cb79db8f-b075-4036-b86a-7e965874fa64" alt="Activity by month"></picture></a>

<a href="https://map.corlecti.com/p/8THW5lF7XKLI"><picture><source media="(prefers-color-scheme: dark)" srcset="https://map.corlecti.com/p/8THW5lF7XKLI/card.svg?theme=dark&amp;block=4a37e38b-d4f4-4f44-acbb-101cf31a7707"><img src="https://map.corlecti.com/p/8THW5lF7XKLI/card.svg?theme=light&amp;block=4a37e38b-d4f4-4f44-acbb-101cf31a7707" alt="Usage by month"></picture></a>

## Contact

Katowice, Poland

[LinkedIn](https://linkedin.com/in/oleh-karmazyn) · [oleh.karmazyn.pl@gmail.com](mailto:oleh.karmazyn.pl@gmail.com)
