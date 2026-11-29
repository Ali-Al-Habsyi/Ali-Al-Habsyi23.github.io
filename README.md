# Creation Cycle PRIME Research Explorer

A dark-themed static GitHub Pages site for Creation Artificial Intelligence. It presents the finite equilibrium research in [Creation-CCycleI-2-PRIME](https://github.com/Ali-Al-Habsyi/Creation-CCycleI-2-PRIME) using an interactive topology lab, a benchmark dashboard, detailed study panels, and a searchable document library.

**Live site** [ali-al-habsyi.github.io](https://ali-al-habsyi.github.io/)

## Explore

- **Graph lab** shows the published directed topologies and configurable graphs of 2–40 nodes. Change input amplitude and interlink coupling, inspect or clamp individual states, and step through a browser-based Picard iteration. The lab uses an illustrative scalar model, and the contraction certificate applies to that model.
- **Benchmarks** pulls the original held-out scores. Filter by architecture, seed, baseline, and metric, then open a run for its validation curve, paired comparisons, bootstrap interval, and parameter audit. Download the individual scenario errors as CSV.
- **Studies** covers all 15 published result groups beyond the benchmark, with their numerical tables and figures.
- **Documents** links the five original proposals, research code, checkpoint audit, and other source evidence. The technical report and the plots used in the interface ship with the site.

## Local preview and verification

Serve the repository root over HTTP with a static server. The site uses browser ES modules and a local JSON data bundle. It has no runtime package dependencies.

```sh
python3 -m http.server 8000
node --test tests/site.test.mjs
```

## Refresh the research snapshot

`data/research.json` records the full upstream Git revision. Regenerate it and the locally served research figures, report, and scenario errors from a checkout of the research repository.

```sh
python3 scripts/build-data.py /path/to/Creation-CCycleI-2-PRIME
```

GitHub Pages serves `main` from the repository root. Keep `.nojekyll`, `index.html`, and the site directories at that level. The Inter license is stored with the font under `assets/fonts/`.
