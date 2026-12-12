# Car Data – Exploratory Data Analysis (EDA)

## Project Overview
This project performs exploratory data analysis on a vehicle dataset. It examines car manufacturers, models, prices (MSRP), engine specifications, fuel economy, transmission types, vehicle styles, and other vehicle characteristics. The notebook uses summary statistics, data-quality checks, feature creation, and visualizations to identify patterns in the dataset.

## Objectives
- Understand the structure and characteristics of the car dataset.
- Identify duplicate records and missing values.
- Apply selected missing-value handling strategies.
- Create derived fields such as **Average MPG** and **Price Segment**.
- Compare prices and vehicle characteristics across manufacturers and categories.
- Explore relationships between horsepower, price, and fuel economy.
- Present selected charts together in an EDA dashboard.

## Project Files
| File | Description |
|---|---|
| `Car.ipynb` | Main Jupyter Notebook containing the complete EDA workflow. |
| `data.csv` | Car dataset used by the notebook. |

## Technologies and Libraries
- Python
- Jupyter Notebook
- Pandas – data loading and manipulation
- NumPy – numerical operations
- Matplotlib – data visualization
- Seaborn – statistical charts
- KaggleHub – optional dataset download in the first notebook section

## Dataset
The notebook loads `data.csv` and uses fields including `Make`, `Model`, `Year`, `MSRP`, `Engine HP`, `Engine Cylinders`, `Engine Fuel Type`, `city mpg`, `highway MPG`, `Vehicle Style`, `Transmission Type`, `Number of Doors`, `Vehicle Size`, and drivetrain information.

The notebook also contains an optional KaggleHub download step for the CooperUnion car dataset. The download cell currently includes a machine-specific Windows destination path. If you already have `data.csv` in this folder, you can skip that cell and load the local file.

## Analysis Workflow
1. Import the required Python libraries.
2. Load and preview the dataset; inspect dimensions, columns, data types, and descriptive statistics.
3. Check duplicate records and missing values.
4. Handle selected missing values using manufacturer-wise median/mode values and an `Unknown` category where appropriate.
5. Leave the noted Tesla Model S horsepower values missing rather than filling them with an unsupported estimate.
6. Create `Average MPG` and categorize MSRP into Budget, Mid-range, Premium, and Luxury segments.
7. Explore price distributions, manufacturer comparisons, yearly price trends, vehicle styles, transmission, doors, cylinders, vehicle size, fuel type, and drivetrain.
8. Examine relationships such as horsepower vs. price and horsepower vs. fuel economy, and review numerical correlations.
9. Build a compact dashboard from selected charts and write conclusions based on the results.

## How to Run
1. Install Python 3 and Jupyter Notebook (or use JupyterLab/VS Code).
2. Open a terminal in this project folder.
3. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn kagglehub jupyter
   ```
4. Start Jupyter:
   ```bash
   jupyter notebook
   ```
5. Open `Car.ipynb` and run the cells from top to bottom.

## Important Notes
- Keep `data.csv` in the same folder as `Car.ipynb`, or update the CSV path in the notebook.
- The optional KaggleHub cell uses a hard-coded local Windows path; change it to your own destination or skip the download if the CSV is already present.
- Some missing values are intentionally retained where the notebook explains that a reliable value cannot be inferred.
- This is an exploratory analysis project, not a car-price prediction model.
