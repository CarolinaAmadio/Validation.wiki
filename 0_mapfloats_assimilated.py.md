
**Name file:** [0_mapfloats_assimilated.py ](https://github.com/CarolinaAmadio/Validation/wiki/FLOAT_AVAILABILITY)

**Action:** This script creates and saves a pandas dataframe containing information such as latitude, longitude, date, and the name of assimilated floats for each variable.

**Inputs:**  
RUN, run  => name run 

NITRATE_PSEUDO=True

INDIR =>  MODEL/DA__FREQ_1 all argmis.dat

INDA  =>  MODEL/DA all [DATE]N3n_check.csv file contain QC info 


**Outputs:**  Float_assimilated_ NAME RUN. .csv if flag NITRATE_PSEUDO==True it create also the file with info on Qc  Float_assimilated_PPCon_N3nqc.csv and eventually  fLOAT_N3N_anomalous.csv with Nitrate with flag2
 

**Example of inputs:** 

```python
RUN, run  = 'PPCON/DA_SATFLOAT_ppcon' , 'PPCon'

NITRATE_PSEUDO=True  

INDIR='/g100_scratch/userexternal/camadio0/'+RUN+'/wrkdir/MODEL/DA__FREQ_1/'

INDA ='/g100_scratch/userexternal/camadio0/'+RUN+'/wrkdir/DA/'
```

**Figure:**

![Screen Shot 2024-04-03 at 17 42 52](https://github.com/CarolinaAmadio/Validation/assets/33064803/6ef74ef4-d9bf-497f-90ae-bbdb155c28dd)


