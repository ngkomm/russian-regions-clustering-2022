# Investments, University Students, and Newspaper Circulation Across Russian Regions

Final project for the **Data Analysis Technologies** program at the **Higher School of Digital Culture, ITMO University** (2022), by **Natalia Gladysheva**[cite: 2, 3].

## Overview

This project explores the relationship across Russian federal subjects (regions) between:

1. **Economic attractiveness** — fixed capital investment per capita (RUB, 2020)[cite: 2, 3].
2. **Higher education development** — university student enrollment (bachelor's, specialist, and master's programs) relative to population[cite: 2, 3].
3. **Print media consumption** — one-time newspaper circulation relative to population (2020)[cite: 2, 3].

Using **K-Means clustering** in **Microsoft Azure Machine Learning**, regions are grouped into interpretable clusters to examine how economic investment, academic hubs, and print circulation align or diverge[cite: 2, 3].

## Data Source

* **Official source:** Rosstat (Federal State Statistics Service), *Regions of Russia. Socio-economic indicators — 2021* (*«Регионы России. Социально-экономические показатели — 2021 г.»*)[cite: 2, 3].
* **Reference URL:** `https://gks.ru/bgd/regl/b21_14p/Main.htm`[cite: 2, 3]
* **Indicators covered:**
  * Fixed capital investment per capita in 2020 (RUB)[cite: 2, 3]
  * University students per 10,000 population in the 2020/2021 academic year (and per capita)[cite: 2, 3]
  * One-time newspaper circulation per 1,000 population in 2020 (and per capita)[cite: 2, 3]

## Repository Contents

* `README.md` — project documentation, methodology, and summary of findings.
* `regions_2020_clean.csv` — cleaned dataset with regional indicators for 2020 (UTF-8 encoding)[cite: 2, 3].
* `presentation_en.pdf` — English version of the project presentation for convenient browser viewing.
* `presentation_ru.pdf` — Russian version of the project presentation for convenient browser viewing.
* `regions_clustering_presentation.pptx` — Russian version of the project presentation in PowerPoint format[cite: 3].

## Methodology & Workflow

1. **Data Collection & Cleaning:** Official regional figures were consolidated in a spreadsheet, text-formatted cells and formatting artifacts were cleaned, and per-capita indicators were prepared alongside rate columns[cite: 2, 3].
2. **Outlier Handling (Main Run):** **Nenets Autonomous Okrug** and **Yamalo-Nenets Autonomous Okrug** exhibit very high per-capita investments driven by resource extraction and small population sizes[cite: 2, 3]. In the primary model, they are filtered out via SQL transformation (`SELECT * FROM t1 WHERE "INVEST right" < 999000;`)[cite: 2, 3].
3. **Normalization:** Features (`INVEST right`, `NP man`, `ST man`) were scaled using **MinMax** normalization to `[0, 1]`[cite: 2, 3].
4. **Clustering & Model Selection:** **K-Means++** was run with parameter sweeping across `3`, `4`, and `5` clusters (`5` seeds per setting) evaluated by **Simplified Silhouette**[cite: 2, 3]. The `5`-cluster solution achieved the highest score (`0.691749`), with `3` clusters close behind (`0.689083`)[cite: 2, 3].

## Key Findings

### Primary Model (5 Clusters, Excluding NAO & YaNAO)

* **Cluster 0** (`avg_INVEST ≈ 0.105`, `avg_NP ≈ 0.133`, `avg_ST ≈ 0.353`)[cite: 3]: The vast majority of regions (over 70 subjects) with relatively modest values across all three indicators[cite: 2, 3].
* **Cluster 1** (`avg_INVEST ≈ 0.407`, `avg_NP = 1.000`, `avg_ST ≈ 0.990`)[cite: 3]: **Moscow** — top newspaper circulation and near-top student share, with lower per-capita investment than resource-heavy regions[cite: 2, 3].
* **Cluster 2** (`avg_INVEST ≈ 0.829`, `avg_NP ≈ 0.069`, `avg_ST ≈ 0.192`)[cite: 3]: High per-capita investment paired with low newspaper circulation and smaller student shares[cite: 2, 3].
* **Cluster 3** (`avg_INVEST ≈ 0.133`, `avg_NP ≈ 0.334`, `avg_ST ≈ 0.967`)[cite: 3]: **Saint Petersburg** and **Tomsk Oblast** — strong higher-education hubs with high student density[cite: 2, 3].
* **Cluster 4** (`avg_INVEST ≈ 0.050`, `avg_NP ≈ 0.888`, `avg_ST ≈ 0.402`)[cite: 3]: **Smolensk Oblast** — high newspaper circulation (second in the sample) with moderate student share and low per-capita investment[cite: 2, 3].

### Supplementary Check (3 Clusters, Including NAO & YaNAO)

Retaining Nenets and Yamalo-Nenets Autonomous Okrugs produces a simpler 3-group split: a resource-investment group (`NAO` and `YaNAO`) with near-zero student density, a group combining **Moscow**, **Saint Petersburg**, and **Smolensk Oblast** around high print circulation and student share, and all remaining regions[cite: 2, 3].

## Author

**Natalia Gladysheva** — Data Analysis Technologies program, Higher School of Digital Culture, ITMO University[cite: 2, 3].
