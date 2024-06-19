## View and analysis of the dataset

After selecting a dataset on the main window, the following tabs are visible in the dataset view:

  - **Dataset** - a preview of **the dataset**,
  - **Dataset statistics** - view the statistics of a dataset,
  - **Charts** - correlation matrix, graph for numerical attributes and nominal attributes.

![Dataset window.](https://github.com/ruleminer/ruleminer/assets/18016634/03fc63ce-4699-4f78-adaf-5419fe30078d)

### Dataset tab

On the **Dataset** tab, the user can view the entire dataset they have loaded. If the whole dataset does not fit on one screen, pagination will be applied. The user can also specify how many rows to fit on one page (5/10/20/50).

For each set, the number of columns and rows are displayed.

![Dataset view.](https://github.com/ruleminer/ruleminer/assets/18016634/8114ca8e-0301-45c2-852d-a793fb111fa2)

Using standard mechanisms, i.e., sorting, the user can view the contents of the loaded dataset. With filtering, they can limit the range of data shown, and with the **Show column selection** option, they can include/exclude the columns of their choice.

![Column chooser](https://github.com/ruleminer/ruleminer/assets/18016634/40caa455-30cd-4ede-a55a-024036f9d435)

The dataset prepared this way can be saved as a separate dataset using the **Save the filtered dataset** option.

![](./images/media/image20.png)

The user can enable sorting by one column by clicking on the header of the selected column. To turn off sorting, select **Clear Sorting**.

![obraz](https://github.com/ruleminer/ruleminer/assets/18016634/b80b47c9-1469-43c2-b525-d8a9c029c183)

To use the filtering option, click the magnifying glass icon located below the column header. Depending on the type of column, different filtering options are available.

![Filtering options for nominal column.](https://github.com/ruleminer/ruleminer/assets/18016634/19908a01-f2b7-4acb-a88f-f17e44f71fe6) 
![Filtering options for numerical column.](https://github.com/ruleminer/ruleminer/assets/18016634/9a37ea34-de99-4b43-b8fb-4bcf2a2d241e)

In addition, the user can classify the selected row using the **Classify** option available from the context menu. After selecting this option, the user is taken to the **Classify** tab available within
the previously selected ruleset.

![Classify option from the context menu.](https://github.com/ruleminer/ruleminer/assets/18016634/503b0e40-3626-4b60-8db5-ad0663b265a6)

**Note:** This option is applicable only if a ruleset has been prepared for the dataset.

### Statistics tab

The **Dataset statistics** tab provides some basic information about the loaded dataset:

  - the name and description of the dataset,

  - information about the dataset - the number of columns and rows,

  - numerical attribute information including:

      - attribute name,

      - the average value of a given attribute,

      - the maximum value of a given attribute,

      - the minimum value of a given attribute,

      - the number of missing values, which means - for how many rows the value for a given attribute is not specified,

  - nominal attribute information, including:

      - attribute name,

      - the number of missing values, which means - for how many rows the value for a given attribute is not specified,

      - mode - the most numerous value,

      - a list of unique values of a given attribute.

![Datasets statistics tab.](https://github.com/ruleminer/ruleminer/assets/18016634/ce4d4cff-2511-42df-ad99-14432a40c2de)

### Charts tab

On the **Charts** tab, the user can see:

  - Correlation matrix,
  - Histogram for numeric attributes, with the ability to specify how many intervals it should be divided into,
  - A nominal attribute chart showing the number of occurrences of a given attribute value.

![Charts tab.](https://github.com/ruleminer/ruleminer/assets/18016634/53b22985-01b3-48bb-979c-13b2c5368504)

A **correlation matrix** is used to analyze the relationship between the various characteristics in this dataset. It is a square matrix in which each cell contains the correlation coefficient between two characteristics.

Correlation in the context of a correlation matrix measures the strength and direction of the relationship between two variables. Correlation values can range from -1 to 1:

  - A value of 1 indicates a perfect positive correlation, meaning that the two traits grow with each other.

  - A value of -1 indicates a perfect negative correlation, meaning that when one characteristic increases, the other decreases.

  - A value of 0 means there is no correlation between features.

Correlation matrix analysis is helpful in data mining because it can identify relationships between features. In the case of machine learning, it can help select features for modeling,
eliminating redundant features, identifying highly correlated features, and understanding which features impact the target variable (class) most.

To summarise, a correlation matrix for a dataset provides an understanding of the relationships between features, which can be vital during data analysis and the process of creating predictive models.

An example of the correlation matrix:

![Correlation matrix.](https://github.com/ruleminer/ruleminer/assets/18016634/1a9fc8c8-ac40-4e50-8ee6-bae814be94c7)

A **histogram for numeric attributes** is a data visualization tool used in data mining. This type of graph presents the distribution of numeric values in a given dataset by dividing the values into a certain number of intervals (bins) and presenting the number of cases that fall within each.

The main features of the histogram for numeric attributes are:

  - **Data distribution**: A histogram allows you to visualize how the data is distributed around different numerical values. This can provide information about the central tendency of the data and its dispersion.

  - **Anomaly detection**: A histogram can help identify unusual or outlier numerical values that may represent anomalies or errors in the data. Such values can be important for data analysis and the modelling process.

  - **Distinguishing between classes**: For classification, histograms can help you understand how attribute values are distributed for different classes. This can be useful in identifying important features for distinguishing between classes.

  - **Feature selection**: Histograms can also be used to select features for modeling. You can analyze which attributes have distributions of values, which are best differentiated between classes, or which have the largest range of values.

![A histogram for numeric attribute.](https://github.com/ruleminer/ruleminer/assets/18016634/9e32de28-a611-4786-8f31-e64610b72094)

A **graph for nominal attributes** is a data visualization tool used in data mining. This chart shows the distribution of nominal attribute values in a dataset by presenting the number of cases belonging to each category or class.

The main features of the chart for nominal attributes are:

  - **Class distribution**: the graph for nominal attributes allows you to see what categories or classes are present in the dataset and how numerous each group is. This helps to understand the evenness or imbalance of classes in the data.

  - **Detecting class imbalance**: Graph analysis for nominal attributes can help to detect class imbalance, that is, an uneven distribution of cases between different categories. This is important because class imbalance can affect the quality of a model, especially for classification algorithms.

  - **Analysis of category distribution**: Graphs for nominal attributes allow you to compare the number of cases in each category and identify any differences in distribution between classes. This can help to identify important features for classification.

  - **Selection of relevant features**: Analyzing charts for nominal attributes can also help select appropriate modeling features. You can analyze which categories have the most significant impact on class membership or which categories have the greatest differences between classes.

![A graph for nominal attributes.](https://github.com/ruleminer/ruleminer/assets/18016634/661f25c2-456b-4554-a34e-fed37b36cc2c)

