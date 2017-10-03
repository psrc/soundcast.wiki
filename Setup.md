## Input Files
You can download the [2014 inputs here](https://file.ac/dnQLe2b-SRU).  This zip file, in combination with the code in this repository has all the files you need to test a model.

## Input Configuration
The primary control configuration for typical runs is the **input_configuration.py** file in the root directory of the Soundcast repository. This file should be updated to identify the location of model inputs prior to running. 

### Input Paths
Near the top of input_configuration.py, ensure that following parameters are accurate and point to the proper input set. 

    scenario_name = '2014'
    model_year = '2014'
    daysim_code = 'R:/SoundCast/daysim_2016'
    master_project = 'LoadTripTables'
    main_inputs_folder =  'R:/SoundCast/Inputs'

### Model Component Control
The default setting for Soundcast is to run all model components, including 
- freeflow assignment and skimming
- Daysim choice models for all simulated person-days
- global iterations between assignment and choice modeling until convergence
- truck, bike, and external trip assignment
- summaries

These components may be run or skipped individually, as defined by parameters in input_configuration.py. The default settings should not be changed to run a standard full model run. If a run is interrupted or only assignment or summary scripts need to be run, True/False statements can be used to control whether model components are executed. 

## Running Soundcast
To start a Soundcast run, set configuration parameters, then open a command prompt. Clone this repository or download as a ZIP file. Use the command prompt to navigate to the Soundcast directory ('cd D:/user/models/soundcast').

Start the virtual environment:
`activate soundcast`

Next to the cursor, you should see "(soundcast)" indicating your virtual environment is active. To start a new run:
`python run_soundcast.py`

Sit back and relax. Run times are about 15 hours on PSRC servers. 