# Working-With-Csv
The read_csv() function in Pandas is used to load CSV files into a DataFrame. It provides many parameters that allow you to customize how data is imported, cleaned, and structured.

Workflow
CSV File → read_csv() → DataFrame → Analysis

Basic Syntax
import pandas as pd
df = pd.read_csv("file.csv")

Parameters Explained
 1. sep

Defines delimiter used in file.

pd.read_csv("data.csv", sep=";")

 2. names

Assign custom column names.

pd.read_csv("data.csv", names=["ID","Name","Marks"])

 3. index_col

Sets a column as index.

pd.read_csv("data.csv", index_col="ID")

 4. header

Specifies row used as column names.

pd.read_csv("data.csv", header=1)

 5. usecols

Loads only selected columns.

pd.read_csv("data.csv", usecols=["Name","Marks"])

 6. skiprows

Skips rows from top.

pd.read_csv("data.csv", skiprows=2)

 7. nrows

Reads limited number of rows.

pd.read_csv("data.csv", nrows=5)

 8. encoding

Specifies file encoding.

pd.read_csv("data.csv", encoding="utf-8")

 9. dtype

Defines data type for columns.

pd.read_csv("data.csv", dtype={"Age":int})

 10. parse_dates

Converts column to datetime.

pd.read_csv("data.csv", parse_dates=["Date"])

 11. converters

Applies function to column values.

pd.read_csv("data.csv", converters={"Name":str.upper})

 12. na_values

Defines custom missing values.

pd.read_csv("data.csv", na_values=["NA","?"])

 13. chunksize

Reads file in parts (useful for large datasets).

for chunk in pd.read_csv("data.csv", chunksize=1000):
    print(chunk.head())

Complete Example

import pandas as pd

df = pd.read_csv(
    "data.csv",
    sep=",",
    names=["ID","Name","Age","Date"],
    header=0,
    index_col="ID",
    usecols=["ID","Name","Age"],
    skiprows=1,
    nrows=10,
    dtype={"Age":int},
    parse_dates=["Date"],
    na_values=["NA","?"]
)

print(df.head())

When to Use These Parameters
 Situation	Parameter
 Different delimiter	sep
 Custom headers	names
 Select columns	usecols
 Large file	chunksize
 Fix data types	dtype
 Handle missing values	na_values


After learning read_csv() you can:
 Import datasets efficiently
 Clean data while loading
 Optimize performance
 Handle large datasets

Author
 Syed Anas
