# Phase 3: Data Preparation

**Goal:** Select, clean, integrate, and transform data into a form suitable for the planned analysis or modeling.

## In simple words

Raw data is rarely ready to use. Preparation makes it consistent and fit for the task. The required operations depend on the data and the project objective.

## What to do

- Select relevant records, files, fields, or variables.
- Integrate data from multiple sources when needed.
- Correct invalid values, resolve duplicates, and handle missing data appropriately.
- Standardize formats, types, units, and labels.
- Transform data or create useful features when justified.
- Split data into training, validation, and test sets when predictive modeling requires it.
- Record every important decision so the process can be reproduced.

## Questions to ask

- Which data is relevant to the objective?
- How should missing, invalid, or duplicate information be handled?
- Are transformations appropriate for the data type?
- Could a preparation step introduce bias or data leakage?
- Can another person reproduce the prepared data?

## Examples across project types

- **Tabular data:** type conversion, missing-value handling, encoding, scaling.
- **Text data:** normalization, tokenization, and removal of unwanted artifacts where appropriate.
- **Image data:** resizing, format checks, and carefully selected augmentation.
- **Time series:** timestamp parsing, resampling, and chronological splitting.

## Common mistakes

- Applying transformations without understanding their impact.
- Fitting preprocessing steps on test data.
- Removing records without documenting why.
- Using the same preparation pipeline for every type of project.

## Deliverable

A prepared dataset or collection, together with reproducible preparation steps and documentation.

## Your turn

Copy and complete the [Data Preparation template](template.md). Then try the [example notebook](example.ipynb).

---

[Previous: Data Understanding](../02_data_understanding/README.md) · [Home](../README.md) · [Next: Modeling](../04_modeling/README.md)
