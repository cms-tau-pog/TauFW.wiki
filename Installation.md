# CMSSW environment
First, setup a CMSSW release. For example,
<table>
<tr>
<td> nanoAODv10 (python3) </td> <td> Older versions (python2) </td>
</tr>
<tr>
<td>

```bash
source /cvmfs/cms.cern.ch/cmsset_default.sh
export CMSSW=CMSSW_12_4_8
export SCRAM_ARCH=slc7_amd64_gcc10
cmsrel $CMSSW
cd $CMSSW/src
cmsenv
```
</td>
<td>

```bash
source /cvmfs/cms.cern.ch/cmsset_default.sh
export CMSSW=CMSSW_11_3_4
export SCRAM_ARCH=slc7_amd64_gcc900
cmsrel $CMSSW
cd $CMSSW/src
cmsenv
```
</td>
</tr>
</table>

> [!IMPORTANT]
> Some notes on choice of CMSSW and operating system (OS):
> * Which CMSSW release should not really matter for post-processing of nanoAOD itself,
> but if you like to use `combine` in the same repository, it is better to use at least the
> [recommended release for the latest Combine version](https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/#setting-up-the-environment-and-installation),
> see below.
> * If you like to use `correctionlib` JSONs for SFs, `python3` is strictly needed. This means you need CMSSW 12 or newer.
> * For CMSSW 12, you can use the `el8_amd64_gcc10` architecture instead of `slc7_*`, although HTCondor on lxplus does not offer EL8 nodes.
> * If you want to use CMSSW 12 or older with an CC7 (`slc7_*_*`) architecture on a system with a newer OS (e.g. EL9), you must _first_ set a [Singularity container](https://cms-sw.github.io/singularity.html) before you run the commands below. However, this will probably break your ability to submit jobs. 
> ```bash
> source /cvmfs/cms.cern.ch/cmsset_default.sh
> cmssw-cc7 # container for CC7 OS (e.g. slc7_*_*)
> ```

Every time you start a new shell session, you need to do the usual `cmsenv`:
```bash
# run container (e.g. cmssw-cc7) if you need it
source /cvmfs/cms.cern.ch/cmsset_default.sh
export SCRAM_ARCH=<architecture>
cd <CMSSW path>/src
cmsenv
```


# TauFW
To install `TauFW`:
```
cd $CMSSW_BASE/src/
git clone https://github.com/cms-tau-pog/TauFW TauFW
scram b -j4
```
With each new session, do
```
export SCRAM_ARCH=slc7_amd64_gcc700
cd $CMSSW/src
cmsenv
```

# PicoProducer

## NanoAOD-tools
If you want to process nanoAOD using `PicoProducer`, install [`NanoAODTools`](https://github.com/cms-nanoAOD/nanoAOD-tools):
```
cd $CMSSW_BASE/src/
git clone https://github.com/cms-nanoAOD/nanoAOD-tools.git PhysicsTools/NanoAODTools
scram b -j4
```

## Corrections
If you want to use tau ID SFs, please install [`TauIDSFs` tool](https://github.com/cms-tau-pog/TauIDSFs):
```
cd $CMSSW_BASE/src/
git clone https://github.com/cms-tau-pog/TauIDSFs TauPOG/TauIDSFs
cmsenv
scram b -j4
```

If you want to use the lepton SFs from the HTT group, please do
```bash
cd $CMSSW_BASE/src/TauFW/PicoProducer/data/lepton/
rm -rf HTT
git clone https://github.com/CMS-HTT/LeptonEfficiencies HTT
```

### [Under development 5/2024] correctionlib
If you want to use the corrections from the central `correctionlib` JSON,
please retrieve them from the central XPOG JSON repository (about 300MB):
```bash
# clone from GitLab
cd $CMSSW_BASE/src/TauFW/PicoProducer
git clone ssh://git@gitlab.cern.ch:7999/cms-nanoAOD/jsonpog-integration.git data/jsonpog

# OR copy them from CVMFS:
cd $CMSSW_BASE/src/TauFW/PicoProducer
cp -rv /cvmfs/cms.cern.ch/rsync/cms-nanoAOD/jsonpog-integration data/jsonpog
```
Please test that you have `correctionlib` installed correctly by running the following shell command:
```bash
python3 -c '
import correctionlib; print(correctionlib.__file__)
from correctionlib import CorrectionSet;
import correctionlib._core; print(correctionlib._core.__file__)'
```

> [!TIP]
> If you want to clone from the CERN GitLab via ssh, make sure you have your public SSH keys (typically `~/.ssh/id_{rsa,ed25519}.pub`) added to [your CERN GitLab account](https://gitlab.cern.ch/-/profile/keys), see [these instructions](https://docs.gitlab.com/ee/user/ssh.html). Alternatively, you can either use Kerberos:
> ```shell
> kinit <lxplus_user>@CERN.CH
> git clone https://<lxplus_user>:@gitlab.cern.ch:8443/<project>/<repo>.git <target>
> ```
> or, HTTPS if you have an [access token](https://gitlab.cern.ch/-/user_settings/personal_access_tokens), see [these instructions](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html):
> ```shell
> git clone https://gitlab.cern.ch/<project>/<repo>.git <target>
> ```

# Combine
If you want to use the `combine` tools in `Fitter`, install combine following the
[latest instructions](https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/#setting-up-the-environment-and-installation),
for example
```bash
cd $CMSSW_BASE/src
git clone https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit.git HiggsAnalysis/CombinedLimit
cd HiggsAnalysis/CombinedLimit
git fetch origin
git checkout v8.1.0 # for CMSSW_10_X
git checkout v9.1.0 # for CMSSW_11_X
```
and then [`CombineHarvester`](https://github.com/cms-analysis/CombineHarvester),
```bash
cd $CMSSW_BASE/src
git clone https://github.com/cms-analysis/CombineHarvester.git CombineHarvester
scramv1 b clean; scramv1 b
git checkout v2.0.0 # for CMSSW_11_X only
```

# TauPOG corrections
For TauPOG-internal work: To create JSON files with TauPOG corrections for
[`correctionlib`](https://github.com/cms-nanoAOD/correctionlib),
please follow the instructions
[here](https://gitlab.cern.ch/cms-tau-pog/jsonpog-integration/-/blob/TauPOG_v2/POG/TAU/README4UPDATES.md).
From at least `CMSSW_11_3_X`, `correctionlib` should be pre-installed.

To create ROOT files including the measured SFs please install [`TauIDSFs` tool](https://github.com/cms-tau-pog/TauIDSFs).
Modify the `TauIDSFs/utils/createSFFiles.py` script to include your measured SFs into the script. 
Finally, run the `TauFW/scripts/tau_createROOT.sh` to generate your ROOT files. They will be created into `TauFW/scripts/data/`
IMPORTANT: please comment and do not delete older SFs
