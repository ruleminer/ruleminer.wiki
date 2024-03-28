## View (analysis) of the dataset

After selecting a dataset on the main window, the following tabs are
visible in the dataset view:

  - **Dataset** - a preview of **the dataset**,

  - **Dataset statistics (Dataset statistics)** - view the statistics of
    a dataset,

  - **Graphs** - correlation matrix, graph for numerical attributes and
    for nominal attributes.

![](./images/media/image15.png)

### Tab Dataset

On the **Dataset** tab, the user can view the entire dataset he has
loaded. If the entire collection does not fit on one screen, then
pagination will be applied. The user can also specify how many rows to
fit on one page (10/25/50).

For each set, the number of columns and the number of rows are
displayed.

![](./images/media/image16.png)

Using standard mechanisms, i.e. sorting, the user can view the contents
of the loaded data set. With filtering, he can limit the range of data
shown, and with the **Show column selection** option, he can exclude the
columns of his **choice.**

![](./images/media/image17.png)

![](./images/media/image18.png)

The data set prepared in this way can be saved as a separate data set -
using the **Save Filtered Data Set** option.

![](./images/media/image19.png)

The user has the option to enable sorting by one column by clicking on
the header of the selected column. To disable sorting, select **Clear
sorting**.

![](./images/media/image20.png)

To use the filtering option, use the "magnifying glass" located below
the column header. Depending on the type of column, other filtering
options are available, similar to the following windows:

![](./images/media/image21.png) ![](./images/media/image22.png)

In addition, the user can classify the selected row using the
**Classify** option available from the context menu. After selecting
this option, the user is taken to the **Classify** tab available within
the previously selected rule set.

**Note: This** option is applicable only if a rulebook has been prepared
for the data set.

### Statistics tab

**The Statistics** tab provides some basic information about the loaded
dataset:

  - The name and description of the collection,

  - Information about the dataset - the number of columns and rows,

  - Numerical attribute information, including:

      - Attribute name,

      - The average value of a given attribute,

      - The maximum value of a given attribute,

      - The minimum value of a given attribute,

      - The number of missing values, that is, for how many rows the
        value for a given attribute is not specified,

  - Nominal attribute information, including:

      - Attribute name,

      - The number of missing values, that is, for how many rows the
        value for a given attribute is not specified,

      - Mode - the most numerous value,

      - A list of unique values of a given attribute.

![](./images/media/image23.png)

### Charts tab

On the **Charts** tab, the user can see:

  - Correlation matrix,

  - Histogram for numeric attributes, with the ability to specify how
    many intervals it should be divided into,

  - A chart for nominal attributes that shows the number of occurrences
    of a given attribute value.

![](./images/media/image24.png)

**A correlation matrix** is used to analyze the relationship between the
various characteristics in this dataset. It is a square table in which
each cell contains the correlation coefficient between two
characteristics.

Correlation in the context of a correlation matrix measures the strength
and direction of the relationship between two variables. Correlation
values can range from -1 to 1:

  - A value of 1 indicates a perfect positive correlation, meaning that
    the two traits grow with each other.

  - A value of -1 indicates a perfect negative correlation, meaning that
    when one characteristic increases, the other decreases.

  - A value of 0 means there is no correlation between features.

Correlation matrix analysis is useful in data mining because it can
identify relationships between features. In the case of machine
learning, it can be useful for selecting features for modeling,
eliminating redundant features, identifying highly correlated features,
and to understand which features have the greatest impact on the target
variable (class).

In a nutshell, a correlation matrix for a dataset provides an
understanding of the relationships between features, which can be
important during data analysis and the process of creating predictive
models.

**A histogram for numeric attributes, on the** other hand, is a data
visualization tool used in data set mining. This type of graph presents
the distribution of numeric values in a given dataset by dividing the
values into a certain number of intervals (bins) and presenting the
number of cases that fall within each of these intervals.

The main features of the histogram for numeric attributes are:

  - **Data distribution**: A histogram allows you to visualize how the
    data is distributed around different numerical values. This can
    provide information about the central tendency of the data and its
    dispersion.

  - **Anomaly detection**: A histogram can help identify unusual or
    outlier numerical values that may represent anomalies or errors in
    the data. Such values can be important for data analysis and the
    modeling process.

  - **Distinguishing between classes**: For classification, histograms
    can help you understand how attribute values are distributed for
    different classes. This can be useful in identifying features that
    are important for distinguishing between classes.

  - **Feature selection**: Histograms can also be used to select
    features for modeling. You can analyze which attributes have
    distributions of values, which are best differentiated between
    classes, or which have the largest range of values.

![](./images/media/image25.png)

**A graph for nominal attributes** is a data visualization tool used in
data set mining. This type of chart is used to show the distribution of
nominal attribute values in a dataset by presenting the number of cases
belonging to each category or class.

The main features of the chart for nominal attributes are:

  - **Class distribution**: the graph for nominal attributes allows you
    to see what categories or classes are present in the dataset and how
    numerous each group is. This helps understand the evenness or
    imbalance of classes in the data.

  - **Detecting class imbalance**: Graph analysis for nominal attributes
    can help detect class imbalance, that is, an uneven distribution of
    cases between different categories. This is important because class
    imbalance can affect the quality of a model, especially for
    classification algorithms.

  - **Analysis of category distribution**: Graphs for nominal attributes
    allow you to compare the number of cases in each category and
    identify any differences in distribution between classes. This can
    help identify important features for classification.

  - **Selection of relevant features**: Analyzing charts for nominal
    attributes can also help select relevant features for modeling. You
    can analyze which categories have the greatest impact on class
    membership, or which categories have the greatest differences
    between classes.

![](./images/media/image26.png)

