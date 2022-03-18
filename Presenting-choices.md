### Start with a demo
The script `BEC_Demo_Choice` shows how easy it is to put a choice on screen. Fill in a minimal amount of specifications in the script and you will immediately get an intuition for how it works. More information is detailed below.

### Four types of choices
The purpose of the presented decisions is to leverage economic discounting behavior, by making participants choose between a highly rewarded but costly option on the one hand, and an uncostly option associated with a smaller reward. We present choices of four types:
1. **delay discounting** _(For example: do you prefer receiving 20€ right now, or 30€ in two months from now?)_ 
2. **risk discounting** _(For example: do you prefer receiving 20€ guaranteed, or 30€ if you win a lottery where you can also lose 10€?)_
3. **physical effort discounting** _(For example: do you prefer receiving 20€ for no effort, or 30€ after climbing 4 flights of stairs?)_
4. **mental effort discounting** _(For example: do you prefer receiving 20€ for no effort, or 30€ after copying 4 pages of text?)_

In order to calculate the payment to the participant, the experimenter can draw rewarded trials that will actually get implemented. This would mean that the participant (1) had to wait the indicated time before the money is wired, (2) saw an animated wheel-of-fortune, (3) had to climb the actual indicated amount of flights of stairs, or (4) was sent home with a print version of ***Lorem ipsum shuffled*** (PDF in the ***Stimuli*** folder), from which they had to copy the indicated amounts of pages and lines. The text consists of nonwords from the famous _lorem ipsum_ random text, but in a shuffled order. The font was altered such that it could not be converted into plain text by text recognition software implemented in scanners or scanning apps on phones. Participants were made conscious of the experience of effort when climbing the stairs on their way up to PRISME, or by copying the first 5 lines of text on the lab computers prior to starting the experiment.\
Uncostly trials or locally implemented costly trials were paid out in cash after the experiment.

### Binary discounting choices
The uncostly option is _smaller and sooner_, and is referred to in BECHAMEL with the prefix or suffix "SS", even if the cost in question is not delay. So, the smaller reward is the variable _SSReward_ (a normalized value between 0 and 1), _SSCost_ is always zero, _choiceSS_ is a logical variable with value "1" when the uncostly option is chosen, and _sideSS_ describes whether the uncostly option was presented on the left or on the right side of the screen.\
Similarly, the costly option is _larger and later_, and is referred to in BECHAMEL with the prefix or suffix "LL", even if the cost in question is not delay. So, the variable _LLCost_ is the cost level, expressed as a value between 0 and 1 (a normalized value between zero cost and the maximum cost level), and the larger reward is the variable _LLReward_ which always takes on the value 1 (for 100%).\
An individual choice can be plotted as a dot with _LLCost_ on the x-axis, and _SSReward_ on the y-axis, as the other two features of the choice are fixed and thus left implicit (i.e., _LLReward = 1_ and _SSCost = 0_):

