During the process of creating a set of CFAST input files with CData, the program generates a Windows and a Linux batch script to assist in running the multiple simulations. This wiki provides guidance on running the Linux script.  While it is tailored to the NIST Linux cluster, the software requirements and procedure should be similar and adaptable to other systems.

## System Requirements

At NIST, we use a bash script that is located in the fds repo called `Utilities/Scripts/qfds.sh`. This script allows you to run jobs quickly because it automatically writes and submits the PBS job control script.  The script for running CFAST Monte Carlo simulations presumes use of this script.  For more information, see [Installing and Running FDS on a Linux Cluster](https://github.com/firemodels/fds/wiki/Installing-and-Running-FDS-on-a-Linux-Cluster).
