### The logic of BECHAMEL

In BECHAMEL, you will find two structures that are constantly referred to: **_AllData_** and **_exp_settings_**. Almost all functions require one of these structures to be inserted.The first, unsurprisingly, is coded so as to make a single structure that contains all collected data. The second structure contains all the settings that are required when using BECHAMEL - there are very few fixed values in all of the scripts and functions in the toolbox, so you can customize a great deal about the experiment by editing this structure.\
The idea behind these structures is to be as comprehensive as possible, so that only few specifications are required as input to most functions - this keeps things oversightly. Below, more elaborate information about these two structures is given.

Most BECHAMEL functions that have the purpose of presenting something on screen, produce the variable _**exitflag**_. Its default value is 0, but when equal to 1, the ESCAPE key was pressed and the experiment must be terminated. You want termination to happen properly, which means: _**AllData**_ is saved, the Psychtoolbox screen is closed, and any connected hardware (e.g., the eyetracker) is shut down. For this purpose, enter the following line of code after each time you call a presentation function:
> `if exitflag; BEC_ExitExperiment(AllData); return; end` 

It is good practice to do this systematically, to make sure you do not lose any data when the experiment needs to be ended prematurely.

### The ***AllData*** structure

This structure is created at the beginning of the experiment and should have the following main fields from the beginning:
* _**exp_settings**_: the first thing you do when using BECHAMEL, is calling this structure (see elaboration below). Enter it in the _**AllData**_ structure, because some functions will require experimental settings as well as other fields from _**AllData**_ as input in order to work.

* _**savedir**_: specify the directory where your data will be saved. This will be a folder inside the data directory defined in _**exp_settings.datadir**_ (by default, this is the _Experiment Data_ folder within the BECHAMEL directory). Scroll down to the example code below, where the initials of the participant and a date/time string are used to create an ID used to make the individual directory. _**AllData.savedir**_ is currently used in functions `BEC_Calibration` (where you can opt to save a summary image of the choice calibration procedure) and `BEC_ExitExperiment` (see explanation above). Frequent saving during your experiment, e.g. after every trial, is advised. The following command saves the structure as file _**AllData.mat**_: `save([AllData.savedir filesep 'AllData'],'AllData');`

* ***triallist***: this field is optional. The function `BEC_MakeTriallist_Mood` shows how the trial list is made for an experiment featuring mood induction and economic choice. Note:
    * ***AllData.triallist*** can be called when presenting moods or emotions if the list of affective stimuli is predefined, although you can choose to define the stimuli at a trial-by-trial basis, too. 
    * ***AllData.triallist*** can also be called by the choice trial generation functions, `BEC_OnlineTrialGeneration` and `BEC_OnlineTrialGeneration_VBA` if the order of choice trials to be presented is predefined, but if it is not, an algorithm inside these functions will present each subsequent choice trial automatically in a fully counterbalanced manner.

See the example code below from `BEC_Master_Mood` for a convenient way of creating and saving the ***AllData*** structure when you start your experiment.

https://github.com/MBB-team/BECHAMEL/blob/5f549a835755f12b8b2243a06c89d2c0d51980c5/BEC_Master_Mood.m#L9-L27