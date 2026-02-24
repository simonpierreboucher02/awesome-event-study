<p align="center">
  <img src="https://img.shields.io/badge/📊-Awesome_Event_Study-blue?style=for-the-badge&labelColor=0D1117" alt="Awesome Event Study"/>
</p>

<h1 align="center">Awesome Event Study in Finance</h1>

<p align="center">
  <strong>The most comprehensive curated list of tools, packages, papers, datasets, and resources for conducting Event Studies in Finance.</strong>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge-flat2.svg" alt="Awesome"></a>
  <img src="https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat" alt="Contributions Welcome"/>
  <img src="https://img.shields.io/badge/license-CC0_1.0-lightgrey.svg?style=flat" alt="License: CC0"/>
  <img src="https://img.shields.io/github/stars/spboucher/awesome-event-study?style=flat&color=yellow" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/spboucher/awesome-event-study?style=flat&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/last-commit/spboucher/awesome-event-study?style=flat&color=green" alt="Last Commit"/>
  <img src="https://img.shields.io/badge/resources-200%2B-purple?style=flat" alt="Resources"/>
  <img src="https://img.shields.io/badge/languages-7-orange?style=flat" alt="Languages"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white" alt="R"/>
  <img src="https://img.shields.io/badge/Stata-1A5276?style=for-the-badge&logo=stata&logoColor=white" alt="Stata"/>
  <img src="https://img.shields.io/badge/Julia-9558B2?style=for-the-badge&logo=julia&logoColor=white" alt="Julia"/>
  <img src="https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge&logo=mathworks&logoColor=white" alt="MATLAB"/>
  <img src="https://img.shields.io/badge/SAS-0060A9?style=for-the-badge&logoColor=white" alt="SAS"/>
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white" alt="Excel"/>
</p>

---

## 📖 What is an Event Study?

An **Event Study** is a statistical methodology used to assess the impact of a specific event on the value of a firm or asset. Originally developed in finance and accounting, it measures **abnormal returns** — the difference between actual returns and expected returns — around the time of an event.

> *"Event studies have a long history and, starting from the seminal work by Fama, Fisher, Jensen, and Roll (1969), have become a staple of financial economics research."*
> — **A. Craig MacKinlay (1997)**, *Journal of Economic Literature*

<p align="center">
  <img src="https://img.shields.io/badge/Since-1969-informational?style=flat-square" alt="Since 1969"/>
  <img src="https://img.shields.io/badge/Citations-100%2C000%2B-red?style=flat-square" alt="Citations"/>
  <img src="https://img.shields.io/badge/Disciplines-Finance%20|%20Economics%20|%20Accounting%20|%20Law-blueviolet?style=flat-square" alt="Disciplines"/>
</p>

---

## 📑 Table of Contents

