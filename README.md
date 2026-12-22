# Banking Customer Behaviour & Marketing Analytics

Exploratory data analysis (EDA), customer segmentation, campaign funnel evaluation, and statistical hypothesis testing on the **UCI Bank Marketing Dataset** (`bank-full.csv`).

## Business Problem

Retail banks promote **term deposits** through outbound phone campaigns, which often suffer from low overall conversion (~11–12%), high call-center effort, and customer fatigue from repeated dialing. Using **45,211** client outreach records, this notebook investigates:

- **Who** is more likely to subscribe based on demographics, occupation, loan holdings, and account balance.
- **How and when** campaigns perform differently across channels, months, repeat-call frequency, and prior campaign history.
- **Which differences matter in practice**, using effect sizes alongside $p$-values and excluding post-call variables (`duration`) to avoid target leakage.

---

## Dataset Source

- **Source:** Official UCI Machine Learning Repository — [Bank Marketing Dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing) (Moro, Laureano, & Cortez, 2011).
- **File loaded:** `bank-full.csv` (`;` delimiter), extracted programmatically in memory from `bank+marketing.zip` → `bank.zip` (no local CSV/ZIP files committed).
- **Dimensions:** **45,211 rows × 17 columns** (plus 7 derived analytical columns during preparation).

---

## Key Findings (Verified Notebook Outputs)

- **Overall Baseline Conversion:** **11.70%** (`5,289 / 45,211` subscribed; `39,922` did not).
- **Hidden Missingness & Sentinels:** Zero standard `NaN` values, but literal `"unknown"` strings appear in `poutcome` (**81.75%**, `36,959`), `contact` (**28.80%**, `13,020`), `education` (**4.11%**, `1,857`), and `job` (**0.64%**, `288`). Additionally, `pdays == -1` marks **81.74%** (`36,954`) never-previously-contacted clients, separated cleanly from the `8,257` prior-contact records (median **194 days**, IQR **194 days**).
- **Strongest Pre-Call Predictor (`poutcome`):** Clients with `poutcome == "success"` converted at **64.73%** (`978 / 1,511`) vs. **9.16%** (`3,386 / 36,959`) for `"unknown"` ($\chi^2 = 4,391.51$, $p < 10^{-300}$, **Cramér's $V = 0.3117$**, medium-to-large effect).
- **Liquidity & Mortgage Status:** Clients without a housing loan converted at **16.70%** (`3,354 / 20,081`) vs. **7.70%** (`1,935 / 25,130`) with a housing loan (Cramér's $V = 0.1391$). Subscribers held a higher median yearly balance (**EUR 733**, IQR `1,949`) than non-subscribers (**EUR 417**, IQR `1,287`; Mann-Whitney $U = 124,589,983.5$, $p = 6.59 \times 10^{-101}$, $r_{rb} = +0.1801$).
- **Repeat-Call Diminishing Returns:** Conversion dropped from **14.60%** (`2,561 / 17,544`) on call #1 to **7.88%** (`139 / 1,764`) on call #5 and **5.81%** (`253 / 4,355`) at **6+ calls** (Mann-Whitney $r_{rb} = -0.1447$).
- **Monthly Volume vs. Rate Caveat:** May absorbed **30.45%** of calls (`13,766`) at **6.72%** (`925 / 13,766`) conversion, whereas March reached **51.99%** (`248 / 477`) on far fewer calls. Because volume, seasonality, and customer selection differ across months, March's higher rate does not imply shifting May calls to March would yield the same conversion.
- **Target Leakage Isolation:** Call `duration` (median **426s** for subscribers vs. **164s** for non-subscribers) is excluded from all pre-call targeting and isolated in a post-contact diagnostic subsection.

---

## Project Files

- `banking_customer_behaviour_analysis.ipynb` — Standalone 13-section EDA and statistical analysis notebook (16 charts).
- `requirements.txt` — Python libraries imported in the notebook.
- `README.md` — Project summary and run instructions.

---

## How to Run Locally

1. **Install dependencies** (Python 3.10+ recommended):
   ```bash
   pip install -r requirements.txt
   ```
2. **Launch or execute the notebook** (requires internet access to download `bank-full.csv` from UCI in memory):
   ```bash
   jupyter notebook banking_customer_behaviour_analysis.ipynb
   ```
   Or execute headlessly:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace banking_customer_behaviour_analysis.ipynb
   ```
