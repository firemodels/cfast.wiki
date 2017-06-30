This is a summary of how to compile the CFAST Validation Guide. This consists of running and processing the CFAST verification and validation cases. These cases are run and processed with each minor release of CFAST.

## Required Software

  CFAST (the latest CFAST installation)

  Git client
  
  Matlab
  
  LaTeX, preferably PDF-LaTeX.

## Initial Tasks

The process has a number of prerequisite steps:

Install CFAST

Fork and clone the CFAST Repository onto your machine. 

The CFAST executable used for running the validation cases is located in `cfast/Utilities/for_bundle/Bin`. Copy the CFAST executable you want to use to this folder and name it `cfast.exe`. If you do not have a Fortran compiler, you can find `cfast` (linux) or `cfast.exe` (Windows) in the installation folder.

On Windows only: Add the program `background.exe` (available in the CFAST installation) to a folder that is in your path, i.e. so that the scripts can find it.

On Windows and linux: Add the executable `VandV_Calcs.exe` to a folder that is in your path.

## Organization

Each sub-folder under the Validation folder of the Repository represents an experimental test series. Within each folder, you will find a folder called `Experimental_Data` and a number of CFAST input files, one for each validation case.  For some data sets, there are a sufficient number of cases that each case is located in a folder of its own. However, it is preferred that you keep all the CFAST input files in the same folder.

## Running the Cases

In Windows, the CFAST validation suite is run using the batch file `runall.bat` located in the validation folder.  This batch script deletes any old simulation results and runs all of the CFAST cases included in the validation suite.  Allow 15 - 30 minutes for the suite to run, depending on your computer speed.

Windows: in the same `Validation` folder, run the batch file `runvv.bat`. This program processes a few special cases.

Windows: cd to the `Verification` folder and run the batch file `runall.bat`. This runs the verification cases.

## Generate comparative plots using Matlab

cd to `cfast/Utilities/Matlab` and run the Matlab scripts called `CFAST_validation_script.m` and then run the script called `CFAST_verification_script.m`. These two scripts create all the plots that are included in the CFAST Validation Guide. If you are not adding cases to the V&V suite, this is all you need to do.

If you are adding cases, note that both the validation and verification scripts make use of another Matlab script called `cfast/Utilities/Matlab/scripts/dataplot.m`. This script assumes that there are two comma-delimited spreadsheet files containing columnated data that can be plotted side by side on the same graph. Multiple pairs of columns can be plotted. In `cfast/Utilities/Matlab` there are two files called `CFAST_validation_dataplot_inputs.csv` and `CFAST_verification_dataplot_inputs.csv` which contain all of the information to make the plots you find in the CFAST Validation Guide. The entries in `CFAST_validation_dataplot_inputs.csv` are organized by the type of output quantity. The first rows are for HGL (Hot Gas Layer) temperature. Most compartment fire validation cases include a comparison of HGL temperature and depth. The entries in `CFAST_verification_dataplot_inputs.csv` are simply in alphabetical order.

A detailed explanation of the columns within the dataplot input file is found in the wiki [Using the Matlab script dataplot.m](https://github.com/firemodels/fds/wiki/Using-the-Matlab-script-dataplot.m)

## Compiling the CFAST Validation Guide using PDF-LaTeX

You do not have to rerun the Validation Suite if you just want to compile the CFAST Validation Guide (assuming these have been run earlier). But you do have to run the Matlab script CFAST_validation_script.m to make all the figures. Here is how you do it:

  Start up Matlab and cd to the Validation/Matlab folder of the Repository.
  
  Type: CFAST_validation_script at the Matlab command prompt.
  
  After about 15 to 30 minutes (depending on your computer speed), cd to docs/Validation_Guide and at the command prompt type: pdflatex Validation_Guide.tex, or invoke PDFLaTeX from within your LaTeX editor/processor.
  
  Type: bibtex Validation_Guide, noting that the .tex is not needed by bibtex, or just remember to run BibTeX from within your LaTeX editor/processor.
  
  Type: pdflatex Validation_Guide.tex twice again to fully establish all the cross-linked references.
  
  Inspect the various plots and graphs in the Guide for accuracy.