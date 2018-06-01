# **Mechanism of Action: Possible PfATP4 Activity Deduced from Parasite Ion Regulation Assays**

The following five compounds inherited compounds were evaluated in parasite ion regulation assays in the [Kirk Laboratory](http://biology.anu.edu.au/research/labs/kirk-lab-membrane-transport-parasites) in 2013, with a subsequent set of seven compounds evaluated in 2014; the hypothesis is that PfATP4 is a Na<sup>+</sup> ATPase that exports Na<sup>+</sup> and imports H<sup>+</sup> (or equivalent) and that the effects of the compounds on Na<sup>+</sup> concentration and pH are attributable to inhibition of this activity. Structures, potency, metabolism/solubility and raw PfATP4 assay data are [here](http://malaria.ourexperiment.org/biological_data/7934/).

![Compounds so far Evaluated in the Kirk Ion Regulation Assay](http://www.openwetware.org/images/5/5d/Updated_PfATP4_Activities.jpg)

(Compounds that are inactive do not dissipate the plasma membrane Na<sup>+</sup> gradient or increase the plasma membrane pH gradient, consistent with them not inhibiting PfATP4 at the concentration tested. The other compounds dissipated the plasma membrane Na<sup>+</sup> gradient and increased the plasma membrane pH gradient at a concentration of 2 μM, consistent with them being PfATP4 inhibitors.)

There is a correlation: compounds inactive in these assays are not potent vs the parasite.

Three Series 4 compounds were evaluated against four resistant strains (Dd2 parent and three different PfATP4 mutants) ([ELN entry](http://malaria.ourexperiment.org/biological_data/10943) and GHI [251](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/251)) in the laboratories of Kiaran Kirk and David Fidock [data here](http://malaria.ourexperiment.org/biological_data/11448/post.html). The compounds were found to have reduced efficacy against the PfATP4 mutants when compared to the parent Dd2 strain. These results have more recently been complemented by a similar experiment from [Chase Smith and the Broad Institute](https://github.com/OpenSourceMalaria/Series4/issues/16), also indicating a shared MoA.

Following the synthesis of the 18 compounds for the [Frontrunners campaign](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/400) in 2016, these and another 18 novel compounds were evaluated in the Ion Regulation assay. Data is posted [here](https://github.com/OpenSourceMalaria/OSM_To_Do_List/issues/477).

![](https://raw.githubusercontent.com/OpenSourceMalaria/Series4/master/Wiki%20Files/PfATP4_2016.png)

~92% of the 2016 data set shows correlation between potency and PfATP4 activity. **However**, the three compounds highlighted in red appear to not follow this trend, with them having activity in one assay but not the other.

[PfATP4 is the apparent target of a number of different chemotypes](http://www.sciencedirect.com/science/article/pii/S2211320715300051).

PfATP4 is implicated in the MoA of several other leading antimalarials in development: [the spiroindolone KAE609](http://www.sciencedirect.com/science/article/pii/S1931312813000358), the [pyrazoleamides](http://www.nature.com/ncomms/2014/141125/ncomms6521/full/ncomms6521.html), the [dihydroisoquinolone (+)-SJ-733](http://www.pnas.org/content/111/50/E5455) and various [aminopyrazoles](http://pubs.acs.org/doi/10.1021/cb500616x).
A striking diversity of other compounds ([from the malaria box](http://onlinelibrary.wiley.com/doi/10.1111/mmi.12765/abstract)) behave in the same way ([summarised here](http://malaria.ourexperiment.org/the_osm_blog/11547/The_Mysterious_World_of_ATP4_Inhibitors.html)), leading to the question: is PfATP4 really the target?
There is no physical proof of binding between any of these compounds and PfATP4, because the protein has not yet been generated pure or crystallised. There is a [homology model](http://www.pnas.org/content/111/50/E5455).
Cross-resistance has been seen between parasites grown to be resistant to compound X (where there are mutations that are associated with PfATP4) and then tested with compound Y, including for the Series 4 compounds, as above.
A current project strand is to develop a pharmacophore model that throws light on which compounds will be active in Kiaran's assay, and how they might be binding to PfATP4 (in part to allow us to de-prioritise the development of any more compounds having this same target). [ An initial attempt at developing this model was unsuccessful](http://malaria.ourexperiment.org/pharmacophore_modelling_/7971/Pharmacophore_Modelling_of_the_Malaria_Box_PfATP4_Active_Compounds.html) (i.e. not predictive - see the figure, where the "P Model predictions" correlate poorly with what was found in the ion regulation assay) possibly because the model did not allow for overlapping binding sites or take into consideration compound chirality. Model generation now needs to be re-attempted, and OSM needs community expertise in this area to proceed.
