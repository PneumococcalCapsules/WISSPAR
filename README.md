# wisspar

WISSPAR: R project scaffolded for PneumococcalCapsules/WISSPAR.

## Structure
- R/: R scripts and functions

## Setup
Run the following from the project root to initialize and push (requires GitHub auth):

```powershell
git init
git branch -M main
git remote add origin https://github.com/PneumococcalCapsules/WISSPAR.git
git add .
git commit -m "Initial commit: scaffold wisspar project"
git push -u origin main
```


## Edits resulting from audit by Narges Ebrahimi
NCT00452790: The dose number is incorrectly recorded as 1 for both the 1m post-prime and 1m post-boost timepoints in WISSPAR data (the schedule is 3+1). It should be changed to 3 for the post-prime timepoint (the time_frame is also "1 month after the 3-dose infant series (18 weeks of age)") and to 4 for the post-boost timepoint.
NCT04384107: For the 1m post-boost timepoint, the dose number should be 4, not 3 (the schedule is 3+1). The result is for "30 Days after Dose 4."
NCT03896477: For Synflorix (GMC) with outcome_overview_time_frame = '4 weeks after completion of primary vaccinations (at age 18 weeks)', the outcome_overview_dose_description should be '1m post primary child', not '1m post boost child'.
NCT00344318: The OPA data are incorrectly labelled as GMC, resulting in duplicate entries. The results with the larger N_immune correspond to the IgG GMC data, whereas those with the smaller N_immune correspond to the OPA data.
NCT00205803: For serotypes 6A and 19A and assay = OPA, the outcome_overview_vaccine should be PCV13 (Pfizer), not PCV7.
NCT03893448: For serotype 3 (GMC), the value, lower limit, and upper limit are the same; only the number of participants differs. From ClinicalTrials.gov – NCT03893448:
Table 5 (GMC): 858 and 856 are the total numbers of participants for PCV15 and PCV13, respectively, whereas 699 and 662 are the serotype 3-specific participant numbers for PCV15 and PCV13, respectively.
Table 6 (GMC post-boost): The participant numbers are the same as those reported for post-primary.
Since the overall number of participants has been used for the other serotypes in WISSPAR, I kept the rows with the overall participant numbers.
Serotype 3 (OPA): It is unclear where the rows with NA confidence intervals come from. Keep the non-missing OPA results, as they match Table 16 (OPA).
NCT02097472: outcome_overview_dose_description for outcome_overview_title=’ Cohort 1: Active Control Only’ should be ‘3m post boost child’ not ‘1m post boost child’. Time frame for Cohort 1 is 12 weeks after the booster dose.

### Resolution (applied to `data/wisspar_export_production.csv`)

The six items below were verified against `data/modified wisspar data.csv` (the audit working file) and applied directly to the production CSV, row-count/value changes confirmed by script:

- **NCT00452790** — `outcome_overview_dose_number` set to `3` for the 16 "1m post primary child" rows and `4` for the 16 "1m post boost child" rows (previously `1` for both).
- **NCT04384107** — `outcome_overview_dose_number` set to `4` for the 14 "1m post boost child" rows that still read `3`.
- **NCT03896477** — `outcome_overview_dose_description` changed from "1m post boost child" to "1m post primary child" for the 10 Synflorix GMC rows at time_frame "4 weeks after completion of primary vaccinations (at age 18 weeks)".
- **NCT00344318** — within each (serotype, vaccine, dose_description) group of 4 duplicate rows, the 2 rows with the larger `outcome_overview_participants` were labeled `GMC` and the 2 with the smaller were relabeled `OPA` (48 rows changed from GMC to OPA; total row count unchanged at 96).
- **NCT00205803** — `outcome_overview_vaccine` changed from `PCV7` to `PCV13 (Pfizer)` for the 2 OPA rows (serotypes 6A and 19A) belonging to the 13vPnC arm; the 7vPnC arm's PCV7 rows were left unchanged.
- **NCT03893448** — for serotype 3, dropped the 4 duplicate IgG/GMC rows carrying the serotype-specific participant counts (686, 712, 699, 662) and the 2 OPA rows with missing confidence intervals (participants 662, 699), keeping the rows with the overall participant counts (856, 858) and the non-missing OPA CI rows (168, 176). Production row count dropped from 6,538 to 6,532.

- **NCT02097472** — `outcome_overview_dose_description` changed from "1m post boost child" to "3m post boost child" for the 10 "Cohort 1: Active Control Only" rows, without deleting any rows (all 20 rows for this trial retained; Cohort 2 left unchanged). Note: the audit working file (`data/modified wisspar data.csv`) did not actually implement this fix correctly — it deleted all 10 Cohort 1 rows outright instead of relabeling them, so this fix was applied by hand directly to the production CSV instead of being carried over from that file.

Other changes present in `data/modified wisspar data.csv` but **not** applied here (outside the scope of the audit notes above, and not merged): deletion of all "pre-boost child" rows for NCT00205803 and NCT03896477, and a global vaccine-name reformatting (e.g. "PCV10 (Synflorix)" → "PCV10(SYNFLORIX)") that does not match this project's naming convention.