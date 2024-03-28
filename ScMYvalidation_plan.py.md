**Name file:**  [ScMYvalidation_plan.py](https://github.com/CarolinaAmadio/Validation/wiki/Validation_SATELLITE)

**Action:**     Calculating Chl or Kd statistics on matchups of Model and Satellite, including RMS and BIAS
   
**Inputs from bash:**

* SAT_WEEKLY_DIR: Directory containing validation files that are weekly averaged (refer to Amadio et al., 2023 for details).
* INPUT_AGGR_DIR: Directory for input aggregation [$run/POSTPROC/AVE_FREQ1/TMP].
* MASKFILE: Path to the mask file.
* OUTFIG/export_data_ScMYValidation_plan_open_sea_STD_CORR.pkl: Output file path for exporting data.
* -l 10: (Optional) Level of significance.
* -v chl: (Optional) Variable to be validated (in this case, chlorophyll concentration).

**Inputs from py scripts:**

* Timestart='20190101'
* Time__end='20200101'

**Output shape and contents : pikle file  export_data_ScMYValidation_plan_open_sea_STD_CORR.pkl**

* LIST[0]=model_TL.Timelist                                  [Time_days]
* LIST[1]=BGC_CLASS4_CHL_**RMS**_SURF_BASIN.                 [Time_days; sub-basins]
* LIST[2]=BGC_CLASS4_CHL_**BIAS**_SURF_BASIN.                [Time_days; sub-basins]
* LIST[3]=MODEL_**MEAN **                                    [Time_days; sub-basins]
* LIST[4]=SAT___**MEAN**                                     [Time_days; sub-basins]
* LIST[5]=BGC_CLASS4_CHL_**RM**S_SURF_BASIN_LOG              [Time_days; sub-basins]
* LIST[6]=BGC_CLASS4_CHL_**BIAS**_SURF_BASIN_LOG             [Time_days; sub-basins]            
* LIST[7]=MODEL__**STD**                                     [Time_days; sub-basins]
* LIST[8]=SAT____**STD**                                     [Time_days; sub-basins]
* LIST[9]=BGC_CLASS4_CHL_**CORR_**SURF_BASIN                 [Time_days; sub-basins]

**Command:** 
`python ScMYvalidation_plan.py -s $SAT_WEEKLY_DIR -i $INPUT_AGGR_DIR -m $MASKFILE -c open_sea -o $OUTFIG/export_data_ScMYValidation_plan_open_sea_STD_CORR.pkl -l 10 -v chl`
 

**Example:**

Here's an example command:

`python ScMYvalidation_plan.py -s /g100_work/OGS_devC/Benchmark/SETUP/POSTPROC/SAT/CHL/WEEKLY_4_24/ -i /g100_scratch/userexternal/camadio0/PPCON/DA_SATFLOAT_ppcon/wrkdir/POSTPROC/output/AVE_FREQ_1/TMP/ -m /g100_work/OGS_devC/Benchmark/SETUP/PREPROC/MASK/meshmask.nc -c open_sea -o /g100_scratch/userexternal/camadio0/PPCON/VALIDAZIONE_RUNs/FIGURE/DA_SATFLOAT_ppcon//SATELLITE//Fig4.3//export_data_ScMYValidation_plan_open_sea_STD_CORR.pkl -l 10 -v chl`

This command runs the ScMYvalidation_plan.py script with the following parameters:

-s: Path to the directory containing weekly-averaged validation files for chlorophyll (CHL) from satellite data.
-i: Path to the directory containing input aggregation data.
-m: Path to the mask file (meshmask.nc) used in the preprocessing setup.
-c: Specifies the region of interest (e.g., "open_sea").
-o: Path to the output pickle file where the validation data will be exported.
-l: Optional parameter specifying the significance level (here, set to 10).
-v: Specifies the variable to be validated (in this case, chlorophyll concentration).



