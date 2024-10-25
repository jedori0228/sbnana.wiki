# Create a working area

Here I am going to use
```
cd /exp/icarus/app/users/${USER}/
mkdir icarus_gundam
cd icarus_gundam
```

# Initial setups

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
```