---
name: ml-data-pipeline
description: Build reliable and reproducible data preprocessing pipelines. Use whenever loading, cleaning, transforming, or splitting datasets.
---

# Data Pipeline

Every dataset should have a reproducible preprocessing pipeline.

## Data Processing

- [ ] Handle missing values.
- [ ] Remove duplicates.
- [ ] Validate data types.
- [ ] Handle outliers where appropriate.
- [ ] Encode categorical variables.
- [ ] Normalize or standardize features if required.

## Dataset Split

Always split before preprocessing leakage can occur.

Typical split:

- Training
- Validation
- Testing

## Prevent Data Leakage

Never allow:

- Test data influencing preprocessing.
- Validation data influencing feature engineering.
- Future information leaking into historical data.

## Documentation

Document:

- Dataset source
- Feature descriptions
- Target variable
- Preprocessing steps

## Verification

- [ ] Pipeline is reproducible.
- [ ] No data leakage.
- [ ] Splits are documented.