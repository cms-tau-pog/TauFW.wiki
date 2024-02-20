This section is intended to provide quick instructions to perform a full Tau ID SF measurement, although simplified. 
<br /> The main goal is to introduce faster newcomers to the different steps of the analysis and to the structure of TauFW itself.
<br /> The tutorial scripts can also serve as a test to run every time there are fundamental changes to the framework.
At the moment, the full analysis che be run both on UL2018 and 2022postEE samples.
<br />  N.B. For troubleshooting always refer to the more detailed sections `PicoProducer`, `Plotter`, `Fitter`.


# Installation
This tutorial assumes you are logged in lxplus7, but works fine also if you are using other machines running CentOS7. 

First setup CMS release, then install TauFW, NanoAODTools and Combine

```bash
export CMSSW=CMSSW_12_4_8
export SCRAM_ARCH=slc7_amd64_gcc10
cmsrel $CMSSW
cd $CMSSW/src
cmsenv
git clone https://github.com/cms-tau-pog/TauFW TauFW
git clone https://github.com/cms-nanoAOD/nanoAOD-tools.git PhysicsTools/NanoAODTools
scram b -j4
git clone https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit.git HiggsAnalysis/CombinedLimit
cd HiggsAnalysis/CombinedLimit
git fetch origin
git checkout v9.1.0
cd $CMSSW/src
git clone https://github.com/cms-analysis/CombineHarvester.git CombineHarvester
cd CombineHarvester
git checkout v2.0.0
cd $CMSSW/src
scramv1 b clean; scramv1 b
```

With each new session, remember to do

```
cd $CMSSW/src
cmsenv
export X509_USER_PROXY=~/.x509up_u`id -u`
voms-proxy-init --voms cms -valid 192:00
```
The last two commands allow you access to samples on DAS (you need to insert voms password).  

# Run PicoProducer 
Go to `TauFW/PicoProducer`.
<br /> The first step is to setup the configuration file `TauFW/PicoProducer/config/config.json`. 

```
pico.py set era 2018UL tutorial/samples_UL2018.py
pico.py set channel mutau 'tutorial.ModuleMuTau jec=False'
```

Now you can check that everything works fine running the analysis module on few events of e.g. DY
```
pico.py run -y 2018UL -c mutau -s DY -m 10000
```
If everything worked out correctly you should find a root file named `pico_mutau_2018UL_DYJetsToLL_M-50.root ` in `TauFW/PicoProducer/output/`.
<br /> Once you checked there are no issues, you can submit the whole batch. 
```
pico.py submit -y 2018UL -c mutau
```
The configuration scripts for the available batch systems are in `TauFW/PicoProducer/python/batch/`.
<br /> The job output will be in `TauFW/PicoProducer/output/2018UL/mutau/`.

<br /> You might have noticed that for each sample there are multiple root files that need now to be merged with `hadd`. Run

```
pico.py hadd -y 2018UL -c mutau
```
The final output will be in `TauFW/PicoProducer/analysis/2018UL/mutau/` and will be used by the Plotter.

# Run Plotter


# Run Fitter