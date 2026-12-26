# ClimAlert: dengue and rain in Bangladesh

The calculation behind the ClimAlert study in [my portfolio](https://rshriddo16-cmd.github.io/portfolio/#work-climalert).

**[Open the notebook](dengue_and_rain.ipynb)**

![Correlation between monthly dengue cases and rain: 0.28 in the same month, 0.54 one month before, 0.66 two months before, 0.59 three months before and 0.36 four months before](lag_test.png)

- Dengue lines up best with rain from **two months earlier** (r = 0.66, 72 months, 2018-2023).
- Two months is also the strongest delay in 33 newer months (r = 0.89, January 2024 to September 2026).
- With the normal seasons removed, the link disappears. Rain helps show when the season comes, not how large it will be.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook dengue_and_rain.ipynb
```

## Data

Both files in `data/` are unchanged copies from [Zenodo record 25581820](https://zenodo.org/records/25581820) by Md. Zahidur Rahman and Nur Mohammed, shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

- `dengue_monthly_dghs.csv`: monthly dengue hospital cases from the health directorate (DGHS)
- `rain_era5_monthly.csv`: monthly rain in the 8 divisional cities (ERA5)
