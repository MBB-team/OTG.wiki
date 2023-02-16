The OTG toolbox can be used compatibly with a number of devices that you may need for your experiment. Moreover, the way that timestamps are collected throughout the toolbox is optimized and made easy for close correspondence between the experimental computer and any external devices (notably, by sending triggers).

### Tablets
First of all, you can run the OTG toolbox on devices that have tactile screens, such as the **Windows Surface**. 
At present, the functions `BEC_ShowChoice` and `BEC_RateEmotion` are compatible with tactile screens - respectively, you can tap on the option you want to select in a binary choice, and slide a slider for dimensional ratings. Just enter at the beginning of your experiment:
>     AllData.plugins.touchscreen = 1; %This is a logical

If you are running your experiment on a Windows Surface, these settings are recommended for enhanced visual appearance of the choice and rating screens:
>     AllData.exp_settings.font.RatingFontSize = 60; %Set fonts larger for the Surface, which has a high PPI
>     AllData.exp_settings.font.FixationFontSize = 80; %Set fonts larger for the Surface, which has a high PPI
>     AllData.exp_settings.font.RewardFontSize = 60; %Set fonts larger for the Surface, which has a high PPI
>     AllData.exp_settings.choicescreen.costbox_left = [2/16 1/6 6.5/16 6/10]; %Left cost visualization is drawn in this "box"
>     AllData.exp_settings.choicescreen.costbox_right = [9.5/16 1/6 14/16 6/10]; %Right cost visualization is drawn in this "box"

Some functions are especially convenient when you are running an OTG experiment on a tablet:\
`BEC_Tactile_PatientID.m`: present a screen where you can enter an ID of the patient/participant, which will be used to save the dataset in the **Experiment data** directory.\
`BEC_Tactile_EscapeScreen.m`: present a screen that asks to confirm whether you want to interrupt the experiment if the [X] is pressed on the top right corner of the screen (or the ESCAPE key in case a keyboard is attached to the tablet).\

### External devices ("plugins")
The OTG toolbox can interact with the following external devices:
* **The EyeTribe eyetracker** for recording pupil dilation and gaze location. Contrary to the devices below, EyeTribe stores data in a buffer on the same device. 
* **BIOPAC** for recording physiological activity such as electrodermal activity (skin conductance), photoplethysmography (heart rate), and electromyography (muscle activity).
* **Arduino** microcontrollers used to send triggers to external devices (e.g., in our past experiments, to a Neuralynx device when recording intracranial EEG).

With the OTG toolbox, you can send event triggers to these devices using the function `BEC_Timekeeping` - see below.\
You can use this script as an inspiration and modify it to serve your needs with other experimental devices you may have plugged in.
(Note that these devices come with their own toolboxes that need to be installed on your computer and accessible in the MATLAB search path.)
Here is an example of how you would specify, when you initialize your experiment, that you are taking physiological recordings with BIOPAC:
>     AllData.plugins.BIOPAC = 1; %This is a logical. Set it at the beginning of your experiment.
Make sure you start your recording in BIOPAC and your trigger channel is open before you use `BEC_Timekeeping`. When during the experiment the Escape key is pressed and `BEC_ExitExperiment` is called, the BIOPAC trigger recording channel is closed in that function.

### Timings in the OTG toolbox
In any experiment, there are typically a number of events that occur frequently and that you want to have precise timings from (e.g., the onset of a choice screen, the beginning of an emotion induction, etc.). You can feed the name of an event as a string, e.g. _'Choice_screenonset'_ into the function `BEC_Timekeeping`. This function will then send a trigger to any device that exists and is flagged 'true' in _plugins_. You can add events yourself, rename them, or change the triggers.\
The output of the function is a structure, _timings_ that contains:
* _event_: the (string) name of the event that was called
* _time_: the timestamp when the function was called, in the convenience format [year month day hour minute seconds]
* _seconds_ : the exact timestamp, in seconds, of the onset of your event. You can obtain this timestamp as the output from Psychtoolbox' `Screen('Flip')` command, or from `GetSecs`. Note: you have to input _seconds_ yourself into the function (it is optional). For example:
>     timings = BEC_Timekeeping('Choice_screenonset',AllData.plugins,GetSecs);

As a suggestion, you can store the outputted _timings_ structure in a 'reel of events' by joining them to the full history of outputted timings:
>     AllData.EventReel = [AllData.EventReel timings];

Using `BEC_Timekeeping` will not only give you accurate onset times of your experiment events, but also have close and oversightly correspondence with plugged in devices.