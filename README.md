# Pandas Lab

This project explores study habits in a synthetic interdisciplinary Bachelor
of AI scenario. It introduces core Pandas, NumPy, and Matplotlib techniques
through a student-made data-analysis exercise.

## Notebook

`lab1pandas.ipynb` compares technical AI subjects with interdisciplinary
subjects such as ethics, cognitive science, and human-computer interaction.
The notebook includes:

- A reproducible synthetic dataset with 240 student records
- Missing-value and duplicate-row checks
- Mean, median, standard deviation, and quartile calculations
- A technical-versus-interdisciplinary group comparison
- Cohen's d and a majority baseline
- Histograms, box plots, scatter plots, confidence intervals, and a correlation map

The data are simulated for learning. They do not represent real students, and
the analysis is descriptive rather than causal.

## Run the notebook

Create a virtual environment, install the required Python packages, and open
the notebook in Jupyter or VS Code:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install pandas numpy matplotlib jupyter
jupyter notebook lab1pandas.ipynb
```
