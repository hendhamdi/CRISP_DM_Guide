
# Phase 3: Data Preparation

**Goal:** Select, clean, integrate, and transform data into a suitable format for analysis or modeling.

## In simple words

Raw data is rarely ready to use. Data preparation makes it more consistent, organized, and suitable for the project's objectives.

The required operations depend on the data type, its quality, and the intended analysis.

![Data Preparation - CRISP-DM Phase 3](../assets/images/data-preparation.png)

## What to do

- Select relevant records, files, fields, or variables.
- Integrate data from multiple sources when necessary.
- Handle missing values, duplicates, and invalid information.
- Standardize formats, data types, units, and labels.
- Transform data and create useful features when justified.
- Organize data into training, validation, and test sets when predictive modeling requires it.
- Document preparation decisions to make the process reproducible.

## Questions to ask

- Which data is relevant to the project objectives?
- How should missing, invalid, or duplicate information be handled?
- Which transformations are appropriate for the data?
- Could a preparation step introduce bias or data leakage?
- Can another person reproduce the preparation process?

## Examples across project types

- **Tabular data:** handle missing values, encode categories, and scale numerical variables.
- **Text data:** normalize text, tokenize words, and remove unwanted artifacts when appropriate.
- **Image data:** resize images, check formats, and apply suitable augmentation.
- **Time series:** parse timestamps, resample observations, and preserve chronological order when splitting data.

## Common mistakes

- Applying transformations without understanding their impact.
- Fitting preprocessing steps on test data.
- Removing records without documenting the reasons.
- Applying the same preparation pipeline to every project.
- Losing the original data or failing to document changes.

## Deliverable

A prepared dataset or collection, together with documented and reproducible preparation steps.

## Your turn

Copy and complete the [Data Preparation template](template.md). Then try the [example notebook](example.ipynb).

---

[Previous: Data Understanding](../02_data_understanding/README.md) · [Home](../README.md) · [Next: Modeling](../04_modeling/README.md)
