This section is intended to provide quick although simplified instructions to perform a full Tau ID SF measurement. 
<br /> The main goal is to introduce newcomers faster to the different steps of the analysis and to the structure of TauFW itself.
<br /> The tutorial scripts can also serve as a test to run everytime there are fundamental changes to the framework.
<br /> At the moment, the full analysis can be run both on UL2018 and 2022postEE samples.
<br />  N.B. For troubleshooting always refer to the more detailed sections `PicoProducer`, `Plotter`, `Fitter`.


# Installation
This tutorial works fine either on CentOS7 or AlmaLinux9, just make sure to follow the installation instructions suitable for you machine operating system.

First setup CMS release, then install TauFW, NanoAODTools and Combine: 

<table>
<tr>
<td> :fire: CMSSW 14 (EL9/AlmaLinux9, python3) :fire: <a href="https://gitlab.cern.ch/groups/cms-tau-pog/-/epics/1#note_8111641">[NEW!]</a> </td>
<td> CMSSW 12 (SLC7/CentOS7, python3) </td>
</tr>
<tr>
<td>

```bash

export CMSSW=CMSSW_14_1_0_pre4 # match Combine v10
export SCRAM_ARCH=el9_amd64_gcc12
cmsrel $CMSSW
cd $CMSSW/src
cmsenv
git clone https://github.com/cms-tau-pog/TauFW TauFW

# clone from GitLab the correction jsons from POGs (in correctionlib format)
cd TauFW/PicoProducer
git clone ssh://git@gitlab.cern.ch:7999/cms-nanoAOD/jsonpog-integration.git data/jsonpog

cd $CMSSW_BASE/src
git clone https://github.com/cms-nanoAOD/nanoAOD-tools.git PhysicsTools/NanoAODTools
scram b -j4
git clone https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit.git HiggsAnalysis/CombinedLimit
cd HiggsAnalysis/CombinedLimit
git fetch origin
git checkout v10.0.0
cd $CMSSW_BASE/src
git clone https://github.com/cms-analysis/CombineHarvester.git CombineHarvester
git fetch origin
git checkout v3.0.0-pre1
cd $CMSSW_BASE/src
scramv1 b clean; scramv1 b
```

</td>
<td>

```bash
export CMSSW=CMSSW_12_4_8
export SCRAM_ARCH=slc7_amd64_gcc10
cmsrel $CMSSW
cd $CMSSW/src
cmsenv
git clone https://github.com/cms-tau-pog/TauFW TauFW

# clone from GitLab the correction jsons from POGs (in correctionlib format)
cd TauFW/PicoProducer
git clone ssh://git@gitlab.cern.ch:7999/cms-nanoAOD/jsonpog-integration.git data/jsonpog

cd $CMSSW_BASE/src
git clone https://github.com/cms-nanoAOD/nanoAOD-tools.git PhysicsTools/NanoAODTools
scram b -j4
git clone https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit.git HiggsAnalysis/CombinedLimit
cd HiggsAnalysis/CombinedLimit
git fetch origin
git checkout v9.1.0
cd $CMSSW_BASE/src
git clone https://github.com/cms-analysis/CombineHarvester.git CombineHarvester
cd $CMSSW_BASE/src
scramv1 b clean; scramv1 b
```

</table>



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
<br /> The first step is to setup the configuration file `TauFW/PicoProducer/config/config.json` by linking the "era" to the "sample" and the "channel" to the "module". 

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
You can check the job status with:
```
pico.py status -y 2018UL -c mutau
```
If jobs failed, you can resubmit with:
```
pico.py resubmit -y 2018UL -c mutau
```
The configuration scripts for the available batch systems are in `TauFW/PicoProducer/python/batch/`.
<br /> The job output will be in `TauFW/PicoProducer/output/2018UL/mutau/`.

Suggestion: to make things faster you can save file info in a txt doing

```
pico.py write -y 2018UL --nevts
```
and then give it as input in  `tutorial/samples_UL2018.py`.

<br /> You might have noticed that for each sample there are multiple root files that need now to be merged with `hadd`.
<br /> To do so, run:

```
pico.py hadd -y 2018UL -c mutau
```
The final output will be in `TauFW/PicoProducer/analysis/2018UL/mutau/` and will be used by the Plotter.

# Run Plotter
Now you are ready to plot relevant event variables to check e.g. Data-MonteCarlo agreement.

```
cd $CMSSW_BASE/src/TauFW/Plotter/tutorial
python3 plot.py -y 2018UL -c mutau
```
The `tutorial` folder contains:
- `plot.py` which defines the histograms to plot 
-  `config`:
    - `samples.py` that contains a list of the processes to include in the plots together with relevant information (cross-sections, initial number of events if needed, weights etc...)
    - `setup_mutau.yml` that defines the selections

You can run the plotter for all the selections defined in the setup or a subset of them or just the baseline doing like:

```
python3 plot.py -y 2018UL -c mutau -S baseline
```
In a similar way, you can decide to plot only some of the defined variables doing: 

```
python3 plot.py -y 2018UL -c mutau -V m_vis
```
The plots will be available in the `plots/` folder.
 


# Run Fitter
Step 0: create TES/LTF/JTF shape variations:

```
pico.py submit/hadd -y 2018UL -c mutau -t _TES0p970 -s DY TT -E tes=0.97
pico.py submit/hadd -y 2018UL -c mutau -t _TES1p030 -s DY TT -E tes=1.03

pico.py submit/hadd -y 2018UL -c mutau -t _LTF0p970 -s DY TT -E ltf=0.97
pico.py submit/hadd -y 2018UL -c mutau -t _LTF1p030 -s DY TT -E ltf=1.03

pico.py submit/hadd -y 2018UL -c mutau -t _JTF0p900 -s DY TT W*J -E jtf=0.90
pico.py submit/hadd -y 2018UL -c mutau -t _JTF1p100 -s DY TT W*J -E jtf=1.10
```

First step is creating the input for the datacard. In the `/Fitter/tutorial` do 

```
python3 createinputs.py -c mutau -y 2018UL
```
It will create root files in the `input/` folder. For this quick tutorial the inputs are divided only by DMs, while for the usual SF measurement bins in p<sub>T</sub> are also used. 
<br /> Next step is datacard creation. E.g. for the DM0 do

````
python3 harvestcards.py input/ztt_tid_mvis_dm0_pt20to150_mt-2018UL.inputs.root -y 2018UL -w Medium -t dm0
````
The card and the input root file can be found in the `cards/` folder.
<br /> Next generate the workspace

```
text2workspace.py cards/ztt_Medium_2018UL_dm0.card.txt -m 90
```
Run the bash script to perform fit, draw impacts plot and save postfit shape. Here an example for dm 0
````
bash ./doFitsAndImpacts.sh Medium 2018UL 0
````
Finally the postfit plots can be obtained running

```
python3 plotpostfit.py -c mt -y 2018UL -wp Medium 
```