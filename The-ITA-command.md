The ITA command has the format
```
ITA 0 100 999
```
where different numbers can be used to request different analyses:
```
    0 : Reduce model
    1 : tests of local independence
    2 : tests of no DIF 
    3 : global test of homogeneity
    4 : analysis of local homogeneity
    5 : global tests of no DIF
    6 : analysis of local DIF
    7 : tests of unidimensionality
    8 : analysis of item correlations
    9 : item fit statistics
   10 : estimate person parameters
   11 : show sufficient margins of the model
   12 : show sufficient margins of all models that have been
        fitted in the current step
   13 : show estimates of all models that have been fitted in the
        current step
   14 : generate output for latent regression
   15 : generate output for ICC curves
   16 : Include incomplete item responses
   17 : Analysis of targeting

  100 : Output on text files
  101 : Extended output
  102 : Save person estimates

  888 : Saves the current model on an INI file that will be
        executed every time the project is opened

  999 : Saves the output on ItemAnalysis.txt and exits from DIGRAM
        And saves the current model on LLR.cmd 
```
