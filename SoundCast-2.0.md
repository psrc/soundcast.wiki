SoundCast 2.0 includes the following model improvements:
* [truck model improvements](https://github.com/psrc/soundcast/wiki/SoundCast-2.0---Trucks)
* [the use of the 2014 household survey for estimation](https://github.com/psrc/soundcast/wiki/SoundCast-2.0---Re-estimation)
* [calibration to 2014 observed network conditions](https://github.com/psrc/soundcast/wiki/SoundCast-2.0-Calibration)
* [sensitivity tests](https://github.com/psrc/soundcast/wiki/SoundCast-2.0---Sensitivity-Tests)
* [airport model improvements](https://github.com/psrc/soundcast/wiki/SoundCast-2.0-Airport)
* [bike assignment and mode choice](https://github.com/psrc/soundcast/wiki/SoundCast-2.0-bike-assignment-and-mode-choice)
* the refresh of input variables to a 2014 base year

The 2014 data that was updated includes: parcel-based land use, the synthetic population, external demand, networks, fares, airport demand, tolls, parking costs, and park and ride capacities.


Implement mode choice for trucks, externals, special generators
•
Inclusion of bike skims in estimation/calibration, use of new parcel accessibility metric code, new truck improvements
•
Refinement of VDFs and arterial delay


Decrease in runtime!
Implement mode choice for trucks, externals, special generators
•
Inclusion of bike skims in estimation/calibration, use of new parcel accessibility metric code, new truck improvements
•
Refinement of VDFs and arterial delay


IXXI Work trips are now based on LEHD Flow Data
Increased volume further into the region.
Non Work Trips distributed using gravity model.
Updated external flows now match WSDOT counts
Using a Daysim feature that accounts for IXXI trips.
Using Airport Survey to create trip table. 
Implemented a mode choice model for these trips.  


 Light Truck Category is intended to capture commercial 	vehicle trips.
Both the Survey and Soundcast do include some portion of these types of trips. 
This is a hard category to validate:
No counts.
No observed Data (flows).

 Four Scenarios:
No Build (2014 network, 2040 land use)
No Toll (2040 network & land use
Toll 10/5 (2040 network, 2040 land use, 10 cents per mile during peak, 5 cents off peak)
Toll 20/2 (2040 network, 2040 land use, 20 cents per mile during peak, 2 cents off peak)
Show Dashboard
https://public.tableau.com/profile/psrc.data#!/vizhome/Soundcast-2040-Sensitivity-Tests/SoundcastResults

2014 Base
2014 Base Land Use and Highway + 2040 Transit

Tableau Notebook:
https://public.tableau.com/profile/psrc.data#!/vizhome/Soundcast-2040-Transit-2014-Pop/SoundcastResults


