## Introduction.

In this note I give some details on how to create a local environment that is in some way compatible with **Oracle Data Science** in Cloud.

## Requirements.

I have tested it on a **Linux Ubuntu (20.04 LTS)** machine at my Home.

But it should work (with minor changes) also on a Mac or using Oracle (or RH) Linux.

## Installation steps.

Install Anaconda
* for example, you can follow the steps detailed [here](https://www.digitalocean.com/community/tutorials/how-to-install-the-anaconda-python-distribution-on-ubuntu-20-04)

Create a conda environment and activate it:

```
conda create -n ads-local3 python=3.8
conda activate ads-local3
```

Install all the required libraries:

```
conda install -c anaconda scikit-learn
conda install pandas

# this is a choice for GBM, you can add others
conda install -c conda-forge catboost
conda install -c conda-forge xgboost
conda install -c conda-forge lightgbm

conda install -c conda-forge matplotlib
conda install -c anaconda seaborn
conda install -c conda-forge plotly

# required for ADSTuner
conda install -c conda-forge optuna

conda install notebook
```

At this point you can install **Oracle ADS**

```
pip install oracle-ads[notebook,boosted]
```


