# Pandas: Not Just Cute Animals

insert image

## 1) Importance and Use Cases
Pandas is an essential Python library designed for efficient data manipulation and analysis. Its versatility extends across various domains, including finance, healthcare, research, and especially sensor data. It is especially useful in sensor data because it allows for data cleaning, exploration, visualization, and statistical analysis. Because it excels in handling structured data, sensor data like IMU data can be easily analyzed and processed for gesture classification.


## 2) Background
Pandas is an open-source Python library that provides high-performance, easy-to-use data structures and data analysis tools. In 2008, Wes McKinney, while working at AQR Capital Management, created this tool and then later released it to the public in 2009. He chose the name "Pandas" as a short form for "Panel Data". 'Panel Data’ describes data sets that include observations over multiple time periods.


### Key Features of Pandas:

insert image

***DataFrame:*** The primary data structure used in Pandas is called a DataFrame. It is a two-dimensional labeled data structure with rows and columns, similar to an Excel spreadsheet.

***Series:*** Each of the columns in the Pandas Dataframe can be labeled as their own Series.
Data Cleaning:  Pandas offers tools for handling missing data, removing duplicates, and transforming data.

***Data Manipulation:*** Pandas provides a wide range of functions for data manipulation, including merging, reshaping, slicing, indexing, and filtering data. Some of which we will go over in this tutorial

***Integration:*** Pandas seamlessly integrates with other Python libraries, such as Matplotlib for visualization and scikit-learn for machine learning. This integration is one of the many reasons why Pandas is useful for sensor data and gesture classification.

***Active Community:*** As an open-source library, there is a huge community ready to answer questions and many examples on the web for common use cases.

***Input/Output:*** Pandas supports reading and writing data from various file formats, including CSV, Excel, SQL databases, JSON, and HTML.


Insert image


## 2) Installation
Installation is straightforward using pip, Python's package manager:

```pip install pandas```


## 3) Simple Tutorial
Let's start with a basic example to understand some of Pandas' capabilities:

In this example, we will create a Dataframe, populate entries, and then visualize it in different ways.

```python
import pandas as pd

# Create a DataFrame
data = {'Name': ['Greg', 'Sunay', 'Kia'],
        'Age': [20, 22, 21],
        'Gender': ['Male', 'Male', 'Male']}
df = pd.DataFrame(data)

# Display the first few rows of the DataFrame
print("DataFrame Head:")
print(df.head())

# Display basic information about the DataFrame
print("\nDataFrame Info:")
print(df.info())

# Descriptive statistics
print("\nDescriptive Statistics:")
print(df.describe())

# Accessing specific columns (series)
print("\nAccessing Specific Columns:")
print(df['Name'])

# Sorting by a column
sorted_df = df.sort_values(by='Age')
print("\nSorted DataFrame:")
print(sorted_df)

# Filtering rows based on condition
filtered_df = df[df['Age'] > 20]
print("\nFiltered DataFrame:")
print(filtered_df)

# Dropping columns
df.drop(columns=['Gender'], inplace=True)
print("\nDataFrame after dropping 'Gender' column:")
print(df)
```
**Explanation:** In this code block, we demonstrate several common Pandas functions:


***Creating a DataFrame:*** We create a DataFrame df from a dictionary data.

***Displaying DataFrame information:*** We use head() to display the first few rows, info() to get basic information about the DataFrame, and describe() to get descriptive statistics.

***Accessing specific columns:*** We access the 'Name' column using bracket notation. The same can be done for 'Age' and 'Gender'

***Sorting by a column:*** We sort the DataFrame by the 'Age' column using sort_values().

***Filtering rows based on condition:*** We filter the DataFrame to include only rows where the 'Age' is greater than 20. Once filtered, the DataFrame removes the rows that don't fit criteria.
Dropping columns: We drop the 'Gender' column from the DataFrame using drop().


## 4) Advanced Tutorial
Building upon the basics, let's explore more advanced features:

In this example, we will show specifically how to clean invalid data, export data, do statistical analysis, and combine different DataFrames.

