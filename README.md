# Applied Statistics: Iris Dataset Analysis

This project investigates the [Iris dataset](https://en.wikipedia.org/wiki/Iris_flower_data_set),
a classic dataset of 150 flowers with sepal and petal measurements for
three Iris species (setosa, versicolor, and virginica). The analysis covers
the distribution of petal measurements, the relationship between petal
length and width, and hypothesis tests comparing the three species.

The analysis is presented as a [Jupyter notebook](https://docs.jupyter.org/en/latest/#what-is-a-notebook),
an interactive document organised into cells of Python code and explanatory
text: you can run the code cells one at a time, or all together, and see
each result directly below the code that produced it. It is useful as a worked example of a complete statistical
analysis in Python: it shows how to load and summarise a dataset, visualise
distributions, fit and interpret a linear regression, and apply common
hypothesis tests (normality tests, t-tests, and ANOVA) with clear
explanations of the results.

## Repository Contents

| File | Description |
|---|---|
| [problems.ipynb](./problems.ipynb) | The main notebook with the full analysis |
| [requirements.txt](./requirements.txt) | Python packages needed to run the notebook |
| [README.md](./README.md) | Project documentation |
| [LICENSE](./LICENSE) | MIT license for this project |
| [.gitignore](./.gitignore) | Files and folders excluded from version control |

## Quick Look

- Click [problems.ipynb](./problems.ipynb) to view the analysis, plots,
  regression, correlation, t-tests, and ANOVA.

## Running the Notebook

You can run `problems.ipynb` in three ways. 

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
   and confirm that all cells execute without errors.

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

`powershell
python -m notebook`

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

1. Summarises petal lengths and assesses their normality, overall and by
   species.
2. Relates petal length and width with Pearson correlation and linear
   regression, overall and by species.
3. Compares each pair of species with t-tests on petal length and width.
4. Compares all three species with one-way ANOVA and Tukey's HSD.

## Key Findings

- Petal lengths are only approximately normal within each species, not
  across the combined dataset.
- Petal length and width are very strongly correlated.
  Within species the correlation is weaker.
- t-tests, ANOVA, and Tukey's HSD all agree: the three species differ
  significantly in both petal length and petal width.

## Notes and Limitations

- The dataset is downloaded at runtime, so an internet connection is needed.
- The sample is small (150 flowers) and observational, so results describe
  associations should not be over-generalized.

## Support

If anything in the notebook is unclear, or something doesn't run as
expected, I'd be happy to hear from you - just open an issue on the
[GitHub issue tracker](https://github.com/CGiardino/applied-statistics/issues),
and I'll get back to you.

## License

This project is released under the [MIT License](./LICENSE).

## Maintainer and Contributions

I'm [Carmine Giardino](https://github.com/CGiardino), and I created and
maintain this repository as my submission for the Applied Statistics module
at [Atlantic Technological University (ATU)](https://www.atu.ie/), Ireland.
Since this is a graded piece of coursework I can't accept external
contributions, but feedback and suggestions through the issue tracker are
always welcome.

Note: this README.md file was generated with the help of an AI assistant ([link](https://chatgpt.com/s/cx_6b185fb4800881918210f20411a497fe)).
