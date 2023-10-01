# Analysis Steps
## 1. Data Importation
The code begins by importing necessary libraries and then uploading a CSV file containing the dataset. This is done using Google Colab's **'files.upload()'** method.

```python
import numpy as np
import matplotlib.pyplot as plt
from google.colab import files
import io
import pandas as pd
import re


data = files.upload()
```
## 2. Data Preprocessing
* The code contains a custom function **'custom_date_converter'** that handles date conversion. We changed the date format from **'01st Jan 88'** to **'01/01/1988'**. This function isn't utilized in the active code, but it's prepared to reformat date strings to a more standard format.
* Data is read into a pandas dataframe, **'df'.**
```python
# import pandas as pd         /// Pycharm (pip install pandas openpyxl)
# import re



# def custom_date_converter(date_str):
#     if not isinstance(date_str, str):
#         return date_str
#     """
#     Converting date string from format '01st Jan 88' to 'mm/dd/year'
#     """
#     # Replace st, nd, rd, th with ''
#     date_str = re.sub(r'(st|nd|rd|th)', '', date_str)
#     # Converting to datetime object
#     date_obj = pd.to_datetime(date_str, format='%d %b %y')
#     # Converting datetime object to desired format
#     return date_obj.strftime('%m/%d/%Y')

# file_path = 'Business_Dataset.xlsx'
# df = pd.read_excel(file_path, engine='openpyxl')

# # Checking if columns 'Release Date' and 'Last Update' exist
# if 'Release Date' in df.columns:
#     df['Release Date'] = df['Release Date'].apply(custom_date_converter)

# if 'Last Update' in df.columns:
#     df['Last Update'] = df['Last Update'].apply(custom_date_converter)

# # Saving modified dataframe back to Excel
# df.to_excel(file_path, index=False, engine='openpyxl')
```
## 3. Listing Games by Publisher
* We grouped the data by 'Publisher' and listed the games associated with each publisher.
* Displayed the publishers and their games.
```python
grouped = df.groupby('Publisher')['Game'].apply(list).reset_index()
for index, row in grouped.iterrows():
    print(f"Publisher: {row['Publisher']}")
    for game in row['Game']:
        print(f" - {game}")
    print("\n")
```
