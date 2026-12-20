
# Phase 2: Data Understanding

**Goal:** Identify the available data, understand its structure and meaning, and assess its quality, relevance, and limitations.

![Data Understanding - CRISP-DM Phase 2](../assets/images/data-understanding.png)

## In Simple Words

Before modifying or preparing the data, take time to explore it. Understand where it comes from, what each record represents, what the fields mean, and whether the data is suitable for the project objectives.

The purpose of this phase is to discover what the data can tell you and identify issues that may affect the project.

## What to Do

- Identify available data sources, owners, access conditions, and usage permissions.
- Collect or access an initial dataset or representative sample.
- Describe the data structure, format, dimensions, fields, and units.
- Examine data types, distributions, patterns, and relationships.
- Assess missing values, duplicates, validity, consistency, and unusual observations.
- Consider data coverage, representativeness, and potential bias.
- Determine whether the available data can support the project objectives.
- Document findings and identify additional data needs.

## Questions to Ask

- What does one row, file, image, or observation represent?
- Where does the data come from, and how was it collected?
- Are the fields, categories, and units understood?
- Is the data complete, relevant, current, and representative?
- Are there missing values, duplicates, or unusual observations?
- Are there permissions or privacy restrictions?
- What important information is missing?

## Examples Across Project Types

- **Tabular data:** Inspect columns, data types, summary statistics, and distributions.
- **Text data:** Examine language, document length, encoding, and sample documents.
- **Image data:** Inspect image dimensions, formats, labels, and class distribution.
- **Time series:** Examine timestamps, frequency, missing periods, and possible trends or seasonal patterns.

These examples illustrate different ways to explore data. The appropriate checks depend on the project.

## Common Mistakes

- Assuming that available data is automatically reliable.
- Ignoring data sources, permissions, or privacy restrictions.
- Changing or removing data before understanding the issues.
- Drawing conclusions from a small or biased sample.
- Confusing correlation with causation.
- Ignoring whether the data is relevant to the project objectives.

## Deliverable

A **Data Understanding Report** documenting:

- Data sources and collection methods.
- Dataset structure and characteristics.
- Initial exploration findings.
- Data quality issues and limitations.
- Relevance to project objectives.
- Recommendations for further data collection.

## Learning Resources

- **Project Template:** Use `template.md` to document data sources, characteristics, exploration findings, and quality issues.
- **Practical Notebook:** Use `example.ipynb` to explore a small dataset with Python and pandas.

## Your Turn

Copy and complete the [Data Understanding template](template.md). Then try the [example notebook](example.ipynb).

---

[Previous: Business Understanding](../01_business_understanding/README.md) · [Home](../README.md) · [Next: Data Preparation](../03_data_preparation/README.md)
