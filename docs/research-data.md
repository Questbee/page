# From records to a dataset

This guide follows one form from its first records to a dataset you can cite.

---

## 1. Describe the study

Open **Studies** and fill in what you know: title, summary, methods, authors with their ORCID, ethics approval, funding and licence. It saves as you type. Everything here goes into the dataset, so writing the methods now saves you from remembering them in two years.

## 2. Look at records while you can still go back

Open **Results** on the form. **To check** lists records worth a second look:

| Sign | What it means |
|---|---|
| Far from the rest | A number well outside the others: more than three times the middle spread beyond the middle half |
| GPS | The position is 0, 0, or the phone reported poor accuracy |
| Identical | Every answer matches another record |
| Fast | Filled in much faster than usual |
| Missing file | A photo or recording has not arrived from the phone |
| Limits and rules | An answer breaks a rule of the form |

These are hints. A strange value can be the most interesting one you have.

## 3. Correct with a trail

Click the pencil beside an answer, write the right value and say why. The value as collected is never lost: the correction, its reason, the account and the date go into `corrections.csv`.

Correct what you know is wrong, such as a misread label. Don't change a value because it is inconvenient.

## 4. Approve

Mark each record **approved**, **flagged** or **rejected**. Rejected records stay in Questbee and in your own package, with their status. They are left out of the package to publish.

## 5. Export

| | Research package | Package to publish |
|---|---|---|
| For | You and your team | Journals, repositories, other researchers |
| Personal questions | Included | Left out |
| Photos and recordings | Included | Left out |
| Rejected records | Included, marked | Left out |
| Positions | As recorded | Rounded, to about 1 km unless you change it |
| Dates | Date and time | Day only |

Both are a ZIP with:

- `data/records.csv`: one row per record. Repeating groups have their own table, joined by `record_id`
- `codebook.csv`: every column explained, with its question, unit, codes and limits
- `datapackage.json`: the same, for software ([Data Package](https://datapackage.org/))
- `corrections.csv`: what was changed after collection, and why
- `analysis/load.R` and `analysis/load.py`: read the tables with types and labels ready
- `README.md` and `CITATION.cff`

To start in R, unzip it, set the working directory to the folder and run:

```r
source("analysis/load.R")
summary(records)
```

In Python:

```bash
python -i analysis/load.py
```

## 6. Check before you publish

Questbee removes what you marked as personal. It can't tell whether a remark names someone, or whether age, job and village together point to one person. The package to publish has a file called `CHECK-BEFORE-PUBLISHING.md`. Go through it, and delete it when you are done.

For threatened species or small communities, round positions more, or leave them out.

## 7. Get a DOI

Upload the folder to a repository such as [Zenodo](https://zenodo.org/), [OSF](https://osf.io/) or [Dryad](https://datadryad.org/). You get a DOI. Add it to the study in Questbee so it appears on the public page and in later exports.

---

## Text for a data management plan

Adapt this, and check it against what your funder asks for.

> **Collection.** Data will be collected with Questbee, an open-source platform running on servers of [institution]. Forms check ranges and required answers at the time of entry. Mobile devices keep records until the server confirms them.
>
> **Quality.** Records will be reviewed within [N] days of collection. Corrections keep the original value, the reason and the date.
>
> **Documentation.** The dataset will include a codebook, machine-readable metadata in the Data Package format, a description of the methods and scripts to load the data in R and Python.
>
> **Protection.** Questions with personal data are marked in the form and removed before sharing. Positions are rounded to [N] km. Access before sharing is limited to [roles].
>
> **Sharing.** The dataset will be deposited in [repository] under [licence] by [date], and will be cited by its DOI.
>
> **Storage.** The database and files are backed up every day to [place] and kept for [N] years.

---

## See Also

- [Getting Started](getting-started.md)
- [API Reference](api-reference.md)
