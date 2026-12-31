# Multiverse Markets

**A fictional market dashboard inspired by comic-book worlds.**

[Open the dashboard](https://multiverse-markets.allengitelman.chatgpt.site)

The project models hypothetical companies, capitalization-weighted indexes, and simulated price movements across separate Marvel and DC continuities. An original finance-style interface includes a large chart, universe navigation, company details, search, sector filters and source-linked news.

The historical view begins in January 1999 to capture the final dot-com run-up and subsequent crash. The first backfill contains 335 complete monthly steps through November 2026, using real FRED economic observations and seven curated, sourced events. All company prices and sector/event effects are explicitly fictional scenario assumptions. The replay uses current company composition and revised data retrospectively; it is not observed stock history, a causal estimate, or a point-in-time backtest.

Ongoing news collection uses official public feeds on the hosted site, with a three-hour refresh schedule and file-backed snapshots. The separate GitHub updater has bounded retries and an official-feed fallback for intermittent GDELT rate limits. Total source outages retain previous prices and expose an error rather than inventing fresh data.

**Technology:** Python, JavaScript, source-linked economic data, GitHub Actions, hosted Worker and object storage.

**Status:** Published dashboard. Desktop interactions and a 390-pixel phone layout were checked; hosted refresh and saved-data readback were verified. The recurring schedule is enabled; saving it is not proof that a future scheduled run has completed. The historical replay is a versioned snapshot and needs a new backfill/publication for later economic releases.

All prices, capitalizations and listings are fictional. This is not an investment product or an official Marvel/DC project. [Public source repository](https://github.com/allengitelman/Multiverse-Markets). No private data or third-party character artwork is published in this showcase.
