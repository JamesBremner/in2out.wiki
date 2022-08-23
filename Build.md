# WEB

1.  Point your browser to the in2ourt repository https://github.com/JamesBremner/in2out

1. Run the `in2out build` workflow.  Here are the instructions for doing this https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow

1. When the build completes successfully, indicated by a green arrow beside the run log, click on the run log and download the artifact `in2out_exec`

1. Unzip the executable.

# DESKTOP

Building the in2out application from source code on your desktop requires considerable experience with installing and running windows tool chains. Here are the high level steps:

1.  Clone this github repository.

1.  Download and install the v11.2 of the g++ 64 bit compiler from http://www.msys2.org/ Follow installation instructions on that page. Note that you will have to stop and restart the MSYS2 command line tool several times. To do this, close the window and then run C:\msys64\msys2_shell. When pacman ( packet manager ) reports "there is nothing to do" run it once more with the command `pacman -S mingw-w64-x86_64-toolchain`  Add the compiler folder ( `..\msys64\mingw64\bin `) to your path

1.  Run the makefile.  Open a command prompt in the folder where you cloned the repository.  Type the command `make -f .vscode/makefile.mk in2out`  If all goes well the executable will be in folder `bin`
