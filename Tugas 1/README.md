# Regression analysis

report.ipynb compares OLS, WLS, two-stage GLS, Ridge, and LASSO on simulated data.
Iterative GLSAR is included as an additional exploration. Ridge and LASSO select
alpha with five ordered validation folds inside the training set; LASSO also
reports which coefficients become zero.
The first 80% of rows form the training set; the remaining 20% form the test set.
Keep the original row order.

The notebook also tests which predictors matter with autocorrelation-robust and
heteroskedasticity-robust standard errors, and checks whether the autocorrelation
improves predictions. The notebook text is in Indonesian.

## Results

| Question | Answer |
|---|---|
| Which predictors matter? | 11 of 30: X1, X4, X6, X9, X11, X15, X17, X19, X23, X26, X30 (GLS with Holm correction) |
| Are the errors independent? | No. AR(1) correlation is about 0.70; Durbin-Watson goes from 0.60 (OLS) to 2.00 (GLS) |
| Is the error variance constant? | No. It grows with X1 squared, which White detects and Breusch-Pagan misses |
| What does GLS add? | Slope standard errors about 41% smaller than OLS |
| Do Ridge and LASSO help? | No. Ridge equals OLS, and no LASSO penalty recovers exactly those 11 predictors |

| Prediction on the test set | RMSE |
|---|---:|
| Previous Y only (naive) | 5.88 |
| OLS, WLS, GLS, Ridge, LASSO using X only | 5.70 |
| GLS using X and the previous row's error | 4.07 |

The five models are tied when only X is used: their test RMSE differs in the fifth
decimal place. The last row applies only when the previous Y is already known.

**Limits:** GLS models the autocorrelation but not the changing variance, the whitened
residuals are still right-skewed (2.05), and the test set is a single block at the end
of the data.

## Data

Google Drive download link: [Click This Link](https://drive.google.com/drive/folders/1ZRIr3VRAD7rCLDqHQKQWTnSYfK_cby2W?usp=sharing).

Download raw_data_simulasi.txt and place it beside report.ipynb.
The file contains 1,500,000 rows with tab-separated columns X1–X30 and Y.
It is about 443 MB and is excluded from Git. The data must be available before
running the notebook.

## Run

Use Python 3.12 and create a virtual environment:

    python -m venv .venv

Activate it with the following PowerShell command:

    .venv\Scripts\Activate.ps1

On macOS/Linux, use:

    source .venv/bin/activate

Install the dependencies and register the notebook kernel:

    python -m pip install -r requirements.txt
    python -m pip install ipykernel
    python -m ipykernel install --user --name regression-report --display-name "Regression report"

Open report.ipynb in a notebook editor, select **Regression report**, and run all
cells from top to bottom. For the JupyterLab interface, also install jupyterlab
and launch it with:

    python -m jupyterlab

The full run takes a few minutes and needs several gigabytes of free memory.
Analysis package versions are pinned in requirements.txt;
notebook interface packages are installed separately.
