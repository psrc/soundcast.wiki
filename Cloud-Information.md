**Step 1. Turn on and set up server.**
* To turn on the server, you need to ask Piset to get an instance started for you. The current best-found instance is
r4.8xlarge which has 32 virtual CPUs, 244 GB of memory, and an hourly price of $3.60 per hour.

A 2014 model run takes about 14 hours on this instance (similar to Modelsrv5).

* Log on to the server using the usual modeller login and password.

* You may need want to re-map the R:\ drive on PSRC's network so you can pull model inputs across.  When you do this, select the option to use another login when mapping the drive.  The reason is that modeller does not have permissions on the R:\ drive. You can use your usual PSRC login and password.

**Step 2. Do any installation that is required (shouldn't usually have to- only if you are making a change to the install or EMME):**
* Note if you need to install SoundCast again (which you shouldn't have to very frequently because we already have an image with the software we need) - follow these steps: https://github.com/psrc/soundcast/wiki/Soundcast-Install
* Pay special attention to make sure you have the right .NET framework.
* If you need to update or install EMME, use the option to install EMME off-line. This will let you download the authorization file (.auth) to a different location and copy it to R:\, then move it over to the cloud.  

**Step 3: Start your run**
* At this point, doing a run should be exactly like running on an internal server.

