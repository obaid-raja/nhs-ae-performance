# NHS A&E Four-Hour Target Tracker

**NHS England has told every hospital trust to see at least 82% of A&E patients within four hours by March 2027. This project checks all 120 trusts with a major A&E against that target, using official data to October 2026, and finds what holds the others back.**

[![Live app](https://img.shields.io/badge/Live_app-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://nhs-ae-performance.streamlit.app/)
[![tests](https://github.com/obaid-raja/nhs-ae-performance/actions/workflows/tests.yml/badge.svg)](https://github.com/obaid-raja/nhs-ae-performance/actions/workflows/tests.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Data](https://img.shields.io/badge/Data-NHS_England-005EB8)
![Updated](https://img.shields.io/badge/Data_to-October_2026-555)

[![The app: look up any NHS trust against the four-hour target](docs/app.png)](https://nhs-ae-performance.streamlit.app/)

<sub>Look up any trust in the [live app](https://nhs-ae-performance.streamlit.app/). The free host sleeps when idle; if you see a "wake up" button, it takes about 30 seconds.</sub>

## At a glance

| 74.0% | 14 of 120 | 83 | 0.000 |
|:---:|:---:|:---:|:---:|
| of patients in England seen within four hours in October 2026 | trusts already at 82% in March 2026 | trusts that must improve faster than last year to reach 82% | maximum difference between my England totals and NHS England's, over 31 months |

## The question

The four-hour standard is the headline measure of A&E performance, and NHS analysts report against it every month. England missed the interim target of 78% in March 2026 (77.1%). The next step is harder: 82% at every trust by March 2027. I wanted to know which trusts can realistically get there, and whether the headline league table is measuring what it seems to.

## Key findings

**1. England has slipped back since the March target.** Performance was 74.0% in October 2026, slightly below October 2025 (74.2%), while attendances rose 4.2%. England last met the original 95% standard in July 2015.

![Four-hour performance in England since 2010](outputs/figures/1_long_run.png)

**2. 82% is out of reach for most trusts at their current pace.** Only 14 trusts were already there. Another 23 would reach it by repeating last year's improvement. **The other 83 need to improve faster than they did last year:** the typical trust in this group needs +9.8 points in a year, and managed +0.4 last year. 37 trusts got worse between March 2025 and March 2026.

![March 2026 performance of 120 trusts, coloured by whether last year's pace reaches 82%](outputs/figures/2_trust_gaps.png)

**3. Long waits for a bed are rising.** 57,840 admitted patients waited 12+ hours from the decision to admit in October 2026, up 6.5% on a year earlier. In the quarter of trusts with the most of these "trolley waits", the median major-A&E score was 58.4%, against 64.3% in the quarter with the fewest.

![Trolley waits against major-A&E performance](outputs/figures/3_trolley_waits.png)

**4. The headline league table partly measures case mix.** The headline figure includes minor injury units and urgent treatment centres, where almost everyone is seen within four hours. Each 10 points of minor-unit share adds about **4.3 points** to a trust's headline score (correlation 0.92). Ranking trusts on major A&E only moves them a median of 20 places, and 43 trusts move 30 places or more.

![Minor-unit share against headline score](outputs/figures/4_case_mix.png)

## I tested a forecast, and it lost to a naive guess

My first plan was to project each trust's March 2027 result from its recent trend. Before using it, I backtested it: standing in October 2025, how well would it have predicted March 2026?

| Predicting March 2026 from data to October 2025 | Mean error |
|---|---:|
| Trend projection | 4.4 points |
| Naive: "same as last March" | **4.0 points** |

The trend method did worse than the naive guess. Autumn trends barely predict the March result (correlation 0.24), because trusts make a big push just before a March target. So instead of a forecast I couldn't defend, each trust's status compares **the improvement it still needs with the improvement it actually achieved last year**. That needs no forecast at all.

## What this means

- **Judge major-A&E performance separately from the headline figure.** Otherwise trusts with large urgent treatment centres look better than their emergency departments are.
- **The four-hour problem is partly a bed problem.** Trusts with more 12-hour waits for a bed perform worse even in major A&E, so faster discharge and bed capacity matter as much as what happens inside A&E.
- **For most trusts, 82% needs a step change.** At last year's pace, 83 of 120 trusts will miss it.

## How I built it

```mermaid
flowchart LR
    A[NHS England<br/>monthly provider CSVs<br/>Apr 2024 to Oct 2026] --> B[Clean:<br/>revised months only,<br/>standard names and regions]
    B --> C{Rebuild England<br/>and match NHS England's<br/>published series}
    C --> D[Measures per trust:<br/>four-hour, major A&E,<br/>12-hour waits, case mix]
    D --> E[Target status<br/>and backtest]
    E --> F[Charts, tables<br/>and Streamlit app]
```

- **Data.** Every monthly provider file for 2024-25 to 2026-27, plus the national series back to 2010. The England total row is missing in some months, so I drop it and rebuild England from the providers.
- **Validation.** My England totals match NHS England's published series in all 31 months, with a maximum difference of 0.000 points. The pipeline stops with an error if this ever fails.
- **Measures.** Rates are always recomputed from pooled counts, never averaged as percentages.
- **Status.** *Already at 82%*; *Reachable at last year's pace* (March 2026 plus last year's improvement reaches 82%); otherwise *Needs faster improvement*.

**Tools:** Python, pandas, Matplotlib, Plotly, Streamlit, pytest, GitHub Actions

<details>
<summary><b>Assumptions and limitations</b></summary>

- The headline measure is the one used for the targets. Major-A&E figures are shown alongside it, not instead of it.
- 12-hour waits are measured from the decision to admit, which trusts can record differently. NHS England's ECDS data measures 12 hours from arrival and gives higher numbers.
- Correlations across trusts describe patterns, not causes. Bed shortages, staffing and local population all overlap.
- Trusts that merged or changed codes are tracked by their current code; months before a merger may be missing.
- Trusts included: the 120 NHS trusts with more than 1,000 major A&E attendances in October 2026.

</details>

<details>
<summary><b>Run it yourself</b></summary>

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
streamlit run app.py              # the app, from the processed data in data/processed/
python run_analysis.py --download # fetch the latest months from NHS England and rebuild everything
pip install pytest && pytest      # 6 tests, including the check against the published England figures
```

The pipeline is built to be re-run each month when NHS England publishes new figures (usually the second Thursday).

```
nhs/              data.py (download, tidy, validate) · analysis.py (targets, backtest, drivers) · figures.py
app.py            Streamlit app
run_analysis.py
data/processed/   provider_months.csv · england_months.csv · england_since_2010.csv
outputs/          figures/ and tables/ (trust status, regions, drivers, headline numbers)
tests/
```

</details>

## Why I built this

The NHS is one of the UK's biggest employers of analysts, and performance against targets is the question they answer every month. I worked the way an NHS performance analyst would: start from the official target, reconcile my numbers to the published figures, test a method before trusting it, and point out where the headline measure can mislead.

---

Data: NHS England, [A&E Attendances and Emergency Admissions](https://www.england.nhs.uk/statistics/statistical-work-areas/ae-waiting-times-and-activity/), Open Government Licence v3.0. Targets: NHS England [2025/26 operating plan position](https://www.england.nhs.uk/long-read/2025-26-operating-plan-position/) and Medium term planning framework (October 2025).
Built by **Obaid Ullah Masood Raja** · [LinkedIn](https://www.linkedin.com/in/raja-obaid) · [More projects](https://github.com/obaid-raja)
