# ChatGPT Adoption Analysis (July 2024 – March 2026)

A data analysis project exploring how real consumers use ChatGPT, based on the
[OpenAI Signals](https://openai.com/signals/) public dataset — 300,000 sampled
messages per month, protected by differential privacy, released under CC-BY 4.0.

This notebook walks through 8 structured analysis steps covering topic
distribution, demographics, geographic adoption, time trends, and growth
patterns — plus three custom angles that go beyond OpenAI's own published
analysis:

- The "back-to-school" seasonality effect in student usage
- How Free, Plus, and Pro users differ in their work-related use
- The "agentic shift" — users delegating tasks rather than asking questions

---

## Repository Structure

```
chatgpt-adoption-analysis/
├── AI_adoption_analysis.ipynb   # Main analysis notebook (8 steps)
├── data/                        # OpenAI Signals CSV files (CC-BY 4.0)
│   ├── share_of_messages_by_topic_month.csv
│   ├── share_of_messages_by_work_related_month.csv
│   ├── share_of_messages_by_age_group_month.csv
│   ├── share_of_messages_by_country_quarter_rank.csv
│   ├── share_of_messages_by_work_schoolwork_month.csv
│   ├── share_of_messages_by_work_related_plan_type_month.csv
│   ├── share_of_messages_by_work_related_ask_do_express_month.csv
│   └── README.pdf
├── requirements.txt
└── README.md
```

---

## Analysis Roadmap

1. **Data Loading & First Look** — load 4 core CSV files and preview each
2. **Data Quality Checks** — missing values, duplicates, data types
3. **Univariate Analysis (Snapshot)** — what one month of data looks like, sliced by topic / work / age
4. **Geographic Analysis** — top countries by per-capita ChatGPT usage
5. **Time Trend Analysis** — how usage has changed from July 2024 to March 2026
6. **Growth & Decline Analysis** — which topics and age groups grew the most
7. **Key Shifts in AI Adoption** — headline numbers from the core analysis
8. **Unique Insights** (beyond OpenAI's own analysis)
    - 8A: Back-to-school effect (seasonality)
    - 8B: Free vs Pro users (monetization)
    - 8C: The agentic shift (asking → doing)

**Key Findings** — a written summary of all insights uncovered, in clear points.

---

## Quick Start

### Requirements

- Python 3.9+
- Install dependencies:
  ```bash
  pip install -r requirements.txt
  ```

### Run

Open the notebook in Jupyter or VS Code:

```bash
jupyter notebook AI_adoption_analysis.ipynb
```

All 11 charts and tabular outputs are already embedded in the notebook —
you can view them directly on GitHub without running anything.

---

## Tech Stack

- **Python 3.9** — language runtime
- **pandas** — data manipulation
- **matplotlib** + **seaborn** — visualization
- **Jupyter Notebook** — interactive analysis

---

## Headline Findings

1. ChatGPT is mainly a personal assistant, not a corporate productivity tool (~70% non-work).
2. Young adults (18–24) dominate, but older age groups are growing fastest.
3. Adoption is led by small, digitally advanced nations (Israel, Singapore, UAE).
4. User intent is shifting from creative writing to practical and technical tasks.
5. ChatGPT is slowly becoming a more serious work tool.
6. A strong "Back-to-School" effect proves ChatGPT is a major academic tool.
7. Paying users use ChatGPT for work; free users use it for life.
8. The "agentic shift" is happening — users delegating more, asking less.

See the notebook's **Key Findings** section for full descriptions and context.

---

## Data Source & Citation

OpenAI Signals dataset (v1.1), released under [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).

> Chatterji, Cunningham, Deming, Hitzig, Ong, Shan, and Wadman.
> *"How People Use ChatGPT."* NBER Working Paper 34255 (2025).

Dataset homepage: [openai.com/signals](https://openai.com/signals/)

---

## License

Code: MIT.
Data: CC-BY 4.0 (see `data/README.pdf` for OpenAI's terms).