- [📖 What is an Event Study?](#-what-is-an-event-study)
- [🔑 Key Concepts](#-key-concepts)
  - [Core Metrics](#core-metrics)
  - [Expected Return Models](#expected-return-models)
  - [Time Windows](#time-windows)
  - [Statistical Tests](#statistical-tests)
- [🐍 Python Packages](#-python-packages)
- [📊 R Packages](#-r-packages)
- [📈 Stata Packages](#-stata-packages)
- [🔮 Julia Packages](#-julia-packages)
- [🧮 MATLAB Resources](#-matlab-resources)
- [📐 SAS Macros](#-sas-macros)
- [📋 Excel Tools](#-excel-tools)
- [🌐 Online Platforms & APIs](#-online-platforms--apis)
- [🔬 Causal Inference & DiD Event Studies](#-causal-inference--did-event-studies)
- [📚 Foundational Papers](#-foundational-papers)
- [📖 Textbooks & Books](#-textbooks--books)
- [🎓 Educational Resources & Tutorials](#-educational-resources--tutorials)
- [🗄️ Datasets & Data Sources](#️-datasets--data-sources)
- [💼 Applications](#-applications)
- [🔗 Related Awesome Lists](#-related-awesome-lists)
- [👥 Authors & Contributors](#-authors--contributors)
- [📄 License](#-license)

---

## 🔑 Key Concepts

### Core Metrics

| Metric | Full Name | Formula | Description |
|:------:|:----------|:--------|:------------|
| ![AR](https://img.shields.io/badge/AR-Abnormal_Return-blue?style=flat-square) | Abnormal Return | `AR_it = R_it - E[R_it]` | Actual return minus expected return on a given day |
| ![AAR](https://img.shields.io/badge/AAR-Average_Abnormal_Return-green?style=flat-square) | Average Abnormal Return | `AAR_t = (1/N) Σ AR_it` | Cross-sectional average of ARs across all firms on event day t |
| ![CAR](https://img.shields.io/badge/CAR-Cumulative_Abnormal_Return-orange?style=flat-square) | Cumulative Abnormal Return | `CAR_i(t1,t2) = Σ AR_it` | Sum of ARs over the event window. Best for **short horizons** |
| ![CAAR](https://img.shields.io/badge/CAAR-Cumulative_Avg_Abnormal_Return-red?style=flat-square) | Cumulative Average Abnormal Return | `CAAR(t1,t2) = (1/N) Σ CAR_i` | Average of CARs across all firms |
| ![BHAR](https://img.shields.io/badge/BHAR-Buy_Hold_Abnormal_Return-purple?style=flat-square) | Buy-and-Hold Abnormal Return | `BHAR_i = Π(1+R_it) - Π(1+E[R_it])` | Compounded difference. Best for **long horizons** |

### Expected Return Models

| Model | Badge | Description |
|:------|:-----:|:------------|
| **Market Model** | ![Market](https://img.shields.io/badge/Model-Market-2196F3?style=flat-square) | `R_it = α_i + β_i·R_mt + ε_it` — Most commonly used. Regresses stock returns on market index. |
| **Market-Adjusted** | ![MktAdj](https://img.shields.io/badge/Model-Market_Adjusted-42A5F5?style=flat-square) | Assumes α=0, β=1: `AR_it = R_it - R_mt` |
| **Mean-Adjusted** | ![MeanAdj](https://img.shields.io/badge/Model-Mean_Adjusted-64B5F6?style=flat-square) | Uses average historical return as expected return |
| **CAPM** | ![CAPM](https://img.shields.io/badge/Model-CAPM-1976D2?style=flat-square) | `E[R_it] = R_f + β_i(R_m - R_f)` — Capital Asset Pricing Model |
| **Fama-French 3-Factor** | ![FF3](https://img.shields.io/badge/Model-FF3-1565C0?style=flat-square) | Market + SMB (Size) + HML (Value) |
| **Carhart 4-Factor** | ![FF4](https://img.shields.io/badge/Model-Carhart_4F-0D47A1?style=flat-square) | FF3 + UMD (Momentum) |
| **Fama-French 5-Factor** | ![FF5](https://img.shields.io/badge/Model-FF5-0A2472?style=flat-square) | Market + SMB + HML + RMW (Profitability) + CMA (Investment) |

### Time Windows

```
◄──────── Estimation Window ────────►  ◄─Gap─►  ◄──── Event Window ────►
                                                          │
   [-250 ........................ -11]  [-10,-6]  [-5 ... 0 ... +5]
                                                          ▲
                                                     Event Date
```

| Window | Badge | Typical Range | Purpose |
|:-------|:-----:|:-------------:|:--------|
| **Estimation Window** | ![Est](https://img.shields.io/badge/Window-Estimation-4CAF50?style=flat-square) | 120–250 days | Estimate model parameters (α, β) |
| **Buffer / Gap** | ![Gap](https://img.shields.io/badge/Window-Buffer-FFC107?style=flat-square) | 5–10 days | Prevent event contamination |
| **Event Window** | ![Event](https://img.shields.io/badge/Window-Event-F44336?style=flat-square) | [-1,+1] to [-10,+10] | Measure abnormal returns |

### Statistical Tests

#### Parametric Tests

| Test | Badge | Reference | Description |
|:-----|:-----:|:----------|:------------|
| **t-test** | ![ttest](https://img.shields.io/badge/Test-t--test-E91E63?style=flat-square) | Traditional | Standard cross-sectional t-test |
| **Patell Test** | ![Patell](https://img.shields.io/badge/Test-Patell-E91E63?style=flat-square) | Patell (1976) | Standardized residual test |
| **BMP Test** | ![BMP](https://img.shields.io/badge/Test-Boehmer_BMP-E91E63?style=flat-square) | Boehmer et al. (1991) | Accounts for event-induced variance |
| **KP Test** | ![KP](https://img.shields.io/badge/Test-Kolari_Pynnonen-E91E63?style=flat-square) | Kolari & Pynnonen (2010) | Adjusts for cross-sectional correlation |
| **Brown-Warner** | ![BW](https://img.shields.io/badge/Test-Brown_Warner-E91E63?style=flat-square) | Brown & Warner (1985) | Portfolio time-series approach |

#### Non-Parametric Tests

| Test | Badge | Reference | Description |
|:-----|:-----:|:----------|:------------|
| **Corrado Rank** | ![Corrado](https://img.shields.io/badge/Test-Corrado_Rank-9C27B0?style=flat-square) | Corrado (1989) | Rank-based test, robust to non-normality |
| **Generalized Sign** | ![GenSign](https://img.shields.io/badge/Test-Gen_Sign-9C27B0?style=flat-square) | Cowan (1992) | Sign test adjusted for estimation period |
| **Wilcoxon** | ![Wilcoxon](https://img.shields.io/badge/Test-Wilcoxon-9C27B0?style=flat-square) | Wilcoxon (1945) | Signed-rank test |
| **GRANK** | ![GRANK](https://img.shields.io/badge/Test-GRANK-9C27B0?style=flat-square) | Kolari & Pynnonen (2011) | Generalized rank test with cross-correlation |

---

## 🐍 Python Packages

<p align="center">
  <img src="https://img.shields.io/badge/Python-Packages-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python Packages"/>
</p>

### PyPI Packages

| Package | Install | Badge | Description |
|:--------|:--------|:-----:|:------------|
| **[eventstudy](https://github.com/LemaireJean-Baptiste/eventstudy)** | `pip install eventstudy` | ![PyPI](https://img.shields.io/pypi/v/eventstudy?style=flat-square&color=blue) ![Stars](https://img.shields.io/github/stars/LemaireJean-Baptiste/eventstudy?style=flat-square) | Market Model, FF3, FF5. Single & multiple events. CSV/text/list inputs. [Docs](https://lemairejean-baptiste.github.io/eventstudy/) |
| **[event-study-toolkit](https://github.com/keysersoze23/event-study-toolkit)** | `pip install event-study-toolkit` | ![PyPI](https://img.shields.io/pypi/v/event-study-toolkit?style=flat-square&color=blue) | CAPM, FF models. GRANK test, Wilcoxon test. CAR computation for stocks & bonds. |
| **[easy_es](https://github.com/Darenar/easy-event-study)** | `pip install easy_es` | ![PyPI](https://img.shields.io/pypi/v/easy_es?style=flat-square&color=blue) | Event study in a few lines. Auto-loads data via yfinance. FF3 model. AR/CAR tables & MCAR plots. |
| **[py-event-studies](https://pypi.org/project/py-event-studies/)** | `pip install py-event-studies` | ![PyPI](https://img.shields.io/pypi/v/py-event-studies?style=flat-square&color=blue) | CRSP-based event studies. FF factors. BMP (1991) & KP (2010) tests. |
| **[paneleventstudy](https://github.com/suahjl/paneleventstudy)** | `pip install paneleventstudy` | ![PyPI](https://img.shields.io/pypi/v/paneleventstudy?style=flat-square&color=blue) | Panel & single-entity models. TWFE and Sun & Abraham (2021) interaction-weighted. |

### GitHub-Only Python Projects

| Repository | Badge | Description |
|:-----------|:-----:|:------------|
| **[CRATES](https://github.com/DocAMYMEI/CRATES)** | ![Stars](https://img.shields.io/github/stars/DocAMYMEI/CRATES?style=flat-square&color=yellow) | Crypto & Cross-Asset Event Study Toolkit. Comprehensive cross-asset analysis. |
| **[EventStudy](https://github.com/zrxbeijing/EventStudy)** | ![Stars](https://img.shields.io/github/stars/zrxbeijing/EventStudy?style=flat-square) | Simple event study via Yahoo Finance API. Excel input/output. |
| **[CAEVENT](https://github.com/eggybyte-technology/CAEVENT)** | ![Stars](https://img.shields.io/github/stars/eggybyte-technology/CAEVENT?style=flat-square) | Event studies using CSMAR database. Market efficiency evaluation. |
| **[Event-Study-Finance](https://github.com/maximenc/Event-Study-Finance)** | ![Stars](https://img.shields.io/github/stars/maximenc/Event-Study-Finance?style=flat-square) | Event Study in Finance (Python implementation). |
| **[eventstudy-streamlit](https://github.com/LemaireJean-Baptiste/eventstudy-streamlit)** | ![Stars](https://img.shields.io/github/stars/LemaireJean-Baptiste/eventstudy-streamlit?style=flat-square) | Interactive Streamlit demo of the eventstudy package. |
| **[EventStudySuite](https://github.com/sn0wfree/EventStudySuite)** | ![Stars](https://img.shields.io/github/stars/sn0wfree/EventStudySuite?style=flat-square) | Event Study Tool Suite in Python. |
| **[memo-maker](https://github.com/bsin-researcher/memo-maker)** | ![Stars](https://img.shields.io/github/stars/bsin-researcher/memo-maker?style=flat-square) | CLI + Streamlit bot for 1-page memos and T-1 to T+3 event studies. |
| **[PythonFinance](https://github.com/danielfrg/PythonFinance)** | ![Stars](https://img.shields.io/github/stars/danielfrg/PythonFinance?style=flat-square) | Basic finance with PastEvent analysis, event windows, AR, CAR. |

---

## 📊 R Packages

<p align="center">
  <img src="https://img.shields.io/badge/R-Packages-276DC3?style=for-the-badge&logo=r&logoColor=white" alt="R Packages"/>
</p>

### CRAN Packages

| Package | Install | Badge | Description |
|:--------|:--------|:-----:|:------------|
| **[eventstudyr](https://github.com/JMSLab/eventstudyr)** | `install.packages("eventstudyr")` | ![CRAN](https://img.shields.io/cran/v/eventstudyr?style=flat-square&color=green) ![Stars](https://img.shields.io/github/stars/JMSLab/eventstudyr?style=flat-square) | Linear panel event studies. Sup-t bands, IV estimation. Based on Freyaldenhoven et al. (2021). |
| **[estudy2](https://github.com/irudnyts/estudy2)** | `install.packages("estudy2")` | ![CRAN](https://img.shields.io/cran/v/estudy2?style=flat-square&color=green) ![Stars](https://img.shields.io/github/stars/irudnyts/estudy2?style=flat-square) | 6 parametric + 6 nonparametric tests. C++ core for speed. Market, mean-adjusted, market-adjusted models. |
| **[eventstudies](https://github.com/xKDR/eventstudies)** | `devtools::install_github("xKDR/eventstudies")` | ![Stars](https://img.shields.io/github/stars/xKDR/eventstudies?style=flat-square) | Market model, augmented market model, excess returns. Wilcox, t-test, Bootstrap inference. Daily & intra-day. |
| **[crseEventStudy](https://github.com/skoestlmeier/crseEventStudy)** | `install.packages("crseEventStudy")` | ![CRAN](https://img.shields.io/cran/v/crseEventStudy?style=flat-square&color=green) ![Stars](https://img.shields.io/github/stars/skoestlmeier/crseEventStudy?style=flat-square) | Cross-sectionally robust long-horizon test. Based on Dutta et al. (2018). |
| **[did](https://github.com/bcallaway11/did)** | `install.packages("did")` | ![CRAN](https://img.shields.io/cran/v/did?style=flat-square&color=green) | Callaway & Sant'Anna (2021) DiD with event-study estimates. Multiple periods & treatment timing. |
| **[did2s](https://github.com/kylebutts/did2s)** | `install.packages("did2s")` | ![CRAN](https://img.shields.io/cran/v/did2s?style=flat-square&color=green) | Gardner (2021) two-stage DiD. `event_study()` with 5+ modern estimators. |
| **[fixest](https://github.com/lrberge/fixest)** | `install.packages("fixest")` | ![CRAN](https://img.shields.io/cran/v/fixest?style=flat-square&color=green) | Ultra-fast fixed-effects. Includes `sunab()` for Sun & Abraham event studies. |

### GitHub-Only R Packages

| Repository | Badge | Description |
|:-----------|:-----:|:------------|
| **[HonestDiD](https://github.com/asheshrambachan/HonestDiD)** | ![Stars](https://img.shields.io/github/stars/asheshrambachan/HonestDiD?style=flat-square&color=yellow) | Robust inference in DiD and event study designs. Rambachan & Roth (2022). |
| **[eventStudy](https://github.com/setzler/eventStudy)** | ![Stars](https://img.shields.io/github/stars/setzler/eventStudy?style=flat-square) | Event studies with heterogeneous dynamic effects. "Stacked" approach. |
| **[AbnormalReturns](https://github.com/axelperschmann/AbnormalReturns)** | ![Stars](https://img.shields.io/github/stars/axelperschmann/AbnormalReturns?style=flat-square) | Event study methodology for abnormal returns computation. |
| **[event2car](https://github.com/LisaLechner/event2car)** | ![Stars](https://img.shields.io/github/stars/LisaLechner/event2car?style=flat-square) | Calculates CAR(s) with varying estimation strategies. |
| **[eventstudy](https://github.com/sipemu/eventstudy)** | ![Stars](https://img.shields.io/github/stars/sipemu/eventstudy?style=flat-square) | Modular R project with parallel execution support. |
| **[fdid](https://github.com/ccfang2/fdid)** | ![Stars](https://img.shields.io/github/stars/ccfang2/fdid?style=flat-square) | Making Event Study Plots Honest via functional data approach. |
| **[EventStudy API](https://github.com/EventStudyTools/api-wrapper.r)** | ![Stars](https://img.shields.io/github/stars/EventStudyTools/api-wrapper.r?style=flat-square) | R API wrapper for EventStudyTools.com. |
| **[EventStudies4Finance](https://github.com/vanessaserrano/EventStudies4Finance)** | ![Stars](https://img.shields.io/github/stars/vanessaserrano/EventStudies4Finance?style=flat-square) | Seven Excel files + R tool based on FF5 model for teaching. |

---

## 📈 Stata Packages

<p align="center">
  <img src="https://img.shields.io/badge/Stata-Packages-1A5276?style=for-the-badge&logoColor=white" alt="Stata Packages"/>
</p>

### Financial Event Studies

| Package | Install | Badge | Description |
|:--------|:--------|:-----:|:------------|
| **[eventstudy](https://ideas.repec.org/c/boc/bocode/s457615.html)** | `ssc install eventstudy` | ![SSC](https://img.shields.io/badge/SSC-available-success?style=flat-square) | Original Stata module. GUI, single-factor model. |
| **[eventstudy2](https://ideas.repec.org/c/boc/bocode/s458086.html)** | `ssc install eventstudy2` | ![SSC](https://img.shields.io/badge/SSC-available-success?style=flat-square) | Most complete. Multiple benchmark models, thin trading handling, large samples. |
| **[estudy](https://journals.sagepub.com/doi/abs/10.1177/1536867X1801800211)** | `ssc install estudy` | ![SSC](https://img.shields.io/badge/SSC-available-success?style=flat-square) | Comprehensive test statistics. LaTeX and spreadsheet export. Pacicco et al. (2018). |
| **[event-study](https://github.com/ariedamuco/event-study)** | via GitHub | ![Stars](https://img.shields.io/github/stars/ariedamuco/event-study?style=flat-square) | Event study implementation in Stata. |
| **[eventstudy (codedthinking)](https://github.com/codedthinking/eventstudy)** | via GitHub | ![Stars](https://img.shields.io/github/stars/codedthinking/eventstudy?style=flat-square) | Event study Stata module. |

### Panel / DiD Event Studies

| Package | Install | Badge | Description |
|:--------|:--------|:-----:|:------------|
| **[eventdd](https://github.com/damiancclarke/eventdd)** | `net install eventdd` | ![Stars](https://img.shields.io/github/stars/damiancclarke/eventdd?style=flat-square) | Panel event study + plotting. Supports regress, xtreg, reghdfe. Clarke & Tapia Schythe. |
| **[did_imputation](https://github.com/borusyak/did_imputation)** | `ssc install did_imputation` | ![Stars](https://img.shields.io/github/stars/borusyak/did_imputation?style=flat-square&color=yellow) | Robust imputation-based estimation. Borusyak, Jaravel & Spiess (2023). |
| **[EventStudyInteract](https://github.com/lsun20/EventStudyInteract)** | via GitHub | ![Stars](https://img.shields.io/github/stars/lsun20/EventStudyInteract?style=flat-square) | Interaction weighted estimator. Sun & Abraham (2020). |
| **[did_multiplegt_dyn](https://github.com/Credible-Answers/did_multiplegt_dyn)** | via GitHub | ![Stars](https://img.shields.io/github/stars/Credible-Answers/did_multiplegt_dyn?style=flat-square) | Multiple groups/periods, non-binary treatment. |
| **[EventStudyWeights](https://github.com/lsun20/EventStudyWeights)** | via GitHub | ![Stars](https://img.shields.io/github/stars/lsun20/EventStudyWeights?style=flat-square) | Weights underlying TWFE event studies. |
| **[stata-honestdid](https://github.com/mcaceresb/stata-honestdid)** | via GitHub | ![Stars](https://img.shields.io/github/stars/mcaceresb/stata-honestdid?style=flat-square&color=yellow) | Robust inference in DiD and event studies. |
| **[panelEvent](https://github.com/damiancclarke/panelEvent)** | via GitHub | ![Stars](https://img.shields.io/github/stars/damiancclarke/panelEvent?style=flat-square) | Panel event study estimation. |
| **[did2s_stata](https://github.com/kylebutts/did2s_stata)** | via GitHub | ![Stars](https://img.shields.io/github/stars/kylebutts/did2s_stata?style=flat-square) | Two-Stage DiD following Gardner (2021). |
| **[event_plot](https://ideas.repec.org/c/boc/bocode/s459033.html)** | `ssc install event_plot` | ![SSC](https://img.shields.io/badge/SSC-available-success?style=flat-square) | Plotting tool for multiple DiD/event study packages. By Kirill Borusyak. |

### Visualization

| Repository | Badge | Description |
|:-----------|:-----:|:------------|
| **[Event-Study-Graphs](https://github.com/sbmeco1991/Event-Study-Graphs)** | ![Stars](https://img.shields.io/github/stars/sbmeco1991/Event-Study-Graphs?style=flat-square) | Create event study graphs in Stata. |
| **[event_study_graphs](https://github.com/hollina/event_study_graphs)** | ![Stars](https://img.shields.io/github/stars/hollina/event_study_graphs?style=flat-square) | Create event study graphs in Stata. |
| **[IanHo2019/Event_Study](https://github.com/IanHo2019/Event_Study)** | ![Stars](https://img.shields.io/github/stars/IanHo2019/Event_Study?style=flat-square) | Educational introduction with visualization. Summarizes Miller (2023). |

---

## 🔮 Julia Packages

<p align="center">
  <img src="https://img.shields.io/badge/Julia-Packages-9558B2?style=for-the-badge&logo=julia&logoColor=white" alt="Julia Packages"/>
</p>

| Package | Badge | Description |
|:--------|:-----:|:------------|
| **[AbnormalReturns.jl](https://github.com/junder873/AbnormalReturns.jl)** | ![Stars](https://img.shields.io/github/stars/junder873/AbnormalReturns.jl?style=flat-square) | The **fastest** method for calculating abnormal returns for large datasets. |
| **[EventStudyInteracts.jl](https://github.com/xiaobaaaa/EventStudyInteracts.jl)** | ![Stars](https://img.shields.io/github/stars/xiaobaaaa/EventStudyInteracts.jl?style=flat-square) | Julia replication of Sun & Abraham (2021) interaction-weighted estimator. |
| **[EventStudy.jl](https://github.com/florian-st/EventStudy.jl)** | ![Stars](https://img.shields.io/github/stars/florian-st/EventStudy.jl?style=flat-square) | Event Study implementation in Julia. |
| **[DiffinDiffs.jl](https://github.com/JuliaDiffinDiffs/DiffinDiffs.jl)** | ![Stars](https://img.shields.io/github/stars/JuliaDiffinDiffs/DiffinDiffs.jl?style=flat-square) | Suite of Julia packages for DiD including event study functionality. |
| **[InteractionWeightedDIDs.jl](https://github.com/JuliaDiffinDiffs/InteractionWeightedDIDs.jl)** | ![Stars](https://img.shields.io/github/stars/JuliaDiffinDiffs/InteractionWeightedDIDs.jl?style=flat-square) | Multi-period DiD with heterogeneous treatment effects. |

---

## 🧮 MATLAB Resources

<p align="center">
  <img src="https://img.shields.io/badge/MATLAB-Resources-0076A8?style=for-the-badge&logo=mathworks&logoColor=white" alt="MATLAB Resources"/>
</p>

| Resource | Badge | Description |
|:---------|:-----:|:------------|
| **[event_studies](https://github.com/fagimenez/event_studies)** | ![Stars](https://img.shields.io/github/stars/fagimenez/event_studies?style=flat-square) | Market model, mean model, sign test, rank test in MATLAB. |
| **[eventstudyTools](https://github.com/aannestad/eventstudyTools)** | ![Stars](https://img.shields.io/github/stars/aannestad/eventstudyTools?style=flat-square) | Interactive data exploration and stock price prediction. |
| **[Event-Study-Robot](https://github.com/gen-li/Event-Study-Robot)** | ![Stars](https://img.shields.io/github/stars/gen-li/Event-Study-Robot?style=flat-square) | Offline MATLAB application for event studies. |
| **[Econometrics Toolbox](https://www.mathworks.com/products/econometrics.html)** | ![MATLAB](https://img.shields.io/badge/Official-MathWorks-orange?style=flat-square) | MATLAB's official toolbox for econometric analysis and time-series. |

---

## 📐 SAS Macros

| Resource | Description |
|:---------|:------------|
| **[WRDS EVTSTUDY Macro](https://wrds-www.wharton.upenn.edu/)** | Official WRDS SAS macro for event studies using CRSP data |
| **[WRDS BETA Macro](https://wrds-www.wharton.upenn.edu/)** | SAS macro for beta estimation in event study context |
| **[event_study.sas](https://github.com/jblocher/sas_util)** | SAS event study macro using S&P 500 additions list |
| **[Eventus](https://www.eventstudy.com/)** | Commercial software by Arnold Cowan running in SAS. State-of-the-art estimation via CRSP |

---

## 📋 Excel Tools

| Resource | Badge | Description |
|:---------|:-----:|:------------|
| **[EventStudies4Finance](https://github.com/vanessaserrano/EventStudies4Finance)** | ![Stars](https://img.shields.io/github/stars/vanessaserrano/EventStudies4Finance?style=flat-square) | Seven Excel files based on FF5 model. No programming knowledge required. |
| **[eventstudy.de Templates](https://eventstudy.de/)** | ![Free](https://img.shields.io/badge/Free-Google_Sheets-34A853?style=flat-square) | Google Sheets template using GoogleFinance API. Enter symbols and dates, data auto-fetches. |

---

## 🌐 Online Platforms & APIs

<p align="center">
  <img src="https://img.shields.io/badge/Platforms-&_APIs-FF6F00?style=for-the-badge" alt="Platforms"/>
</p>

### Web Platforms

| Platform | Badge | Description |
|:---------|:-----:|:------------|
| **[EventStudyTools.com](https://www.eventstudytools.com/)** | ![Free](https://img.shields.io/badge/Free-GUI-success?style=flat-square) ![API](https://img.shields.io/badge/API-REST-blue?style=flat-square) | Most comprehensive web service. **ARC** (Abnormal Return), **AVC** (Abnormal Volume), **Volatility** calculators. Supports Market, CAPM, FF3, Carhart 4F, FF5. Free GUI + paid API. |
| **[WRDS Event Study](https://wrds-www.wharton.upenn.edu/pages/grid-items/event-study/)** | ![Academic](https://img.shields.io/badge/Academic-Subscription-orange?style=flat-square) | Event study tool within WRDS. Uses CRSP, Compustat, NYSE TAQ. Institutional subscribers only. |
| **[Eventus (Cowan Research)](https://www.eventstudy.com/)** | ![Commercial](https://img.shields.io/badge/Commercial-License-red?style=flat-square) | Industry-standard commercial software by Arnold Cowan. Available via WRDS. |
| **[eventstudy.de](https://eventstudy.de/)** | ![Free](https://img.shields.io/badge/Free-Educational-success?style=flat-square) | Educational platform with step-by-step guides and Google Sheets templates. |

### APIs

| API | Badge | Description |
|:----|:-----:|:------------|
| **[ARC API (RapidAPI)](https://rapidapi.com/eventstudytools-default/api/abnormal-return-calculator1)** | ![API](https://img.shields.io/badge/RapidAPI-REST-0055DA?style=flat-square) | Abnormal Return Calculator API. Includes data retrieval. By EventStudyTools. |
| **[AVC API (RapidAPI)](https://rapidapi.com/eventstudytools-default/api/abnormal-volume-calculcator)** | ![API](https://img.shields.io/badge/RapidAPI-REST-0055DA?style=flat-square) | Abnormal Volume Calculator API. By EventStudyTools. |
| **[Volatility API (RapidAPI)](https://rapidapi.com/eventstudytools-default/api/abnormal-volatility-calculator)** | ![API](https://img.shields.io/badge/RapidAPI-REST-0055DA?style=flat-square) | Abnormal Volatility Calculator API. By EventStudyTools. |

---

## 🔬 Causal Inference & DiD Event Studies

<p align="center">
  <img src="https://img.shields.io/badge/Causal-Inference-FF5722?style=for-the-badge" alt="Causal Inference"/>
</p>

> Modern event study methodology has converged with the Difference-in-Differences (DiD) literature, addressing issues like staggered treatment adoption and heterogeneous treatment effects.

### Multi-Language Packages

| Package | Language | Badge | Description |
|:--------|:--------:|:-----:|:------------|
| **[HonestDiD](https://github.com/asheshrambachan/HonestDiD)** | R | ![Stars](https://img.shields.io/github/stars/asheshrambachan/HonestDiD?style=flat-square&color=yellow) | Robust inference & sensitivity analysis. Rambachan & Roth (2022). |
| **[stata-honestdid](https://github.com/mcaceresb/stata-honestdid)** | Stata | ![Stars](https://img.shields.io/github/stars/mcaceresb/stata-honestdid?style=flat-square&color=yellow) | Stata version of HonestDiD. |
| **[did_imputation](https://github.com/borusyak/did_imputation)** | Stata | ![Stars](https://img.shields.io/github/stars/borusyak/did_imputation?style=flat-square&color=yellow) | Imputation-based estimation. Borusyak, Jaravel & Spiess (2023). |
| **[didimputation](https://github.com/kylebutts/didimputation)** | R | ![Stars](https://img.shields.io/github/stars/kylebutts/didimputation?style=flat-square) | R version of imputation-based DiD. |
| **[did](https://github.com/bcallaway11/did)** | R | ![Stars](https://img.shields.io/github/stars/bcallaway11/did?style=flat-square) | Callaway & Sant'Anna (2021). Multiple periods with event-study type estimates. |
| **[did2s](https://github.com/kylebutts/did2s)** | R | ![Stars](https://img.shields.io/github/stars/kylebutts/did2s?style=flat-square) | `event_study()` function implementing 5+ modern estimators in unified syntax. |
| **[EventStudyInteract](https://github.com/lsun20/EventStudyInteract)** | Stata | ![Stars](https://img.shields.io/github/stars/lsun20/EventStudyInteract?style=flat-square) | Sun & Abraham (2020) interaction-weighted estimator. |
| **[did_multiplegt_dyn](https://github.com/Credible-Answers/did_multiplegt_dyn)** | Stata | ![Stars](https://img.shields.io/github/stars/Credible-Answers/did_multiplegt_dyn?style=flat-square) | Event-study DiD with multiple groups and periods. |
| **[lpdid](https://github.com/danielegirardi/lpdid)** | Stata | ![Stars](https://img.shields.io/github/stars/danielegirardi/lpdid?style=flat-square) | Local Projections DiD (LP-DiD) estimators. |
| **[fastdid](https://github.com/TsaiLintung/fastdid)** | R | ![Stars](https://img.shields.io/github/stars/TsaiLintung/fastdid?style=flat-square) | Fast and flexible DiD implementation. |
| **[staggered](https://github.com/jonathandroth/staggered)** | R | ![Stars](https://img.shields.io/github/stars/jonathandroth/staggered?style=flat-square) | Roth & Sant'Anna (2023) staggered DiD estimator. |
| **[CausalPy](https://github.com/pymc-labs/CausalPy)** | Python | ![Stars](https://img.shields.io/github/stars/pymc-labs/CausalPy?style=flat-square) | Bayesian causal inference including DiD. |
| **[causalverse](https://github.com/mikenguyen13/causalverse)** | R | ![Stars](https://img.shields.io/github/stars/mikenguyen13/causalverse?style=flat-square) | Comprehensive toolkit: DiD, event studies, synthetic control, IV. |

### Knowledge Hubs

| Resource | Badge | Description |
|:---------|:-----:|:------------|
| **[Asjad Naqvi's DiD Hub](https://asjadnaqvi.github.io/DiD/)** | ![Stars](https://img.shields.io/github/stars/asjadnaqvi/DiD?style=flat-square&color=yellow) | **The** most comprehensive tracker of ALL DiD/event study innovations. Continuously updated. |
| **[Pedro Sant'Anna's DiD Resources](https://psantanna.com/did-resources/)** | ![Resource](https://img.shields.io/badge/Resource-Hub-blue?style=flat-square) | Curated list by a leading researcher in the DiD field. |
| **[LOST Stats: Event Study](https://lost-stats.github.io/Model_Estimation/Research_Design/event_study.html)** | ![Resource](https://img.shields.io/badge/Library-LOST-blue?style=flat-square) | Implementations in R, Stata, Python, and Julia. |

---

## 📚 Foundational Papers

<p align="center">
  <img src="https://img.shields.io/badge/Academic-Papers-673AB7?style=for-the-badge" alt="Papers"/>
</p>

### Seminal Methodology

| Year | Paper | Badge | Contribution |
|:----:|:------|:-----:|:-------------|
| 1969 | **[Fama, Fisher, Jensen & Roll](https://www.bu.edu/econ/files/2011/01/FFJR.pdf)** — *The Adjustment of Stock Prices to New Information* | ![Seminal](https://img.shields.io/badge/Seminal-1969-gold?style=flat-square) | **The original event study.** Stock price behavior around stock splits. First direct test of market efficiency. |
| 1985 | **[Brown & Warner](https://doi.org/10.1016/0304-405X(85)90042-X)** — *Using Daily Stock Returns* | ![Foundation](https://img.shields.io/badge/Foundation-1985-silver?style=flat-square) | Established standard methodology with daily data. Power and specification of test statistics. |
| 1997 | **[MacKinlay](https://www.bu.edu/econ/files/2011/01/MacKinlay-1996-Event-Studies-in-Economics-and-Finance.pdf)** — *Event Studies in Economics and Finance* | ![Survey](https://img.shields.io/badge/Survey-1997-silver?style=flat-square) | **Definitive survey** of event study methodology. Statistical framework, market model, estimation. *JEL* 35(1), 13-39. |
| 2007 | **[Kothari & Warner](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=608601)** — *The Econometrics of Event Studies* | ![Handbook](https://img.shields.io/badge/Handbook-2007-silver?style=flat-square) | Comprehensive survey covering short-horizon and long-horizon studies, risk adjustment, biases. |
| 2023 | **[Miller](https://www.aeaweb.org/articles?id=10.1257/jep.37.2.203)** — *An Introductory Guide to Event Study Models* | ![Modern](https://img.shields.io/badge/Modern-2023-blue?style=flat-square) | Accessible overview in *Journal of Economic Perspectives* 37(2), 203-230. |

### Statistical Testing

| Year | Paper | Badge | Contribution |
|:----:|:------|:-----:|:-------------|
| 1976 | **Patell** — *Corporate Forecasts of Earnings Per Share* | ![Test](https://img.shields.io/badge/Test-Patell-E91E63?style=flat-square) | Introduced the standardized abnormal return test. |
| 1989 | **Corrado** — *A Nonparametric Test for Abnormal Security-Price Performance* | ![Test](https://img.shields.io/badge/Test-Corrado_Rank-9C27B0?style=flat-square) | Nonparametric rank test, more powerful than standard parametric tests. |
| 1991 | **[Boehmer, Musumeci & Poulsen](https://doi.org/10.1016/0304-405X(91)90032-F)** — *Event-Study Methodology Under Event-Induced Variance* | ![Test](https://img.shields.io/badge/Test-BMP-E91E63?style=flat-square) | Accounts for event-induced variance changes. |
| 2010 | **[Kolari & Pynnonen](https://academic.oup.com/rfs/article-abstract/23/11/3996/1605665)** — *Event Study Testing with Cross-sectional Correlation* | ![Test](https://img.shields.io/badge/Test-KP-E91E63?style=flat-square) | Adjusts for cross-correlation when event dates cluster. *RFS* 23(11). |
| 2011 | **Kolari & Pynnonen** — *Nonparametric Rank Tests for Event Studies* | ![Test](https://img.shields.io/badge/Test-GRANK-9C27B0?style=flat-square) | Generalized rank test with cross-correlation adjustment. |

### Long-Horizon Methods

| Year | Paper | Badge | Contribution |
|:----:|:------|:-----:|:-------------|
| 1997 | **Barber & Lyon** — *Detecting Long-run Abnormal Stock Returns* | ![Long](https://img.shields.io/badge/Long_Run-BHAR-purple?style=flat-square) | Recommends BHAR over CAR for long horizons. |
| 1999 | **[Lyon, Barber & Tsai](https://onlinelibrary.wiley.com/doi/abs/10.1111/0022-1082.00101)** — *Improved Methods for Tests of Long-Run Abnormal Stock Returns* | ![Long](https://img.shields.io/badge/Long_Run-Improved-purple?style=flat-square) | BHAR with reference portfolios + skewness-adjusted t-stat. Calendar-time portfolios. |

### Modern Causal Inference

| Year | Paper | Badge | Contribution |
|:----:|:------|:-----:|:-------------|
| 2021 | **Sun & Abraham** — *Estimating Dynamic Treatment Effects in Event Studies* | ![Modern](https://img.shields.io/badge/Modern-IW_Estimator-blue?style=flat-square) | Interaction-weighted estimator for heterogeneous treatment effects. |
| 2021 | **Freyaldenhoven et al.** — *Visualization, Identification, and Estimation* | ![Modern](https://img.shields.io/badge/Modern-Panel_ES-blue?style=flat-square) | Panel event study recommendations. IV estimation. |
| 2023 | **[Borusyak, Jaravel & Spiess](https://arxiv.org/abs/2108.12419)** — *Revisiting Event Study Designs* | ![Modern](https://img.shields.io/badge/Modern-Imputation-blue?style=flat-square) | Robust and efficient imputation-based estimation. |
| 2021 | **Callaway & Sant'Anna** — *DiD with Multiple Time Periods* | ![Modern](https://img.shields.io/badge/Modern-CS_DiD-blue?style=flat-square) | Group-time average treatment effects with aggregation to event-study. |
| 2022 | **Rambachan & Roth** — *A More Credible Approach to Parallel Trends* | ![Modern](https://img.shields.io/badge/Modern-HonestDiD-blue?style=flat-square) | Sensitivity analysis for violations of parallel trends. |

---

## 📖 Textbooks & Books

| Book | Author(s) | Badge | Description |
|:-----|:----------|:-----:|:------------|
| **[The Econometrics of Financial Markets](https://press.princeton.edu/books/hardcover/9780691043012/the-econometrics-of-financial-markets)** | Campbell, Lo & MacKinlay | ![Classic](https://img.shields.io/badge/Classic-Princeton-orange?style=flat-square) | **The** definitive chapter on event-study analysis. Princeton University Press, 1997. |
| **[Event Studies for Financial Research](https://link.springer.com/book/10.1057/9781137368799)** | Kliger & Gurevich | ![Guide](https://img.shields.io/badge/Guide-Palgrave-blue?style=flat-square) | Comprehensive hands-on guide with implementation framework. Palgrave Macmillan, 2014. |
| **[Tidy Finance with R](https://www.tidy-finance.org/r/)** | Scheuch, Voigt, Weiss & Frey | ![Open](https://img.shields.io/badge/Open_Access-Free-success?style=flat-square) | Covers CRSP, Compustat, factor models, beta estimation with reproducible R code. |
| **[Tidy Finance with Python](https://www.tidy-finance.org/python/)** | Scheuch, Voigt, Weiss & Frey | ![Open](https://img.shields.io/badge/Open_Access-Free-success?style=flat-square) | Python version of Tidy Finance. Full open-source code. |
| **[The Effect](https://theeffectbook.net/)** | Nick Huntington-Klein | ![Open](https://img.shields.io/badge/Open_Access-Free-success?style=flat-square) | [Chapter on Event Studies](https://theeffectbook.net/ch-EventStudies.html) for causal inference. |
| **[Causal Inference: The Mixtape](https://mixtape.scunning.com/)** | Scott Cunningham | ![Open](https://img.shields.io/badge/Open_Access-Free-success?style=flat-square) | DiD and event study design chapters. |
| **[Causal Inference for the Brave and True](https://matheusfacure.github.io/python-causality-handbook/)** | Matheus Facure | ![Open](https://img.shields.io/badge/Open_Access-Free-success?style=flat-square) | Python-based causal inference with DiD and event study chapters. |

---

## 🎓 Educational Resources & Tutorials

<p align="center">
  <img src="https://img.shields.io/badge/Educational-Resources-009688?style=for-the-badge" alt="Educational"/>
</p>

### University Guides

| Resource | Badge | Description |
|:---------|:-----:|:------------|
| **[Princeton: Event Study with Stata](https://libguides.princeton.edu/eventstudy)** | ![Princeton](https://img.shields.io/badge/Princeton-Guide-FF6F00?style=flat-square) | Step-by-step with two worked examples. WRDS data access. |
| **[MIT Event Study Page](https://web.mit.edu/doncram/www/eventstudy.html)** | ![MIT](https://img.shields.io/badge/MIT-Guide-A31F34?style=flat-square) | Classic MIT resource aggregating tools and references. |

### Online Courses & Workshops

| Resource | Badge | Description |
|:---------|:-----:|:------------|
| **[Mixtape Sessions: Causal Inference II](https://github.com/Mixtape-Sessions/Causal-Inference-2)** | ![Course](https://img.shields.io/badge/Course-Workshop-blue?style=flat-square) | Scott Cunningham's materials with DiD/event study exercises. |
| **[Empirical Finance PhD (Julia)](https://github.com/PaulSoderlind/EmpiricalFinancePhD)** | ![PhD](https://img.shields.io/badge/PhD-Course-blue?style=flat-square) | Paul Söderlind's PhD course in empirical asset pricing. Julia code. |
| **[BSE: Tidy Finance Summer Course](https://bse.eu/summer-school/data-science-finance/tidy-finance-reproducible-research-in-data-science)** | ![BSE](https://img.shields.io/badge/BSE-Summer_School-blue?style=flat-square) | Barcelona School of Economics summer course on reproducible finance. |

### Tutorials & Blogs

| Resource | Badge | Description |
|:---------|:-----:|:------------|
| **[EventStudyTools.com: Methodology Introduction](https://www.eventstudytools.com/introduction-event-study-methodology)** | ![Tutorial](https://img.shields.io/badge/Tutorial-Web-success?style=flat-square) | Comprehensive introduction to CAAR, methodological choices, and tests. |
| **[EventStudyTools.com: Significance Tests](https://www.eventstudytools.com/significance-tests)** | ![Reference](https://img.shields.io/badge/Reference-Tests-success?style=flat-square) | Detailed coverage of all parametric and non-parametric tests. |
| **[Empirical Accounting (Ch. 13)](https://iangow.github.io/far_book/event-studies.html)** | ![Textbook](https://img.shields.io/badge/Open_Book-R_Code-success?style=flat-square) | Ian Gow's open-access chapter on event studies with R code. |
| **[A Guide on Data Analysis: Event Studies](https://bookdown.org/mike/data_analysis/sec-event-studies.html)** | ![Guide](https://img.shields.io/badge/Bookdown-R-success?style=flat-square) | Covering short-run and long-run event studies with R code. |
| **[LOST Stats: Event Study](https://lost-stats.github.io/Model_Estimation/Research_Design/event_study.html)** | ![LOST](https://img.shields.io/badge/LOST-Multi_Lang-success?style=flat-square) | Implementation in R, Stata, Python, and Julia. |
| **[eventstudy.de](https://eventstudy.de/)** | ![Free](https://img.shields.io/badge/Free-Sheets-success?style=flat-square) | Steps in conducting event studies + Google Sheets template. |
| **[FinTech Professor: Stata Codes](https://fintechprofessor.com/completed-projects/stata-codes-for-event-study-methodology/)** | ![Stata](https://img.shields.io/badge/Ready_Made-Stata-success?style=flat-square) | Ready-made Stata code for event study methodology. |
| **[Event Study Wikipedia](https://en.wikipedia.org/wiki/Event_study)** | ![Wiki](https://img.shields.io/badge/Wikipedia-Overview-lightgrey?style=flat-square) | General overview for beginners. |

### Applied Repositories (Educational)

| Repository | Badge | Description |
|:-----------|:-----:|:------------|
| **[econometric-algorithms](https://github.com/TatevKaren/econometric-algorithms)** | ![Stars](https://img.shields.io/github/stars/TatevKaren/econometric-algorithms?style=flat-square) | OLS, event study (Trump tweets impact), time series in Python, R, Stata. |
| **[Empirical-Finance](https://github.com/bradleyboyuyang/Empirical-Finance)** | ![Stars](https://img.shields.io/github/stars/bradleyboyuyang/Empirical-Finance?style=flat-square) | Fama-French models, idiosyncratic volatility, event study in Jupyter. |
| **[Stata-Event_Study](https://github.com/arlionn/Stata-Event_Study)** | ![Stars](https://img.shields.io/github/stars/arlionn/Stata-Event_Study?style=flat-square) | Stata .ado and .do files for event studies. |

---

## 🗄️ Datasets & Data Sources

<p align="center">
  <img src="https://img.shields.io/badge/Data-Sources-795548?style=for-the-badge" alt="Data Sources"/>
</p>

### Academic / Institutional Databases

| Dataset | Provider | Badge | Description |
|:--------|:---------|:-----:|:------------|
| **[CRSP](https://www.crsp.org/)** | Center for Research in Security Prices | ![Gold](https://img.shields.io/badge/Gold_Standard-US_Returns-FFD700?style=flat-square) | Daily/monthly returns, market cap, industry codes for NYSE, NASDAQ, AMEX. The gold standard for US event studies. |
| **[Compustat](https://www.spglobal.com/marketintelligence/)** | S&P Global | ![Accounting](https://img.shields.io/badge/Data-Accounting-blue?style=flat-square) | Firm-level accounting data: book equity, profitability, investment, balance sheet. |
| **[CRSP/Compustat Merged](https://wrds-www.wharton.upenn.edu/)** | CRSP/S&P | ![Merged](https://img.shields.io/badge/Data-Merged-green?style=flat-square) | Links PERMNO with GVKEY for combined stock + accounting data. |
| **[WRDS](https://wrds-www.wharton.upenn.edu/)** | Wharton | ![Platform](https://img.shields.io/badge/Platform-Meta-orange?style=flat-square) | Meta-platform: CRSP, Compustat, TAQ, Capital IQ, Eventus, and more. |
| **[NYSE TAQ](https://wrds-www.wharton.upenn.edu/)** | NYSE via WRDS | ![HF](https://img.shields.io/badge/Data-High_Freq-red?style=flat-square) | Trades & Quotes for intraday event studies. |
| **[Capital IQ Key Developments](https://wrds-www.wharton.upenn.edu/)** | S&P via WRDS | ![Events](https://img.shields.io/badge/Data-Events-purple?style=flat-square) | Corporate event database (M&A, earnings, restructurings). |
| **[CSMAR](https://www.gtarsc.com/)** | GTA | ![China](https://img.shields.io/badge/Data-China-red?style=flat-square) | China Stock Market & Accounting Research Database. Chinese equivalent of CRSP/Compustat. |
| **[Thomson Reuters Datastream](https://www.lseg.com/en/data-analytics)** | LSEG/Refinitiv | ![Intl](https://img.shields.io/badge/Data-International-blue?style=flat-square) | International stock data for non-US event studies. |
| **[Bloomberg](https://www.bloomberg.com/professional/products/bloomberg-terminal/)** | Bloomberg LP | ![Pro](https://img.shields.io/badge/Data-Professional-black?style=flat-square) | Real-time and historical data for professional analysis. |

### Free / Open Data

| Dataset | Badge | Description |
|:--------|:-----:|:------------|
| **[Yahoo Finance](https://finance.yahoo.com/)** | ![Free](https://img.shields.io/badge/Free-API-success?style=flat-square) | Free stock prices. Accessible via `yfinance` (Python) or `quantmod` (R). Great for teaching & small-scale research. |
| **[Kenneth French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)** | ![Free](https://img.shields.io/badge/Free-Factors-success?style=flat-square) | **Essential.** Fama-French factor data (3F, 5F, momentum), industry portfolios, risk-free rate. |
| **[FRED (Federal Reserve)](https://fred.stlouisfed.org/)** | ![Free](https://img.shields.io/badge/Free-Macro-success?style=flat-square) | Macroeconomic data: interest rates, GDP, unemployment for macro event studies. |

---

## 💼 Applications

<p align="center">
  <img src="https://img.shields.io/badge/Event_Study-Applications-E91E63?style=for-the-badge" alt="Applications"/>
</p>

### Corporate Finance

| Application | Badge | Description | Key Reference |
|:------------|:-----:|:------------|:--------------|
| **Mergers & Acquisitions** | ![M&A](https://img.shields.io/badge/App-M%26A-FF5722?style=flat-square) | The most classic application. Measure acquirer/target abnormal returns around announcement. Target premiums typically positive. | [EST: M&A](https://www.eventstudytools.com/mergers-acquisitions) |
| **Earnings Announcements** | ![Earnings](https://img.shields.io/badge/App-Earnings-FF5722?style=flat-square) | Post-Earnings Announcement Drift (PEAD) — one of the most robust anomalies in finance. | [PEAD Study](https://github.com/shreyasxi/PEAD-Anomaly-in-US-Equities) |
| **IPOs** | ![IPO](https://img.shields.io/badge/App-IPO-FF5722?style=flat-square) | First-day returns (underpricing) and long-run post-IPO performance. | — |
| **Stock Splits** | ![Split](https://img.shields.io/badge/App-Stock_Split-FF5722?style=flat-square) | The original FFJR (1969) application. Still studied today. | [FFJR 1969](https://www.bu.edu/econ/files/2011/01/FFJR.pdf) |
| **Dividends** | ![Div](https://img.shields.io/badge/App-Dividends-FF5722?style=flat-square) | Impact of dividend declarations, changes, and omissions. | — |
| **Share Repurchases** | ![Buyback](https://img.shields.io/badge/App-Buybacks-FF5722?style=flat-square) | Market reaction to buyback announcements. | — |
| **Credit Rating Changes** | ![Rating](https://img.shields.io/badge/App-Ratings-FF5722?style=flat-square) | Upgrades and downgrades by Moody's, S&P, Fitch. | — |
| **Index Inclusion** | ![Index](https://img.shields.io/badge/App-Index-FF5722?style=flat-square) | S&P 500 reconstitution effects and index arbitrage. | — |

### Regulatory & Policy

| Application | Badge | Description |
|:------------|:-----:|:------------|
| **Regulatory Changes** | ![Reg](https://img.shields.io/badge/App-Regulation-1565C0?style=flat-square) | Impact of Dodd-Frank, SOX, Basel III, MiFID on affected firms. |
| **Political Events** | ![Political](https://img.shields.io/badge/App-Political-1565C0?style=flat-square) | Elections, policy announcements, government interventions, trade wars, sanctions. |
| **Central Bank Announcements** | ![CB](https://img.shields.io/badge/App-Central_Bank-1565C0?style=flat-square) | Fed rate decisions, quantitative easing, forward guidance. |
| **Tax Policy** | ![Tax](https://img.shields.io/badge/App-Tax_Policy-1565C0?style=flat-square) | Tax reform announcements and their market impact. |

### ESG & Climate

| Application | Badge | Description |
|:------------|:-----:|:------------|
| **ESG Events** | ![ESG](https://img.shields.io/badge/App-ESG-4CAF50?style=flat-square) | ESG rating changes, controversies, sustainability report releases. |
| **Natural Disasters** | ![Disaster](https://img.shields.io/badge/App-Disasters-4CAF50?style=flat-square) | Stock price impact on affected firms and industries. ESG disclosure changes post-disaster. |
| **Climate Policy** | ![Climate](https://img.shields.io/badge/App-Climate-4CAF50?style=flat-square) | Carbon tax announcements, Paris Agreement, EU Green Deal effects. |
| **Pandemic Events** | ![COVID](https://img.shields.io/badge/App-Pandemic-4CAF50?style=flat-square) | Market crashes, sectoral impacts, vaccine announcements, lockdowns. |

### Crypto & Digital Assets

| Application | Badge | Description | Repository |
|:------------|:-----:|:------------|:-----------|
| **Crypto Events** | ![Crypto](https://img.shields.io/badge/App-Crypto-F7931A?style=flat-square) | Exchange hacks, regulatory announcements, halving events, hard forks. | [CRATES](https://github.com/DocAMYMEI/CRATES) |
| **Blockchain Adoption** | ![Blockchain](https://img.shields.io/badge/App-Blockchain-F7931A?style=flat-square) | Firm-level blockchain adoption disclosure effects. | — |

### Other Applications

| Application | Badge | Description |
|:------------|:-----:|:------------|
| **Product Launches / Recalls** | ![Product](https://img.shields.io/badge/App-Products-607D8B?style=flat-square) | New product announcements, safety recalls, FDA approvals. |
| **Data Breaches** | ![Cyber](https://img.shields.io/badge/App-Cybersecurity-607D8B?style=flat-square) | Impact of security incidents on stock prices. |
| **Litigation** | ![Legal](https://img.shields.io/badge/App-Litigation-607D8B?style=flat-square) | Lawsuit filings, settlements, verdict announcements. |
| **Insider Trading** | ![Insider](https://img.shields.io/badge/App-Insider-607D8B?style=flat-square) | Detecting abnormal returns around insider or congressional trades. |
| **Macro Announcements** | ![Macro](https://img.shields.io/badge/App-Macro-607D8B?style=flat-square) | GDP, unemployment, trade deficit report impacts. |

### Applied Research Repositories

| Repository | Badge | Topic |
|:-----------|:-----:|:------|
| **[EventStudy_Covid19VN](https://github.com/tunglinhpham/EventStudy_Covid19VN)** | ![Stars](https://img.shields.io/github/stars/tunglinhpham/EventStudy_Covid19VN?style=flat-square) | COVID-19 impact on Vietnam stock market |
| **[crypto-event-study](https://github.com/studiofarzulla/crypto-event-study)** | ![Stars](https://img.shields.io/github/stars/studiofarzulla/crypto-event-study?style=flat-square) | Crypto market infrastructure vs regulatory shocks |
| **[earnings_news_jar](https://github.com/vgreg/earnings_news_jar)** | ![Stars](https://img.shields.io/github/stars/vgreg/earnings_news_jar?style=flat-square) | How earnings news transmits to stock prices |
| **[ecb-textual-analysis](https://github.com/da-b-est/ecb-textual-analysis)** | ![Stars](https://img.shields.io/github/stars/da-b-est/ecb-textual-analysis?style=flat-square) | ECB speeches NLP + CAPM abnormal returns |
| **[PEAD-Anomaly-in-US-Equities](https://github.com/shreyasxi/PEAD-Anomaly-in-US-Equities)** | ![Stars](https://img.shields.io/github/stars/shreyasxi/PEAD-Anomaly-in-US-Equities?style=flat-square) | Post-Earnings Announcement Drift 2000-2023 |
| **[Sentiment-Analysis-Event-Driven](https://github.com/WayneDW/Sentiment-Analysis-in-Event-Driven-Stock-Price-Movement-Prediction)** | ![Stars](https://img.shields.io/github/stars/WayneDW/Sentiment-Analysis-in-Event-Driven-Stock-Price-Movement-Prediction?style=flat-square) | NLP-based event-driven stock prediction |

---

## 🔗 Related Awesome Lists

| List | Badge | Description |
|:-----|:-----:|:------------|
| **[awesome-quant](https://github.com/wilsonfreitas/awesome-quant)** | ![Stars](https://img.shields.io/github/stars/wilsonfreitas/awesome-quant?style=flat-square&color=yellow) | **The** curated list of quantitative finance libraries, packages, and resources. |
| **[awesome-ai-in-finance](https://github.com/georgezouq/awesome-ai-in-finance)** | ![Stars](https://img.shields.io/github/stars/georgezouq/awesome-ai-in-finance?style=flat-square) | LLMs, deep learning strategies, and tools for financial markets. |
| **[Asjad Naqvi's DiD](https://github.com/asjadnaqvi/DiD)** | ![Stars](https://img.shields.io/github/stars/asjadnaqvi/DiD?style=flat-square&color=yellow) | Most comprehensive DiD/event study innovations tracker. |
| **[awesome-economics](https://github.com/antontarasenko/awesome-economics)** | ![Stars](https://img.shields.io/github/stars/antontarasenko/awesome-economics?style=flat-square) | Curated links for economists. NBER, research tools. |
| **[awesome-investing](https://github.com/mr-karan/awesome-investing)** | ![Stars](https://img.shields.io/github/stars/mr-karan/awesome-investing?style=flat-square) | Curated investment and finance resources. |
| **[awesome-sustainable-finance](https://github.com/open-risk/awesome-sustainable-finance)** | ![Stars](https://img.shields.io/github/stars/open-risk/awesome-sustainable-finance?style=flat-square) | Sustainable finance resources. |
| **[awesome-quant-ai](https://github.com/leoncuhk/awesome-quant-ai)** | ![Stars](https://img.shields.io/github/stars/leoncuhk/awesome-quant-ai?style=flat-square) | Quantitative investment with AI/ML. |

---

## 👥 Authors & Contributors

<table>
  <tr>
    <td align="center">
      <a href="https://www.spboucher.ai">
        <strong>Simon-Pierre Boucher</strong>
      </a>
      <br/>
      <a href="mailto:spbou4@protonmail.com">
        <img src="https://img.shields.io/badge/Email-spbou4%40protonmail.com-8B89CC?style=flat-square&logo=protonmail&logoColor=white" alt="Email"/>
      </a>
      <br/>
      <a href="https://www.spboucher.ai">
        <img src="https://img.shields.io/badge/Web-spboucher.ai-000000?style=flat-square&logo=safari&logoColor=white" alt="Website"/>
      </a>
      <br/>
      <sub>Creator & Maintainer</sub>
    </td>
    <td align="center">
      <strong>Claude (Anthropic)</strong>
      <br/>
      <a href="https://claude.ai">
        <img src="https://img.shields.io/badge/AI-Claude_Opus_4.6-D97757?style=flat-square" alt="Claude"/>
      </a>
      <br/>
      <sub>Research & Compilation</sub>
    </td>
  </tr>
</table>

---

## 🤝 Contributing

Contributions are welcome! If you know of a tool, package, paper, or resource that should be included:

1. Fork this repository
2. Add your resource in the appropriate section
3. Submit a Pull Request

Please ensure your PR follows the existing format with proper badges and descriptions.

---

## 📄 License

<p align="center">
  <a href="https://creativecommons.org/publicdomain/zero/1.0/">
    <img src="https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg?style=for-the-badge" alt="CC0"/>
  </a>
</p>

To the extent possible under law, **Simon-Pierre Boucher** has waived all copyright and related or neighboring rights to this work. This work is published from Canada.

---

<p align="center">
  <img src="https://img.shields.io/badge/Made_with-❤️-red?style=for-the-badge" alt="Made with love"/>
  <img src="https://img.shields.io/badge/Powered_by-Research-blue?style=for-the-badge" alt="Powered by Research"/>
</p>

<p align="center">
  <strong>If you find this list useful, please consider giving it a ⭐</strong>
</p>
