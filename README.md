# Applied Statistics: Iris Dataset Analysis

A set of four applied statistics problems on Fisher's Iris dataset, solved in Python with Jupyter Notebook. This project was made for my college course on applied statistics.



The dataset has 150 flowers (50 each of *Iris setosa*, *Iris versicolor*, and *Iris virginica*). The analysis focuses on **petal length** and **petal width**, in centimeters.




## Problems Covered

| # | Topic | Methods |
|:-:|-------|---------|
| 1 | Descriptive statistics and normality | Mean, SD, histograms, Q-Q plots, Shapiro-Wilk test |
| 2 | Correlation | Pearson correlation, scatter plots |
| 3 | Hypothesis testing | Six Welch's t-tests |
| 4 | Analysis of variance | One-way ANOVA |

## Key Findings

### Problem 1: Descriptive Statistics and Normality
- Average petal length across all 150 flowers is **3.758 cm**. By species it is 1.462 cm for setosa, 4.260 cm for versicolor, and 5.552 cm for virginica.
- Petal lengths cluster by species, so one normal distribution does not describe the combined data well. Normality should be checked within each species.

### Problem 2: Correlation Between Petal Length and Width
- Petal length and width are very strongly correlated across all flowers (**r = 0.9629**).
- Within species the correlation is lower: setosa 0.3316, versicolor 0.7867, virginica 0.3221. The overall value is inflated by the size differences between species.

### Problem 3: Comparing Species Using t-Tests
- All six Welch's t-tests were significant (p < 0.001), so every species pair differs in both petal length and petal width.
- Average petal size increases from setosa to versicolor to virginica.

### Problem 4: Testing Differences Across Species with ANOVA
- Petal length: F(2, 147) = 1180.161, p ≈ 2.86 × 10⁻⁹¹.
- Petal width: F(2, 147) = 960.007, p ≈ 4.17 × 10⁻⁸⁵.
- At least one species mean differs for each measurement. The Problem 3 results show which pairs differ.




## Repository Structure

```
applied-statistics/
├── problems.ipynb   # Problem notebooks
├── AGENTS.md        
├── README.md
├── LICENSE          # MIT License
└── .gitignore
```



## Built With

- Python 3
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- SciPy


## Getting Started

You'll need Python, Jupyter, and the Iris dataset. The steps below walk through the setup.

### Prerequisites

- Python 3.9 or later
- Jupyter Notebook or JupyterLab
- The Iris dataset as `iris.csv`, with the columns `petal_length`, `petal_width`, and `species`. It is available from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/53/iris).

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/sarabDevOps/-applied-statistics.git
   cd ./-applied-statistics
   ```
2. Install the dependencies
   ```bash
   pip install pandas numpy matplotlib scipy jupyter
   ```
3. Place `iris.csv` in the same folder as the notebook.
4. Launch Jupyter
   ```bash
   jupyter notebook
   ```

## Usage

Open `problems.ipynb` and run the cells from top to bottom. Each problem loads its own data, so the problems can be run independently. The notebook looks for `iris.csv` in the same folder first. If yours is stored elsewhere, change the `DATA_PATH` variable in the data-loading cell.

Each problem in the notebook includes its own methodology, discussion, and references.


## About the Course

- **Course:** [Applied Statistics]
- **Instructor:** [Dr. Ian McLoughlin]
- **Semester:** [Winter 26/27]



## Author

[Sarabjeet](https://github.com/sarabDevOps)


## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
