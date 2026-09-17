Seattle-Tacoma International Airport (Sea-Tac) is treated as a special generator for trips in Soundcast. Daysim accounts for typical trips for workers at the airport since the airport parcels contain jobs, but trips to the airport for travel and pickup/dropoff are accounted for with a 4-step model approach. Airport trips are added to Daysim trips as a part of the supplemental trip tables (including external-internal travel) for assignment. The code that processes airport trips is found in [scripts\supplemental\create_airport_trips.py](https://github.com/psrc/soundcast/blob/main/scripts/supplemental/create_airport_trips.py). 

Trips to the Sea-Tac are estimated using the following formula, based on surveys from New Jersey and North Carolina, and as applied in Minneapolis (via research by Fehr and Peers and Stantec), originally developed as part of [PSRC's 4k 4-step model](https://www.psrc.org/sites/default/files/2022-03/4kmodeldocumentation4.0.3.pdf).

    - `Airport Trip Ends HBO (production zone) = 0.02112 * population`
    - `Airport Trip Ends WBO (production zone) = 0.01486 * employment`

Enplanement data and forecasts are used to control airport trips totals. These are available in the [soundcast input database] table "seatac" (https://github.com/psrc/soundcast/wiki/Inputs#database-db-inputs) provided as standard run inputs. 

taz | enplanements | year
-- | -- | --
983 | 84190 | 2006
983 | 85280 | 2007
983 | 86370 | 2008
983 | 87460 | 2009
983 | 88560 | 2010
983 | 92730 | 2011
983 | 96900 | 2012
983 | 101070 | 2013
983 | 105240 | 2014
983 | 109220 | 2015
983 | 113200 | 2016
983 | 117180 | 2017
983 | 121160 | 2018
983 | 125140 | 2019
983 | 129120 | 2020
983 | 133100 | 2021
983 | 137090 | 2022
983 | 141070 | 2023
983 | 145050 | 2024
983 | 149030 | 2025
983 | 153170 | 2026
983 | 157320 | 2027
983 | 161470 | 2028
983 | 165610 | 2029
983 | 169760 | 2030
983 | 173910 | 2031
983 | 178050 | 2032
983 | 182200 | 2033
983 | 186350 | 2034
983 | 190490 | 2035
983 | 194640 | 2036
983 | 198790 | 2037
983 | 202930 | 2038
983 | 207080 | 2039
983 | 211230 | 2040
983 | 215380 | 2041
983 | 219530 | 2042
983 | 223680 | 2043
983 | 227830 | 2044
983 | 231980 | 2045
983 | 236130 | 2046
983 | 240280 | 2047
983 | 244430 | 2048
983 | 248580 | 2049
983 | 252730 | 2050


After set to the control totals, trips are divided in half to represent trips to and from the airport. Trips are then split by mode using shares from home-based other trips previously derived for [external trips](https://github.com/psrc/soundcast/wiki/Externals). These trips are further divided by time of day.

