# INPUT

## LINE

A line is a sequence of ascii characters terminated with '\n' character

## PACKAGE
 A package is a sequence of lines of unknown number.

## HEADER

 A HEADER  does not contain a valid datestamp.  "mm/dd/yyy is not a valid datestamp.  A package may contain any number of HEADER  lines, grouped together  before the first data line.

## DATA
 A data line contains an initial valid datestamp e.g. 07/04/2016  There can be any number of data lines in a package.

## LASTDATA
 The last data line in a package is followed by a HEADER



# PACKAGE HANDLING

The program stores each line of input until the next line arrives.  If the previous line is a LAST DATA line,  it is modified and output, followed by a new package termination line "package_end\n".  If the previous line is an ordinary data line or a HEADER then it is output.