# Installing the package
## Follow these steps to install in your Rstudio:

1) install(devtools) in R studio 
* install.packages("devtools")
* library(devtools)
2) install package
* install_github("tfettrow/analyze_nback_subject")

## Follow these steps to install and allow editing of the scripts:
1) copy the repository's https url for cloning
2) In Rstudio choose "File" "New Project"
3) Choose the "version control" option and insert the repository url

# Using the function in R
This function is very rigid in expecting specific folder structure and file names!
## Folder Structure and File Names (see XX Shell_Scripts link XX:
* Subject Folder
  * Figures (would typically be created by a shell script in beginning phases of MRI analysis)
  * Processed (would typically be created by a shell script in beginning phases of MRI analysis)
    * MRI_files
    * Nback_files
  * Raw
    * MRI_files
    * Nback_files
      * Nback_results.xlsx
## Run the function
XX what should the wd be? XX
1) Should be able to call the function by typing crunchanalysis::analyze_nback_subject("replace with subject folder path")
2) Common errors are due to inverted "/" and if using data on shared drive it may be necessary to include "//cifs.rc.ufl.edu"


## How to Push and Pull for updates
1) ...

