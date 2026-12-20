# A Practical Guide to CRISP-DM

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-orange)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Contributions welcome](https://img.shields.io/badge/Contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

A beginner-friendly, domain-independent guide to the Cross-Industry Standard Process for Data Mining (CRISP-DM).

This guide can be applied to different types of data projects, including data analysis, data mining, machine learning, natural language processing (NLP), computer vision, clustering, and forecasting.

It combines clear explanations, reusable templates, and practical Python notebooks to help students and beginners understand and apply each phase of the CRISP-DM methodology.

## The CRISP-DM Process

![CRISP-DM Process](assets/images/crisp-dm-process.webp)

CRISP-DM consists of six interconnected phases:

| Phase | Main question | Guide |
|---|---|---|
| **1. Business Understanding** | What is the objective of the project? | [Guide](01_business_understanding/README.md) · [Template](01_business_understanding/template.md) · [Notebook](01_business_understanding/example.ipynb) |
| **2. Data Understanding** | What data is available, and what can we learn from it? | [Guide](02_data_understanding/README.md) · [Template](02_data_understanding/template.md) · [Notebook](02_data_understanding/example.ipynb) |
| **3. Data Preparation** | How can the data be cleaned and prepared? | [Guide](03_data_preparation/README.md) · [Template](03_data_preparation/template.md) · [Notebook](03_data_preparation/example.ipynb) |
| **4. Modeling** | Which techniques are appropriate for the project? | [Guide](04_modeling/README.md) · [Template](04_modeling/template.md) · [Notebook](04_modeling/example.ipynb) |
| **5. Evaluation** | Do the results meet the project objectives? | [Guide](05_evaluation/README.md) · [Template](05_evaluation/template.md) · [Notebook](05_evaluation/example.ipynb) |
| **6. Deployment** | How can the results be delivered and maintained? | [Guide](06_deployment/README.md) · [Template](06_deployment/template.md) · [Notebook](06_deployment/example.ipynb) |


## How to use this guide

For each CRISP-DM phase:
1. Read the phase guide to understand its objectives and activities.
2. Use the corresponding template to organize your own project.
3. Explore the Jupyter notebook to understand the practical concepts.
4. Adapt the examples and recommendations to your project's needs.

The templates are reusable and can be adapted to different industries and project types.

## An Iterative Methodology

CRISP-DM is not a strictly linear process. The six phases are interconnected, and project teams may return to earlier phases when new information or challenges arise.

For example, data exploration may reveal that additional data is needed, while evaluation may show that the modeling approach should be improved.

Deployment does not necessarily mean creating a machine learning API. Depending on the project, the final deliverable may be a report, dashboard, dataset, workflow, or application.

## Running the Notebooks

The practical examples are provided as Jupyter notebooks (`.ipynb`).

To run them locally, install Python 3.10 or later and the project dependencies:

```bash
pip install -r requirements.txt
jupyter lab
```

Then open the notebook corresponding to the phase you want to explore.

## Learning Objectives

By using this guide, learners will be able to:

- Understand the purpose of each CRISP-DM phase.
- Define clear business and data objectives.
- Explore data sources and identify data quality issues.
- Prepare and transform data in a structured way.
- Understand how analytical and machine learning techniques are selected.
- Evaluate results against project objectives.
- Plan the delivery and maintenance of project results.

## Contributing

Suggestions, corrections, examples, and translations are welcome.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting an issue or pull request.

## License

This project is distributed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

**Learning note:** This repository is an educational guide to CRISP-DM. It is not an official certification or a substitute for project-specific standards and governance.
This project is distributed under the MIT License. See [LICENSE](LICENSE).

---

**Learning note:** This repository is an educational interpretation of CRISP-DM, not an official certification or a substitute for project-specific standards and governance.
