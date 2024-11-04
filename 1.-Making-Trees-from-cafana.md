# Create a working area

Here I am going to use
```
cd /exp/icarus/app/users/${USER}/
mkdir icarus_gundam
cd icarus_gundam
```

# Apptainer to run SL7

Write a bash script `apptainer_sl7_icarus.sh` like below and `source apptainer_sl7_icarus.sh` to activate SL7 container

```
#!/bin/bash

#sh /exp/$(id -ng)/data/users/vito/podman/start_SL7dev.sh

[[ -d '/scratch' ]] && export APPTAINER_BINDPATH+="${APPTAINER_BINDPATH:+,}/scratch"

export myPS1="[\u@\h \W]$ "
export APPTAINERENV_PS1=$myPS1

#export myPS1=${PS1:-"[\h \D{}] \W > "}
#export APPTAINERENV_PS1="SL7> $myPS1"

echo "Current working directory is: ${PWD}"
/cvmfs/oasis.opensciencegrid.org/mis/apptainer/current/bin/apptainer exec \
--pid --ipc \
-B /etc/hosts,/run/user/$(id -u),/tmp,/opt,/cvmfs,/exp/,/pnfs/,/nashome \
--home ~/:${HOME} --pwd ${PWD} \
/cvmfs/singularity.opensciencegrid.org/fermilab/fnal-dev-sl7:latest /bin/bash --rcfile /exp/$(id -ng)/data/users/vito/podman/profile

echo "Exiting SL7 dev container and clening up tokens from /run/user area (if any)"
rm -fv /run/user/$(id -u)/bt_u$(id -u)
```

# Setup scripts

## Initial setups

Commands here is to create an initial sbnana directories with a baseline feature branches.

```
$ cat setup_for_initiation_v09_75_03.sh 
#!/bin/bash

## sbnana v09_75_03
## sbnanaobj v09_21_03

source /cvmfs/icarus.opensciencegrid.org/products/icarus/setup_icarus.sh

dirName=v09_75_03
mkdir ${dirName}; cd ${dirName}
mrb newDev -v v09_75_03 -q e20:prof
source localProducts_larsoft_v09_75_03_e20_prof/setup
cd srcs

mrb g -t icarus_gundam_v09_75_03 sbnana
mrb g -t icarus_gundam_v09_21_03 sbnanaobj
mrb g -t v01_04 sbndata

# update sbndata
cd sbndata
git pull origin feature/awood_NuMIFluxSystsUpdate
git pull origin feature/jskim_dEdXUncTemplate
LOCALSBNDATA=/pnfs/icarus/persistent/users/jskim/icarus_gundam/sbndata
cp ${LOCALSBNDATA}/beamData/NuMIdata/* beamData/NuMIdata/
mkdir -p anaData/NuMI
cp ${LOCALSBNDATA}/anaData/NuMI/* anaData/NuMI/

mrbsetenv
# compile the initial package
mrb i -j4
```

## Setup scripts for later

```
$ cat setup_for_analysis_v09_75_03.sh 
#!/bin/bash

## sbnana v09_75_03
## sbnanaobj v09_21_03

source /cvmfs/icarus.opensciencegrid.org/products/icarus/setup_icarus.sh

wd=`pwd`

dirName=v09_75_03
cd ${dirName}
source localProducts_larsoft_v09_75_03_e20_prof/setup

#setup sam_web_client v3_3

mrbsetenv

export SBNDATA_DIR=${wd}/${dirName}/srcs/sbndata/
export FW_SEARCH_PATH=${SBNDATA_DIR}/Calorimetry/:${FW_SEARCH_PATH}
```

# Running cafe script

An example script is locate at `v09_75_03/srcs/sbnana/sbnana/SBNAna/icarus_gundam/MakeTree.C`

To run the script,

```
cafe -bq MakeTree.C
```

The script outputs a ROOT file with the Tree.
