# INPUT

## LINE

A line is a sequence of ascii characters terminated with '\n' character

## PACKAGE
 A package is a sequence of lines of unknown number.

## HEADER

 The first line of a package does NOT contain an initial valid datestamp

## DATA
 Every line except the first in a package contains an initial valid datestamp e.g. 07/04/2016

# PACKAGE HANDLING

 There is no way to distinguish the last line of a package. It is an ordinary data line .

The program stores each line of input until the next line arrives.  If the new line is a data line, the previous line is output.  If the new lines is a package header, then the previous line ( i.e. the last line of the previous package ) is modified and output, followed by a new package termination line "package_end\n"