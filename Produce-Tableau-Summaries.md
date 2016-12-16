## Generate daysim summary text files
 
- starting from the soundcast code root, run python scripts/summarize/calibration/daysim_summary.py [input_dir]  [output_dir]
- all files with h5 extension will be aggregated and included in a set of summary text files, to be stored in output_dir
- the script accepts any number of identically formatted h5 files (either daysim_outputs or survey files)
- results for each output source will be tagged in a column "source" based on the file name (e.g., 'daysim' or 'survey')
    - change the name of the h5 to something descriptive, especially if there multiple files with the same name. 
- to reduce copying, assign output_dir as an existing Tableau repo location. 
    - currently, Tableau worksheets look here "J:\Projects\Soundcast\soundcast_dashboard\model_output"

## Refresh Tableau extract and publish data

- log into Tableau server (psrc3896) using the shared account (username:biud, password is on Stefan/Kris's whiteboard) and open the Tableau workbook:
    - J:\Projects\Soundcast\Soundcast.twb 
- in worksheet view, select Data -> Refresh All Extracts
- sometimes color palates need to be adjusted or other minor fixes are required before publishing
- view locally or publish to Tableau Public by selecting Server -> Tableau Public -> Save to Tableau Public As
    - use the shared Tableau account information (username: biud@psrc.org, same password as above). 