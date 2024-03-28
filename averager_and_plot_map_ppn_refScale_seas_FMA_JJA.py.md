**Name file:** [averager_and_plot_map_ppn_refScale_seas_FMA_JJA.py](https://github.com/CarolinaAmadio/Validation/wiki/Validation_SATELLITE)   

**Action:**  Create a seasonal map of the ppn integrated 0-200m in the Med Sea

**Inputs:**  input files: AVE_FREQ_1/TMP  name_var: ppn operaton: integral/avg mask: /meshmask.nc outdir: Fig4.7refScale/$SEASON 
                          file info: Plotlist_bio.xml datestart 20190101 date_end 20200101 season WINTER run_name $RUN

**Outputs:**  1) a Map.png 2) a map_*.nc file 3) a csv. File *nc and *csv serves to skip the computation of the integral if we will run the script more than 1 time and to eventually run the file to plot the contour diff between 2 figures 

**Command:** python averager_and_plot_map_ppn_refScale_seas_FMA_JJA.py -i $INPUT_AGGR_DIR  -v ppn  -t integral -m $MASKFILE -o $OUTDIR/Fig4.7refScale/$STAGIONE -l Plotlist_bio.xml -s $DATESTART -e $DATEEND -seas $STAGIONE -run $RUN

**Example:** 

python averager_and_plot_map_ppn_refScale_seas_FMA_JJA.py -i /g100_scratch/userexternal/camadio0/PPCON/DA_SATFLOAT_ppcon/wrkdir/POSTPROC/output/AVE_FREQ_1/TMP/ -v ppn -t integral -m /g100_work/OGS_devC/Benchmark/SETUP/PREPROC/MASK/meshmask.nc -o /g100_scratch/userexternal/camadio0/PPCON/VALIDAZIONE_RUNs/FIGURE/DA_SATFLOAT_ppcon//SATELLITE//Fig4.7refScale/WINTER -l Plotlist_bio.xml -s 20190101 -e 20200101 -seas WINTER -run DA_SATFLOAT_ppcon

**Figure:**
![h_Summer_Map_ppn_Ave 201701-201901_Int0000-0200m-0200m_refScale_mgm2d](https://github.com/CarolinaAmadio/Validation/assets/33064803/96e4b33d-badd-4f6f-b395-920eaa67cf9f)


 