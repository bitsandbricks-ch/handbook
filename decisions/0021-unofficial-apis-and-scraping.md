# 0021 Unofficial APIs and scraping

**Context:** Fooddex wants a Bring shopping-list bridge (no public API, only a reverse-engineered
one) and weekly offers from Swiss retailers (no public feeds). Nothing in the handbook covers
code that depends on unofficial interfaces.

**Decision:** an integration that uses an unofficial API or scrapes a website:
- is for personal use, lives in its own module and is off until switched on;
- starts read-only and gains write abilities one at a time ([principles](../core/principles.md));
- keeps working when the source breaks: the module reports it and the rest of the app carries on;
- respects the site's terms and robots rules, caches results and fetches no more than daily;
- stores any account credentials encrypted ([0008](0008-runtime-settings-in-the-app.md)) and never in logs.

**Consequences:** [security](../core/security.md) links here. Fooddex's Bring and offer modules follow it.
