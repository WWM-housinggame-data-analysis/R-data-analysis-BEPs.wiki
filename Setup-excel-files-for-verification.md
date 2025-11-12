## GameSession data
Download the session data from the administration site and unzip the file locally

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