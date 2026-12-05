# Personalised Movement Recognition

### Investigating Individual-Specific Calibration in Wearable Sensor-Based Machine Learning

## Research notebook for more information
[The Movement Lab](https://claude.ai/artifact/AxR7KVAAzP8qy1fKoydKCy)

## Overview

This project investigates whether individual-specific calibration data can improve machine-learning-based movement classification.

Using the MHEALTH dataset, I developed and compared general and personalised Random Forest models to classify standing, frontal arm elevation and knee bending from wearable inertial sensor measurements.

## Research Question

How does the amount of individual-specific calibration data affect the classification of movement patterns across different participants?

## Dataset

- Dataset: [UCI MHEALTH](https://archive.ics.uci.edu/dataset/319/mhealth+dataset)
- Participants: 10
- Sensor location: Right lower arm
- Measurements: Three-axis acceleration and gyroscope data
- Selected activities: Standing, arm elevation and knee bending

## Initial Findings

Both initial models achieved 99.81% average accuracy. Although their predictions were identical, the personalised model generally achieved lower multiclass Brier scores.

## How to Run

The project was developed using Python in Google Colab.

1. Open the notebook in the `notebooks` directory.
2. Download the MHEALTH dataset from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/319/mhealth+dataset).
3. Upload the dataset files to your Colab environment.
4. Run the notebook cells in order.

### Requirements

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

**Note:** The original dataset is not included in this repository. Please obtain it from its official source.

## Project Status

Version 1: Initial general-versus-personalised model comparison completed.

Version 2: Investigating the effect of different calibration-data quantities.

## References

- Banos et al. (2014). MHEALTH dataset.
- *Personalized ML-based wearable robot control improves impaired arm function* (2025). [Research paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC12317069/)
