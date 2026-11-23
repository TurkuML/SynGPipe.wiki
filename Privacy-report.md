## Purpose and scope

The privacy report assesses record proximity and membership-disclosure vulnerability using the measures implemented in the current notebook. It is an empirical assessment and should not be interpreted as a formal privacy certification.

## Distance to Closest Record (DCR)

The notebook uses **Gower distance** to compare records across datasets. DCR is the distance from a record to its closest record in another dataset.

The report compares these pairings:

| Comparison | Label used in the notebook | Meaning |
|------------|----------------------------|---------|
| Train to Train | TTD | A training record compared with other training records. |
| Train to Holdout | THD | A training record compared with a record in the real holdout set. |
| Train to Synthetic | TSD | A training record compared with a synthetic record. |
| Holdout to Synthetic | HSD | A holdout record compared with a synthetic record. |

The user enters a **Minimum DCR** threshold. The current interface initially sets this value to `0.0`, which corresponds to exact matches. The report shows distance distributions, median distances, and record counts/rates at or below the selected threshold.

### Relative DCR indicators

The notebook also reports two relative indicators based on comparing TSD and THD for a training record:

- `TSD = 0` and `THD != 0`;
- `TSD < THD`.

These are record-proximity indicators used by the current implementation. They should be interpreted in context and not as standalone proof of identity disclosure.

> **Important:** The notebook explicitly notes that a low DCR alone does not imply identity disclosure. DCR is a proximity indicator, not evidence by itself of a privacy breach.

## Membership-disclosure vulnerability

### Adversary DCR attack

The implemented attack assumes that an adversary has access to the synthetic dataset and an attack dataset consisting of:

- 50% records sampled from the training dataset (members); and
- 50% records not used for training (non-members, sampled from the holdout data).

The attack ranks records by their distance to the synthetic dataset. The hypothesis is that training members may be closer to synthetic records than non-members.

### AUC and Mann–Whitney test

The report displays an AUC and a one-sided Mann–Whitney p-value for the distance-based attack. In the notebook's explanation:

- AUC = 1.0 means every member is closer than every non-member under the attack score.
- AUC = 0.5 means the attack performs no better than random guessing.
- AUC below 0.5 means non-members are closer under the attack score.

The notebook provides an interpretation message based on the AUC and statistical test. Treat that message as an indication from this particular attack, not as a complete privacy assessment.

### Precision@K

Precision@K examines how many training members appear among the K records closest to the synthetic dataset. The report displays K values from 1 to 10 and an average across repeated attacker datasets.

In the current implementation, the attack is repeated across 100 attacker datasets, or 10 when the training set contains more than 1,000 records.

## Differential privacy and interpretation

Some SynGPipe synthesizers are explicitly labelled DP. For those methods, the notebook reports epsilon (and delta where applicable), including budget used during DP range estimation. Other available synthesizers are not labelled DP.

Do not infer a differential privacy guarantee from the fact that a dataset is synthetic or that a privacy report has been generated. Check which synthesizer was used and review its reported privacy parameters.

## Saving the privacy report

Select **Save Privacy Report**. The combined HTML report is saved as:

`Results/<dataset_name>/privacy_report.html`

Supporting files are stored in the `privacy/` subfolder.