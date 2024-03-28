**Name file:**  [plot_timeseries_RMS_CORR.py](https://github.com/CarolinaAmadio/Validation/wiki/Validation_SATELLITE)

**Action:** Create a table with time (daily/monthly/seasonal, etc.) and basins (16+2 in the Mediterranean) averaged statistics (RMS, Bias, etc.).

**Inputs:** export_data_ScMYValidation_plan_open_sea_STD_CORR.pkl

**Outputs:** FMA_JJA_table4.1_chla.csv [rows: Sub-basins Columns [eg]: FMA_JJA_table4.1_chla.csv]

**Command:**

`OUTBARPLOT=$OUTDIR/BARPLOT/`

`python plot_timeseries_RMS_CORR.py -i $OUTFIG/export_data_ScMYValidation_plan_open_sea_STD_CORR.pkl -o $OUTBARPLOT -r $RUN`

**Example:** 
`python plot_timeseries_RMS_CORR.py -i /g100_scratch/userexternal/camadio0/PPCON/VALIDAZIONE_RUNs/FIGURE/DA_SATFLOAT_ppcon//SATELLITE//Fig4.3//export_data_ScMYValidation_plan_open_sea_STD_CORR.pkl -o /g100_scratch/userexternal/camadio0/PPCON/VALIDAZIONE_RUNs/FIGURE/DA_SATFLOAT_ppcon//SATELLITE//BARPLOT/ -r DA_SATFLOAT_ppcon/`

***

**Figure:**

![Screen Shot 2024-03-28 at 14 50 05](https://github.com/CarolinaAmadio/Validation/assets/33064803/c7e8ca39-8d3c-4806-96ae-255be45002bd)

Ensure the paths and variables such as $OUTDIR, $OUTBARPLOT, and $RUN are correctly specified according to your setup.
