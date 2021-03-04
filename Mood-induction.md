### Source material
Experiments that feature the induction of good or bad moods and aim to show their spillover to decision-making, are a continuation of the work of Fabien Vinckier. See **Vinckier et al., _Nature Communications_ (2018)** (DOI: [10.1038/s41467-018-03774-z](https://www.nature.com/articles/s41467-018-03774-z)).
The experiment features a quiz, and BECHAMEL includes the stimuli and functions used to have the participant play the mood-changing quiz.

### Functions for the mood quiz
The demo master script `BEC_Master_Mood` makes clear how the different functions can be applied. Here they are in chronological order:

* `BEC_ShowQuizQuestion` presents the specified quiz question on screen. The specifications to the question to be presented are: the question you're asking, the answer options A/B/C/D, and which of those is the correct answer. The function stores the specifics of the quiz trial and the participant's response in the structure _AllData.quiztrialinfo_. An example function for making a trial list of quiz questions is `BEC_MakeTriallist_Mood`. Note that during the presentation of the quiz question, it is possible to interrupt the experiment by pressing ESCAPE, in which case _exitflag = 1_ will be produced.

* `BEC_ShowFeedback` tells the participant whether the answer was correct (_feedback = 1_) or incorrect (_feedback = -1_), or whether time ran out (_feedback = 0_). This is done with a positive/negative emoji and a congruent sound. One of the key properties of the mood induction is that this feedback is controlled by the experimenter, such that episodes with a higher rate of positive feedback occur even if the participant gives incorrect answers.

* `BEC_RateEmotion` will present a rating screen - in the case of mood experiments, enter _'mood'_ as the third input argument. It will prompt the participant to evaluate their mood on a scale from _bad mood_ to _good mood_. Upon presenting the screen, the slider becomes active and follows movements of the mouse in an intuitive fashion. A rating is indicated with a click or by dragging the cursor, and confirmed by selecting on "OK".
>     [Ratings,timings,exitflag] = BEC_RateEmotion(window,AllData,which_rating)
You can tailor the rating window by altering the settings. For example: 

* `BEC_RateMood` asks the participant how they feel and has their mood rated on a one-dimensional scale. Rating occurs with the **mouse**, which becomes active when this screen is presented, so that the slider on the evaluation scale can follow the mouse. By clicking **on** the slider, the participant selects a mood level. (Note that this may take a few example trials to get used to.) After a mood level has been selected, two buttons appear, allowing the participant to either confirm or correct the indicated mood level. Once the screen disappears, the cursor is hidden again.

* (You can either present your decision task here, or before the mood rating.)

### Settings for mood experiments
In the ***exp_settings*** structure produced by `BEC_Settings`, you can control:
- **Graphics defaults**, including the ones that are relevant for the appearance of the quiz
- **Trial generation settings** for mood experiments, which are relevant for `BEC_MakeTriallist_Mood`
- **Mood stimuli**: you can control the various timings, the quiz screen layout, and define the instruction slides that are presented with `BEC_InstructionScreens`. Here, the database of quiz questions is also loaded.

