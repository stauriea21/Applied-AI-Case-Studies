# Curating Tech Job Postings for Early-Career Applicants

**Objective.** Help people compare what job listings disclose about pay, location and employment type without discarding useful listings that have missing information. This was my ITAI 3375 final project.

**My work.** I set up a reproducible sample, audited missing fields and duplicates, manually reviewed 20 postings, tested a strict filter, added completeness scores and review flags, and documented validation and governance decisions. Tools include Python, pandas, NumPy, Hugging Face Datasets, JSON and CSV.

## Data and verified findings

I used configuration S of the [DataForge tech job posting dataset](https://huggingface.co/datasets/zalizedata/tech-job-postings-salary-dataset). The notebook drew 500 records with 22 source columns from a 35,417-record source using seed 42.

| Check | Saved result |
| --- | ---: |
| Exact duplicate rows, duplicate job IDs or duplicate URLs | 0 in each check |
| Missing structured salary | 303 |
| Postings removed by requiring salary, employment type and country | 391 |
| Postings retained with completeness scores and flags | 500 |


## Installation and reproduction

Open the [public supporting notebook](https://github.com/stauriea21/ITAI3375-Course-Portfolio/blob/main/final-project-tech-job-postings/supporting-notebook.ipynb) in Colab and run the setup cell for Hugging Face Datasets. The workflow uses pandas and NumPy. Run it from top to bottom to regenerate a local curated CSV and audit JSON. The [project evidence](https://github.com/stauriea21/ITAI3375-Course-Portfolio/tree/main/final-project-tech-job-postings) includes the original aggregate audit, data sheet, validation record and governance plan.

**Limitations.** Counts describe the documented sample. The upstream dataset may change, and missing structured salary does not rule out salary appearing in free text. The public case study uses aggregate findings and the extraction workflow while row-level redistribution terms remain unresolved.