```python
import pandas as pd

# Create a DataFrame
data = {'Name': ['Greg', 'Sunay', 'Kia', None],
        'Age': [20, None, 21, 24],
        'Gender': ['Male', 'Male', 'Male', 'Female']}
df = pd.DataFrame(data)
print("\nDataFrame with Missing Values:")
print(df)

# Handling missing values
# Filling missing values
df['Age'].fillna(df['Age'].mean(), inplace=True)
print("\nDataFrame after Filling Missing Values:")
print(df)

# Dropping rows with missing values
df = df.dropna()
print("\nDataFrame after Dropping Rest of Missing Values:")
print(df)

# Exporting Data
df.to_csv('geniuses.csv', index=False)  # Save DataFrame to a CSV file

# Group by gender and calculate average age
avg_age = df.groupby('Gender')['Age'].mean()
print("\nAverage Age by Gender:")
print(avg_age)

# Merging DataFrames
df1 = pd.DataFrame({'Name': ['Greg', 'Sunay', 'Kia'],
                    'Salary': [200000, 100000, 100000]})
merged_df = pd.merge(df, df1, on='Name')
print("\nMerged DataFrame:")
print(merged_df)

```

insert image

***Explanation:*** In this code block, we demonstrate some more advanced basic functions for data usage:


***Filling Missing Values:*** We can use many different statistical methods to fill data. The one used in this example was filling missing/invalid data with the average of all the valid data. Other options include the mode, a singular value, or random.

***Dropping Rows with Missing Values:*** If it doesn't make sense to fill the missing value, there is an option to completely remove that data point, we do so using the dropna() function.

***Exporting Data:*** The versatility of Pandas allow us to export the data created, modified, and analyzed by Pandas into many different formats. In this example we export the data to a .csv file that can be opened in Excel.

***Grouping and Calculating:*** To see total statistics of different types of data, we can group them by different features and then take the statistics of each of those groups. We can also simply find the statistics of each feature without grouping by removing .groupby()

insert image

***Merging:*** Sometimes we need to merge data from two different DataFrames. This can be a result of having two different sensor datas, two different spreadsheets, or even just two sets of the same data. The example shows how to merge data that have the same columns.


## 5) Advanced IMU Data Processing Tutorial
Let's explore advanced IMU data processing techniques using Pandas, assuming we have our own IMU data stored in a dictionary called IMU:


In this example we will go over populating a Pandas DataFrame with IMU data and doing simple data analysis on it such as averages, cleaning data, and sorting data.

```python
import pandas as pd

# Create DataFrame with past IMU Values (one instance of invalid gyroscope values)
data = {"time": [0,1,2,3],
        "ax": [0.1, None, 0.3, 0.4],
        "ay": [0.5, 0.6, 0.7, 0.8],
        "az": [1.0, 1.1, 1.2, 1.3],
        "gx": [10, 20, None, 40],
        "gy": [50, 60, None, 80],
        "gz": [100, 110, None, 130]}
imu_df = pd.DataFrame(data)


# Sample IMU data dictionary per one message from MQTT
IMU = { "time": 4,
        "ax": 0.1,
        "ay": 0.4,
        "az": 1.4,
        "gx": 18,
        "gy": 60,
        "gz": 140}

#Add one row of IMU values to DataFrame
imu_df.loc[len(imu_df)] = IMU

# Display DataFrame
print("IMU DataFrame:\n", imu_df)

# Filling in Missing Data
imu_df["ax"].fillna(imu_df["ax"].mean(), inplace=True)
print("Filling Missing Data:\n", imu_df)

# Removing Extra Invalid Data
imu_df.dropna(inplace=True)
print("Removing Extra Invalid:\n", imu_df)

# Finding Averages of Each Feature
feature_averages = imu_df.mean()
print("\nAverages of Each Feature:")
print(feature_averages)

# Finding Mode of Each Feature
feature_modes = imu_df.mode()
print("\nModes of Each Feature:")
print(feature_modes)

# Sorting by Highest Gyroscopic Rotation
sorted_df = imu_df.sort_values(by='gz', ascending=False)
print("\nDataFrame Sorted by Highest Z-Gyroscopic Rotation:")
print(sorted_df)

sorted_df = imu_df.sort_values(by='gy', ascending=False)
print("\nDataFrame Sorted by Highest Y-Gyroscopic Rotation:")
print(sorted_df)

sorted_df = imu_df.sort_values(by='gx', ascending=False)
print("\nDataFrame Sorted by Highest X-Gyroscopic Rotation:")
print(sorted_df)

```
**Explanation:** In this code snippet, we create a Pandas DataFrame imu_df from the IMU dictionary containing IMU sensor readings. Each Series in the DataFrame represents a sensor axis (ax, ay, az, gx, gy, gz), and the corresponding values are lists of sensor readings. The DataFrame provides a structured representation of the IMU data, facilitating further analysis and processing. In this example, we preprocessed the data by first filling in the invalid AX data with an average of the AX data, then removed any other rows with invalid data. Then to initiate gesture analysis, we found some statistics (averages and modes). Once we found those values of interest, we sorted based on highest rotational movement. All of these are examples of what can be done with sensor readings from IMU to pick and choose for gesture recognition.


