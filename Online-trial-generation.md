### Demo: simulation
Keeping all of the default settings in `BEC_Settings`, you can quickly simulate 100 trials of the online trial generation procedure as follows:
>     AllData = struct;
>     for trial = 1:100
>         AllData = BEC_OnlineTrialGeneration_VBA(AllData);
>     end
You can also run `BEC_Demo_Calibration` and see how the online trial generation procedure fits the model to your own choices.

