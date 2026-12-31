# Procurement Research & Pharmacy Copilot

**Tools for comparing purchasing options and explaining tradeoffs.**

## Procurement Research Agent

A TypeScript procurement prototype supports exact or near-exact product matching, acceptable substitute search, normalized price ranking, search caching, and cart-level optimization. It combines model-assisted parsing with deterministic fallback logic and a fixture-backed scraper interface.

**Technology:** TypeScript, Node.js, Express, Prisma, model-assisted parsing and embeddings.

## Pharmacy Copilot

[Public Pharmacy Copilot source](https://github.com/allengitelman/pharmacy-copilot).

A separate purchasing demo uses sample CSVs and a rules engine to compare NDCs, supplier quotes, reimbursement mixes, and margin opportunities. It provides a small browser interface for exploring purchasing decisions.

**Technology:** Python, FastAPI, CSV data, browser UI.

## What this work demonstrates

Turning a broad purchasing problem into structured inputs, comparable options, and reviewable results. My work spans workflow design and AI-assisted implementation.

**Status:** Prototypes and demonstrations. Sample-data outputs are not evidence of customer savings, clinical suitability, production integrations, or validated financial recommendations. The Procurement Research Agent source remains private; Pharmacy Copilot's sample-data implementation is public; no supplier credentials, customer invoices, or private pricing data are published here.
