# Exploring Plasma Metabolite Changes After Severe Trauma

An exploratory analysis of public plasma metabolomics data from severely injured patients, looking at how metabolite profiles change over the first 72 hours after injury.

This is a small learning project. It does **not** predict coagulopathy (see [Limitations](#limitations)).

## Background

Severe trauma can cause trauma-induced coagulopathy, a failure of normal blood clotting that raises the risk of bleeding and death. Metabolites respond quickly to shock and tissue injury, so they may help detect it earlier. This project is a first look at the metabolomics data, as a step towards combining metabolites with clinical markers (such as INR) in a machine learning model.

## Data

- **Source:** metabolomics layer of the PAMPer trial (plasma from severely injured patients), obtained from Mendeley Data.
- **Samples:** 503 in total: 198 trauma at 0 h (admission), 144 at 24 h, 144 at 72 h, and 17 healthy controls.
- **Values:** relative metabolite levels from mass spectrometry, not absolute concentrations.
- **Not included in this repository.** Download the data from the original source, check its licence, and cite it.

## Workflow

1. Load the Excel file and transpose it so rows are samples and columns are metabolites.
2. Remove xenobiotics (drugs and food compounds) and metabolites that are mostly at their minimum value (likely undetected). About 599 metabolites remain.
3. Log-transform and fill remaining gaps with each metabolite's median.
4. Label samples (Healthy, 0 h, 24 h, 72 h) from the sample ID.
5. Standardise and run PCA.
6. For patients with both 0 h and 24 h samples, calculate the mean change in log level and plot the 10 largest changes.

## Results

![PCA](pca.png)

- Many admission (0 h) samples sit apart from the 24 h and 72 h samples, so the metabolite profile shifts in the first 24 hours.
- 24 h and 72 h samples look similar, and healthy controls lie closer to the later samples.
- The groups overlap a lot. PC1 and PC2 explain only about 29% of the variance.

![Top changes](top_changes.png)

- **Lower at 24 h:** pentose acid, glycocholate, glycerol 3-phosphate, heme, nicotinamide, isocitrate, 1-methylnicotinamide, maltotriose.
- **Higher at 24 h:** two pregnanediol sulfates (steroid metabolites).

## Possible interpretation (hypotheses only)

- Isocitrate, nicotinamide and 1-methylnicotinamide relate to energy and NAD metabolism, which shock can disturb.
- Heme may be high early because of red blood cell breakdown.
- Glycocholate is a bile acid and may reflect liver or gut stress.
- Steroid sulfates may reflect the stress hormone response.
- Maltotriose may come from fluids or nutrition rather than the body.

## Limitations

- Exploratory only. It shows a change over time, not coagulopathy.
- The sheet used has no INR or other clotting measure, so no coagulopathy label was possible.
- The top-10 changes are ranked by size only, with no statistical testing or multiple-testing correction.
- Transfusion, fluids, treatment and the trial's plasma arm may explain part of the change.
- No external validation.

## Next steps

- Link samples to clinical data (INR, platelets, lactate, TEG) and define coagulopathy.
- Add paired statistical tests with FDR correction.
- Build a cross-validated model (logistic regression, random forest) comparing clinical markers only, metabolites only, and both, with preprocessing fitted inside each training fold to avoid leakage.

## How to run

```bash
pip install pandas numpy matplotlib scikit-learn openpyxl
python trauma_pca.py
```

Place `Metabolomics_layer_of_PAMPer.xlsx` in the same folder. In Google Colab, upload the file first. Save the two plots as `pca.png` and `top_changes.png` for this README.

## Credits

Data: PAMPer trial metabolomics dataset (Mendeley Data). Please cite the original authors and dataset.
