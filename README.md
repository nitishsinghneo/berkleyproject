# What drives used-car asking prices?

Assignment 11.1 · CRISP-DM

Use the same make and model, then look for similar model years and mileage when pricing a used car. Body style and location help narrow the list of comparable vehicles. This analysis uses advertised prices, so the dealership should check the findings against its own sales and margin records before changing what it buys.

## Findings

- **Age and mileage were the strongest predictors.** Shuffling those two fields together increased the model’s average error by **$9,043**. Shuffling make and model increased it by **$2,689**. This shows how much the model relied on each group of fields.
- **Lower-mileage cars had higher asking prices.** In the training data, the median was **$30,990** at 25,000 miles or less, **$16,950** at over 50,000 through 100,000 miles, and **$6,495** above 150,000 miles. These groups contain different makes, models, and model years. Compare similar vehicles when deciding what to offer for one car.
- **Body style helps narrow the search.** The median listing was **$28,750** for a pickup, **$15,500** for an SUV, and **$11,995** for a sedan. The price gap between body styles gives no indication of which vehicles will sell faster.
- **Keep the condition and title checks.** Sellers left condition blank in **40.8%** of listings, which limits what the model can tell us about condition. Inspect the car and verify its title before making an offer.

## How close were the estimates?

After filtering for asking prices of $1,000–$100,000, model years 1990–2022, and reported mileage up to 350,000, and removing exact repeats, **320,957 of 426,880** listings remained. Known matching VINs stayed together throughout the three-fold cross-validation and the holdout split. The table shows how the models performed on **65,234 held-out listings**.

| Model | Mean absolute error | RMSE | R² |
| --- | ---: | ---: | ---: |
| Training-set median | $11,259 | $14,957 | −0.069 |
| Ridge regression | $4,887 | $7,424 | 0.737 |
| Gradient boosting | **$3,225** | **$5,231** | **0.869** |

Gradient boosting missed asking prices by **$3,225 on average**, about **71% less** than the median-price baseline. It reduced the average miss by **$1,661** versus ridge, with a 95% interval of **$1,544 to $1,767** from resampling holdout vehicle groups. For listings above $50,000, average error rose to **$11,057**.

Ridge is easier to interpret. Holding other inputs fixed, it estimated **$6,624 less** for a vehicle five model years older and **$955 less** at 100,000 miles than at 50,000 miles. These are estimates for the listed vehicles. The dataset has no listing timestamp or transaction price, and a vehicle with no usable VIN could appear in more than one split.

## Next steps for the dealership

1. **Price from local comparables.** Start with the same make and model, then narrow by year, mileage, and body style. Check trim, condition, and title when a listing is far outside the comparable range.
2. **Appraise expensive or unusual cars individually.** Use an in-person appraisal when the asking price is above $50,000, close comparables are scarce, or the vehicle falls outside the analysis ranges.
3. **Test a buying change in one segment.** Compare similar vehicles at different mileages. Track the selling price, days to sell, and gross margin after acquisition and reconditioning costs. Use those results to decide whether lower-mileage stock is worth paying more for.

[Open the executed notebook](used_car_pricing.ipynb) for the data checks, plots, model settings, and six CRISP-DM phases.

## Run the notebook

1. In a Python 3.12 environment, run `python -m pip install -r requirements.txt`.
2. Download the [course starter archive](https://mo-pcco.s3.us-east-1.amazonaws.com/BH-PCMLAI-R2/module11/practical_application_II_starter.zip) and place its `data/vehicles.csv` under this repository’s `data/` directory. To use a different location, set `VEHICLES_CSV` to the CSV path before starting Jupyter.
3. From the repository root, run `jupyter lab`, open `used_car_pricing.ipynb`, and choose **Kernel → Restart Kernel and Run All Cells**.

[Course CRISP-DM overview](https://mo-pcco.s3.us-east-1.amazonaws.com/BH-PCMLAI-R2/module11/readings_starter.zip)
