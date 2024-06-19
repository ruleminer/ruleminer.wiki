## Data loading

Since the RuleMiner tool is used to generate rules based on datasets
loaded into the application, in order to get started the user must load
the dataset for which rule will be generated.  
The user can either load the data while adding a new project (the next
steps of the wizard that supports adding a new project) or add it to an
existing project using the Add **New Dataset** button, and then go
through the same steps of the wizard - **Choose File, Data Format,
Column Configuration** and **Dataset Information**.

![Steps of adding a dataset.](https://github.com/ruleminer/ruleminer/assets/18016634/b41392c5-123b-4ec5-97fc-613fa2decbd1)


### Step _Choose file_

In the **Choose File** step, the user can either point to a data file or
drag and drop a data file (dataset) using the drag\&drop mechanism.

![File upload](https://github.com/ruleminer/ruleminer/assets/18016634/c28d38d8-e27b-4a28-b547-2a342c85510f)

**Note**: the current version of the software only allows loading
CSV files. If the user has only an XLSX file, then from MS Excel, use
the **File\> Save As** option, and from the list of available types,
select the **UTF-8 (comma-separated) CSV file (\*.csv)** option.

At the same time, note that in the case described above, the separator
will be a comma.

![Uploaded CSV file.](https://github.com/ruleminer/ruleminer/assets/18016634/280e9b70-391f-4802-8fd3-261bdc21d9e4)

After pointing or dragging the file, press the **Next** button to move
to the next wizard window.

### Step _Data format_

In the **Data Format** step, the user must specify basic information
regarding the data file to be loaded:

1.  **Does the file have a header?** - a tag indicating whether column
    headers are placed in the first row of the file. If this option is
    checked, then automatically, the values from the first row will
    become column names. If not, then the column names will be created
    automatically as 0,1,..., N-1, where N is the number of columns.

2.  **Choose encoding** - the code page of the file UTF-8.

**Note**: It is required that the CSV file has UTF-8 encoding.

3.  **Separator** - a character that separates consecutive columns in
    CSV files. It is usually a comma or semicolon.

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

![Data format configuration window.](https://github.com/ruleminer/ruleminer/assets/18016634/9b995fdd-7f58-4713-ae70-c00432dd82e2)

### Step _Column configuration_

In the **Column configuration** step, the user should specify basic
information regarding the loaded columns.

The user can choose what type the preset column is:

  - **Numerical** - dedicated to integers and floating-point numbers,

  - **Nominal** - dedicated to character and logical fields.

From the drop-down list, the user can select the **decision column**.

**Note**: If there is a "class" name in the header, in the case of
classification, such a column will automatically be set as a decision
attribute.

**Note:** Once the dataset has been loaded, the column type can no
longer be changed. If you want to change the column type to a different
one, you must load the dataset again and set the appropriate type for
the indicated column in the Column Configuration step.

By using the **Previous** button or selecting the previous step number
in the progress bar, the user can go back to the previous step of the
wizard. By selecting another number, one can go back to one of the
previous steps.

After completing the required information, the user should press
**Next** to proceed to the next window.

![Column configuration window.](https://github.com/ruleminer/ruleminer/assets/18016634/5afbf597-92d3-4b9d-b076-534c4bfed2b9)

### Step _Dataset information_

In the **Dataset Information** step, the user should specify the name of
the loaded dataset.

On the window, the user must:

  - fill the **Dataset name** field,

  - fill the **Dataset description** field.

By using the **Previous** button or selecting the previous step number
in the progress bar, the user can go back to the previous step of the
wizard. By selecting another number, one can go back to one of the
previous steps.

![Dataset information window](https://github.com/ruleminer/ruleminer/assets/18016634/425a38fd-0688-4ae7-ae6e-378124982887)

After filling in the required information, in order to save the project
together with the loaded dataset or the dataset itself, the user
should press the **Save** button.

After pressing **Save**, the project with a dataset will be shown in the RuleMiner application.

![New project and an uploaded dataset.](https://github.com/ruleminer/ruleminer/assets/18016634/7bcfe8bf-96b2-48e8-8d14-eaaa03480cc4)