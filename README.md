# Daily Stress and Objective Sleep Quality in the MMASH Dataset

Individual course project (Digital Health and Human Behavior, Aalto University). The analysis examines whether perceived daily stress is associated with actigraphy-measured sleep in healthy young men, using the MMASH dataset.

## Key findings

n = 21 participants (one of the 22 had no sleep data and was excluded):

- No significant association between daily stress (Daily Stress Inventory) and any of four actigraphy sleep outcomes: total sleep time, time awake after sleep onset, number of awakenings and sleep fragmentation index. Spearman correlations with Holm correction, all Holm-adjusted p-values 0.65 or higher.
- The strongest (non-significant) association was between stress and sleep fragmentation (ρ = 0.32, 95% bootstrap CI −0.13 to 0.66; permutation test p = 0.162).
- Adjusting for trait anxiety, mood, caffeine or alcohol changed the correlations by at most 0.06. In multiple regression, all confidence intervals included zero and leave-one-out R² was negative, so the models did not predict better than the sample mean.
- Exploratory: self-reported sleep quality (PSQI) did not agree with actigraphy, and heart rate variability during sleep (n = 19) was not significantly related to stress.
- With one night per participant and 21 people, the study can only detect strong effects. A null result here does not show that stress has no effect on sleep.

## Data cleaning

- Fixed impossible values (a trait-anxiety score and an age of 0).
- Diary activity codes were shifted by one compared with the documentation. Code 0 was checked against the sleep times from the wrist device (it matches sleep), and all codes were read as the documented code minus one.
- Corrected wake-up dates for participants who went to bed before midnight, and combined one participant's two sleep periods into one night.

## Contents
- `DHHB_report.pdf` – the project report
- `AnalysisMMASH.ipynb` – all code related to the analysis
- `requirements.txt` – Python packages needed
- `README.md` – this file

## Data
The data are not included in this repository. Download MMASH v1.0.0 from PhysioNet:
https://physionet.org/content/mmash/1.0.0/

1. Download the ZIP file from the page above and extract it.
2. Inside it is `MMASH.zip`. Unzip it into a folder called `data` next to the notebook,
   so that the participant folders are at `data/DataPaper/user_1 … user_22`.

## Setup
Python 3.10. Install the packages with:

    pip install -r requirements.txt

## How to run
Open `AnalysisMMASH.ipynb` in Jupyter and run all cells
(Kernel → Restart Kernel and Run All Cells).

The notebook saves the figures used in the report into the same folder:
`fig1_dsi_sleep.png`, `fig2_hr_highest_lowest_dsi.png`,
`fig3_exploratory_psqi_hrv.png` and `fig4_permutation.png`.

## AI use
See the AI disclosure statement at the end of the report.
