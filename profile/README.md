<p align="center">
  <img alt="Flakewatch" src="./assets/flakewatch-horizontal-clair.svg#gh-light-mode-only" height="56">
  <img alt="Flakewatch" src="./assets/flakewatch-horizontal-sombre.svg#gh-dark-mode-only" height="56">
</p>

<h3 align="center">Know <em>why</em> your Playwright tests flake, with evidence.</h3>

<p align="center">
Test observability for Playwright suites. Other tools tell you <em>which</em> tests are flaky.<br>
Flakewatch tells you <strong>why</strong>, and shows you the proof.
</p>

---

**What it does**

- **Flight recorder.** A lightweight Playwright fixture records step timings, network calls and console errors on every run, green ones included.
- **Causal diagnosis.** It correlates failures with workers, test ordering, shards, parallelism and time, and diffs green and red runs side by side. It also pinpoints the commit where a test started to flake.
- **Evidence-first AI.** Every sentence of a diagnosis cites a measurable fact. When the evidence is too thin, Flakewatch says so instead of guessing.
- **Where your CI time goes.** It shows the slowest tests and steps, duration drift, and the minutes lost to retries.
- **EU-hosted, private by default.** Request bodies and headers are never captured.

**Status:** in active development. We are looking for a few design partners running Playwright in CI.
