# EarthMoon wiki (source)

Long-form material that the short docs in `docs/` summarize: data inventories, method experiments, run reports, history. This folder is the source of truth; the GitHub wiki is a mirror built by `python tools/docs/publish_wiki.py`. Do not edit the GitHub wiki by hand.

| Folder | Content | Written by |
|---|---|---|
| `data/` | Lunar ([moon.md](data-moon)), Martian ([mars.md](data-mars)) and Earth ([earth.md](data-earth)) data inventories; [coverage review](data-coverage-review) | T10, T11, T12, T14 |
| `methods/` | **How sites are selected: [multi-criteria, by use](methods-criteria) (T54)**; environment profiles ([profiles.md](methods-profiles)), [parameters](methods-parameters), [sampling](methods-sampling), [comparison](methods-comparison), [mapping](methods-mapping), [refresh](methods-refresh), [analog links and names](methods-analog-links) | T20 to T26 |
| `runs/` | Reports of computation runs, with hashes and numbers: [earth cube](runs-earth-cube), [lunar profiles](runs-moon-profiles), [comparison pilot](runs-compare-pilot), [run-001](runs-run-001), [run-002](runs-run-002), [run-002 geology](runs-run-002-geology), [run-002 context](runs-run-002-context), [run-mars-001](runs-run-mars-001), [run-mars-002](runs-run-mars-002); [simulated expert review](review-expert-panel-2026-11-25) | T40 onwards |
| `ui/` | Interface specifications ([map-spec.md](ui-map-spec)) | T26 |
| `validation/` | The v3 evaluation grid with its evidence ([v3-grid](validation-v3-grid)) and the checks of every run ([checks-by-run](validation-checks-by-run)); [known analog sites against the literature criteria](validation-known-analogs) | T49, T53 |
| `v2/` | Full v2 scientific documents, unchanged | T02 |
| `baseline.md` | Quality baseline before v3 | T01 |
| `rankings.md` | Latest rankings report of the running API (`tools/validation/rankings.py`) | v2 |
