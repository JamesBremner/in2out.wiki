Building the in2out application from source code requires considerable experience with installing and running windows tool chains. Here are the high level steps:

1.  Clone this github repository. Place clone in a folder, which for these instructions, I will assume is called `code/in2out` ( If you follow this and the remaining instructions exactly you will not need to edit the makefile )

1.  Download and install the v11.2 of the g++ 64 bit compiler from http://www.msys2.org/ Follow installation instructions on that page. Note that you will have to stop and restart the MSYS2 command line tool several times. To do this, close the window and then run C:\msys64\msys2_shell. When pacman ( packet manager ) reports "there is nothing to do" run it once more with the command `pacman -S mingw-w64-x86_64-toolchain`

1.  Set your IDE to use the v11.2 g++ compiler installed in the previous step.  ( I recommend using VSCODE - there are several VSCODE project files that you can use in the repository.  In this case, you must add the compiler folder ( `..\msys64\mingw64\bin `) to your path )

1.  Install git, if you do not aleady have it.  Instructions: https://www.techrepublic.com/article/how-to-install-github-desktop/#:~:text=That's%20right%2C%20even%20though%20GitHub,install%20Git%20(Figure%20B).

1. Download the source code package manager from https://github.com/JamesBremner/codepackage/releases/latest.  Install in folder `code/ravencode` Open a command window in `code/ravencode`.  Run the following commands which download the socket wrappers and event manager.

```
 pack windex
 pack await
 pack sqlite
 ```

6. Download the v1.78 boost libraries to folder `code/boost/boost1_78` from https://www.boost.org/users/history/version_1_78_0.html.  This build can be challenging if you are not familiar with it, so alternatively you can use the pre-built binaries in `code/in2out/bin/boost1_78builtbins.zip`. Unzip the contents of the zip into the code folder.  

1.  Run the makefile  `code/in2out/.vscode/makefile.mk`  If you are using VSCODE then this can be accomplished by pressing the F9 key.  If all goes well the executable will be in `code/in2out/bin`
