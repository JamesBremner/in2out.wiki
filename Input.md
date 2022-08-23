# INPUT

## LINE

A line is a sequence of ascii characters terminated with '\n' character

## PACKAGE
 A package is a sequence of lines of unknown number.

## HEADER 1

 The first line of a package does NOT contain an initial valid datestamp.

## HEADER X

 HEADER X does not contain a valid datestamp.  "mm/dd/yyy is not a valid datestamp.  Header X immediately follows a HEADER 1 or a HEADER X line.  A package may contain any number of HEADER X lines, grouped together following the HEADER 1 line and before the first data line.

## DATA
 A data line contains an initial valid datestamp e.g. 07/04/2016  There can be any number of data lines in a package.

# PACKAGE HANDLING

 There is no way to distinguish the last line of a package. It is an ordinary data line .

The program stores each line of input until the next line arrives.  If the new line is a data line, the previous line is output.  If the new lines is a HEADER 1, then the previous line ( i.e. the last line of the previous package ) is modified and output, followed by a new package termination line "package_end\n"  The HEADER X lines are handled as ordinary data lines.