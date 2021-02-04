Soundcast inputs and outputs come in a variety of data formats. Many are conventional text or Emme files, while some are stored in formats like HDF5 which work with Python. This section will describe how to efficiently interact with special file formats and large text files that are generally too large for analysis in Excel. There are many ways to work with this data, but these examples show how PSRC works with the data internally. 

# Working with Large Text-Based Files
There are many inputs and outputs that are simple text files, delimited by comma (CSV), whitespace, or tabs. Since Soundcast works at a highly disaggregate level of parcels and individual trips (over 15 million rows), these files can often be quite large. These large files often require merging operations (e.g., adding household information to trip records, parcel data to households, etc.) 

For these reasons, PSRC uses the Python library **Pandas** to work with almost all of the Soundcast data. Pandas allows users to quickly read and operate on text-based data much like one would in a sophisticated spreadsheet or in a database. Using Python for these operations has the added benefit of documenting procedures for repeatability and review. The following code snippets are provided to show examples of how the Pandas library is used to process some key input and output data. 

To use Python for these procedures, we recommend using either an IDE or **Jupyter notebooks**

Load the pandas library and apply the handle "pd"; any time pd appears in the code, it means we are using a component of the pandas library.

`import pandas as pd`

For this example we will load a set of standard outputs for households and persons. We will create a calculation of the number of households by income . Note that the file path specified should be a full path (e.g., 'C://user/soundcast/outputs/daysim/_households.tsv') to the file location or the IDE/script should be running from the Soundcast root directory (e.g., 'C://user/soundcast').  

`df_hh = pd.read_csv('outputs/daysim/_household.tsv', delim_whitespace=True)`
`df_person = pd.read_csv('outputs/daysim/_person.tsv', delim_whitespace=True)`