# Wine Causal Analysis

This project performs a causal analysis on the quality of Tuscan **Sangiovese grapes**, using data and a causal graph derived from the study by Magrini et al. (2017). The goal is to quantify the causal effect of different agronomic treatments on several quality indicators of the grapes, such as anthocyanins (`Anthoc`), sugar content (`Brix`), polyphenols (`Polyph`), pH, and grape weight (`GrapeW`).

## Project Structure

- `WineCausalAnalysis.ipynb` — Main notebook containing the full analysis.
- `requirements.txt` — Python dependencies required to run the project.
- `data/sangiovese.gml` — Causal graph encoded in GML format.
- `data/sangiovese.csv` — Dataset with observations for each treatment group.

> **Note:** The notebook was originally developed on Google Colab. File paths for the `.gml` and `.csv` files must be updated to match your local environment or Google Drive setup.

## Methodology

The analysis is structured in three main parts:

**1. Average Treatment Effect (ATE)**  
Using the `DoWhy` library, a causal model is defined over the graph and the ATE of the treatment on `Anthoc` and `Brix` is estimated via backdoor linear regression. The treatment is binarized by comparing two groups (control: `T1a`, treatment: `T4a`).

**2. Structural Causal Model (SCM)**  
A Linear Gaussian Additive Noise Model (ANM) is fitted to every node of the causal graph using `DoWhy GCM`. Root nodes are assigned an empirical distribution, while all other nodes use a linear regressor with Gaussian noise estimated from the residuals.

**3. Causal Mediation Analysis (NDE & NIE)**  
A custom `CausalMediationSCM` class implements counterfactual-based estimation of:
- **Natural Direct Effect (NDE):** the effect of the treatment on the outcome that does not pass through a given mediator.
- **Natural Indirect Effect (NIE):** the effect mediated through a specific intermediate variable.

The following mediation queries are analyzed:
- NDE of `Treatment` on `Polyph` through `BunchN`
- NDE of `Treatment` on `Polyph` through `Anthoc`
- NIE of `Treatment` on `pH` through `BunchN`
- NIE of `Treatment` on `GrapeW` through `Anthoc`

## Requirements

Install all dependencies with:

```bash
pip install -r requirements.txt
```

## Reference

Magrini, Alessandro, et al. "A conditional linear Gaussian network to assess the impact of several agronomic settings on the quality of Tuscan Sangiovese grapes." *Biometrical Letters*, vol. 54, no. 1, Polish Biometric Society, 2017, pp. 25–42. https://doi.org/10.1515/bile-2017-0002
