# MetroCare Emergency Room Data Analysis

A group project for the HIDS Python Programming course. The assignment is to automate the consolidation and analysis of emergency-room data for the fictional MetroCare Community Hospital, helping its teams understand patient visits and operational performance.

## Team

- Margarida Belo — Email: [maria.liragomes@edu.em-lyon.com]
- Evamaria Castillo — Email: [evamaria.castillosanchez@edu.em-lyon.com]
- Synne Masdal — Email: [synne.masdal@edu.em-lyon.com]

## Project objectives

The project is designed to combine the three source files (the hospital visit data and gender-code mapping) into one dataset and export the consolidated data to Excel. It will then answer the assignment's technical and operational questions:

- Report the row and column counts for the original and consolidated datasets.
- List the consolidated column names, show its first and last five rows, and provide descriptive statistics.
- Calculate total visits, visits by gender, the three departments with the most visits, average patient satisfaction, and average waiting time.
- Create charts of visits by gender and by department.
- Export analysis tables to Excel and charts to PNG.

An interactive Streamlit interface is an optional extension to the assignment.

## Data

The assignment's source files are provided separately through the course materials and are not included in this repository. Add the files locally before running the completed analysis.

## Getting started

This project uses [uv](https://docs.astral.sh/uv/) to manage its Python environment and dependencies. Python 3.14 or newer is required.

```bash
uv sync
```

## Current status

The repository currently contains a starter demo rather than the completed data-analysis pipeline. Run the demo with:

```bash
uv run python scripts/demo.py
```

## Project structure

- `data/`: location reserved for data files; the source datasets are not committed.
- `scripts/`: Python scripts, including the starter demo.
- `src/project_group_06/`: Python package.
