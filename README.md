# Sleep Data — Exploratory Data Analysis (EDA)

An exploratory data analysis of `sleep_data.csv` looking at how sleep duration, sleep quality, stress levels, and age relate to one another.

## Tools Used
* **Python**
* **pandas** — loading, cleaning, and grouping data
* **seaborn & matplotlib** — data visualization

## Key Visualizations
* **Sleep Duration Distribution:** Histogram with a KDE curve showing how sleep hours are distributed across the dataset.
* **Sleep Duration by Age Group:** Boxplot comparing sleep duration across age ranges (`25-34`, `35-44`, `45-54`, `55-64`).
* **Correlation Heatmap:** Matrix highlighting relationships between numeric variables like sleep duration, sleep quality, stress level, and physical activity.

## Key Takeaways
* **Sleep Duration & Quality (`r = 0.88`):** Strong positive correlation — longer sleep aligns closely with higher sleep quality.
* **Stress & Sleep Quality (`r = -0.90`):** Strong negative correlation — higher stress levels align with lower sleep quality.
* **Stress & Sleep Duration (`r = -0.81`):** Higher stress tends to go hand-in-hand with fewer hours of sleep.
* **Physical Activity & Stress (`r = -0.03`):** Almost no linear relationship in this dataset.

## How to Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/desmondgn/Exploratory-Data-Analysis-Project-Sleep-Study.git)
