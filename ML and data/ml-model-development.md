---
name: ml-model-development
description: Develop machine learning models following reproducible engineering practices. Use when creating, modifying, or comparing models.
---

# Model Development

Build models that are reproducible and easy to compare.

## Before Training

Document:

- Model architecture
- Hyperparameters
- Loss function
- Optimizer
- Random seed

## During Training

Track:

- Training loss
- Validation loss
- Metrics
- Learning rate
- Epoch time

## Reproducibility

- [ ] Fix random seeds.
- [ ] Save checkpoints.
- [ ] Save best-performing model.
- [ ] Record software versions.

## Verification

- [ ] Training reproducible.
- [ ] Hyperparameters documented.
- [ ] Best checkpoint saved.