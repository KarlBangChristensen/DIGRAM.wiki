Saved as, e.g., `C:\Dropbox\GRM\DIGRAM.cmd` the command file looks like this

```
ITEMS abcdefgh
EXO ij
LLR
ITA 0 100 999
```

note that variables used in the item analysis are labeled using the letters `a`, `b`, ... The command script tells DIGRAM the variable names of of the items and of the exogenous variables. The version of the file show above causes DIGRAM to fit the Rasch model, estimating item parameters using CML, but the line `LLR` can be used to specify graphical Rasch models and the line `ITA` can be extended to contain command for further analyses. 