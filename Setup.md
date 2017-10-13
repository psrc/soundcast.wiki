## Input Files
You can download the [2014 inputs here](https://file.ac/FkkcbCvLwlc/).  This zip file, in combination with the code in this repository has all the files you need to test a model.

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

These components may be run or skipped individually, as defined by parameters in input_configuration.py. The default settings should not be changed to run a standard full model run. If a run is interrupted or only assignment or summary scripts need to be run, True/False statements can be used to control whether model components are executed. The following table describes the configurable parameters in input_configuration.py.

|Variable|Default Setting|Description|
|----|----|----|
|base_year|'2014'||
|scenario_name|'2014'||
|model_year|'2014||
|daysim_code|||
|master_project|||
|main_inputs_folder|||
|base_inputs|||
|scenario_inputs|||
|run_convert_hhinc_2000_2010|||
|add_distance_pricing|||
|distance_rate_dict|||
|add_hot_lane_tolls|||
|hot_rate_dict|||
|min_hov_node|||
|run_accessibility_calcs|||
|run_copy_daysim_code|||
|run_setup_emme_project_folders|||
|run_setup_emme_bank_folders|||
|run_copy_large_inputs|||
|run_import_networks|||
|run_daysim_zone_inputs|||
|run_copy_seed_skims|||
|run_skims_and_paths_seed_trips|||
|run_skims_and_paths_free_flow|||
|should_build_shadow_price|||
|run_skims_and_paths|||
|run_truck_model|||
|run_supplemental_trips|||
|run_daysim|||
|run_supplemental_generation|||
|should_run_reliability_skims|||
|run_accessibility_summary|||
|run_network_summary|||
|run_grouped_summary|||
|run_soundcast_summary|||
|run_truck_summary|||
|run_landuse_summary|||
|run_daysim_report|||
|run_day_pattern_report|||
|run_mode_choice_report|||
|run_dest_choice_report|||
|run_long_term_report|||
|run_time_choice_report|||
|run_district_summary_report|||
|pop_sample|||
|max_iterations_list|||
|min_pop_sample_convergence_test|||
|min_pop_sample_convergence_test|||
|shadow_work|||
|shadow_con|||