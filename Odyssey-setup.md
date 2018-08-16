Running hyspdisp on the Harvard Odyssey cluster

# Hysplit

# Installing R packages on Odyssey

Create the folder `apps/R` in your home folder

```bash
mkdir apps
mkdir apps/R
```

Modify your `.bashrc` file as follows:

```bash
# .bashrc

# Source global definitions
if [ -f /etc/bashrc ]; then
. /etc/bashrc
fi

# User specific aliases and functions
source new-modules.sh

module load R

# replace username with your username.  You may have to change home03 too.
export R_LIBS_USER=/n/home03/username/apps/R:$R_LIBS_USER
```

## SplitR

In an R session:

```r
devtools::install_github("lhenneman/SplitR")
```

## rgdal

