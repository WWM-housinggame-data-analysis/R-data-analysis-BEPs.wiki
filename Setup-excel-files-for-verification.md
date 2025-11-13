## Data analysis folder structure
`Datasets: Raw data downloaded from the survey or game website`

`Scripts_githubcoder: Raw data downloaded from the survey or game website`

`> functions: code common elements for the data analysis`

## Database rules
* Database tables do not change name
* Rename database id columns with the alias from the table to avoid id ambiguity. For example, player table **p_id**
* Rename database added columns with the alias from the table it comes from. For example, **code** comes from the player table **p_code**
## Coding rules
Data names indicate the data type for data analysis as prefix
* var_: data variables
* col_: data columns
* df_: dataframes
* calculated_:
### Combine_csvs_to_excel 
Illustrates how the function works for one data folder from the session
* If libraries are not running, run in the R console the command install.packages("library in the file")
* Get the path of the current script (works in RStudio)
* Define the dynamic folder name (change as needed)
* List all CSV files in the folder
* Create a new Excel workbook
* Add each CSV file as a separate sheet
* Save the Excel file in the same directory as the script
### Combine_csvs_to_excel_function
Makes a function out of the above script

### Read_dataset_files
Read the database folder to create accordingly the dataframes
* Get the path of the current script (works in RStudio)
* Set folder path dynamically
* List all CSV files in the folder
* Make sure dataset folder exists
* Read all CSVs into a list
* Optionally, name each list element by its file name (without extension)