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

## LASTDATA
 The last data line in a package is followed by a non data line - a line without a valid datestamp. "mm/dd/yyy" is not a valid datestamp.

## HEADER

 A HEADER  does not contain a valid datestamp.  "mm/dd/yyy is not a valid datestamp.  A package may contain any number of HEADER  lines, grouped together  before the first data line.

# PACKAGE HANDLING

The program stores each line of input until the next line arrives.  If the previous line is a LAST DATA line,  it is modified and output, followed by a new package termination line "package_end\n".  If the previous line is an ordinary data line or a HEADER then it is output.