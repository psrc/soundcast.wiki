The Puget Sound region is home to a number of military bases that house and employee thousands of enlisted staff and civilian workers. Daysim does not account for trips to and from these locations so they are handled with a separate submodel. This processing occurs within `scripts/supplemental/military_parcel_loading.py`

Enlisted personnel are placed on military parcels according to current distributions and do not grow into future, concurrent with military plans of steady staffing into the future. These military-specific parcels are appended to the original land-use file, providing a new set of households and workers for Daysim, thereby allowing travel to and from military zones. 

## JBLM
Joint Base Lewis McChord is one of the largest employers in the region. Travel in and out of the installation is constrained to 17 gates spread throughout the installation where more than 153,000 daily vehicle trips occur everyday. In SoundCast, trips to and from JBLM are matched to base year observations by gate. This is accomplished by treating each gate as a separate traffic analysis zone and scaling the total trips at each gate to the observed gate volumes.

Trips are broken down by work and non-work related trip purposes using existing staffing levels. Work trips are then distrusted to fixed locations based on license plate and zip code surveys while non-work related trips rely on a gravity model distribution.

* **Total Workers Commuting from Off Base: 41,700**
* **Total Daily Work Trips to JBLM: 83,400 (each worker gets 2 work trips)**
* **Total Daily Non-Work Trips: 69,700**

Work trips for each gate are distributed to TAZ's around the region using the results of a JBLM zip code survey and Bluetooth observations of flow from a 2013 survey performed for the Washington State Department of Transportation. The distribution of these trips remains constant into the future. These distributions vary for each gate.

Subarea Name	Inbound	Outbound
* I-5 Thurston	57%	57%
* DuPont	11%	11%
* Steilacoom  /University Place	10%	10%
* Lakewood	5%	5%
* Tacoma	6%	6%
* King County	0%	0%
* Puyallup	6%	6%
* East Pierce County	3%	3%
* Kitsap Peninsula	2%	2%
* Lewis Main	0%	0%
* Lewis North	0%	0%
* Total	100%	100%
