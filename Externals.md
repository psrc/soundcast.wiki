Daysim estimates travel behavior only for people within the 4-county PSRC region. However, there is a significant amount of travel between the region and adjacent counties. Trips from or to outside regions (or across the region without stopping, such as along I-5) are included as "supplemental" trips in Soundcast, using a separate modeling approach. 

External trips use two input files

1. inputs/supplementals/generation/externals.csv
   * only shopping trips are generated, which are used to balance observed vehicle flows from the following file. 

2. inputs/supplementals/distribution/External_Work_NonWork_Inputs.xlsx* the number of trips flowing into and out of external stations by mode, sourced from JBLM travel study
To estimate future trips, the base values are assumed to grow at the same rate as employment, which is a 45% increase between 2014 and 2040. 

Trips to/from JBLM stations, however, are to remain constant over time.
