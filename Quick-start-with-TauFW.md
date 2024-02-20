This section is intended to provide quick instructions to perform a full Tau ID SF measurement, although simplified. 
<br /> The main goal is to introduce faster newcomers to the different steps of the analysis and to the structure of TauFW itself.
<br /> The tutorial scripts can also serve as a test to run every time there are fundamental changes to the framework.


# Installation
This tutorial assumes you are logged in lxplus7, but works fine also if using other machines running CentOS7. 

First setup CMS release 
```bash
export CMSSW=CMSSW_12_4_8
export SCRAM_ARCH=slc7_amd64_gcc10
cmsrel $CMSSW
cd $CMSSW/src
cmsenv
```

# Set up configuration file


# Run PicoProducer 


# Run Plotter


# Run Fitter