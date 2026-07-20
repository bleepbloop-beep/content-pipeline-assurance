# Content Pipeline Assurance Dashboard

A single-file dashboard for monitoring the health of AI content pipelines — test pass rates, silent-failure detection, latency, and eval cost, in one view.

**Live demo:** https://bleepbloop-beep.github.io/content-pipeline-assurance/

## Why

AI content workflows fail differently than normal software: the pipeline keeps running, the output *looks* fine, and nobody notices the model started hallucinating metadata or drifting outside the tag taxonomy. An automation nobody verifies is just a slower way to make mistakes.

This dashboard is the visibility layer over an assurance suite: what ran, what failed, what would have shipped silently.

## What it shows

- **Pass rate** across the last 14 runs, with trend
- **Silent failures caught** — issues that produce plausible-looking output and would pass human skim review
- **Failures by category** — LLM extraction, LLM tagging, workflow logic, API contract, UI regression
- **Latency and cost per run** — eval spend visibility
- **Failure detail table** with severity and root-cause notes

## Use it with real data

The dashboard ingests [Playwright](https://playwright.dev) JSON reports directly — drag and drop, no backend:

```bash
npx playwright test --reporter=json > report.json
# then drag report.json onto the dashboard
```

Works with any Playwright suite, including my [playwright-ai-qa-suite](https://github.com/bleepbloop-beep/playwright-ai-qa-suite).

## Run it

It's one HTML file. Open `index.html` in a browser. That's the whole deployment story — which is also why it hosts free on GitHub Pages.

## Roadmap

- [ ] Ingest LLM eval-harness results (golden-dataset diffs, LLM-as-judge scores)
- [ ] Multi-run history via uploaded report batches
- [ ] Drift alerts when pass rate degrades across N runs

---

Part of an open toolkit for **AI systems in content operations, tested like software**: test suite → eval harness → this dashboard.

Built by [bleepbloop-beep](https://github.com/bleepbloop-beep) · bleepbloop1303@gmail.com
