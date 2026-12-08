# What drives used-car asking prices?

**Dealer report · Required Assignment 11.1 · CRISP-DM**

Start with **make and model, vehicle age, and mileage** when choosing comparable listings. Compare within a body type and local market before adjusting prices or changing which vehicles you buy. These findings describe asking prices in the course dataset. Use your own sales and margin records to test whether the same factors drive customer demand.

## Findings

- **Age and mileage provided the most pricing information.** Shuffling those two inputs together increased the selected model’s average pricing error by about **$9,043**. Shuffling make and model together increased it by about **$2,689**. Those figures measure predictive value in this model.
- **Lower-mileage vehicles were listed higher.** The median was **$30,990** for listings at 25,000 miles or less, **$16,950** at over 50,000 through 100,000 miles, and **$6,495** above 150,000 miles. Each band contains a different mix of vehicles. Use these figures to spot broad patterns, then compare similar vehicles.
- **Body type matters when choosing comparable listings.** Median asks were **$28,750 for pickups**, **$15,500 for SUVs**, and **$11,995 for sedans** in the training listings. These are market segments with different vehicle mixes. A higher asking price alone gives no evidence of faster sales or higher profit.
- **Condition needs an in-person appraisal.** Condition was missing in **40.8%** of the source listings. Its modest model importance may reflect limited reporting. Continue checking condition and title before making an offer.

## How close were the estimates?

The analysis retained **320,957** of **426,880** listings after applying price, model-year, and mileage limits and removing exact repeats. Models were compared using three-fold cross-validation, with known matching VINs kept together. The table reports results on **65,234 held-out listings**.

| Approach | Mean absolute error | RMSE | R² |
| --- | ---: | ---: | ---: |
| Use the same median price for every listing | $11,259 | $14,957 | −0.069 |
| Ridge regression | $4,887 | $7,424 | 0.737 |
| **Gradient boosting** | **$3,225** | **$5,231** | **0.869** |

The gradient-boosting model missed asking prices by **$3,225 on average**, about **71% less error** than the median-price benchmark. Its average error reached **$11,057** for listings above $50,000. Use a manual appraisal in that range and whenever close comparables are scarce.

In the comparison with ridge, gradient boosting reduced the average error by about **$1,661**. The 95% confidence interval was **$1,544 to $1,767**, based on resampling vehicle groups in the holdout set. It describes uncertainty for similar listings in this dataset.

The ridge model also helps explain the direction of some pricing differences. With other model inputs held fixed, it estimated that five additional model years of age corresponded to a **$6,624 lower asking price**, and 100,000 miles versus 50,000 miles to a **$955 lower asking price**. These fitted estimates describe how listings were priced in this dataset.

## Next steps for the dealership

1. **Build a comparable set before buying or repricing.** Start with the same make and model, then narrow by model year, mileage, title and condition, body style, and local market. Review listings with substantially different asking prices for missing equipment, condition, or trim details.
2. **Pilot a narrow inventory change.** Within one of your existing high-volume segments, test whether similarly priced vehicles with lower mileage also deliver better days-to-sale and gross margin after accounting for acquisition and reconditioning costs. Use those outcomes to decide whether to pay more for lower-mileage stock.
3. **Refresh benchmarks with current data.** Record the original ask, transaction price, days to sell, and gross margin. Compare those outcomes across similar vehicles before expanding the pilot. Keep specialty vehicles, vehicles outside the modeled ranges, and expensive stock in the manual appraisal process.

The source covers advertised vehicles. Transaction prices, customer preferences, and profitability need dealership records. The modeled scope was **$1,000–$100,000**, model years **1990–2022**, and up to **350,000 miles** when mileage was reported. Vehicles without usable VINs may be relisted across evaluation splits, and the dataset has no listing date for a time-based validation.

[View the executed notebook](used_car_pricing.ipynb) for the CRISP-DM analysis, charts, model settings, and holdout checks.

## Reproduce the analysis

1. Use Python 3.12 and install the dependencies with `python -m pip install -r requirements.txt`.
2. Download the [official starter archive](https://mo-pcco.s3.us-east-1.amazonaws.com/BH-PCMLAI-R2/module11/practical_application_II_starter.zip). Extract its `data/vehicles.csv` to the same path in this project. The notebook also accepts an alternate path through the `VEHICLES_CSV` environment variable.
3. Launch `jupyter lab` from this directory, open `used_car_pricing.ipynb`, and run all cells. Saved outputs can be read directly on GitHub.

Methodology follows the six phases in the [course CRISP-DM overview](https://mo-pcco.s3.us-east-1.amazonaws.com/BH-PCMLAI-R2/module11/readings_starter.zip). The notebook records the filters, split, feature transformations, cross-validation grid, and evaluation.
