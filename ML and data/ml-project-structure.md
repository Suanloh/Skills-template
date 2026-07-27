---
name: ml-project-structure
description: Maintain a clean and reproducible machine learning project structure. Use when creating new ML projects or adding datasets, models, notebooks, or training pipelines.
---

# ML Project Structure

Organize the project so experiments remain reproducible and maintainable.

## Directory Organization

Use a consistent project layout.

```
project/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── external/
│
├── notebooks/
│
├── src/
│   ├── data/
│   ├── features/
│   ├── models/
│   ├── training/
│   ├── evaluation/
│   └── utils/
│
├── configs/
├── checkpoints/
├── outputs/
├── reports/
└── tests/
```

## Requirements

- [ ] Keep raw data immutable.
- [ ] Separate preprocessing from training.
- [ ] Keep notebooks for exploration only.
- [ ] Move reusable code into `src/`.
- [ ] Store configuration separately from code.

## Verification

- [ ] Project structure follows convention.
- [ ] No training logic inside notebooks.
- [ ] Configuration files are externalized.