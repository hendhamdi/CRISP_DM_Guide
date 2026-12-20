
# Data Preparation – Project Template

Use this template to document how the available data is selected, cleaned, transformed, and organized for the analysis or modeling activities.

The exact preparation steps depend on the data type and project objectives. Do not apply every operation automatically.

## 1. Data Selection

- **Source datasets / files:** [List selected sources]
- **Selection criteria:** [Explain why this data was selected]
- **Excluded data:** [Describe exclusions and reasons]
- **Final data scope:** [Describe the resulting dataset or collection]

## 2. Data Integration

[Describe how data from different sources is combined, aligned, or linked, if applicable.]

## 3. Data Cleaning

| Issue identified | Preparation action | Reason | Result / verification |
|---|---|---|---|
| [Missing values, duplicates, invalid values, etc.] | [Action] | [Reason] | [Result] |

Document any records or information removed and justify the decision.

## 4. Data Transformation

Describe relevant transformations, such as:

- Type conversion and format standardization.
- Encoding categorical variables.
- Scaling or normalization.
- Text processing.
- Image or signal transformations.
- Aggregation or restructuring.

**Transformations applied:**

[Describe the operations and their reasons.]

## 5. Feature or Attribute Preparation

- **Selected attributes:** [List and explain]
- **Removed attributes:** [List and explain]
- **New attributes / features:** [Describe how they were created]
- **Selection method:** [Explain, if applicable]

For projects that do not use predictive features, describe the equivalent preparation of the data elements.

## 6. Data Partitioning

Complete this section only when the project requires separate datasets for training, validation, and testing.

- **Partition strategy:** [Random, stratified, time-based, group-based, or other]
- **Training set:** [Size or proportion]
- **Validation set:** [Size or proportion, if used]
- **Test set:** [Size or proportion]
- **Leakage prevention:** [Explain how information leakage is avoided]

For non-modeling projects, explain how the data was organized for analysis instead.

## 7. Reproducibility

- **Preparation scripts / notebook:** [Link or path]
- **Libraries and versions:** [List]
- **Random seed:** [If applicable]
- **Preparation decisions recorded:** [Yes / No and details]
- **Original data preserved:** [Yes / No and details]

## 8. Data Preparation Review

- [ ] Selected data is relevant to the project objectives.
- [ ] Integration steps are documented, if applicable.
- [ ] Cleaning decisions are justified.
- [ ] Transformations are documented and verified.
- [ ] Feature or attribute preparation is explained.
- [ ] Data partitions are appropriate, if applicable.
- [ ] Data leakage has been considered.
- [ ] The prepared data is ready for the next activity.

## 9. Remaining Issues and Next Steps

[Document unresolved issues and explain whether another iteration is needed.]

---

**Reminder:** Keep the original data unchanged when possible, and make preparation steps reproducible.
