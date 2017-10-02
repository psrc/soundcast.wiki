The following table lists the directories and files in `inputs` folder under the master model directory.

|Name|Type|Description|
|:----|:----|:-----------|
|**Network**|
|[networks](https://github.com/RSGInc/BKRCast/wiki/Inputs#networks)|Directory|Network inputs|
|[vdfs](https://github.com/RSGInc/BKRCast/wiki/Inputs#vdfs)|Directory|Volume-delay functions|
|[Fares](https://github.com/RSGInc/BKRCast/wiki/Inputs#fares)|Directory|Transit fare files|
|[tolls](https://github.com/RSGInc/BKRCast/wiki/Inputs#tolls)|Directory|Toll inputs|
|**Land Use**|
|[accessibility](https://github.com/RSGInc/BKRCast/wiki/Inputs#accessibility)|Directory|Parcel accessibility (buffer) inputs|
|[2014](https://github.com/RSGInc/BKRCast/wiki/Inputs#2014)|Directory|Land-use and skim inputs for 2014 scenario|
|[lu_type.csv](https://github.com/RSGInc/BKRCast/wiki/Inputs#lu_typecsv)|File|Land-use type definitions|
|**DaySim**|
|[parcels_urbansim.txt](https://github.com/RSGInc/BKRCast/wiki/Inputs#primary-parcel-file-parcels_urbansimtxt)|File|Primary parcel file; this is an input to accessibility calculations that produces a buffered parcel file for DaySim|
|[node_index_2014.txt](https://github.com/RSGInc/BKRCast/wiki/Inputs#node-index-file-node_index_2014txt)|File|Node index file|
|[node_to_node_distance_2014.h5](https://github.com/RSGInc/BKRCast/wiki/Inputs#node-to-node-distance-file-node_to_node_distance_2014h5)|File|Node-to-node shortest distances|
|[parcel_nodes_2014.txt](https://github.com/RSGInc/BKRCast/wiki/Inputs#parcel-to-nodes-file-parcel_nodes_2014txt)|File|Nearest all-street nodes for parcels|
|[p_r_nodes.csv](https://github.com/RSGInc/BKRCast/wiki/Inputs#park-and-ride-nodes-p_r_nodescsv)|File|Park-and-ride locations|
|[bkr_worker_ixxifractions.dat](https://github.com/RSGInc/BKRCast/wiki/Inputs#ixxi-worker-fractions-bkr_worker_ixxifractionsdat)|File|Zone-based shares of workers who are in-commuting and out-commuting| 
|[TAZIndex.txt](https://github.com/RSGInc/BKRCast/wiki/Inputs#zone-file-tazindextxt)|File|Zone index file|
|[hh_and_persons.h5](https://github.com/RSGInc/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5)|File|Synthetic population|
|[TAZ_District_CrossWalk.csv](https://github.com/RSGInc/BKRCast/wiki/Inputs#zone-to-district-correspondence-taz_district_crosswalkcsv)|File|Zone-to-district correspondence|
|[bkr_roster.csv](https://github.com/RSGInc/BKRCast/wiki/Inputs#daysim-roster-file-bkr_rostercsv)|File|DaySim impedance roster file|
|[bkr-roster.combinations.csv](https://github.com/RSGInc/BKRCast/wiki/Inputs#daysim-roster-combinations-file-bkr-rostercombinationscsv)|File|Input for mode/path-type combinations in DaySim|
|[coefficients](https://github.com/RSGInc/BKRCast/wiki/Inputs#coefficients)|Directory|DaySim coefficient files|
|[shadow_pricing](https://github.com/RSGInc/BKRCast/wiki/Inputs#shadow-pricing)|Directory|Starting shadow prices|
|**Auxiliary Models**|
|[supplemental](https://github.com/RSGInc/BKRCast/wiki/Inputs#supplemental)|Directory|Supplemental model inputs|
|[bikes](https://github.com/RSGInc/BKRCast/wiki/Inputs#bikes)|Directory|Bike model inputs|
|[trucks](https://github.com/RSGInc/BKRCast/wiki/Inputs#trucks)|Directory|Truck model inputs|
|[4k](https://github.com/RSGInc/BKRCast/wiki/Inputs#4k)|Directory|Truck model inputs based on estimates from trip-based 4k model
|[etc](https://github.com/RSGInc/BKRCast/wiki/Inputs#etc)|Directory|Other inputs; see trips and household survey file
|**Skim and Assignment**|
|[IntraZonals](https://github.com/RSGInc/BKRCast/wiki/Inputs#intrazonals)|Directory|Input files for intrazonal travel time calculations|
|[skim_params](https://github.com/RSGInc/BKRCast/wiki/Inputs#skim_params)|Directory|Parameter settings for skimming and assignment|
|[daysim_outputs_seed_trips.h5](https://github.com/RSGInc/BKRCast/wiki/Inputs#daysim_outputs_seed_tripsh5)|File|DaySim seed trips for initial assignment|
|[skim_flags.csv](https://github.com/RSGInc/BKRCast/wiki/Inputs#skim_flagscsv)|File|

## Network

### networks
The following table lists the network-related inputs:

|Name|Type| Description|
|:----|:-----|:----|
|[tod]_roadway.in|File|Roadway network file by time of day (tod): am, md, pm, ni
|[tod]_transit.in|File|Transit network file by time of day (tod): am, md, pm, ni
|[tod]_turns.in|File|Turns network file by time of day (tod): am, md, pm, ni
|vehicles.txt|File|List of transit vehicles and characteristics
|modes.txt|File|List of modes and their characteristics
|sc_headways.csv|File|Transit headways by route and time period
|rdly|Directory|Contains `[tod]_rdly.txt` files; road delays by time of day (tod): am, md, pm, ni
|fixes|Directory|Contains a subdirectory `ferries` that contains `[tod]_roadway.in` files; roadway network changes for ferries by time of day (tod): am, md, pm, ni

### vdfs
The following table lists the text files (by time period) describing volume-delay functions (vdfs) for both roadway and transit assignments:

|File|Description|
|:----|:------|
|vdfs6to9.txt|Volume-delay functions for AM period (6:00 a.m. to 9:00 a.m.)
|vdfs9to1530.txt|Volume-delay functions for MD period (9:00 a.m. to 3:30 p.m.)
|vdfs1530to1830.txt|Volume-delay functions for PM period (3:30 p.m. to 6:30 p.m.)
|vdfs1830to6.txt|Volume-delay functions for NI period (6:30 p.m. to 6:00 a.m.)

### fares
The following table lists input files providing transit fares, by transit zones: 

|File|Description|
|:----|:------|
|am_fares_farebox.in| AM off-peak farebox fares (2010 dollars); the structure of the file: origin zone, destination zone, fare($)
|md_fares_farebox.in| MD off-peak farebox fares (2010 dollars); the structure of the file: origin zone, destination zone, fare($)
|am_fares_monthly_pass.in| AM peak monthly pass cost (2010 dollars); the structure of the file: origin zone, destination zone, pass cost($)
|md_fares_monthly_pass.in| MD off-peak monthly pass cost (2010 dollars); the structure of the file: origin zone, destination zone, pass cost($)
|transit_fare_zones.grt| Transit fare zones: gt1 (seattle ride free), gt2 (seattle), gt3 (king county), gt4 (everett transit), gt5 (snohomish county), gt6 (pierce county), gt7 (kitsap county), gt8 (kitsap - walk to ferry)

### tolls
The following table lists input files providing cost (tolls or fare) to use the roadway system and include ferries:

|File|Description|
|:----|:------|
|[tod]_roadway_tolls.in| Roadway tolls by time of day (tod): am, md, pm, ni; the file does not have a header and structured in the following format: fromnode, tonode, sov toll, hov2 toll, hov3 toll, light truck toll, medium truck toll, heavy truck toll
|ferry_vehicle_fares.in|Fare for vehicles on ferry; the file does not have a header and structured in the following format: fromnode, tonode, sov fare, hov2 fare, hov3 fare, light truck fare, medium truck fare, heavy truck fare
|bridge_ferry_flags.in| Bridge and ferry flags (not being used?)

## Land Use

### 2014
The following table lists land-use and seed skim inputs for the 2014 scenario; in the beginning of a model run, these inputs are copied to corresponding directories. The directory contains two subdirectories:
* landuse
* seed_skims

The `landuse` subdirectory contains files for accessibility calculations:

|File|Description|
|:----|:----|
|daily_parking_costs.csv|Daily parking cost in format: ensemble, avg. daily cost
|hourly_parking_costs.csv|Hourly parking cost in format: ensemble, avg. hourly cost
|hh_and_persons.h5|Synthetic population in HDF5 format; the file contains `Household` and `Person` data
|distribute_jblm_jobs.csv|Format: parcel_id, taz, employment, x_coord (feet), y_coord (feet)
|parcels_urbansum.txt|Input parcel file with land-use data
|parcels_military.csv|Military parcel employment in format: parcel_id, taz, employment, x_coord (feet), y_coord (feet)

The `seed_skims` sub-directory contains seed skims for four time periods. These skims are used to speed up run time. The seed skims can be updated by simply copying them from a previous model run and put in this sub-folder. When `run_skims_and_paths_seed_trips` is set to `False` and `run_copy_seed_skims` is set to `True` in [input_configuration.py](https://github.com/RSGInc/BKRCast/blob/master/input_configuration.py), the model copies these skims to the `inputs` folder for DaySim to use. Alternatively, if you do not want to use seed skims, set `run_skims_and_paths_seed_trips` to `True` and the model will build an initial set of skims (travel times, costs and distances) using DaySim seed trips.

|File|Description|
|:----|:----|
|6to9.h5|Skims for AM period (6:00 a.m. to 9:00 a.m.)
|9to1530.h5|Skims for MD period (9:00 a.m. to 3:30 p.m.)
|1530to1830.h5|Skims for AM period (3:30 p.m. to 6:30 p.m.)
|1830to6.h5|Skims for AM period (6:30 p.m. to 6:00 a.m.)

### accessibility
This directory contains input files for parcel accessibility calculations; the accessibility calculations involve generating a buffered parcel file:

|File|Description|
|:----|:----|
|all_streets_links_2014.csv|All street network links in format: from_node, to_node, length
|all_streets_nodes_2014.csv|All street nodes in format: node_id, x_coord (feet), y_coord (feet)
|distribute_jblm_jobs.csv|Format: parcel_id, taz, employment, x_coord (feet), y_coord (feet)
|enlisted_personnel.csv| Not needed?
|parcels_military.csv|Military parcel employment in format: parcel_id, taz, employment, x_coord (feet), y_coord (feet)
|parcels_urbansim.txt|Input parcel file with landuse data
|PugetSoundNetwork.h5|Not needed?
|PugetSoundNetworkAddons.h5|Not needed?
|transit_stops_2014.csv|A list of transit stops with submode flags; the file is structured as: light_rail, commuter_rail, brt, ferry, bus, express, x_coord (feet), y_coord (feet)

In DaySim, it is important to have measures not only of within a particular parcel but also what lies in the area immediately surrounding each parcel. These measures are created by defining a “buffer” area around each parcel and counting what lies inside the buffer. These variables can then be used in DaySim in a way similar to how zonal land use and density variables are used in TAZ-based models, with the advantage that the buffer is defined in exactly the same way for each parcel. The process of calculating buffered variables is called accessibility calculations. 

The buffer variables that DaySim uses include:

* The number of households in the buffer;
* Employment (number of jobs) in the buffer in various employment sectors;
* Enrollment in schools in the buffer, segmented by grade schools and colleges;
* The number of spaces and average price of paid off-street parking in the buffer;
* The number of transit stops within the buffer (segmented by sub-mode, if relevant);
* The number of street intersections in the buffer, segmented by 1-node (dead-end or cul-de-sac), 3-node (T-junction), and 4+node intersections

In addition, DaySim also uses the distance from the parcel centroid to the nearest transit stop (by transit sub-mode, if relevant), as well as the distance to the nearest open space area while simulating models.

The accessibility process requires all street network (all_streets_links_2014.csv and all_streets_nodes_2014.csv) inputs to determine parcel to parcel, parcel to intersection and parcel to transit stop distance. The process calculates buffer variables for a parcel by summing landuse variables of all parcels within a certain buffer distance of the particular parcel. As BKRCast is based on SoundCast, the all-street network is provided by PSRC. The all-street network is generally denser than the EMME highway network. The all-street network can be updated when there are significant changes in the network (more or fewer links). As the accessibility calculations use only link length (distance), the other link or node attributes do not matter. 

### lu_type.csv
The file contains land-use type definitions:

|Field|Description|
|:----|:----|
|description|Land-use description
|generic_land_use_type_id|Generic land-use ID
|land_use_name|Land-use type
|land_use_type_id|Land-use ID
|unit_name|Unit: building_sqft or parcel_sqft

## DaySim

### Primary Parcel File (parcels_urbansim.txt)

This file is ASCII delimited with a header record. `Real>=0` indicates a non-negative number that does not need to be an integer value.

|Field	        |Valid Values	|Description|
|:------        | :--------------:| :---------|
|PARCELID	|1-9999999	|The parcel ID number; values must be unique positive integers, in ascending order (gaps are permitted, but are not efficient for memory)
|XCOORD_P	|1-999999999	|The x coordinate of the parcel centroid, in integer length units (typically SPF)  
|YCOORD_P	|1-999999999	|The y coordinate of the parcel centroid, in integer length units (typically SPF)  
|SQFT_P	|0-999999999	|The area of the parcel, in thousands of square-length units (typically sqft, does not need to be an integer)
|TAZ_P	|1-9999999	|The zone that the parcel is in; must be a valid zone_id in the “zone” file 
|LUTYPE_P	|0-9999999	|A land-use type value; this variable currently has no mandatory use in the DaySim code and is available for region-specific use 
|HH_P	|Real >=0	|The number of households residing on a parcel 
|STUGRD_P 	|Real >=0	|The number of grade school (K-8) students enrolled in schools on a parcel 
|STUHGH_P       |Real >=0	|The number of high school (9-12) students enrolled in schools on a parcel; if this is not available separately, then set to 0 and put the number of K-12 students in stugrd_p
|STUUNI_P	|Real >=0	|The number of university/college students enrolled in schools on a parcel  
|EMPEDU_P   	|Real >=0	|The number of educational employees working on a parcel 
|EMPFOO_P 	|Real >=0	|The number of food service employees working on a parcel 
|EMPGOV_P	|Real >=0	|The number of government employees working on a parcel 
|EMPIND_P 	|Real >=0	|The number of industrial employees working on a parcel 
|EMPMED_P       |Real >=0	|The number of medical employees working on a parcel 
|EMPOFC_P	|Real >=0	|The number of (other) office employees working on a parcel 
|EMPRET_P	|Real >=0	|The number of retail employees working on a parcel 
|EMPSVC_P	|Real >=0	|The number of (other) service employees working on a parcel 
|EMPRSC_P       |Real >=0       |The number of retail and service employees working on a parcel; DaySim does not use this category
|EMPOTH_P	|Real >=0	|The number of other sector employees working on a parcel; typically contains construction, agriculture, and mining 
|EMPTOT_P	|Real >=0	|The total number of employees working on a parcel; should equal the sum of the nine previous fields
|PARKDY_P	|Real >=0	|The number of paid public off-street parking spaces on a parcel with per-day pricing  (May overlap with parkhr_p if have both types of pricing)
|PARKHR_P	|Real >=0	|The number of paid public off-street parking spaces on a parcel with per-hour pricing (May overlap with parkdy_p if have both types of pricing.)
|PPRICDYP	|Real >=0	|The average price of public off-street parking spaces on a parcel with per-day pricing (In cents per day)
|PPRICHRP	|Real >=0	|The average price of public off-street parking spaces on a parcel with per-hour pricing (In cents per hour)
|APARKS         |Real >=0       |Publicly accessible open-space area on a parcel
|NPARKS         |Real >=0       |The number of publicly accessible open space areas on a parcel 

The accessibility calculations use this parcel file and produce a buffered parcel file (`buffered_parcels.dat`) that is then used by DaySim. The relevant DaySim configuration parameters for the buffered parcel file include the following:
* RawParcelPath  (string file name and path)
* RawParcelDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)
* UseShortDistanceNodeToNodeMeasures (set True if node distance files are available)
* UseShortDistanceCircuityMeasures (set True if circuity measures are available on the parcel file; the NodeToNodeMeasures setting takes precedence over this one)
* MaximumBlendingDistance (the maximum distance, in miles, to which the short-distance measures are used to adjust zone-to-zone skim-based travel times) 

### Node Index File (node_index_2014.txt)
This file is ASCII delimited with a header record.

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|ANodeID	|1-9999999	|The ANode ID, from the all-streets network; for efficiency, there should be a node present in the ParcelNode file 
|FirstRecord	|1-999999999	|The position in the NodeNodeDistances file for the first record with ANodeID as the A node
|LastRecord	|1-999999999	|The position in the NodeNodeDistances file for the last record with ANodeID as the A node (LastRecord >= FirstRecord)

Relevant DaySim configuration parameters:
* NodeIndexPath  (string file name and path)
* NodeIndexDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)

### Node-to-Node Distance File (node_to_node_distance_2014.h5)
DaySim is designed to take advantage of more accurate distances for short distance on-street trips than are available from the TAZ-to-TAZ road network skims. These more accurate shortest-path node-to-node distances are calculated from an “All Streets Network” which is a network (as the name indicates) that consists of all the streets in the model region. A typical model network would only consist of freeways, expressways, and major and minor arterials.  This coarser network cannot accurately represent the accessibility between small geographies such as parcels. These short distance microzone-level impedances are most important for non-motorized trips such as bike and walk trips. Thus, facilities such a freeways and expressways, freeway ramps, and other facilities that are not available to non-motorized modes are excluded from the all-streets based network path building.  In addition, short driveways (if present) are also typically dropped from the all-streets network in order to reduce the computation burden.  The modified all streets network is then used to generate node-to-node shortest path distance. These short distance impedances are directly used by the Daysim choice models, in conjunction with more typical TAZ-based impedances. 

The node to node distance file needs to be updated only when there are significant changes in the all-street network (more or fewer links). As currently the node-to-node distances are created using based on shortest distance path (link length), the link attributes other than length do not matter. PSRC has a process to generate the distance file, so if an updated all-street network is available, the process can be run and an updated distance file can be generated.

This file is in HDF5 format.

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|ANodeID	|1-9999999	|The ANode ID, from the all-streets network; for efficiency, there should be a node present in the ParcelNode file
|BNodeID	|1-9999999	|The BNode ID, from the all-streets network; for efficiency, there should be a node present in the ParcelNode file; the file should be sorted first by ANodeID and then by BNodeID within ANodeID
|Distance	|1-999999999	|The node-node shortest-path distance, in length units (typically feet)  

Relevant DaySim configuration parameters:
* NodeDistancesPath  (string file name and path)
* NodeDistancesDelimiter  (ASCII code, 9=tab, 32=space, 44=comma, 0=binary)

### Parcel-to-Nodes File (parcel_nodes_2014.txt)
This file is ASCII delimited with a header record.

|Field	        |Valid Values	|Description|
|:------        | :--------------:| :---------|
|parcelid	|1-9999999	|The parcel ID number; this file must have the same number of records as the raw parcel file, with the parcel IDs in the same order
|node_id	|1-999999999	|The ID of the nearest all-streets network node; this is an integer that does not need to be unique in this file (two or more parcels may share the same nearest node.)  

Relevant DaySim configuration parameters:
* RawParcelNodePath  (string file name and path)
* RawParcelNodeDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)


### Park-and-Ride Nodes (p_r_Nodes.csv)

This file is for park and ride lot/path choice in DaySim. This file is an ASCII delimited file with a header record. 

|Field	        |Valid Values	|Description|
|:------        | :--------------:| :---------|
|Node_ID	|1-9999999	|The park-and-ride node ID number; values must be unique positive integers, in ascending order
|Zone_ID	|1-9999999	|The zone that the lot is associated in; must be a zone ID present in the raw zone file; may be either an internal (destination-eligible zone) or a special park-and-ride zone that allows more accurate zone-to-zone skims for park and ride  
|xcoord	        |1–9999999	|The x coordinate of the lot, in integer-length units (typically SPF)   
|ycoord	        |1–9999999	|The y coordinate of the lot, in integer-length units (typically SPF)   
|capacity	|0–9999999	|The number of parking spaces in the lot. A value of 0 makes the lot unavailable as a choice option, but can be useful for including a lot as a placeholder for future/alternative scenarios   
|cost	        |0–9999999	|The daily parking cost for the lot, in hundredths of monetary units (typically this is cents)  

Relevant DaySim configuration parameters:
* RawParkAndRideNodePath  (string file name and path)
* RawParkAndRidePathDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)
* ShouldReadParkAndRideNodeSkim (if true, DaySim will get park and ride mode LOS from zone-to-zone skims listed in the Roster, rather than using lot/path choice)
* MaximumMilesToDriveToParkAndRide (to save run time, a limit on the drive search radius for park-and-ride lot/path choice)
* MaximumRatioDriveToParkAndRdieVersusDriveToDestination (to save run time and avoid illogical lot choices, a limit on the ratio of the drive access distance to park-and-ride and the drive access distance to the final destination)

### IXXI Worker Fractions (bkr_worker_ixxifractions.dat)
This is a file that DaySim uses for the work location model. This is the file that is used to set the percentage of workers living in each zone that work outside the region and the percentage of jobs in each zone that are filled by workers living outside the region.  DaySim does not select a usual workplace or simulate internal home-work tours for the I-X fraction of workers, and makes the X-I fraction of jobs unavailable as usual work locations for regional residents. Both fractions tend to be larger toward the edges of modeled regions.

The file is an ASCII delimited file with optional header.

|Field	        |Valid Values	|Description|
|:------        | :--------------:| :---------|
|Zone_ID	|1-9999999	|The zone ID number; values must be unique positive integers, in ascending order; there must be the same number of records in the same order as in the raw zone file
|ix_frac	|0.00 – 1.00	|The fraction of workers living in the zone that have a usual work location outside the modeled region (not in a destination-eligible zone)  
|xi_frac	|0.00 – 1.00	|The fraction of jobs in the zone that are filled by workers living outside of the region (not in a destination-eligible zone)  

The relevant DaySim configuration parameters are:
* IxxiPath  (string file name and path)
* IxxiDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)
* IxxiFirstLineIsHeader (if true, DaySim requires a header record)

### Zone File (TAZIndex.txt)
This file indicates to DaySim which zone numbers are valid. If there are gaps in the zone numbering (unused zone numbers), then this file is used to set up a mapping from the nominal zone numbers to an internal zone numbering that is used to reduce the amount of memory required to save zone-to-zone skim matrices.

The file is ASCII delimited with a header record.

|Field	        |Valid Values	|Description|
|:------        | :--------------:| :---------|
|Zone_ID	|1 – 9999999	|The zone ID number used in the network software that produces skims; values must be unique positive integers, in ascending order.
|Zone_ordinal	|1 – 9999999	 |A zone index number internal to DaySim, which is mapped to Zone_id; values must be unique positive integers in ascending order; values will generally begin at 1 with no gaps in numbering, although gaps are allowed 
|Dest_eligible	|0 or 1	|A binary variable indicating whether or not a zone is eligible as a destination in Daysim; zones that are not eligible as destinations include external zones or special park-and-ride lot zones 
|External	|0 – 99	|This variable was originally used as a binary variable to indicate external zones, but was not used in the DaySim code; it is now used to indicate a district mapping of the zones; including district mapping is optional and only necessary if ODShadowPricing is used or if there are other region-specific variables that are district-based
|xcoord	|1 – 9999999	|This variable is optional and only needed if transit stop areas are used for transit skims; the x coordinate of the zone centroid, in integer length units (typically SPF)   
|ycoord	|1 – 9999999	|This variable is optional and only needed if transit stop areas are used for transit skims; the x coordinate of the zone centroid, in integer length units (typically SPF)   

Relevant DaySim configuration parameters include the following:
* RawZonePath  (string file name and path)
* RawZoneDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)

### Synthetic Population (hh_and_persons.h5)

**Household**

|Field	        |Valid Values	|Description|
|:------        | :--------------:| :---------|
|hhno	|1 - 9999999	|The household ID number; values must be unique positive integers and should be in ascending order
|hhsize	|1 – 99	|The number of persons in the household; must equal the number of person records for the household in the raw person file  
|hhvehs	|0 - 99	|The number of autos in the household; this could be made optional as input, as it is computed by DaySim
|hhwkrs	|0 – 99	|The number of workers in the household; this could be made optional as input, as it is computed by DaySim from the person records
|hhftw	|0 – 99	|The number of HH members with person type=full-time worker; this could be made optional as input, as it is computed by DaySim
|hhptw	|0 – 99	|The number of HH members with person type=part-time worker; this could be made optional as input, as it is computed by DaySim
|hhret	|0 – 99	|The number of HH members with person type=retired adult; this could be made optional as input, as it is computed by DaySim
|hhoad	|0 – 99	|The number of HH members with person type=other non-working adult; this could be made optional as input, as it is computed by DaySim
|hhuni	|0 – 99	|The number of HH members with person type=university student; this could be made optional as input, as it is computed by DaySim
|hhhsc	|0 – 99	|The number of HH members with person type=grade school student age 16+; this could be made optional as input, as it is computed by DaySim
|hh515	|0 – 99	|The number of HH members with person type=child age 5-15; this could be made optional as input, as it is computed by DaySim
|hhcu5	|0 – 99	|The number of HH members with person type=child age 0-4; this could be made optional as input, as it is computed by DaySim
|hhincome	|-1  – 9999999	|The household annual income, in integer dollars; a negative value is interpreted as missing data in DaySim estimation mode
|hhownrent	|1 – 9	|Household own versus rent status; this could be made optional as input, as it is not currently used in the DaySim model code 
|hhrestype	|1 – 9	|Household residence building type; this could be made optional as input, as it is not currently used in the DaySim model code
|hhparcel	|1 – 9999999	|The ID of the parcel on which the household lives; must be a parcel ID found in the raw parcel file
|hhhtaz	|1 – 9999999	|The ID of the zone in which the household lives; this could be made optional as input, as the parcel file has the parcel-zone correspondence
|hhexpfac	|Real >= 0	|The expansion factor for the household; a non-negative real number that is typically 1.0 in a synthetic population
|samptype	|0 - 99	|The type of sample used; this could be made optional as input, as it is not used in the DaySim model code, but can be useful with survey data in model estimation to identify different sample types

Relevant DaySim configuration parameters:
* RawHouseholdPath  (string file name and path)
* RawHouseholdDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)

**Person**

|Field	        |Valid Values	|Description|
|:------        | :--------------:| :---------|
|hhno	|1 - 9999999	|The household ID number; values must be unique positive integers, and should be in ascending order; must be present in the Household file
|pno	|1 – 99	|The person sequence number within the household; values must be unique positive integers within a household, and in ascending order from 1 up to “hhsize” in the Household file 
|pptyp	|1 - 8	|Person type (1=full time worker, 2=part time worker, 3=non-worker age 65+, 4=other non-working adult, 5=university student, 6=grade school student/child age 16+, 7=child age 5-15, 8=child age 0-4); this could be made optional and computed within DaySim for synthetic populations based on ACS PUMS; for other survey data, the coding and rules may be more variable and better done outside DaySim
|pagey	|0 – 99	|Age in years (integer)
|pgend	|1 – 9	|Gender (1=male, 2=female, 9=missing data for estimation)
|pwtyp	|0 - 2	|Worker type (0=non-worker, 1=full time worker, 2=part time worker)
|pwpcl	|-1 - 9999999	|Usual work location parcel ID; -1 for none/missing, otherwise must be a valid parcel ID present in the Parcel file 
|pwtaz	|-1 - 9999999	|Usual work location zone ID; this could be made optional as input as the Parcel file has the parcel-zone correspondence 
|pwautime	|-1 - 9999999	|The one-way peak auto travel time between the residence and usual work parcels; a real number of minutes, -1 if no usual work location; could be made optional as input, used as output for calibration
|pwautime	|-1 - 9999999	|The one-way peak auto travel distance between the residence and usual work parcels; a real number of miles, -1 if no usual work location; could be made optional as input, used as output for calibration
|pstyp	|0 - 2	|Worker type (0=non-student, 1=full time student, 2=part time student if known – part-time distinction not used in DaySim code)
|pspcl	|-1 - 9999999	|Usual school location parcel ID; -1 for none/missing, otherwise must be a valid parcel ID present in the Parcel file 
|pstaz	|-1 - 9999999	|Usual school location zone ID; this could be optional as input, as the Parcel file has the parcel-zone correspondence  
|psautime	|-1 - 9999999	|The one-way peak auto travel time between the residence and usual school parcels; a real number of minutes, -1 if no usual school location; could be made optional as input, used as output for calibration
|psautime	|-1 - 9999999	|The one-way peak auto travel distance between the residence and usual school parcels; a real number of miles, -1 if no usual school location; could be made optional as input, used as output for calibration
|puwmode	|-1 – 9	|The usual mode used to work; this is optional as it is a placeholder for possible models that may be added to DaySim in the future
|puwarrp	|-1 – 9	|The usual arrival period at work; this is optional as it is a placeholder for possible models that may be added to DaySim in the future
|puwdepp	|-1 – 9	|The usual departure period from work; this is optional as it is a placeholder for possible models that may be added to DaySim in the future
|ptpass	|0 – 1	|Transit pass ownership (0=no, 1=yes); this is computed by DaySim and could be made an optional input in application mode
|ppaidprk	|0 – 1	|Worker has to pay to park at work (0=no, 1=yes); this is computedby DaySim and could be made an optional input in application mode
|pdiary	|0 – 1	|Survey respondent used their diary? (0=no, 1=yes); this is only relevant for survey data in estimation and could be made optional in application mode
|pproxy	|0 – 1	|Survey responses by proxy? (1=no, 2=yes, 3=by mail, 9=missing); this is only relevant for survey data in estimation and could be made optional in application mode
|psexpfac	|Real >= 0	|The expansion factor for the person; a non-negative real number; in application mode, this could be made optional since it is set equal to hhexpfac

Relevant DaySim configuration parameters:
* RawPersonPath  (string file name and path)
* RawPersonDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)

### Zone-to-District Correspondence (TAZ_District_CrossWalk.csv)
This file is used by the popsampler process to identify zones corresponding to a district. Seven districts are identified: BKR, Kitsap, Pierce, Rest of King, Seattle, and Snohomish.

This is a comma-delimited file with a header record.

|Field	        |Valid Values	|Description|
|:------        | :--------------:| :---------|
|zone_id | 1-1355|Zone ID|
|district|"BKR," "Kitsap," "Pierce," "Rest of King," "Seattle," or "Snohomish" |District name

### DaySim Roster File (bkr_roster.csv)
The roster file is a convenient and flexible way to define which skim matrices are used for all modes/path types and level-of-service (LOS) variables for all times of day. 

The file is a CSV file with a header record.

|Field	      |Description|
|:------      | :---------|
|#variable	|Skim variable label, as referred to in the DaySim code
|mode	        |Skim mode label, as referred to in the DaySim code and present in the Roster Combinations file (walk, bike, SOV, HOV2, HOV3, transit, park-and-ride, school-bus, or other)
|path-type	|Path type label, as refereed to in the DaySim code, and the mode/path type combination must be TRUE in the Roster Combinations file (full-network, no-tolls, local-bus, light-rail, premium-bus, commuter-rail, or ferry)
|vot-group	|Value of time class, with boundaries set in the properties file; valid values are very-low, low, medium, high, very-high, or all 
|start-minute	|First minute for which skim applies, in minutes past midnight
|end-minute	|Last minute for which skim applies, in minutes past midnight; if lower than start-minute, then period spans midnight
|length	|The “zone” system used for the matrix; “maxzone” uses Zone, “transitstop” uses TransitStopArea, “null” returns a value of 0 instead of reading in a matrix (in which case the “file-type” and “name” columns should also be “null”)|
|File-type	|The format of the file (text-ij, TransCAD, Cube, Emme, VISUM-binary, HDF5, OMX, BIN, or null)
|name	|The matrix file name (plus the table name for HDF5 or OMX files); the directory path is assumed to be the same as for the Roster file
|field	|The matrix number on the file for the particular variable; for “text-ij,” it is the column number; for “Cube,” it is the Cube matrix number
|transpose	|If TRUE, DaySim will use the transpose of the matrix that is read in; this indicates that the origin and destination zones for the matrix should be “switched” and the transpose should be used 
|blend-variable	|This is the variable to use for “short-distance blending;” it is only relevant for the walk, bike, and auto modes, but not for transit; in practice, this should always be set as “distance," which is what the DaySim code assumes
|blend-path-type	|This is the path type to use for “short-distance blending;" if it is set to “null,” then DaySim assumes that the “blend-path-type” is the same as the “path-type” entry on the same row
|factor	|A factor to be applied to the matrix (e.g., 20 to turn walk distance to time); if null, then factor is 1
|scaling	|If TRUE, matrix is scaled by 100 before being stored as a 2-byte integer; BIN matrices are assumed to already be scaled

### DaySim Roster Combinations File (bkr-roster.combinations.csv)
The roster combinations file is used with the Roster file to determine which mode-path type combinations are valid in the Roster file. A “path type” is essentially a “submode” in DaySim, such as tolled versus nontolled networks for auto modes or local bus versus light rail (plus optional bus) networks for transit. The file has columns that enumerate the nine modes used in the current model system (walk, bike, SOV, HOV2, HOV3, transit, park-and-ride, school-bus, and other) and seven rows that enumerate the path types currently used (full-network, no-tolls, local-bus, light-rail, premium-bus, commuter rail, ferry). The cells are TRUE for valid combinations within DaySim and FALSE otherwise.

Here is an example of the file:

|#	        |Walk	|Bike	|SOV	|HOV2	|HOV3	|Transit |Park-and-Ride	|School Bus|Other|
|---------------|-------|-------|-------|-------|-------|--------|-------|-------|------|
|Full-Network	|TRUE	|TRUE	|TRUE	|TRUE	|TRUE	|FALSE	 |FALSE	|TRUE	|FALSE
|No-Tolls	|FALSE	|FALSE	|TRUE	|TRUE	|TRUE	|FALSE	 |FALSE	|FALSE	|FALSE
|Local-Bus	|FALSE	|FALSE	|FALSE	|FALSE	|FALSE	|TRUE	 |TRUE	|FALSE	|FALSE
|Light-Rail	|FALSE	|FALSE	|FALSE	|FALSE	|FALSE	|TRUE	 |TRUE	|FALSE	|FALSE
|Premium-Bus	|FALSE	|FALSE	|FALSE	|FALSE	|FALSE	|TRUE	 |TRUE	|FALSE	|FALSE
|Commuter-Rail	|FALSE	|FALSE	|FALSE	|FALSE	|FALSE	|TRUE	 |TRUE	|FALSE	|FALSE
|Ferry	        |FALSE	|FALSE	|FALSE	|FALSE	|FALSE	|TRUE	 |TRUE	|FALSE	|FALSE

### Coefficients
This directory contains 23 files providing coefficients for different DaySim models. The coefficient files are in *.F12 format and can be edited by the user for calibration purposes.

Here is a list of coefficient files in the directory:

|Coefficient File| Model|
|----------------|------------|
|[AutoOwnershipModel_psrcper1.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/AutoOwnershipModel_psrcper1.F12)| Auto ownership model
|[EscortTourModeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/EscortTourModeModel.F12)| Escort tour mode model
|[IndividualPersonDayPatternModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/IndividualPersonDayPatternModel.F12)| Individual person day pattern model
|[IntermediateStopGenerationModel_psrcper1.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/IntermediateStopGenerationModel_psrcper1.F12)|Intermediate stop generation model
|[IntermediateStopLocationModel_psrcper1.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/IntermediateStopGenerationModel_psrcper1.F12)| Intermediate stop location model
|[OtherHomeBasedTourModeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/OtherHomeBasedTourModeModel.F12)|Other home based tour mode model
|[OtherHomeBasedTourTimeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/OtherHomeBasedTourTimeModel.F12)|Other home based tour time model
|[OtherTourDestinationModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/OtherTourDestinationModel.F12)|Other tour destination model
|[PayToParkAtWorkplaceModel_psrcper1.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/PayToParkAtWorkplaceModel_psrcper1.F12)|Pay to park at workplace model
|[PersonExactNumberOfToursModel_psrcper1.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/PersonExactNumberOfToursModel_psrcper1.F12)|Person exact number of tours model
|[SchoolLocationModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/SchoolLocationModel.F12)|School location model
|[SchoolTourModeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/SchoolTourModeModel.F12)|School tour mode model
|[SchoolTourTimeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/SchoolTourTimeModel.F12)|School tour time model
|[TransitPassOwnershipModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/TransitPassOwnershipModel.F12)|Transit pass ownership model
|[TripModeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/TripModeModel.F12)|Trip mode model
|[TripTimeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/TripTimeModel.F12)|Trip time model
|[WorkbasedSubtourGenerationCoefficients_SACOG-v1.5.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/WorkbasedSubtourGenerationCoefficients_SACOG-v1.5.F12)|Work-based subtour generation model
|[WorkBasedSubtourModeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/WorkBasedSubtourModeModel.F12)|Work-based subtour mode model
|[WorkBasedSubtourTimeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/WorkBasedSubtourTimeModel.F12)|Work-based subtour time model
|[WorkLocationModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/WorkLocationModel.F12)|Work location model
|[WorkTourDestinationModel_psrcper1.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/WorkTourDestinationModel_psrcper1.F12)|Work tour destination model
|[WorkTourModeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/WorkTourModeModel.F12)|Work tour mode model
|[WorkTourTimeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/WorkTourTimeModel.F12)|Work tour time model

### Shadow Pricing
This directory contains "shadow_pricing.txt" file. This file, if `should_build_shadow_price` is set to `False`, is used as a starting point for shadow prices in order to obtain stable results. Fixed starting shadow prices is also helpful in replicating an activity-based run with the same inputs. The shadow prices are intermediate outputs of a DaySim run. In absence of initial shadow prices, set `should_build_shadow_price` is to `False` and the model will create shadow prices from scratch. The shadow prices should be built from scratch when the model is run with new sets of inputs. Once a model run produces satisfactory results, the shadow prices from that run can be used as starting shadow prices to future runs get stable results.

Shadow prices are used to constrain employment and school enrollment in a parcel by its actual capacity. In every feedback loop, BKRCast runs three iterations of DaySim with only work and school location choice models to create stable shadow prices. At each iteration of running the work location model, the shadow price for a particular parcel (or the corresponding TAZ if the number of workers in the parcel is smaller than a user-specified threshold) is incremented by an amount equal to `LN(Jobs in the land use data / Workers predicted to work there)*StepSize`, where StepSize is also a user-specified input.  There are other user-specified threshold-values that tell DaySim what is “close enough”, so that it doesn’t try to match everything exactly. 

## Auxiliary Models

### supplemental
This directory contains inputs used in supplemental models (external, group quarters and special generators).

|Name|Type|Description|
|:----|:----|:-----------|
|distribution|Directory|Inputs for supplemental trip distribution (empty)
|generation|Directory|Inputs for supplemental trip generation
|trips|Directory|Seed supplemental trips
|gravity_model.json|File|Gravity model coefficients by purpose, used in calculations of friction factors
|inc_college_dict.json|File|
|inc_k12_dict.json|File|
|inc_size_workers_dict.json|File|
|inc_veh_dict.json|File|
|matrix_balancing_spec.json|File|
|mode_dict.json|File|
|purp_tod_dict.json|File|
|time_dict.json|File|

The seed supplemental trips are used when `run_skims_and_paths_seed_trips` is set to `True` in input_configuration.py. In that case, BKRCast used DaySim seed trips and seed supplemental trips to assign an initial demand on the network and create an initial set of skims. The seed supplemental trips can be updated from a previous model run outputs.

While transferring PSRC's SoundCast model to BKRCast, the seed supplemental trips were converted from PSRC's 4k zone system to BKR's zone system using [this script](https://github.com/RSGInc/BKRCast/wiki/SoundCast-to-BKRCast#psrc2bkr_tripspy) under `psrc_to_bkrcast_scripts`. The conversion is no longer required as the supplemental trips from a previous BKRCast run (`outputs/supplemental/[tod].h5`) can be used as seed supplemental trips for any new BKRCast run.

### bikes
This directory contains inputs for bike model.

|Name|Description|
|----|-----------|
|bike_counts.csv|Bike counts in roadway network in format: inode, jnode, bike facility class, count
|emme_attr.in|Bike attributes in roadway network in format: inode, jnode, bike facility class, slope
|bkwt.in|Intermediate output with bike weights for roadway links in format: inode, jnode, bike weight

### trucks
This directory contains data and settings for the truck model.

|Name|Description|
|----|-----------|
|tazdata.in|Zone land-use variables; households by income, employment, group quarter population, college (full-time) enrollment
|hhemp|Household and employment data by zone
|trucks.in|Zones with industrial use allowed
|district19_ga.ens|Zone partions: ga01(Bellevue), ga02(Kirkland), ga03(Redmond), ga04(Bellevue Fringe), ga05(Kirkland Fringe), ga06(Redmond Fringe), ga07(External), ga08(External Stations), ga09(Park and Ride)
|agshar.in|Agricultural/forestry/fishing employment share in TAZ
|equipshar.in|Manufacturing (equipment) employment share in TAZ
|minshar.in|Mining share in TAZ
|prodshar.in|Manufacturing (products) employment share in TAZ
|tcushar.in|Transportation/communication/utilities employment share in TAZ
|whlsshar.in|Wholesale employment share in TAZ
|const.in|Construction employment in TAZ
|medium_trucks_ee.in|External-external medium truck trips (2014)
|medium_trucks_ei.in|External-internal medium truck trips (2014)
|medium_trucks_ie.in|Internal-external medium truck trips (2014)
|heavy_trucks_ee.in|External-external heavy truck trips (2014)
|heavy_trucks_ei.in|External-internal heavy truck trips (2014)
|heavy_trucks_ie.in|Internal-external heavy truck trips (2014)
|heavy_trucks_reeb_ee.in|needed?
|heavy_trucks_reeb_ei.in|needed?
|heavy_trucks_reeb_ie.in|needed?
|special_gen_light_trucks.in|Light-truck trips to special generators
|special_gen_medium_trucks.in|Medium-truck trips to special generators
|special_gen_heavy_trucks.in|Heavy-truck trips to special generators
|truck_operating_costs.in|Truck operating cost (cents per mile) by truck type
|matrix_balancing_spec.txt|Matrix balancing specifications for Emme module
|matrix_calc_spec.txt|Matrix calculation specifications for Emme module
|origin_emp_dict.txt|
|parcels_allowable_lu.txt|
|truck_emp_dict.txt|
|truck_gen_calc_dict.txt|
|truck_matrices_dict.txt|
|truck_tod_factor_dict.txt|
|input_skims.txt|

### 4k
This directory contains truck model inputs based on estimates from the trip-based 4k model.

|File Name|Description|
|----|------|
|auto.h5|Trips by four time periods|

### etc
This directory contains other inputs, such as seed trips for DaySim and survey files for DaySim outputs validation.

|File Name|Description|
|----|------|
|daysim_output_seed_trips.h5|Seed trips to use in first iteration of DaySim|
|survey.h5|Household travel survey for DaySim estimation validation summaries|

## Skim and Assignment

### IntraZonals
This directory contains files for intrazonal travel time calculations.

|File Name|Description|
|----|------|
|destination_tt.in|Terminal times (in minutes) destination/attraction trip end
|origin_tt.in|Terminal times (in minutes) origin/production trip end
|taz_acres.in|Zone area in acres

### skim_params
This directory contains settings for skimming and assignment.

|File Name|Description|
|----|------|
|time_of_day.json|
|time_of_day_crosswalk_ab_4k_dictionary.json|
|transit_fare_dictionary.json|
|emme_bank_dimensions.json|
|matrix_balancing_spec.json|
|temp_link_Calculation.json|
|bike_assignment.json|
|bike_network_setup.json|
|bike_skim_setup.json|
|bike_walk_assignment.json|
|bike_walk_matrix_dict.json|
|demand_crosswalk_ab_4k_dictionary.json|
|demand_matrix_dictionary.json|
|extended_transit_assignment.json|
|general_attribute_based_skim.json|
|general_generalized_cost_skim.json|
|general_path_based_assignment.json|
|general_path_based_volume.json|
|intrazonal_dictionary.json|
|link_calculation.json|
|matrix_calc_spec.json|
|matrix_calculation.json|
|node_calculation.json|
|tolls.json|
|transit_line_calculation.json|
|transit_line_definition.json|
|transit_segment_calculation.json|
|transit_skim_aggregate_matrix_names.json|
|transit_skim_setup.json|
|truck_model.json|
|user_classes.json|

### daysim_outputs_seed_trips.h5
This HDF5 format file contains DaySim seed trips to use in first iteration of DaySim when `run_skims_and_paths_seed_trips` is set to `True` in `input_configuration.py`. This file can be updated using the daysim trip outputs (.h5) from a previous model run. The file contains following data:

|Name|Description|
|----|------|
|[Trip](https://github.com/RSGInc/BKRCast/wiki/Outputs#trip-file-_triptsv)|Trips
|[Tour](https://github.com/RSGInc/BKRCast/wiki/Outputs#tour-file-_tourtsv)|Tours
|[Person](https://github.com/RSGInc/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5)|Persons
|[PersonDay](https://github.com/RSGInc/BKRCast/wiki/Outputs#person-day-file-_person_daytsv)|Person-day pattern
|[Household](https://github.com/RSGInc/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5)|Households
|[HouseholdDay](https://github.com/RSGInc/BKRCast/wiki/Outputs#household-day-file-_household_daytsv)|Household-day pattern

