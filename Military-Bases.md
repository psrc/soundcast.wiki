The Puget Sound region is home to a number of military bases that house and employee thousands of enlisted staff and civilian workers. Daysim does not account for trips to and from these locations so they are handled with a separate submodel. This processing occurs within `scripts/supplemental/military_parcel_loading.py`

Enlisted personnel are placed on military parcels according to current distributions and do not grow into future, concurrent with military plans of steady staffing into the future. These military-specific parcels are appended to the original land-use file, providing a new set of households and workers for Daysim, thereby allowing travel to and from military zones. 

## JBLM
Joint Base Lewis McChord is one of the largest employers in the region. Travel in and out of the installation is constrained to 17 gates spread throughout the installation where more than 153,000 daily vehicle trips occur everyday. In SoundCast, trips to and from JBLM are matched to base year observations by gate. This is accomplished by treating each gate as a separate traffic analysis zone and scaling the total trips at each gate to the observed gate volumes.

Trips are broken down by work and non-work related trip purposes using existing staffing levels.

Total Work Trips by JBLM Gate				
TAZ	Gate Name	In	Out	Total
3061	Camp Murray	1,089	1,089	2,178
3070	Lewis North	9,259	9,259	18,518
3346	McChord Family Housing	817	817	1,634
3348	McChord North Gate	109	109	218
3349	McChord Main	4,085	4,085	8,170
3350	McChord South	1,688	1,688	3,376
3351	Liberty	8,987	8,987	17,974
3352	Logistics Center	1,362	1,362	2,724
3353	Madigan	6,263	6,263	12,526
3354	DuPont	3,812	3,268	7,080
3355	East Gate	3,949	3,949	7,898
3356	Center/Mounts	272	817	1,089
Total Daily Work Trips for all Gates		41,692	41,693	83,385


Traffic at each gate is distributed to TAZ's around the region using the results of a JBLM zip code survey and Bluetooth observations of flow from a 2013 survey performed for the Washington State Department of Transportation. The distribution of these trips remains constant 