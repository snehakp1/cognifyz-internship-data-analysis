# cognifyz-internship-data-analysis
# Data Analysis of Restaurant Data

This project involves a comprehensive analysis of a restaurant dataset to gain insights into the food industry. It was conducted as part of a data analysis internship with Cognifyz Technologies. The objective is to perform various analytical tasks and extract meaningful information from the dataset.

## 1. Problem Statement

The goal of this project is to analyze a restaurant dataset and perform tasks across multiple levels. For this project, the following tasks were completed:

### Task 1: Top Cuisines
- Identify the top three most popular cuisines based on the number of restaurants serving them.
- Calculate the percentage of restaurants that serve each of these top cuisines.

### Task 2: City Analysis
- Determine the city with the highest number of restaurants.
- Calculate the average restaurant rating for each city.
- Identify the city with the highest average rating.

### Task 3: Price Range Distribution
- Visualize the distribution of restaurants across different price ranges using a histogram or bar chart.
- Calculate the percentage of restaurants in each price range category.

### Task 4: Online Delivery
- Calculate the percentage of restaurants that offer online delivery services.
- Compare the average ratings of restaurants with and without online delivery


## 2. Dataset Details

The analysis was performed on a CSV file named `Dataset.csv`, which contains information about various restaurants. Key columns include:

- **Restaurant ID**: Unique identifier for each restaurant
- **Restaurant Name**: Name of the restaurant
- **Country Code**: Country code of the restaurant
- **City**: City where the restaurant is located
- **Address**: Full address of the restaurant
- **Cuisines**: List of cuisines offered
- **Average Cost for two**: Average cost for a meal for two
- **Has Table booking**: Yes/No flag indicating table booking availability
- **Has Online delivery**: Yes/No flag indicating online delivery availability
- **Price range**: Categorical value (1-4) representing price level
- **Aggregate rating**: Overall user rating
- **Rating text**: Text description of the rating
- **Votes**: Number of votes received

## 3. What I Did

### Data Preprocessing
- Loaded the dataset into a pandas DataFrame.
- Checked for missing values, duplicates, and data type inconsistencies.
- Cleaned the data to ensure accuracy for analysis.

### Task-Specific Analysis

**Top Cuisines**
- Split the `Cuisines` column to count individual cuisines.
- Identified the top three most frequent cuisines.
- Calculated the percentage of restaurants serving each top cuisine.

**City Analysis**
- Grouped restaurants by `City` to count the number of restaurants per city.
- Calculated the average `Aggregate rating` for each city.
- Determined the city with the highest average rating.

**Price Range Distribution**
- Counted restaurants in each `Price range` category (1-4).
- Visualized the distribution using a bar chart.
- Calculated the percentage of restaurants in each price range.

**Online Delivery**
- Counted restaurants offering online delivery (`Has Online delivery = Yes`).
- Calculated the percentage of restaurants with online delivery.
- Compared average ratings between restaurants with and without online delivery.

## 4. Tools and Libraries
- Python 3
- pandas
- matplotlib / seaborn (for visualization)
- Jupyter Notebook

## 5. Conclusion
This analysis provided insights into popular cuisines, city-wise restaurant distribution, price range trends, and online delivery services in the dataset. These insights can help businesses and customers understand trends in the restaurant industry.