[[https://github.com/MBB-team/BECHAMEL/blob/master/Stimuli/choices.png|alt=choices]]

Each individual has their own _indifference curve_ that describes for which cost levels of the costly option, there is an equivalent uncostly option of which the smaller reward has the same subjective value. _SS_ choices are found above the indifference curve, _LL_ choices are found below the indifference curve.
 
### Presenting a choice
The choice types that are featured in BECHAMEL are discounting paradigms with 4 types of cost: delay, risk, physical effort, and mental effort. They are respectively referred to as numbers 1-4 in the variable _choicetype_.\
Presenting a choice on screen is very simple and requires only the minimal information mentioned above. You just have to fill in a _trialinput_ structure, and enter the settings structure and Psychtoolbox window.
>     trialinput.choicetype  %Set number (1:delay/2:risk/3:physical effort/4:mental effort)
>     trialinput.SSReward    %Reward for the uncostly (SS) option (between 0 and 1)
>     trialinput.Cost        %Cost level or the costly (LL) option (between 0 and 1)
>     [trialoutput,exitflag] = BEC_ShowChoice(window,exp_settings,trialinput)
Additionally, in _trialinput_ you can set the side at which the _SS_ option is presented, flag whether this is an example trial (which means there is more text on screen and the risk lottery is animated), specify the inter-trial interval during which a fixation cross is on screen, flag whether the pupil must be recorded with an eye tracker, and enter the trial number (which is used in setting the _scene_ for the pupil data).

The output of the function is a structure containing all relevant information related to the choice that was just made. Most importantly, _choiceSS_ is the choice (1 for uncostly option chosen, 0 for costly option chosen) and _RT_ is the response time in seconds. If the participant took too long to respond (i.e., the timeout time defined as _exp_settings.timings.max_resp_time_ was exceeded), then _choiceSS_ and _RT_ are set to NaN. Same is the case if the ESCAPE key was pressed, in which case _exitflag_ is set to 1.\
In most of the master scripts that are in the BECHAMEL toolbox, and notably in the **online trial generation** and **choice calibration** scripts, the data of all trials are gathered in a structure called ***trialinfo***. For reproducibility of the results and simplicity of using shared choice analysis functions later, it is strongly recommended to do the same:
>     if choicetrial == 1
>         AllData.trialinfo = trialoutput;
>     else
>         AllData.trialinfo(choicetrial) = trialoutput;
>     end

Choice data can be recovered from the _trialinfo_ structure. For example, if you want to visualize the choices that were made, consider the following lines of code:
>     trialinfo = struct2table(AllData.trialinfo);
>     figure; scatter(trialinfo.Cost,trialinfo.SSReward,40,trialinfo.choiceSS,'filled')
>     xlabel('Cost');ylabel('Small reward');title('Choices')
You should get something that looks like the figure above on your screen.

### Visualizing the costs
There are a number of different functions in the BECHAMEL toolbox called to present the choices. This is how they work:
* `BEC_ShowChoice` is the function that you call and that prepares, presents, and stores the choice. It also monitors for a response: a keypress on a computer, or a touch when the screen is tactile.
    * `BEC_DrawChoiceScreen` is literally a drawing function; it puts all the text and graphics on screen for any choice type. It also selects which cost is being drawn, which is done by either of the following auxiliary functions:
        * `BEC_DrawDelayCost`, `BEC_DrawRiskCost`, `BEC_DrawPhysicalEffortCost`,`BEC_DrawMentalEffortCost`. The bilateral cost visualization is put on screen. (Note: the visualization of delay below is new, it looked different before. The old version can still be found in `BEC_DrawDelayCost2`.)

We chose to present the choices with a visualization of the costs, rather than a number on screen. The logic was that this would hopefully reduce heuristic decision-making (e.g., _"I reject any risk >40%"_). The reward, in euros, is still shown as a number rounded to multiples of 0.10€. When _trialinput.Example = 1_, there is more accompanying text on screen; otherwise, only the visualized costs and rewards are on screen. To represent the cost level, a red shaded area in a symbolic representation of the cost was chosen.


**Delay: example trial**

[[https://github.com/MBB-team/BECHAMEL/blob/master/Stimuli/choice_delay_example.png|alt=choice_delay_example]]

**Delay: test trial**

[[https://github.com/MBB-team/BECHAMEL/blob/master/Stimuli/choice_delay.png|alt=choice_delay]]

**Risk: example trial**

[[https://github.com/MBB-team/BECHAMEL/blob/master/Stimuli/choice_risk_example.png|alt=choice_risk_example]]

**Risk: test trial**

[[https://github.com/MBB-team/BECHAMEL/blob/master/Stimuli/choice_risk.png|alt=choice_risk]]

**Physical effort: example trial**

[[https://github.com/MBB-team/BECHAMEL/blob/master/Stimuli/choice_physicaleffort_example.png|alt=choice_physicaleffort_example]]

**Physical effort: test trial**

[[https://github.com/MBB-team/BECHAMEL/blob/master/Stimuli/choice_physicaleffort.png|alt=choice_physicaleffort]]

**Mental effort: example trial**

[[https://github.com/MBB-team/BECHAMEL/blob/master/Stimuli/choice_mentaleffort_example.png|alt=choice_mentaleffort_example]]

**Mental effort: test trial**

[[https://github.com/MBB-team/BECHAMEL/blob/master/Stimuli/choice_mentaleffort.png|alt=choice_mentaleffort]]



***

**Verbose: delay**

[[https://github.com/MBB-team/BECHAMEL/blob/master/Stimuli/EmoOnline/online_delay.png|alt=delai]]

**Verbose: risk**

[[https://github.com/MBB-team/BECHAMEL/blob/master/Stimuli/EmoOnline/online_risk.png|alt=risque]]

**Verbose: effort**

[[https://github.com/MBB-team/BECHAMEL/blob/master/Stimuli/EmoOnline/online_effort.png|alt=effort]]

**Example implementation: with emotions**

[[https://github.com/MBB-team/BECHAMEL/blob/master/Stimuli/EmoOnline/online_trial.png|alt=COGEMO]]

[[https://github.com/MBB-team/BECHAMEL/blob/master/Stimuli/EmoOnline/ICMlogo.png|alt=Institut du Cerveau]]


