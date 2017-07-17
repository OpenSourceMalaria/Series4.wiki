# **Physicochem/metabolism/PK**

The scheme below shows all the inherited met/PK data inherited, plus additional [data](http://malaria.ourexperiment.org/biological_data/8408/post.html) for compounds more recently [sent](http://malaria.ourexperiment.org/biological_data/8226/post.html) to Monash (green). (Associated discussion: GHI [107](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/107)). [ Dec 2016: Tool for predicting sites of metabolism](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/471)

![Series 4 Compounds Evaluated for Solubility and Metabolic Clearance](http://www.openwetware.org/images/f/ff/Metabolism_Summary.png)

For the more recent set, solubility was still seen as low and needs improving. The metabolic stability measured for the recent set appears not to be a mouse-specific event and needs to be improved to deliver a candidate. Met ID data (below) could help in the design of new analogs with improved stability. Is there a correlation between metabolic stability and Log D?

Some [inherited data](http://malaria.ourexperiment.org/biological_data/7934) where the nature of the assay used was not clear: MMV669360 CLint 142 uL/min/kg and t1/2 = 12 min. 

The PK curve for the relatively weak amide MMV670246 is shown below for oral & IV legs & parameters. The original data are contained in [this picture](http://www.openwetware.org/wiki/Image:MMV670246_rat_PK_data.png).

![MMV670246 in rat PK](http://www.openwetware.org/images/8/84/MMV670246_rat_PK.png)

A compound with better _in vitro_ balance is MMV670652 but this compound has not been in rat PK. It may be possible to improve potency by synthesis of the more potent enantiomer - this is being addressed through synthesis of the synthetically simpler methyl analog [OSM-S-208](http://malaria.ourexperiment.org/osm_procedures/9907/OSMS208.html), the enantioenriched version of which was MMV669844.

The data for MMV639565 were contained in an inherited [PDF summary of pharmacokinetics and efficacy](http://malaria.ourexperiment.org/biological_data/7960/post.html).

As would be expected HLM ''vs.'' RLM shows a general correlation with approx 4-fold shift on average. However, for most of the more potent analogs, this increases to over 10-fold. The figure below shows the 4 sub 30 nM compounds with HLM & RLM measured: MMV670652, MMV670945, MMV670438 and MMV670947. (_It looks like there are several other compounds here exhibiting good metabolic parameters for which we do not have data_)

![HLM vs RLM](http://www.openwetware.org/images/d/de/HLM_vs_RLM.png)