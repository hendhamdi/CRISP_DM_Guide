# A Practical Guide to CRISP-DM

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-orange)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Contributions welcome](https://img.shields.io/badge/Contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

A beginner-friendly, **domain-independent guide** to the Cross-Industry Standard Process for Data Mining (CRISP-DM). It can be adapted to data analysis, data mining, machine learning, NLP, computer vision, clustering, forecasting, and other data projects.

This repository combines concise explanations, reusable phase templates, and executable Python notebooks. Examples are illustrative learning exercises; they are not a single end-to-end case study.

## The six phases
![CRISP-DM Process](assets/images/crisp-dm-process.jpg)
| Phase | Main question | Guide |
|---|---|---|
| 1. Business Understanding | Why are we doing this project, and what does success mean? | [README](01_business_understanding/README.md) · [Template](01_business_understanding/template.md) · [Notebook](01_business_understanding/example.ipynb) |
| 2. Data Understanding | What data is available, and what does it tell us? | [README](02_data_understanding/README.md) · [Template](02_data_understanding/template.md) · [Notebook](02_data_understanding/example.ipynb) |
| 3. Data Preparation | How should the data be selected, cleaned, and transformed? | [README](03_data_preparation/README.md) · [Template](03_data_preparation/template.md) · [Notebook](03_data_preparation/example.ipynb) |
| 4. Modeling | Which analytical techniques are suitable? | [README](04_modeling/README.md) · [Template](04_modeling/template.md) · [Notebook](04_modeling/example.ipynb) |
| 5. Evaluation | Do the results meet the project objectives? | [README](05_evaluation/README.md) · [Template](05_evaluation/template.md) · [Notebook](05_evaluation/example.ipynb) |
| 6. Deployment | How will the results be delivered, used, and maintained? | [README](06_deployment/README.md) · [Template](06_deployment/template.md) · [Notebook](06_deployment/example.ipynb) |

## How to use this guide

1. Read the main README for an overview.
2. Follow the six phases in order, while remembering that CRISP-DM is iterative.
3. Read the phase README for its purpose, activities, common pitfalls, and deliverables.
4. Copy the phase `template.md` into your own project and fill it in.
5. Run the corresponding notebook to explore a small, generic Python example.
6. Adapt the activities and tools to your own project. Not every technique is required for every project.

## Important: CRISP-DM is iterative

The six phases are not a one-way checklist. Findings during data understanding, preparation, modeling, evaluation, or deployment may require revisiting earlier decisions. Deployment is also not necessarily a machine-learning API: a report, dashboard, dataset, workflow, or application may be the appropriate deliverable.

## Repository structure

```text
crisp-dm-guide/
├── 01_business_understanding/
│   ├── README.md
│   ├── template.md
│   └── example.ipynb
├── 02_data_understanding/
│   ├── README.md
│   ├── template.md
│   └── example.ipynb
├── 03_data_preparation/
│   ├── README.md
│   ├── template.md
│   └── example.ipynb
├── 04_modeling/
│   ├── README.md
│   ├── template.md
│   └── example.ipynb
├── 05_evaluation/
│   ├── README.md
│   ├── template.md
│   └── example.ipynb
├── 06_deployment/
│   ├── README.md
│   ├── template.md
│   └── example.ipynb
├── assets/
├── requirements.txt
├── .gitignore
├── CONTRIBUTING.md
└── LICENSE
```

## Getting started

### Requirements

- Python 3.10 or later
- pip
- Jupyter Notebook or JupyterLab

### Setup

```bash
git clone https://github.com/hendhamdi/CRISP_DM_Guide.git
cd CRISP_DM_Guide

python -m venv .venv
```

Activate the environment:

**Windows (PowerShell):**
```powershell
.venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**
```bat
.venv\Scripts\activate.bat
```

**macOS / Linux:**
```bash
source .venv/bin/activate
```

Install the dependencies and launch Jupyter:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
jupyter lab
```

Open any `example.ipynb` notebook and run its cells from top to bottom.

## Learning objectives

After using this guide, learners should be able to:

- Explain the purpose of each CRISP-DM phase.
- Translate a practical need into clear project and data objectives.
- Explore data sources and assess data quality.
- Prepare data in a documented and reproducible way.
- Select and apply techniques appropriate to a project.
- Evaluate technical results and practical value.
- Plan delivery, monitoring, maintenance, and future iterations.

## Contributing

Suggestions, corrections, examples, and translations are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).

---

**Learning note:** This repository is an educational interpretation of CRISP-DM, not an official certification or a substitute for project-specific standards and governance.
