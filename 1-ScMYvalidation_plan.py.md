**Calculating Chl and Kd statistics on matchups of Model and Satellite, including RMS and BIAS.**

Results are computed and stored in a pickle file provided as an argument.

**Inputs from bash:**

* SAT_WEEKLY_DIR: Directory containing validation files that are weekly averaged (refer to Amadio et al., 2023 for details).
* INPUT_AGGR_DIR: Directory for input aggregation.
* MASKFILE: Path to the mask file.
* OUTFIG/export_data_ScMYValidation_plan_open_sea_STD_CORR.pkl: Output file path for exporting data.
* -l 10: (Optional) Level of significance.
* -v chl: (Optional) Variable to be validated (in this case, chlorophyll concentration).

**Inputs from py scripts:**

* Timestart='20190101'
* Time__end='20200101'

**Command:**

python ScMYvalidation_plan.py -s $SAT_WEEKLY_DIR -i $INPUT_AGGR_DIR -m $MASKFILE -c open_sea -o $OUTFIG/export_data_ScMYValidation_plan_open_sea_STD_CORR.pkl -l 10 -v chl



