**Name file:** [plot_timeseries_STD.py](https://github.com/CarolinaAmadio/Validation/wiki/Validation_SATELLITE)
  
**Action:**   Plot timeseries for Chlorophyll-a (Chla) or diffuse attenuation coefficient (Kd).

**Inputs:**   File:   export_data_ScMYValidation_plan_open_sea_STD_CORR.pkl

**Outputs:**  Figure of time series of model vs satellite chlorophyll-a concentration with standard deviation: chl_lev2_STD.png

**Command:** `python plot_timeseries_STD.py -v chl -i $OUTDIR/Fig4.3/export_data_ScMYValidation_plan_open_sea_STD_CORR.pkl -o $OUTDIR/Fig4.2/`

**Example:** `python plot_timeseries_STD.py -v chl -i /g100_scratch/userexternal/camadio0/PPCON/VALIDAZIONE_RUNs/FIGURE/DA_SATFLOAT_ppcon//SATELLITE//Fig4.3/export_data_ScMYValidation_plan_open_sea_STD_CORR.pkl -o /g100_scratch/userexternal/camadio0/PPCON/VALIDAZIONE_RUNs/FIGURE/DA_SATFLOAT_ppcon//SATELLITE//Fig4.2/`

**Figure:**

![Screen Shot 2024-03-28 at 18 29 42](https://github.com/CarolinaAmadio/Validation/assets/33064803/ed7f5cfa-062c-464e-9e90-f850f7c75105)
