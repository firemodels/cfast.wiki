This is a summary of how to run and process the CFAST validation cases, which consist of comparisons of CFAST with full-scale fire experiments. These cases are run and processed with each minor release of CFAST.

Note that if all you want to do is compile the CFAST Validation Guide, make sure you have all the software except the Fortran compiler, check out the CFAST Repository from GitHub, and skip to the last step, "Compiling the CFAST Validation Guide."

All of the CFAST input files are located in the Validation folder of the CFAST repository.

## Required Software

  Git client
  
  Fortran 90 compiler (You need this only if you want to compile CFAST yourself)
  
  Matlab
  
  LaTeX, preferably PDF-LaTeX.

## Initial Tasks

The process has a number of prerequisite steps:

Fork and clone the CFAST Repository onto your machine. 

The CFAST executable used for running the validation cases is located in `cfast/Utilities/for_bundle/Bin`. Copy the CFAST executable you want to use to this folder and name it `cfast.exe`.

## Organization

Each sub-folder under the Validation folder of the Repository represents an experimental test series. Within each folder, you will find a folder called `Experimental_Data` and a number of CFAST input files, one for each validation case.  For some data sets, there are a sufficient number of cases that each case is located in a folder of its own. However, it is preferred that you keep all the CFAST input files in the same folder.

## Running the Cases

In Windows, the CFAST validation suite is run using the batch file `runall.bat` located in the validation folder.  This batch script deletes any old simulation results and runs all of the CFAST cases included in the validation suite.  Allow 15 - 30 minutes for the suite to run, depending on your computer speed.

## Generate comparison plots and statistics using dataplot.m

The preferred method for plotting comparisons of experimental data and CFAST predictions is by using the Matlab script called `cfast/Utilities/Matlab/scripts/dataplot.m`. This script assumes that there are two comma-delimited spreadsheet files containing columnated data that can be plotted side by side on the same graph. Multiple pairs of columns can be plotted. 

In `cfast/Utilities/Matlab` there is a file called `CFAST_validation_dataplot_inputs.csv` which contains all of the information to make the plots you find in the CFAST Validation Guide. The entries are organized by the type of output quantity. The first rows are for HGL (Hot Gas Layer) temperature. Most compartment fire validation cases include a comparison of HGL temperature and depth. 

A detailed explanation of the columns within the dataplot input file is found in the wiki [Using the Matlab script dataplot.m](https://github.com/firemodels/fds/wiki/Using-the-Matlab-script-dataplot.m)

## Compiling the CFAST Validation Guide

You do not have to rerun the Validation Suite if you just want to compile the CFAST Validation Guide (assuming these have been run earlier). But you do have to run the Matlab script CFAST_validation_script.m to make all the figures. Here is how you do it:

  Start up Matlab and cd to the Validation/Matlab folder of the Repository.
  
  Type: CFAST_validation_script at the Matlab command prompt.
  
  After about 15 to 30 minutes (depending on your computer speed), cd to docs/Validation_Guide and at the command prompt type: pdflatex Validation_Guide.tex, or invoke PDFLaTeX from within your LaTeX editor/processor.
  
  Type: bibtex Validation_Guide, noting that the .tex is not needed by bibtex, or just remember to run BibTeX from within your LaTeX editor/processor.
  
  Type: pdflatex Validation_Guide.tex twice again to fully establish all the cross-linked references.
  
  Inspect the various plots and graphs in the Guide for accuracy.