## 6) Gesture Detection from Advanced IMU Data
Now, let's proceed with gesture detection from the advanced IMU data:


In this example we will detect a simple gesture of rotating the IMU from ~0 degrees to ~180 degrees on the Z axis within a window frame of 10 IMU readings. 

```python
import pandas as pd

# Window length
window_len = 10

# Create DataFrame with past IMU Values (one instance of invalid gyroscope values)
data = {"time": [0,1,2,3],
        "ax": [0.1, 0.2, 0.3, 0.4],
        "ay": [0.5, 0.6, 0.7, 0.8],
        "az": [.85, 1.1, 0.5, 0.2],
        "gx": [10, 20, 60, 40],
        "gy": [50, 60, 120, 80],
        "gz": [100, 110, 150, 130]}
imu_df = pd.DataFrame(data)

# Sample IMU data dictionary per one message from MQTT
IMU = { "time": 4,
        "ax": 0.1,
        "ay": 0.4,
        "az": -0.95,
        "gx": 18,
        "gy": 60,
        "gz": 140}

imu_df.loc[len(imu_df)] = IMU

# Removing Data based on Window
if imu_df.shape[0] > window_len:
    imu_df = imu_df.iloc[1:]

# Detect Gestures based on Threshold Crossing
gestures = []
in_gesture = False
start_index = None
for index, row in imu_df.iterrows():
    if row['az'] > 0.9 and not in_gesture:
        in_gesture = True
        start_index = row['time']
    elif row['az'] < -0.9 and in_gesture:
        in_gesture = False
        end_index = row['time']
        gestures.append((start_index, end_index))

# Output Detected Gestures
print("\nDetected Gestures:")
for gesture in gestures:
    print("Gesture from time ", start_index, " to ", end_index)
```
**Explanation:** In this segment, we define a threshold for gesture detection based on accelerometer readings along the z-axis (az). We iterate through the DataFrame to detect gestures by identifying threshold crossings within a certain time window. Detected gestures, represented by start and end indices, are then printed for further analysis or processing.


## 7) Conclusion:
Pandas is a spectacular data processing, cleaning, and storing library that can make it easy to manage large amounts of sensor data. With in-built methods to calculate averages, maximums, minimums, and frequencies of values, Pandas is the number one choice for sensor data combing. With a succint and easy to sort, clean, and export data, Pandas is also great for preprocessing data to be used in machine learning applications great for gesture recognition.


## 8) References:
https://en.wikipedia.org/wiki/Pandas_(software)

https://pandas.pydata.org/docs/user_guide/index.html#user-guide

https://pypi.org/project/pandas/

https://www.nvidia.com/en-us/glossary/pandas-python/

https://fabsta.github.io/blog/python/cheat%20sheet/2020/03/23/data-science-snippets.html


1063 words not including code.