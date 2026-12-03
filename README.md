# Who Is Responsible for Global CO₂ Emissions?

**A data visualization project using Python (pandas, matplotlib) and 275 years of emissions data**

Who emits the most CO₂? The answer depends on how you measure it. This project looks at emissions three ways: total per year, per person, and cumulative since 1750. It shows how the "biggest polluter" changes with each measure. It also tests whether wealthy countries have really grown their economies while cutting emissions.

*Final project for DATA 3453 – Data Visualization, Mount Royal University (Fall 2026).*

![Slope chart: country rankings change across annual, per-person and cumulative CO₂](figures/fig3_rank_slope.png)

## Key findings

- **No single "biggest emitter."** China emits the most today (**32%** of the world's fossil CO₂ in 2024). The United States has emitted the most in history (**24%** of all CO₂ since 1750). India ranks #3 by yearly total but **last of 14** per person.
- **Growth and emissions can be separated.** **20 of 24** wealthy countries grew their economies between 2005 and 2022 while cutting CO₂. The UK cut emissions by 45% while its GDP grew 21%.
- **But not fast enough.** Those cuts run at only 1–3.5% a year. Part of them is "outsourced" through imported goods. All countries combined still **increased** emissions by **27%** over the same period.

![Scatter plot: change in GDP vs change in CO₂, 2005–2022](figures/fig8_decoupling_scatter.png)

## What's inside

| Figure | Question it answers | Chart type |
|---|---|---|
| 1 | How have global emissions changed since 1850? | Line with uncertainty band |
| 2 | Who emits the most today? | Highlighted line chart |
| 3 | Does the ranking change with the measure? | Slope chart of ranks |
| 4 | Do countries' share of CO₂ match their share of people? | Dot plot |
| 5 | Do richer countries emit more per person? | Bubble chart (log–log, 4 variables) |
| 6 | What fuels are being burned? | Small multiples |
| 7 | Have wealthy countries decoupled GDP from CO₂? | Indexed small multiples |
| 8 | How does decoupling compare across 121 countries? | Annotated scatter |
| 9 | How much do imports change the picture? | Diverging bar chart |

## Design approach

The charts are made for general readers who follow climate news but aren't data specialists.

- **Message titles:** each title states the finding, and a grey subtitle says exactly what is measured.
- **Highlight and grey:** only the countries that carry the story get colour; everything else is light-grey context.
- **Consistent colour:** the US is always blue, China orange and India aqua, across every figure. The palette was checked for colour-blind readers.
- **Direct labels** instead of legends, and units written out in plain words.

### Redesigns: first draft → final

I redesigned three charts from matplotlib defaults. The notebook keeps both versions side by side.

| Before | After |
|---|---|
| ![Before: default spaghetti line chart](figures/before_fig2_spaghetti.png) | ![After: highlighted line chart](figures/fig2_who_emits_now.png) |
| ![Before: grouped bars of raw values](figures/before_fig3_grouped_bars.png) | ![After: slope chart of ranks](figures/fig3_rank_slope.png) |
| ![Before: pie chart](figures/before_fig4_pie.png) | ![After: dot plot of shares](figures/fig4_shares_dotplot.png) |

## Data handling

- **Source:** [Our World in Data CO₂ dataset](https://github.com/owid/co2-data) (CC BY 4.0). It has 50,411 rows and 79 variables, covering 1750–2024.
- **No double counting:** the file mixes 218 countries with aggregates (World, continents, income groups, EU-27). I separated them so countries and regions are never added together.
- **Limitations shown in the charts themselves:**
  - ±5% uncertainty on global emissions.
  - Missing GDP and consumption data, with the number of countries included stated on each chart.
  - The difference between where goods are made and where they're used (Fig. 7 and 9).

## Run it yourself

```bash
pip install -r requirements.txt
jupyter notebook co2_responsibility_analysis.ipynb
```

Choose **Kernel → Restart Kernel and Run All Cells**. Every figure is saved to `figures/`. The data is stored compressed (`data/owid-co2-data.csv.gz`), and pandas reads it directly.

## Files

```
├── co2_responsibility_analysis.ipynb   notebook that builds every figure
├── data/owid-co2-data.csv.gz           OWID dataset (compressed)
├── figures/                            all final and "before" charts (PNG)
└── report/
    ├── final-report.pdf                written report
    └── presentation.pdf                presentation slides
```

---
Data: Ritchie, H., Rosado, P., & Roser, M. *CO₂ and Greenhouse Gas Emissions*. Our World in Data (CC BY 4.0).
