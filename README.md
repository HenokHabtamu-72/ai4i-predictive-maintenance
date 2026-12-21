# Predicting milling machine failures

[Open the project notebook](EGN2203_Project.ipynb) · [Get the AI4I 2020 dataset](https://archive.ics.uci.edu/dataset/601) · [View dependencies](requirements.txt)

Can temperature, spindle speed, torque and tool wear flag a machine failure? This EGN 2203 course project compares logistic regression, a decision tree and a random forest on 10,000 simulated machining records.

## What the model caught

| Test split | Failures detected | Missed | False alarms |
| --- | ---: | ---: | ---: |
| Random holdout | 58 of 66 | 8 | 3 |
| Later records, ordered by time | 27 of 37 | 10 | 0 |

The tuned random forest reached an F1 score of 0.91 on the random holdout. On the later records, nine of the ten missed failures involved tool wear. The notebook explores why the difference matters in section 6.13.

The data come from a simulation with defined failure rules. Performance on a working mill would need separate evaluation.

## Reproduce the analysis

1. Clone or download this repository and open a terminal in its root.
2. Create a virtual environment with `python -m venv .venv`. Activate it with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS or Linux.
3. Run `python -m pip install -r requirements.txt`.
4. Extract `ai4i2020.csv` from the [UCI download](https://archive.ics.uci.edu/dataset/601) into `data/` beside the notebook. The notebook also accepts the CSV in the repository root and writes `ai4i2020_clean.csv` beside it.
5. Open [EGN2203_Project.ipynb](EGN2203_Project.ipynb) in Jupyter or VS Code, select the virtual environment as the kernel and choose **Run All**.

To run from the terminal and keep the original notebook intact, write the results to a separate file.

```sh
python -m nbconvert --to notebook --execute EGN2203_Project.ipynb --output EGN2203_executed.ipynb
```

## Inside the notebook

The analysis removes 27 records with conflicting labels, explores the remaining observations and tests three hypotheses with a t-test, a chi-square test and ANOVA. It then adds mechanical power, tool wear × torque and temperature difference as features before comparing classifiers and alarm thresholds.

## Sources

- [Original course repository](https://github.com/Kidus-Tesfaye/ai4i-predictive-maintenance)
- [AI4I 2020 Predictive Maintenance Dataset](https://doi.org/10.24432/C5HS5C), UCI Machine Learning Repository, CC BY 4.0
- Matzka, S. (2020). [Explainable Artificial Intelligence for Predictive Maintenance Applications](https://doi.org/10.1109/AI4I49448.2020.00023). International Conference on Artificial Intelligence for Industries.
