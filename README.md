# Fraud-Galaxy-Beautiful-Data-Visualization
Transforming financial fraud data into constellation-style visual art using machine learning and Python.

# 🌌 Fraud Constellation Galaxy


An experimental project where I tried to turn fraud transaction data into something visual instead of only looking at charts, metrics, and classification results.

![Fraud Constellation Galaxy](fraud_constellation_cover.png)

---

This project started in Google Colab as a normal fraud detection experiment.

I was working with transaction data and testing machine learning ideas, but after a while I became more interested in the visual patterns inside the data itself.

So instead of stopping at ROC curves and confusion matrices, I started experimenting with turning transactions into particles, stars, and geometric structures.

The final result became a mix of:
- fraud detection
- data visualization
- pattern exploration
- and computational art

---

## What I did in Colab

I loaded a subset of transaction data using Pandas and focused only on a few columns that felt visually interesting:
- transaction amount
- transaction step/time
- fraud labels
- transaction type

After cleaning the data, I sampled part of the dataset and started transforming numerical values into spatial coordinates.

Using NumPy and Matplotlib, I mapped:
- transaction amounts → radial distance
- transaction timing → angular position
- fraud labels → brighter highlighted points

Then I experimented with:
- polar-style coordinate systems
- randomized galaxy distributions
- constellation-like line connections
- glow effects
- layered scatter plots
- and different galaxy-inspired color palettes

At some point the project stopped feeling like a normal machine learning notebook and started feeling more like building a small digital universe from financial behavior.

---

## Machine Learning Side

Alongside the visualization work, I also experimented with fraud detection techniques using:
- XGBoost
- SMOTE
- threshold tuning
- ROC-AUC evaluation
- confusion matrices
- recall optimization

The dataset was highly imbalanced, so one of the main challenges was improving fraud detection without producing too many false positives.

Final model performance:
- ROC-AUC ≈ 0.96
- improved fraud recall after threshold tuning

---

## Visualization Concept

In the final visualization:
- normal transactions become background galaxy particles
- fraud transactions appear as brighter stars
- suspicious activity forms constellation-like structures

I liked the idea that hidden fraud patterns could look almost cosmic when mapped spatially.

---

## Tools Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost

---

The notebook contains both:
- the fraud detection experiments
- and the galaxy visualization generation process

---

Yeganeh Safari
