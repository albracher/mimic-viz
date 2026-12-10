# ICU Data Visualization with MIMIC-III

This was one of the first assignments I did for AI 380H - Fall 2026. As it was my first time using MIMIC-III, I went with five vizzes and utilized Python + Seaborn to do so.

The rules were no bar charts or boxplots, and each viz had to use different tables and variables than the lecture tutorial. So I tried to pick parts of the database the lectures didn't touch.

## Visualizations

1. **Fluid balance over an ICU stay.** Cumulative inputs minus outputs from ICU admission, with survivors vs. non-survivors shown as median lines and IQR bands. MIMIC-III splits inputs across two tables (CareVue and MetaVision), so I had to combine them. (`INPUTEVENTS_MV`, `INPUTEVENTS_CV`, `OUTPUTEVENTS`, `ADMISSIONS`)
2. **ICU call-out wait times.** ECDF step curves showing how long patients waited after being cleared to leave the ICU, one line per unit. (`CALLOUT`)
3. **Abnormal labs by outcome.** A dumbbell plot comparing how often each lab came back abnormal for patients who died vs. survived. (`LABEVENTS`, `D_LABITEMS`, `ADMISSIONS`)
4. **Antibiogram.** A heatmap of resistance rates by organism and antibiotic. I printed the number of isolates in each cell and blanked out cells with fewer than 3, so tiny samples wouldn't look meaningful. (`MICROBIOLOGYEVENTS`)
5. **Diagnosis co-occurrence network.** I rolled ICD-9 codes up to chapters and used lift to see which chapters show up together more than chance. I only drew pairs with lift ≥ 1.15 and at least 8 shared admissions. (`DIAGNOSES_ICD`)

Within my notebook, I went through the same general process for each: check the tables, prepare the data, then plot out the vizzes.

## Data

I used the [MIMIC-III Clinical Database Demo](https://physionet.org/content/mimiciii-demo/) (100 patients), which is open access on PhysioNet. 
The data isn't in the repo: in order to get it, people need to make an account on PhysioNet and place the files in a `mimic_iii_data/` folder next to the notebook.

## How to run?

```bashf
pip install pandas numpy matplotlib seaborn networkx jupyterlab
```

Then open the notebook in JupyterLab and run it top to bottom.

## Files

* `DataVisualization.ipynb`: all five vizzes
* `slides.pdf`: the presentation

## Notes

With only 100 patients, these are more about showing what the data looks like than making real claims. Some groups (like non-survivors) get pretty small.
