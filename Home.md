# Installing the package

## Simplest Option - Follow these steps to install in your Rstudio:

1) install(devtools) in R studio 
    * install.packages("devtools")
    * library(devtools)
2) install package
    * install_github("tfettrow/analyze_nback_subject")

## Other Option - Follow these steps to install and allow updates through version control:
1) Point your Rstudio to Git.exe
2) copy the repository's https url for cloning
3) In Rstudio choose "File" "New Project"
4) Choose the "version control" option and insert the repository url

# Using the functions in R
This function is very rigid in expecting specific folder structure and file names!
## Folder Structure and File Names (see [Crunch Shell Scripts repo](https://github.com/tfettrow/Crunch_Shell_Scripts) for more info):
* Subject Folder
  * Figures (would typically be created by a shell script in beginning phases of MRI analysis)
  * Processed (would typically be created by a shell script in beginning phases of MRI analysis)
    * MRI_files
    * Nback_files
  * Raw
    * MRI_files
    * Nback_files
      * Nback_results.xlsx

## Export Eprime to Excel
1) Open Results file in Eprime
2) Export this file via Excel and save as nback_results.txt
3) Save nback_results.txt as nback_results.xlsx

## Run subject level analysis function
1) Call the function crunchanalysis::analyze_nback_subject("replace with subject folder path with respect to current working directory")

## Run group level analysis function
1) Call the function crunchanalysis::analyze_nback_group=("group_name", c("file path of subject 1", "file path of subject 2", "file path of subject N"))

## Common errors 
    * inverted "/" 
    * subject path is not appropriate for current working directory (check working directory by using getwd())
    * syntax for arguments, especially the group function, is easy to miss something.. pay close attention to syntax shown above



## Pull for updates 
1) If you chose the "Simplest Option" for install, then simply reinstalling should pull updates
2) If you have the "Other Option" and have version control setup in R, then click the pull button in top right of rstudio

