Welcome, this page shows the steps to load the data collection into the prototype notebook.  

# Load with Function

Use the `load_data_collection()` to load all the files:

```
real_data_collection = load_data_collection(#your_files_directory)
```  
- Input: `str`, folder name of where all your relational CSV files are stored.
- Output: `dict`, a dictionary that stores loaded `Pandas` `dataframe`s objects for each CSV files.
- Notes: as mentioned in the 'Getting Started' page, since the notebook benchmarks with the *SDV* algorithms, **'.csv'** extensions of the files are **required for the *SDV* package to work**.  

After loading the files, the output dictionary should have structure similar to below:
```
{
    'table1' : table1_df_obj,
    'table2' : table2_df_obj,
    ......
}
```

# Manual Data Loading  
If you somehow don't like using the function, you can load the data files into a similar dictionary as long as they have the same structure as the output dictionary shown in the previous step.  

---
Continues on the 'Load Metadata and Relationships' page.