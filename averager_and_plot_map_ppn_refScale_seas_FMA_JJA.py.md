**Name file:** [averager_and_plot_map_ppn_refScale_seas_FMA_JJA.py](https://github.com/CarolinaAmadio/Validation/wiki/Validation_SATELLITE)   

**Action:**  Create a seasonal map of the ppn integrated 0-200m in the Mediterranean Sea.

**Inputs:**  

* Input files: AVE_FREQ_1/TMP
* Variable name: ppn
* Operation: integral/avg
* Mask: /meshmask.nc
* Output directory: Fig4.7refScale/$SEASON
* File info: Plotlist_bio.xml
* Start date: 20190101
* End date: 20200101
* Season: WINTER
* Run name: $RUN

**Outputs:** 

* Winter_Map_ppn_Ave.201901-202001_Int0000-0200m-0200m_refScale_mgm2d.png
* Winter_Map_ppn_Ave.201901-202001_Int0000-0200m-0200m_refScale_mgm2d.nc
* ppn_Winter_mean_basin.csv. The .nc file serves to skip the computation of the integral if we run the script more than once, while the .csv file can be used to plot the contour difference between two figures if needed.


**Command:** 

`python averager_and_plot_map_ppn_refScale_seas_FMA_JJA.py -i $INPUT_AGGR_DIR  -v ppn  -t integral -m $MASKFILE -o $OUTDIR/Fig4.7refScale/$SEASON -l Plotlist_bio.xml -s $DATESTART -e $DATEEND -seas $SEASON -run $RUN`

**Example:** 

`python averager_and_plot_map_ppn_refScale_seas_FMA_JJA.py -i /g100_scratch/userexternal/camadio0/PPCON/DA_SATFLOAT_ppcon/wrkdir/POSTPROC/output/AVE_FREQ_1/TMP/ -v ppn -t integral -m /g100_work/OGS_devC/Benchmark/SETUP/PREPROC/MASK/meshmask.nc -o /g100_scratch/userexternal/camadio0/PPCON/VALIDAZIONE_RUNs/FIGURE/DA_SATFLOAT_ppcon//SATELLITE//Fig4.7refScale/WINTER -l Plotlist_bio.xml -s 20190101 -e 20200101 -seas WINTER -run DA_SATFLOAT_ppcon`

**Figure:**
![h_Summer_Map_ppn_Ave 201701-201901_Int0000-0200m-0200m_refScale_mgm2d](https://github.com/CarolinaAmadio/Validation/assets/33064803/96e4b33d-badd-4f6f-b395-920eaa67cf9f)

Make sure to adapt the variables such as $INPUT_AGGR_DIR, $MASKFILE, $OUTDIR, $SEASON, $DATESTART, $DATEEND, and $RUN to match your specific setup.
 