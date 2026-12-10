# Iris Dataset Analysis using Python and SQL Server

## Project Overview
This project focuses on analyzing the Iris Flower Dataset using Python, Pandas, SQL Server, and Matplotlib. The dataset is loaded into Pandas, stored in SQL Server, and analyzed using SQL queries. Visualizations are created to understand the differences between three Iris flower species.

## Dataset Details
- **Dataset Name:** Iris Flower Dataset
- **Source:** UCI Machine Learning Repository
- **Dataset Link:** https://archive.ics.uci.edu/dataset/53/iris
- **Total Records:** 150
- **Total Columns:** 5

### Dataset Columns

| Column Name | Description |
|---|---|
| sepal_length | Length of the sepal in cm |
| sepal_width | Width of the sepal in cm |
| petal_length | Length of the petal in cm |
| petal_width | Width of the petal in cm |
| class | Species of the Iris flower |

## Technologies Used
- Python
- Google Colab / Jupyter Notebook
- Pandas
- Matplotlib
- SQL Server Express
- SQL Server Management Studio (SSMS)
- PyODBC / SQLAlchemy

## Project Steps
1. Selected the Iris Flower Dataset from UCI.
2. Loaded the dataset using Pandas.
3. Displayed the first five rows using `df.head()`.
4. Checked dataset dimensions using `df.shape`.
5. Connected Python with SQL Server.
6. Stored the dataset in SQL Server.
7. Retrieved data using SQL queries.
8. Created charts using Matplotlib.
9. Analyzed the results and observations.

## SQL Analysis
SQL queries are used to retrieve and analyze Iris flower data, including species-wise records and average measurements.

## Visualizations
- Sepal Length vs Sepal Width
- Petal Length vs Petal Width
- Species-wise flower comparison

## Key Findings
1. Iris-setosa has smaller petal measurements compared to the other species.
2. Iris-versicolor has medium-sized petal measurements.
3. Iris-virginica has the largest petal measurements.
4. Petal measurements help distinguish the three Iris flower species.
5. Python and SQL Server make data storage and analysis easier.

## Project Structure
```text
Iris-Dataset-Analysis/
│
├── Iris_Dataset_Analysis.ipynb
├── README.md
└── dataset_link.txt
```

## How to Run
1. Clone or download this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Install the required Python libraries.
4. Configure your SQL Server connection.
5. Run all notebook cells.
6. View the SQL query results and visualizations.

## Author
**Abinesh**

## License
This project is created for educational and learning purposes.
