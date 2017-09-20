SoundCast 2.0 was estimated using the [2014 household travel survey](https://www.psrc.org/travel-surveys-spring-2014-household-survey), 2014 highway and transit networks, and 2014 land use data.

The coefficients from this round of estimation can be found by:
1. Downloading the file [here](https://github.com/psrc/soundcast/blob/master/docs/Daysim1.8%20Users%20Guide.xlsx) that shows all the variables in the models.
2. Going to the correct ALOGIT coefficient file for a specific estimation [here](https://github.com/psrc/soundcast/tree/3ec1b01d9790e9a0a249f9c2765dc9ffebdf1a1b/inputs/coefficients).

For example, if you wanted to understand the work tour mode model, you would open [this coefficient file](https://github.com/psrc/soundcast/blob/3ec1b01d9790e9a0a249f9c2765dc9ffebdf1a1b/inputs/coefficients/WorkTourModeModel.F12) and find the worksheet called Work Tour Mode and align the coefficient ids to see the values.

The final calibration coefficients that was used for the Transportation Plan be found in the [master branch coefficient directory](https://github.com/psrc/soundcast/tree/master/inputs/coefficients).