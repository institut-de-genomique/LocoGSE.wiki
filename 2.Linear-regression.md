# Data format

Example of TSV file. The format of the example dataset is like this. It is in test/dataset_for_R.txt.

|  Name_of_sample  |  Experimental_Depth  |  Computed_Depth  |  Number_of_Nucleotides  |  Estimation_Size(Optional)  |        
|--- |:-: |:-: |  :-:  |  --: |   
|  Lecanthemum vulgare  |  0.50  |    0.4  |  1000000  |  4800  |  
|  Senecio Doronicum  |  0.8  |  0.75  |  9000000  |  2500  |  

To build a robust linear model and to appreciate the accuracy of this model, some packages must be installed and loaded. The Robust model is adapted in this situation because when the depth is very low, some outliers can appear and skew the slope estimation.
```
library(ggplot2)
library(robustbase)
library(robust)
library(caret)
```

Besides, import the database and build the robust model :
```
data <- read.csv("test/dataset_for_R.txt.",sep="\t")
robust_linear_regression <- lmrob(data$Experimental_Depth~0+data$Computed_Depth,method="MM")
slope_model <- robust_linear_regression$coefficients
```
`Experimental_Depth` corresponds to the depth computed by LocoGSE. `Computed_Depth` corresponds to the depth computed with a known slope thanks to the Lander-Waterman equation.
The line must pass through 0. This command...

```
summary(robust_linear_regression)
```
... should give the following log :

```
Call:
lmrob(formula = data$Computed_Depth ~ 0 + data$Experimental_Depth, method = "MM")
 \--> method = "MM"
Residuals:
     Min       1Q   Median       3Q      Max 
-1.00407 -0.11718  0.06306  0.29868  1.77932 

Coefficients:
                        Estimate Std. Error t value Pr(>|t|)    
data$Experimental_Depth    1.895      0.108   17.55   <2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Robust residual standard error: 0.2807 
Multiple R-squared:  0.9428,	Adjusted R-squared:  0.9421 
Convergence in 20 IRWLS iterations

Robustness weights: 
 2 observations c(7,26) are outliers with |weight| = 0 ( < 0.0013); 
 7 weights are ~= 1. The remaining 68 ones are summarized as
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
 0.1339  0.8716  0.9277  0.8663  0.9835  0.9976 
Algorithmic parameters: 
       tuning.chi                bb        tuning.psi        refine.tol           rel.tol         scale.tol         solve.tol       eps.outlier             eps.x 
        1.548e+00         5.000e-01         4.685e+00         1.000e-07         1.000e-07         1.000e-10         1.000e-07         1.299e-03         3.432e-12 
warn.limit.reject warn.limit.meanrw 
        5.000e-01         5.000e-01 
     nResample         max.it       best.r.s       k.fast.s          k.max    maxit.scale      trace.lev            mts     compute.rd fast.s.large.n 
           500             50              2              1            200            200              0           1000              0           2000 
                  psi           subsampling                   cov compute.outlier.stats 
           "bisquare"         "nonsingular"         ".vcov.avar1"                  "SM" 
seed : int(0)  
``` 

After that, some plots can be created to visualize data : [Plotting](Plotting)