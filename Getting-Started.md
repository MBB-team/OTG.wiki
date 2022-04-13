_If you are looking for a hands-on approach to getting started quickly, have a look at the already existing studies that implement BECHAMEL and their master scripts that you find in the "Projects" directory, and their descriptions on the [corresponding page of this Wiki](https://github.com/MBB-team/BECHAMEL/wiki/Projects)._

### The logic of BECHAMEL

In BECHAMEL, you will find two structures that are constantly referred to: ***AllData*** and ***exp_settings***. Almost all functions require one of these structures to be inserted. The first, unsurprisingly, is coded so as to make a single structure that contains all collected data. The second structure contains all the settings that are required when using BECHAMEL - there are very few fixed values in all of the scripts and functions in the toolbox, so you can customize a great deal about the experiment by editing this structure. Make sure you browse through the settings and see if the defaults are suited for your experiment.\
The idea behind these structures is to be as comprehensive as possible, so that only few specifications are required as input to most functions in the toolbox - this keeps things oversightly. Below, more elaborate information about these two structures is given.

The BECHAMEL functions that have the purpose of presenting something on screen, produce the variable _**exitflag**_. Its default value is 0, but when equal to 1, the ESCAPE key was pressed and the experiment must be terminated. You want termination to happen properly, which means: _**AllData**_ is saved, the Psychtoolbox screen is closed, and any connected hardware (e.g., the eyetracker) is shut down. For this purpose, enter the following line of code after each time you call a presentation function:
> `if exitflag; BEC_ExitExperiment(AllData); return; end` 

It is good practice to do this systematically, to make sure you do not lose any data when the experiment needs to be ended prematurely.

### The ***AllData*** structure

This structure is created at the beginning of the experiment and should have the following main fields from the beginning:
* _**exp_settings**_: the first thing you do when using BECHAMEL, is calling this structure (see elaboration below). Enter it in the _**AllData**_ structure, because some functions will require experimental settings as well as other fields from _**AllData**_ as input in order to work.

* _**savedir**_: specify the directory where your data will be saved. This will be a folder inside the data directory defined in _**exp_settings.datadir**_ (by default, this is the _Experiment Data_ folder within the BECHAMEL directory). Scroll down to the example code below, where the initials of the participant and a date/time string are used to create an ID used to make the individual directory. _**AllData.savedir**_ is currently used in functions `BEC_Calibration` (where you can opt to save a summary image of the choice calibration procedure) and `BEC_ExitExperiment` (see explanation above). Frequent saving during your experiment, e.g. after every trial, is advised. The following command saves the structure as file _**AllData.mat**_: `save([AllData.savedir filesep 'AllData'],'AllData');`

* ***triallist***: this field is optional. The function `BEC_MakeTriallist_Mood` shows how the trial list is made for an experiment featuring mood induction and economic choice. Note:
    * _AllData.triallist_ can be called when presenting moods or emotions if the list of affective stimuli is predefined, although you can choose to define the stimuli at a trial-by-trial basis, too. 
    * _AllData.triallist_ can also be called by the choice trial generation functions, `BEC_OnlineTrialGeneration` and `BEC_OnlineTrialGeneration_VBA` if the order of choice trials to be presented is predefined, but if it is not, an algorithm inside these functions will present each subsequent choice trial automatically in a fully counterbalanced manner.

See the example code below for a convenient way of creating and saving the ***AllData*** structure when you start your experiment.

>     %Start the experiment from the beginning, or at an arbitrary point. This depends on whether AllData exists.
>         if ~exist('AllData','var') %Make new dataset
>             AllData = struct; %Data structure
>             AllData.exp_settings = BEC_Settings; %Settings structure
>             AllData.initials = input('Initials: ','s'); %Participant data
>             savename = [AllData.initials '_' datestr(clock,30)]; %Directory name where the dataset will be saved
>             AllData.savedir = [exp_settings.datadir filesep savename]; %Directory path where the data will be saved      
>             mkdir(exp_settings.datadir,savename); %Create the directory where the data will be stored
>             disp('Dataset and directory created.')
>         else %A dataset already exists
>             clearvars -except AllData %Keep only the data structure
>         end

### The ***exp_settings*** structure

This structure is produced by calling `exp_settings = BEC_Settings`. It contains almost all settings that you'll need, and more. If you want to modify anything, you just have to scroll to the section that is relevant for your present purposes and make the changes there.
The sections are:
* **Setup**: (please leave untouched)

* **Directories**: defaults for the directories that contain stimuli and experiment data. Modifying is not recommended.

* **Graphics defaults**: allows you to set the fonts and colors. Current default settings are optimized testing in PRISME. You will most likely want to make your fonts appear larger when using the MS Windows Surface Pro (which has a higher PPI).

* **Choice screen configuration**: please verify that these settings are suited for your experiment. 
    * _Cost and reward features_: select the fixed reward and fixed loss (in euros), and the maximum cost level for each of the 4 choice types. These values are associated with the costly choice option. The current defaults have have been successful for modelling economic discounting in the PRISME population in multiple studies.
    * _Timings_: choose the minimum and maximum response time, the time during which the selected choice is shown (confirmed) on screen, and the [min max] fixation time between choices, between which a jittered value will be drawn.
    * _Choice screen visual parameters_: here, all the visual features of the choice screen are constrained, mostly as "rects" with the idiosyncrasies of Psychtoolbox (i.e. _[x1 y1 x2 y2]_ with the origin in the top left corner). Note especially the variable called _costbox_, which is an imaginary rectangular box within which the costs are visualized on screen. Again, default settings are optimized for PRISME, but when using a laptop or a Windows Surface for example, consider making the cost box larger.

* **Choice trial generation settings**: please verify that these settings are suited for your experiment.
    * _Choice triallist creation settings_: (optional) these are the settings that were used in `BEC_MakeTriallist_Mood`. If you make your own trial list function, make a decision about which choice types you wish to include.
    * _Example choice trials_: 12 suggested choices that would give a participant a good impression of the range of costs/rewards in the experiment.
    * _Online trial generation_: please verify that these settings are suited for your experiment, if you are using the online trial generation procedure.
        - _Choice types_: specify the choice types that you want to include, but leave the names untouched (e.g., if you want to include choice types 1, 2, and 4, the four type names must exist.)
        - _Sampling grid_: (please leave untouched - the current default is to bin the cost spectrum, which consists of 50 cost levels, into 5 bins and to fit the value function as broken down into 5 linear segments)
        - _Parameter settings_: (please leave untouched, these settings are optimized for model fitting - see the dedicated page of the algorithm for more information)
        - _Calibration settings_: these settings are only useful if you have a choice calibration phase in your experiment. Agnostic priors are specified here, as well as the number of calibration trials and four burn trials (these are optional, can be set empty: _[ ]_).
        - _Algorithm settings_: the value _max_n_inv_ is important because it specifies how many past trials of the given choice type to take into account in the online trial generation. If you have an experiment where you anticipate episodes where choice behavior will be altered (e.g., mood experiments), you want to allow the algorithm to reflect those drifts. If this is not of interest to you, simply set this variable to a very high value. The other variables in this section are relevant specifically to the Gauss-Newton algorithm ("[G-N]") that is used in the non-VBA version of the online trial generation procedure, and should be left untouched.
        - _VBA: Dimensions and Options_: please leave untouched; the online trial generation procedure contains all the settings for a version with 5 bins (i.e. 6 parameters).

* **Trail generation settings for emotions or moods studies**: these settings are specific to the trial generation of the incidental emotions experiment and the mood induction experiment (and their _triallist_ functions). See the corresponding pages for specifics: [emotion experiments](https://github.com/MBB-team/BECHAMEL/wiki/Emotion-induction) and mood experiments.

* **Mood stimuli**: these settings are specific to the presentation of mood induction stimuli. See the [corresponding page](https://github.com/MBB-team/BECHAMEL/wiki/Mood-induction) for specifics.

* **Emotion stimuli**: these settings are specific to the presentation of emotion induction stimuli. See the [corresponding page](https://github.com/MBB-team/BECHAMEL/wiki/Emotion-induction) for specifics.