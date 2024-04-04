**Name file:** profiler.py   

**Author:**  Giorgio Bolzon gbolzon@ogs .it

**Action:**  Script to generate profiles of model files in the same time and locations where instruments
 such as BGC-Argo and gliders have been found.

**Inputs:**  
RUN 
INPUTDIR= POSTPROC/AVE_FREQ_1/TMP or POSTPROC/RESTART_BEFORE/TMP

BASEDIR= wrkdir/PROFILATORE_FLOAT_AVE/'

DATESTART and DATE__END  

**Dependencies:** 

export ONLINE_REPO

export MASKFILE

Valid/VarDescriptor.xml'

**Outputs:**  

jobProfiler.sh      PROFILES      PUNTI       TMP

**Command:**

python profiler.py

**Example:** 
RUN="/PPCON/DA_SATFLOAT_ppcon"
INPUTDIR="/g100_scratch/userexternal/camadio0/" + RUN + "/wrkdir/POSTPROC/output/AVE_FREQ_1/TMP"
BASEDIR='/g100_scratch/userexternal/camadio0/' + RUN + '/wrkdir/PROFILATORE_FLOAT_AVE/'
DATESTART = '20190101'
DATE__END = '20200101'

**Detailed description**

The profiler.py file facilitates the matchup between model output (analysis or background) and observations. It creates a directory containing the PROFILES, PUNTI, and TMP files. The results of this execution need to be imported into subsequent validation scripts.
