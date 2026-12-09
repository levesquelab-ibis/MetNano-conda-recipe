# Installation:
`MetNano` and all of its dependencies will be available on bioconda. In the meantime, it is possible to build and use a `MetNano` conda environment by following these steps:

1) Download the `MetNano-conda-recipe` repository at https://github.com/levesquelab-ibis/MetNano-conda-recipe

2) Use the following commands to build the conda recipe:
```
# Unzip the downloaded repository
unzip MetNano-conda-recipe-main.zip

# Create dedicated MetNano environment
conda create -n metnano
conda activate metnano

# Install MetNano from conda recipe
conda build -c conda-forge -c bioconda MetNano-conda-recipe-main/
conda install --use-local metnano -c conda-forge -c bioconda
```
The conda recipe to build `MetNano` will be distributed with the software until it is available on bioconda.
