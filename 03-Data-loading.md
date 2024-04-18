## Data loading

Since the RuleMiner tool is used to generate rules based on datasets
loaded into the application, in order to get started the user must load
the dataset for which rule will be generated.  
The user can either load the data while adding a new project (the next
steps of the wizard that supports adding a new project) or add it to an
existing project using the Add **New Dataset** button, and then go
through the same steps of the wizard - **Choose File, Data Format,
Column Configuration** and **Dataset Information**.

![](./images/media/image6.png)

### Step Choose file

In the **Choose File** step, the user can either point to a data file or
drag and drop a data file (dataset) using the drag\&drop mechanism.

![](./images/media/image8.png)

**Note** that the current version of the software only allows loading
CSV files. If the user has only an XLSX file, then from MS Excel, use
the **File\> Save As** option, and from the list of available types,
select the **UTF-8 (comma-separated) CSV file (\*.csv)** option.

At the same time, note that in the case described above, the separator
will be a semicolon.

![](./images/media/image10.png)

After pointing or dragging the file, press the **Next** button to move
to the next wizard window.

### Step Data format

In the **Data Format** step, the user must specify basic information
regarding the data file to be loaded:

1.  **Does the file have a header?** - a tag indicating whether column
    headers are placed in the first row of the file. If this option is
    checked, then automatically the values from the first row will
    become column names, if not, then the column names will be created
    automatically as 0,1,..., N-1; where N is the number of columns.

2.  **Choose encoding** - the code page of the file UTF-8.

**Note**: It is required that the CSV file has UTF-8 encoding.

3.  **Separator** - a character that separates consecutive columns, in
    CSV files it is usually  
    a comma or semicolon.

4.  **Decimal value** - a character that separates values in
    floating-point numbers, such as 1.23 (then select a period ”.”) or
    1,23 (then select a comma “,”).

**Note**: If a comma is selected and the delimiter is also a comma,
floating point values should be passed in quotation marks.

5.  **Missing values**- specifies which character indicates missing
    (unknown) values. In some datasets, missing values are marked, for
    example, as a question mark "?" - in such a situation, a question
    mark should be placed in the field. If the user does not enter
    anything, only empty values are considered as missing values.

Using the **Previous** button, the user can go back to the previous step
of the wizard. The **Preview** table presents the first nine rows from
the collection and the header.

After completing the required information, the user should press the
**Next** button to proceed to the next wizard window.

![](./images/media/image11.png)

### Step Configure columns

In the **Column Configuration** step, the user should specify basic
information regarding the loaded columns.

The user can choose what type the preset column is:

  - **Numeric -** dedicated to integers and floating-point numbers**,**

  - **Categorical -** dedicated to character and logical fields**.**

From the drop-down list, the user can select the **decision column**.

**Note**: If there is a "class" name in the header, in the case of
classification, such a column will automatically be set as a decision
attribute.

**Note:** Once the dataset has been loaded, the column type can no
longer be changed. If you want to change the column type to a different
one, you need to load the dataset again and set the appropriate type for
the indicated column in the Column Configuration step.

By using the **Previous** button or selecting the previous step number
in the progress bar, the user can go back to the previous step of the
wizard. By selecting another number, one can go back to one of the
previous steps.

After completing the required information, the user should press
**Next** to proceed to the next window.

![](./images/media/image12.png)

### Step Dataset information

In the **Dataset Information** step, the user should specify the name of
the loaded dataset.

On the window, the user must:

  - Fill the **Dataset Name** field,

  - Fill the **Dataset Description** field**.**

**By using the Previous** button or selecting the previous step number
in the progress bar, the user can go back to the previous step of the
wizard. By selecting another number, one can go back to one of the
previous steps.

![](./images/media/image13.png)

After filling in the required information, in order to save the project
together with the loaded collection or the collection itself, the user
should press the **Save** button.

After pressing **Save,** an information about uploading the dataset
appears along with a request not to close the browser tab, while after
loading the data, the user is asked **if they want to open the
dataset**.

![](./images/media/image14.png)

When the **Open** button is pressed, the **Dataset** tab is opened,
otherwise (when the **Cancel** button is pressed) a blank page is
displayed. If data was loaded into an existing project, previously
opened tabs will be displayed.

![](./images/media/image15.png)

