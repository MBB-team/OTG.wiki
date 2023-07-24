If you are thinking of using OTG for your experiment, you may want to take a look at the demo scripts that are in the toolbox.
Note that these demo scripts also make use of the various convenience functions that are in the toolbox, and that these may serve your experimental needs, too. 

* `BEC_Demo_Choice.m`\
This is the most straightforward demonstration of how choices are visualized (see also [this page](https://github.com/MBB-team/OTG/wiki/Presenting-choices)). You will see how little information needs to be minimally specified to present choices. Run the script to open a Psychtoolbox window and make some example decisions.

* `BEC_Demo_Calibration.m`\
Run this script to see how online trial generation works (see also [this page](https://github.com/MBB-team/OTG/wiki/Choice-calibration)). A reduced-sized Psychtoolbox screen appears and a battery of choices is presented. With each decision you make, the updating of the indifference curve that describes your preferences is visualized in a separate MATLAB figure. The script is elaborately commented with more information.

* `BEC_Demo_DEER_Calibration.m`\
This could be the master script of an experiment. The participant views instructions (slides in the **Stimuli** folder), sees example trials, and performs a choice battery (i.e. the calibration) for each of the 4 cost types: delay, physical effort, mental effort, and risk (D.E.E.R.).\
At the end, you have an estimate of the participant's individual indifference curve for each cost type. If the experiment ends here, this information can be used to compare individuals: some people display steep discounting, others don't.

* `BEC_Demo_DEER_Multisession.m`\
Much like the _BEC_Demo_DEER_Calibration_, this could be the master script of a complete experiment. It goes further in the sense that it facilitates a follow-up session after the initial calibration. This allows for within-participant comparisons, as has been applied in studies where there was a clinical treatment or experimental manipulation between the calibration and the follow-up session. Here, the research question was whether preferences had shifted between the initial test (calibration) and the retest (follow-up).

Note: before running these demos, make sure you have added VBA to your Matlab path (unless you have specified in the scripts that you want to use the non-VBA version of `BEC_OnlineTrialGeneration`)