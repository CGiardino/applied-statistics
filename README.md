# Applied Statistics

This repository contains my submission for the Applied Statistics module.
The project uses Python and a Jupyter notebook to investigate the Iris
dataset: the distribution of petal measurements, the relationship between
petal length and width, and hypothesis tests comparing the three species.

## Quick Look

- Click [problems.ipynb](./problems.ipynb) to view the analysis, plots,
  regression, correlation, t-tests, and ANOVA.
- You can view and run the notebook in [Google Colab](https://colab.research.google.com/).

## Running the Notebook

To run `problems.ipynb`, you can follow these steps:

1. Ensure you have [Python](https://www.python.org/) and [Jupyter](https://jupyter.org/) installed on your machine. You can install them using [Anaconda](https://www.anaconda.com/products/distribution/) or [uv](https://docs.astral.sh/uv/).

2. Clone the repository to your local machine using the following command:

   ```bash
   git clone https://github.com/CGiardino/applied-statistics.git
   ```

3. Navigate to the cloned repository:

   ```bash
   cd applied-statistics
   ```

4. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Start the Jupyter server:

   ```bash
   jupyter notebook
   ```

   Open `problems.ipynb`, choose **Kernel > Restart Kernel and Run All Cells**,
   and confirm that all cells execute without errors.

## Dependencies

The notebook uses the packages listed in
[requirements.txt](./requirements.txt):

 - `pandas` for loading and describing the data
 - `matplotlib` for creating the histograms and scatter plot
 - `numpy` for numerical computing and the fitted normal/regression curves
 - `scipy` for normality tests, t-tests, and ANOVA
 - `seaborn` for strip plots comparing the species
 - `scikit-learn` for the linear regression model and R-squared score
 - `statsmodels` for the statistical summary of the regression fit
 - `notebook` and `ipykernel` for running the notebook

## About the Notebook

The notebook downloads the Iris dataset from the
[Seaborn data repository](https://github.com/mwaskom/seaborn-data) and works
through four problems:

1. Checks the data, calculates summary statistics, plots histograms of petal
   lengths, and assesses normality within each species.
2. Examines the relationship between `petal_length` and `petal_width` using
   linear regression and Pearson correlation, both overall and per species.
3. Compares each pair of species with independent-samples t-tests on petal
   length and width.
4. Compares all three species simultaneously with one-way ANOVA.
