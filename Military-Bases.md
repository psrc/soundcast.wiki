The Puget Sound region is home to a number of military bases that house and employee thousands of enlisted staff and civilian workers. Daysim does not account for trips to and from these locations so they are handled with a separate submodel. This processing occurs within `scripts/supplemental/military_parcel_loading.py`

Enlisted personnel are placed on military parcels according to current distributions and do not grow into future, concurrent with military plans of steady staffing into the future. These military-specific parcels are appended to the original land-use file, providing a new set of households and workers for Daysim, thereby allowing travel to and from military zones. 

## JBLM
Joint Base Lewis McChord is one of the largest employers in the region. Travel in and out of the installation is constrained to 17 gates spread throughout the installation where more than 153,000 daily vehicle trips occur everyday. In SoundCast, trips to and from JBLM are matched to base year observations by gate. This is accomplished by treating each gate as a separate traffic analysis zone and scaling the total trips at each gate to the observed gate volumes.

Trips are broken down by work and non-work related trip purposes using existing staffing levels. Work trips are then distrusted to fixed locations based on license plate and zip code surveys while non-work related trips rely on a gravity model distribution.

* **Total Workers Commuting from Off Base: 41,700**
* **Total Daily Work Trips to JBLM: 83,400 (each worker gets 2 work trips)**
* **Total Daily Non-Work Trips: 69,700**

Work trips for each gate are distributed to TAZ's around the region using the results of a JBLM zip code survey and Bluetooth observations of flow from a 2013 survey performed for the Washington State Department of Transportation. The distribution of these trips remains constant into the future. These distributions vary for each gate and are shown below.

### Camp Murray (TAZ 3061) _(Inbound/Outbound)_
* I-5 Thurston	_(57% / 57%)_
* DuPont	_(11% / 11%)_
* Steilacoom  /University Place	_(10% / 10%)_
* Lakewood	_(5% / 5%)_
* Tacoma	_(6% / 6%)_
* King County	_(0% / 0%)_
* Puyallup	_(6% / 6%)_
* East Pierce County	_(3% / 3%)_
* Kitsap Peninsula	_(2% / 2%)_
* Lewis Main	_(0% / 0%)_
* Lewis North	_(0% / 0%)_


### Lewis North (TAZ 3070) _(Inbound/Outbound)_
* I-5 Thurston	_(24% / 26%)_
* DuPont	_(3% / 3%)_
* Steilacoom  /University Place	_(2% / 2%)_
* Lakewood	_(9% / 7%)_
* Tacoma	_(8% / 10%)_
* King County	_(1% / 2%)_
* Puyallup	_(11% / 11%)_
* East Pierce County	_(10% / 6%)_
* Kitsap Peninsula	_(1% / 2%)_
* Lewis Main	_(31% / 31%)_
* Lewis North	_(0% / 0%)_

### McChord Gates (TAZ's 3346, 3348, 3350) _(Inbound/Outbound)_
* I-5 Thurston	_(20% / 17%)_
* DuPont	_(2% / 1%)_
* Steilacoom  /University Place	_(0% / 0%)_
* Lakewood	_(36% / 34%)_
* Tacoma	_(23% / 23%)_
* King County	_(2% / 2%)_
* Puyallup	_(10% / 14%)_
* East Pierce County	_(3% / 3%)_
* Kitsap Peninsula	_(2% / 3%)_
* Lewis Main	_(2% / 3%)_
* Lewis North	_(0% / 0%)_

### Liberty Gate (TAZ 3351) _(Inbound/Outbound)_
* I-5 Thurston	_(32% / 37%)_
* DuPont	_(6% / 4%)_
* Steilacoom  /University Place	_(1% / 2%)_
* Lakewood	_(14% / 11%)_
* Tacoma	_(13% / 15%)_
* King County	_(2% / 2%)_
* Puyallup	_(8% / 7%)_
* East Pierce County	_(2% / 3%)_
* Kitsap Peninsula	_(1% / 1%)_
* Lewis Main	_(0% / 0%)_
* Lewis North	_(21% / 18%)_

### Logistics Gate (TAZ 3352) _(Inbound/Outbound)_
* I-5 Thurston	_(35% / 36%)_
* DuPont	_(9% / 5%)_
* Steilacoom  /University Place	_(1% / 0%)_
* Lakewood	_(20% / 17%)_
* Tacoma	_(19% / 26%)_
* King County	_(2% / 2%)_
* Puyallup	_(9% / 9%)_
* East Pierce County	_(2% / 2%)_
* Kitsap Peninsula	_(1% / 1%)_
* Lewis Main	_(0% / 0%)_
* Lewis North	_(2% / 2%)_