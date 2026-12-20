# Applied Statistics: Iris Dataset Analysis

This project uses the [Iris dataset](https://en.wikipedia.org/wiki/Iris_flower_data_set),
which contains sepal and petal measurements for 150 flowers from three
species: setosa, versicolor, and virginica. The notebook looks at petal
length distributions, the relationship between petal length and width, and
whether the species differ in their petal measurements.

The analysis is in [problems.ipynb](./problems.ipynb). It includes plots,
correlations, a linear regression, normality checks, t-tests, and ANOVA,
with explanations of the results alongside the code.

## Repository Contents

| File | Description |
|---|---|
| [problems.ipynb](./problems.ipynb) | The main notebook with the full analysis |
| [requirements.txt](./requirements.txt) | Python packages needed to run the notebook |
| [README.md](./README.md) | Project documentation |
| [LICENSE](./LICENSE) | MIT license for this project |
| [.gitignore](./.gitignore) | Files and folders excluded from version control |

## Quick Look

Click [problems.ipynb](./problems.ipynb) to view the analysis, plots, regression, correlation, t-tests, and ANOVA.

## Running the Notebook

Choose whichever option suits your setup.

Note: the notebook was tested with
[Python 3.12.7](https://www.python.org/downloads/release/python-3127/).

### Option 1: Google Colab (no installation)

Open the notebook directly in
[Google Colab](https://colab.research.google.com/github/CGiardino/applied-statistics/blob/main/problems.ipynb)
and choose **Runtime > Run all**. All required packages are already
available in Colab.

### Option 2: Local Python virtual environment

1. Ensure you have [Python](https://www.python.org/) installed.

2. Clone the repository and move into it:

   ```bash
   git clone https://github.com/CGiardino/applied-statistics.git
   cd applied-statistics
   ```

3. Create and activate a virtual environment:

   **macOS/Linux:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   **Windows:**

   ```powershell
   python -m venv .venv
   .venv\Scripts\activate
   ```

4. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Start the Jupyter server:

   ```bash
   jupyter notebook
   ```

   Open [problems.ipynb](./problems.ipynb), choose **Kernel > Restart Kernel and Run All Cells**,
   and confirm that all cells run without errors.

If any of these steps fails on Windows, see
[Troubleshooting on Windows](#troubleshooting-on-windows) below.

### Option 3: VS Code or PyCharm

1. Clone the repository (see Option 2, step 2) and open the folder in
   [VS Code](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)
   (with the Python and Jupyter extensions) or
   [PyCharm](https://www.jetbrains.com/help/pycharm/jupyter-notebook-support.html).
2. Let the IDE create a virtual environment from `requirements.txt`, or
   create one as in Option 2 and select it as the interpreter/kernel.
3. Open `problems.ipynb` and run all cells.

### Troubleshooting on Windows

**"Running scripts is disabled on this system" when activating the venv.**
PowerShell's execution policy is blocking `Activate.ps1`. Allow locally
created scripts for your user account and try again:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Alternatively, activate the environment from the Command Prompt (cmd)
instead:

```bat
.venv\Scripts\activate.bat
```

**"An Application Control policy has blocked this file" when running
pip or jupyter.** Windows is blocking the venv's wrapper executables.
Invoke them through Python instead. For pip:

```powershell
python -m pip install -r requirements.txt 
```

For Jupyter:

```powershell
python -m notebook
```

**"DLL load failed" when importing scipy or statsmodels.** The App
Control policy is also blocking the packages' compiled libraries, and
there is no workaround within Python. On a personal Windows 11 machine
you can disable Smart App Control under **Settings → Privacy & security →
Windows Security → App & browser control → Smart App Control settings**
and re-enable it afterwards. Otherwise, run the notebook in Google Colab
([Option 1](#option-1-google-colab-no-installation)) instead.

## Dependencies

The notebook uses the packages listed in
[requirements.txt](./requirements.txt):

- `pandas` loads and summarizes the data.
- `matplotlib` and `seaborn` create the plots.
- `numpy` handles numerical calculations and fitted curves.
- `scipy` provides normality and variance tests, Welch t-tests, and ANOVA.
- `scikit-learn` fits the linear regression model.
- `statsmodels` provides the regression summary, Welch ANOVA, and Games-Howell comparisons.
- `notebook` and `ipykernel` run the notebook.

## About the Notebook

The notebook downloads the Iris dataset from the
[Seaborn data repository](https://github.com/mwaskom/seaborn-data) and covers:

1. Summarises petal lengths and assesses their normality, overall and by
   species.
2. Relates petal length and width with Pearson correlation and linear
   regression, overall and by species.
3. Compares each pair of species with t-tests on petal length and width.
4. Compares all three species with one-way ANOVA and Games-Howell.

## Results at a Glance

- Petal lengths look roughly normal within each species, but not when the
  species are combined. Petal widths depart from normality in two groups,
  and the groups have unequal variances.
- Petal length and width are strongly correlated overall; the relationship
  is weaker within individual species.
- The Welch t-tests and ANOVA find differences between species. Games-Howell
  finds significant differences for every pair and is suited to the unequal
  variances in these data.

## Notes and Limitations

- The dataset is downloaded at runtime, so an internet connection is needed.
- The dataset has 150 flowers and is observational. The results describe
  these data and should not be generalized too broadly.

## License

This project is released under the [MIT License](./LICENSE).

## Maintainer and Support

My name is [Carmine Giardino](https://github.com/CGiardino), 
and I created this repository as my submission 
for the Applied Statistics module at [Atlantic Technological University (ATU)](https://www.atu.ie/), Ireland.

If anything in the notebook is unclear, or something doesn't run as expected, 
please open an issue on the [GitHub issue tracker](https://github.com/CGiardino/applied-statistics/issues), and I will be happy to get back to you.

Note: this README.md file was generated with the help of an AI assistant ([link](https://chatgpt.com/s/cx_6b27027b76a88191a6de9ee2d13f1fd0)).
