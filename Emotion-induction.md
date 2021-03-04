### Emotion induction experiments

BECHAMEL contains the scripts and stimuli to induce emotions according to the experiments of Roeland Heerema.
The idea is simple: present a combination of a text vignette and a piece of music for a given amount of time, and then go on to present a follow-up task. This task can be anything that you're interested in, but in the BECHAMEL context it is economic decisions. In order to enhance the likelihood of emotional spillover, the music keeps on playing after the vignette has disappeared off screen, until you turn it off.
The vignette stimuli can be found in the ***Emotion stimuli*** section of `BEC_Settings`. The music stimuli are in the ***Stimuli*** subfolder of the toolbox.\
The script `BEC_Master_Emotion` was used in a 30-minute version of an experiment featuring incidental emotion induction and 2D economic choice. It gives a good indication of how BECHAMEL can be used.

### Main functions from the toolbox

Below are a the functions that should meet most users' purposes, presented in a chronological order of how they would likely be used during the experiment.

* **Preliminary termination**. First of all: note that is good practice in BECHAMEL to allow the experiment to be terminated by pressing the ESCAPE key, in which case _exitflag = 1_. By calling `BEC_ExitExperiment(AllData)`, you make sure all is properly saved (data), closed (Psychtoolbox windows), and terminated (connected hardware, e.g. the eyetracker) when you close.
>     if exitflag; BEC_ExitExperiment(AllData); return; end %Terminate experiment

* **"Wash out"** any prior emotional state by telling participants to relax and clear their mind. Interrupt the experiment by pressing Escape. The onset time of the screen is produced as the second output argument.
>     [exitflag, timestamp] = BEC_Washout(window,AllData);

* **Emotion induction**: after a fixation cross, present the vignette and, if specified, the music. If _stim_ is an integer trial number, this function presents the stimulus that is specified in the corresponding trial from **_AllData.triallist_**. Alternatively, you can specify the vignette and music stimuli yourself, in which case _stim_ is a structure. The output contains the _player_, the object for playing music, _timings_, a structure containing the precise onsets of the different screens (fixation, vignette, second fixation), and _exitflag_ is a logical that is 1 when Escape is pressed during the induction.
>     [player,timings,exitflag] = BEC_EmotionInduction(window,stim,AllData);

* (You can now present your task, e.g. in order to present one economic choice:)
>     [trialoutput,exitflag] = BEC_ShowChoice(window,AllData.exp_settings,trialinput);

* **Stop the music** at any time with the command `clear player`. Note that the variable _player_ is outputted by the emotion induction script and that music is presented using Matlab's own sound player code, i.e. _NOT_ using the sound playing functions from the Psychtoolbox. The reason for this is that these Psychtoolbox functions persistently yet unpredictably gave very deep errors on the Windows computers from the PRISME classroom.

* **Rate the emotional state**. The function `BEC_RateEmotion` will present a rating screen - in the case of emotion experiments, enter _'emotions'_ as the third input argument. It will prompt the participant to evaluate feelings of _happiness_, _sadness_, and _curiosity_. Upon presenting the screen, the slider becomes active and follows movements of the mouse in an intuitive fashion. A rating is indicated with a click or by dragging the cursor, and confirmed by selecting on "OK". The following cursur then becomes active, but past ratings can still be altered. This function is functional both for a physical mouse as well as on tactile screens.
>     [Ratings,timings,exitflag] = BEC_RateEmotion(window,AllData,which_rating)

### Emotion trial generation settings
In ***exp_settings.trialgen_emotions***, you can set all the values that are relevant to your emotion induction experiment:
* emotionnames = {'Happy','Sad','Neutral'};
* n_inductions = 60;   %total number of inductions
* i_break = 31;        %break at the beginning of this trial
* n_emotions = 3;      %number of different emotions
* n_music_stim = 5;    %number of different music stimuli
* i_music_emo = 1:2;   %indices of emotions that have music (happiness and sadness)
* i_neutral = 3;       %index of the neutral condition
* inductions_per_emo = 20;     %number of inductions per emotion condition
* choices_per_induction = 6;   %number of choices following each induction

### Emotion presentation settings
* Timings
* Indices
* Examples at the beginning of the experiment (for example vignettes, see below)
* Music (1-5)
* Instruction slides (example)
* Vignettes (1-20)  