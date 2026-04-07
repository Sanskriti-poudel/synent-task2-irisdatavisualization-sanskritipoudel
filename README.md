Iris Dataset – Data Visualization & Feature Comparison

Problem Statement:

The objective of this task is to explore and visualize the Iris dataset to understand the relationships between different features. By using graphs like bar charts, histograms, and scatter plots, we aim to compare features and identify patterns that help distinguish between different flower species.

Dataset Details:

The dataset used is the Iris dataset, which contains measurements of iris flowers are as follows:
Id – Unique identifier
SepalLengthCm – Length of sepal
SepalWidthCm – Width of sepal
PetalLengthCm – Length of petal
PetalWidthCm – Width of petal
Species – Type of iris flower
Iris-setosa
Iris-versicolor
Iris-virginica

Approach:

1. Data Loading
Imported required libraries like pandas and matplotlib
Loaded dataset using read_csv()
2. Data Visualization
Bar Chart: Used to show the count of each species
Histogram: Used to understand distribution of sepal length
Scatter Plot: Used to compare relationships between features (e.g., sepal length vs petal length)
3. Feature Comparison
Compared sepal features and petal features
Observed how different features behave across species
Used scatter plots to visualize separation between species

Results:

Bar chart showed that all species are fairly balanced
Histogram revealed how values are distributed across features
Scatter plot showed a strong relationship between petal length and petal width
Petal features clearly separate the species, while sepal features overlap
