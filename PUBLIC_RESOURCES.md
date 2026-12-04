# Public resources

This index lists the public resources declared in [`datapackage.json`](datapackage.json). It is intentionally narrower than the full repository tree.

**Project:** Velocidades de Internet — Chile, Colombia y comparadores internacionales  
**Working package version:** 0.1.0  
**Canonical landing:** https://selguetagodoy.github.io/dataset-velocidades-internet.html  
**Version DOI: https://doi.org/10.5281/zenodo.22921203**

| Resource | Path | Format | Size | Git blob SHA |
|---|---|---:|---:|---|
| annual-comparison-2008-2026 | [`data/comparacion_anual_2008_2026.csv`](data/comparacion_anual_2008_2026.csv) | csv | 2190 (2.1 KB) | `07ba806f825edab65c873530eec90620c637d281` |
| sources | [`sources.csv`](sources.csv) | csv | 838 (0.8 KB) | `dee2f8810f965a0dc3cfc818ab5017869b22f99d` |

## Integrity

The central research portfolio QA compares each declared resource against the current `main` Git tree. A size or Git blob SHA change requires an explicit update to `datapackage.json`.

This is a repository-integrity control, not a substitute for release-level cryptographic checksums in an archived snapshot.

## Chile: actualización trimestral Q3 2026 (julio–septiembre)

Actualización de la rama de desarrollo al 3 de diciembre de 2026; no modifica el snapshot DOI ni la serie anual internacional. Se incorporan nueve archivos derivados de [Chile Digital Inclusion](https://github.com/selguetagodoy/Chile-Digital-Inclusion/tree/main/data/ookla), incluyendo 681 observaciones comuna × red, 32 región × red, rankings, controles espaciales y serie 2024Q1–2026Q3. Los tiles completos permanecen en ese repositorio canónico.

| Red | Tests | Descarga (Mbps) | Subida (Mbps) | Latencia (ms) |
|---|---:|---:|---:|---:|
| Fija | 637455 | 422.733 | 364.356 | 9.281 |
| Móvil | 137207 | 90.920 | 20.343 | 36.679 |

Promedios de tiles ponderados por tests; no equivalen a medianas del Speedtest Global Index ni a cobertura de hogares. Fuente: [Speedtest® by Ookla® Global Fixed and Mobile Network Performance Maps](https://github.com/teamookla/ookla-open-data), licencia [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Análisis de Sebastián Elgueta Godoy. La licencia de origen se mantiene para los datos derivados.

- [chile_2026q3_summary.csv](data/q3-2026/chile_2026q3_summary.csv)
- [chile_2026q2_vs_2026q3.csv](data/q3-2026/chile_2026q2_vs_2026q3.csv)
- [chile_2024q1_2026q3_longitudinal.csv](data/q3-2026/chile_2024q1_2026q3_longitudinal.csv)
- [chile_2026q3_communes.csv](data/q3-2026/chile_2026q3_communes.csv)
- [chile_2026q3_regions.csv](data/q3-2026/chile_2026q3_regions.csv)
- [chile_2026q3_commune_rankings.csv](data/q3-2026/chile_2026q3_commune_rankings.csv)
- [chile_2026q2_vs_2026q3_communes.csv](data/q3-2026/chile_2026q2_vs_2026q3_communes.csv)
- [chile_2026q2_vs_2026q3_regions.csv](data/q3-2026/chile_2026q2_vs_2026q3_regions.csv)
- [spatial_assignment_coverage_q2_q3.csv](data/q3-2026/spatial_assignment_coverage_q2_q3.csv)

