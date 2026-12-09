## Sena Gülsüm Akgün

Chronobiology and sleep researcher, İzmir, Türkiye. I study how the light people actually receive in daily life relates to their sleep, using wrist-worn light loggers, consumer sleep trackers and statistical analysis in R.

MSc Biotechnology (2026) and BSc Molecular Biology and Genetics (2025), İzmir Institute of Technology.

### Publications

- **Akgün, S.G.** et al. (2026). Light exposure and sleep architecture in real-world settings. *npj Biological Timing and Sleep*, 3, 30. [doi:10.1038/s44323-026-00087-z](https://doi.org/10.1038/s44323-026-00087-z)
- Zauner, J., Didikoglu, A., … **Akgün, S.G.**, et al. (2026). Environmental and behavioural determinants of the personal light exposome. *bioRxiv*. [doi:10.64898/2026.06.04.730226](https://doi.org/10.64898/2026.06.04.730226)

### Code

Each repository covers one data type or one analysis, and runs end to end on synthetic inputs with `Rscript run_all.R`.

| Repository | Scope | Report |
|---|---|---|
| [condor-actlumus-qc-pipeline](https://github.com/Senagulsum/condor-actlumus-qc-pipeline) | Import and quality control of Condor ActLumus light-logger exports: study-window trimming, duplicates, clock gaps, non-wear detection, daily light summaries | [HTML](https://senagulsum.github.io/condor-actlumus-qc-pipeline/) |
| [mam-sensor-dreem-html](https://github.com/Senagulsum/mam-sensor-dreem-html) | MaM Lab, a browser app for EMG / EOG / ECG from a MaM Sense board via Arduino (Web Serial): live filtering, signal-quality checks, guided tests and recording; Dreem headband tab and clock sync | [Open app](https://senagulsum.github.io/mam-sensor-dreem-html/) |
| [dreem-sleep-html-report](https://github.com/Senagulsum/dreem-sleep-html-report) | Dreem-style headband exports: hypnograms, standard sleep metrics, stage transitions, agreement with the device summary | [HTML](https://senagulsum.github.io/dreem-sleep-html-report/) |
| [evolutionary-genomics-r](https://github.com/Senagulsum/evolutionary-genomics-r) | McDonald–Kreitman tests and dN/dS for tissue-specific versus genome-wide genes | [HTML](https://senagulsum.github.io/evolutionary-genomics-r/) |

Code linked to my thesis and manuscripts in preparation is private until publication.

### Conventions in these repositories

- `R/` holds the core functions only. Synthetic inputs are generated separately in `data-raw/` and written to `data/`, so the same analysis runs on real files placed in `data/`.
- `analysis/report.Rmd` is the analysis; `docs/index.html` is its rendered output.
- READMEs state the input format, the processing and exclusion rules, and how to reproduce the report.
- No participant data are stored in any public repository.

### Tools

R and R Markdown · tidyverse · lubridate · LightLogR · lme4 / lmerTest · melanopic EDI and actigraphy data processing · multiple-testing correction
