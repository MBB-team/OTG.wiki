In the OTG toolbox, a choice calibration is an instantiation of online trial generation. The enormous benefit is that you need relatively few trials to get an impression of people's indifference curve (simulations have shown that 25 trials tends to suffice, and that more than 40 tends to be unnecessary).
After a calibration, you can compare individuals or run a follow-up test (e.g. after an experimental or clinical manipulation) to see if choice preferences have shifted when retesting.

### How does choice calibration work?
To best get an idea of how the choice calibration works, you can try it yourself by running the `BEC_Demo_Calibration` script.\
In the first lines of the script, under the section _What do you want to demonstrate?_, there are three settings to be set:
* **choicetype**: which type of cost do you want to feature? Set the value to either 1 (delay), 2 (risk), 3 (physical effort), or 4 (mental effort).
* **n_example_trials**: number of example trials (with random costs and rewards) you want to show before starting the calibration. Example trials have more accompanying text on screen.
* **n_calibration_trials**: number of calibration trials

The demonstration will show you that the estimated indifference curve gets updated and gradually shifts away from its initially set (agnostic) prior values. This is done iteratively using an online trial generation procedure. A figure is produced that visualizes this procedure and shows you the update with every choice you make. The colors in the grid present the likelihood of being at indifference: yellow means a high probability of being at indifference, blue values are further removed from the indifference curve.

### Running the calibration procedure
Call the function `BEC_Calibration` in your master script. It requires the following input:
* _AllData_: the data structure
* The type of cost discounting that you want to calibrate: set value to either 1 (delay), 2 (risk), 3 (physical effort), or 4 (mental effort).
* _window_: the Psychtoolbox window
* A figure flag: set to (0) for not showing a figure, set to (1) save a summary figure at the end of the calibration in _AllData.savedir_, but do not produce that figure because the Psychtoolbox screen is open, or set to (2) to produce a figure that will get updated real-time, just for demonstration purposes.

The output produced is:
* _AllData_, which now contains a field _AllData.calibration.(typename)_ with the calibration results.
* _exitflag_: 0 by default, but will be flagged to '1' if ESCAPE was pressed during the choice presentation and the calibration was prematurely terminated.
The results of the calibration can be saved once the calibration is complete (it is not saved during the calibration procedure).