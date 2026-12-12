# Breast Cancer Data Lab

This project builds on the Pandas and data-science exercises in the reference
[lab notebook](https://github.com/Apekchhaya/AI-LAB-/blob/main/venv/lab1.ipynb).
It uses the same scikit-learn Breast Cancer Wisconsin dataset to practice
statistical analysis with real observations.

## Tactical notebook

`version_alpha_tactical.ipynb` tests one focused question: **does tumor mean
area differ between malignant and benign observations?**

The notebook includes a title, learning objectives, background theory, worked
examples, an analysis, discussion, and conclusion. Its code uses pandas,
NumPy, Matplotlib, and scikit-learn to summarize the data, compare group means,
calculate Cohen's d, and check simple prediction baselines.

In the dataset, target `0` means malignant and target `1` means benign. The
best threshold is selected using the full dataset, so its accuracy is an
exploratory result—not independent model validation. This notebook is for
learning and is not a clinical diagnostic tool.

## Run the notebook

Install the required Python packages, then open the notebook in Jupyter or
VS Code:

```bash
python -m pip install pandas numpy matplotlib scikit-learn
jupyter notebook version_alpha_tactical.ipynb
```
