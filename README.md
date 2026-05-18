# Fraud-Galaxy-Beautiful-Data-Visualization
Transforming financial fraud data into constellation-style visual art using machine learning and Python.

# 🌌 Fraud Constellation Galaxy

A small experiment where I tried to turn fraud detection data into something that feels more visual and alive instead of just charts and metrics.

![Fraud Constellation Galaxy](fraud_constellation_cover.png)

---

I originally started this in Google Colab as a normal fraud detection project using the PaySim transaction dataset.

At first, I focused on the machine learning side of the project:
- loading and preprocessing transaction data
- handling imbalanced classes
- training an XGBoost model
- experimenting with SMOTE
- tuning thresholds
- checking ROC curves, confusion matrices, recall, precision, and F1-score

The dataset was highly imbalanced, so one of the biggest challenges was improving fraud detection without creating too many false positives.

While working on the data in Colab, I became more interested in the patterns themselves.

Instead of only looking at tables and evaluation metrics, I started experimenting with mapping transactions into spatial structures using Python and Matplotlib.

That eventually turned into this visualization.

In this galaxy:
- normal transactions become background particles
- fraud transactions appear as brighter stars
- suspicious behaviors connect together like constellations

The final result became less about building a perfect classifier and more about exploring what hidden financial behavior could look like visually.

---

Most of the visualization was built directly in Google Colab using:
- NumPy
- Pandas
- Matplotlib

I experimented with:
- polar-style coordinate mapping
- randomized spatial distributions
- geometric fraud connections
- layered scatter plots
- glow effects
- and different galaxy-inspired color palettes

I wanted the final image to feel somewhere between:
- data visualization
- anomaly detection
- and computational art

---

The machine learning side of the project uses:
- XGBoost
- SMOTE
- threshold tuning
- ROC-AUC evaluation

Final model performance:
- ROC-AUC ≈ 0.96
- improved fraud recall after threshold tuning

---

Tools used:
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost

---

The notebook contains both:
- the fraud detection workflow
- and the galaxy visualization generation process

---

Yeganeh Safari
