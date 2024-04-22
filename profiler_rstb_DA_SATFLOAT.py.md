**Name file:**  [profiler_rstb_DA_SATFLOAT.py ](https://github.com/CarolinaAmadio/Validation/wiki/)

**Action:**  This script generates a "profiling" by using match-ups. It identifies the model output closest to the position of a BGC-Argo profile and saves both the positional data (in a directory named "PUNTI" with file extension .dat) and the model profile (in a directory named "PROFILI" with file extension .netcdf).
 
**Inputs:** 

in bash:  ONLINE_REPO (the bgc argo dataset used) MASKFILE (the meshmodelmask)

in script: 

RUN = name run 

INPUTDIR => POSTPROC/output/RST_BEFORE/TMP  --> after creating clorophyll and linking N3Nand all vars in the same dir from the DA__FREQ1 in the MODEL dir 

BASEDIR  => PROFILATORE_FLOAT_RST_BEF_V9C   --> usually in the wrkdir of the same run

**Outputs:**  

It creates 3 directories in the BASEDIR: PROFILI, PUNTI, TMP

**Command:** python profiler_rstb_DA_SATFLOAT.py
 