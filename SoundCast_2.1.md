The SoundCast 2.1 code and inputs reflect the latest model as of May 2018. The openly available inputs that are linked below are only available with the SoundCast 2.1 code.

[SoundCast 2.0 code](https://github.com/psrc/soundcast/releases/tag/v2.0) was used in the [PSRC Regional Transportation Plan](https://www.psrc.org/our-work/rtp) (RTP) in Fall 2017. Furthermore, QCEW confidential employment data was also used in the RTP, and in comparison the inputs that are available online come from the [open LODES employment data source](https://lehd.ces.census.gov/data/).

### Code
The source code is available [here](https://github.com/psrc/soundcast/releases/tag/v2.1) on GitHub.
Code changes since the SoundCast 2.0 release for the Regional Transportation Plan include:
* Code and input clean up for easier model use
* Mode choice for airport trips
* Bug fix in destination choice model for social/recreation trips
* Summary script refinement
* Script that allows moving households and jobs for land use changes

### Inputs
The openly available inputs are designed to work the code version above and are not compatible with SoundCast 2.0.  They use LODES employment data. The [PSRC Regional Transportation Plan](https://www.psrc.org/our-work/rtp) used confidential QCEW employment data. Comparisons of model runs results using LODES vs. confidential QCEW can be found in this [draft document](files/Employment_Datasets_for_SoundCast_Draft1.docx).

The 2014 Base Year inputs are available for [download here](https://file.ac/0aKGxLSYIfU/). The zipped file is approximately 1.8 GB.

The 2040 Constrained Plan-Land Use Vision inputs are available for [download here](https://file.ac/ufVdqVT_TrM/). The zipped file is approximately 1.8 GB.The 2040 constrained plan represents the regional vision for land use and transportation under fiscal constraint.


### Outputs for Comparison
You may want to compare your model results to results performed by PSRC. 

For direct comparison, when the model run completes, there should be an output named topsheet.html.  This has the overarching model metrics like VMT, VHT and mode shares.  For comparison to 2014, [view this 2014 topsheet](http://htmlpreview.github.io/?https://github.com/psrc/soundcast/blob/dev/output_templates/topsheet_2014_SoundCast2.1.html). For comparison to 2040, [view this 2040 topsheet](http://htmlpreview.github.io/?https://github.com/psrc/soundcast/blob/dev/output_templates/topsheet%20-%202040_SoundCast2.1.html) comes from a 2040 run with SoundCast 2.1 code and LODES employment data.

For a more detailed summary, [download this excel SoundCast 2.1 summary](https://github.com/psrc/soundcast/blob/dev/output_templates/SoundCastResults_2.1_for_comparison.xlsx) using the LODES employment dataset.

For comparison to the previous code set and ESD inputs, [download this excel SoundCast 2.0 file](https://github.com/psrc/soundcast/blob/dev/output_templates/SoundCastResults_2.0_for_comparison.xlsx).



