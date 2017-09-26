---++ Growing Trips from Base Year
---+++ Externals

External trips use two input files:<br />1. inputs/supplementals/generation/externals.csv
   * only shopping trips are generated, which are used to balance observed vehicle flows from the following file
2. inputs/supplementals/distribution/External_Work_NonWork_Inputs.xlsx
   * the number of trips flowing into and out of external stations by mode, sourced from JBLM travel study
To estimate future trips, the base values are assumed to grow at the same rate as employment, which is a 45% increase between 2014 and 2040. Trips to/from JBLM stations, however, are to remain constant over time.

-- Main.BriceNichols - 24 Jul 2017