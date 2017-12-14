### sed

```bash
#replace 0 by dot ( . )
sed 's/\ 0/\ ./g' file
```

### zip
```bash
#zip(package) a directory
zip -r myZip.zip Hao/myDirectory
```

### link
```
#symbolic link
ln -s oriFile destFile
ln -s ori/* . #link all files in one directory to another

#find th eoriginal file of a sybolic link
ls -l file
readlink file
Raw
```

#### Examples
  * [Genomic BLUP](#GBLUP)
  * [Bayesian Ridge Regression](#BRR)
  * [Bayesian LASSO](#BL)
  * [BayesA](#BayesA)
  * [BayesB](#BayesB)
  * [Parametric Shrinkage and Variable Selection](#BRR-BA-BB)
  * [Fitting models for genetic and non genetic factors](#FMP)
  * [Fitting a pedigree + markers BLUP model](#MP)
  * [Reproducing Kernel Hilbert Spaces Regression with single Kernel methods](#RKHS)
  * [Reproducing Kernel Hilbert Spaces Regression with Kernel Averaging](#RKHS-KA)
  * [Prediction in testing data sets using a single training-testing partition](#Trn-Tst1)
  * [Prediction in testing data sets based on multiple training-testing partitions](#Trn-Tst2)
  * [Modeling heterogeneous error variances](#HV)
  * [Modeling genetic by environment interactions](#GxE)
  * [BGLR-J Utils (a collection of utilitary functions)](#Utils)

### Genomic BLUP
<div id="GBLUP" />

The example below fits the so-called G-BLUP model. 
