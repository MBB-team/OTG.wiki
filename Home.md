### _Developer's note_
_Note [January 2021]: this toolbox and its wiki are under construction!_
_To do list for BECHAMEL:_
* _Change the delay visualization._
* _Make a verbose version of the choices (similar to the example trial)._

_**Once this is done, a standalone version of BECHAMEL will go online that should be fully functional. At some later point, the extra features below will be added**._
* _Implement eyetracking (setting markers and "scenes", Eyetribe calibration, data saving)_
* _Implement touchscreen compatibility for PRISME touchscreen computers, and Microsoft Surface (probably)_
* _Example master script for incidental emotion studies_

### What is BECHAMEL?
BECHAMEL stands for **Battery of Economic CHoices And Mood/Emotion Links**. Thus, it has two purposes: to induce moods or emotions, and to present economic choices. For these purposes, a Matlab toolbox of scripts and functions has been made using the [Psychtoolbox](http://psychtoolbox.org/) for all things visual, and the [VBA toolbox](https://mbb-team.github.io/VBA-toolbox/) for (almost) all things related to modelling.\
The aim has been to make BECHAMEL, in its entirety or only just its components, easy and intuitive to use. This should encourage MBB or external users to apply it to their experiments and produce results that are comparable and reproducible between studies.

The toolbox was first developed in 2020, when it was used and improved in multiple experiments. 
As of 2021, this wiki is online. Should the information on this wiki not suffice, you can e-mail me (roelandheerema@hotmail.com).

### How this wiki is organized
The first page to read is _**[Getting Started](https://github.com/MBB-team/BECHAMEL/wiki/Getting-Started)**_, which explains the main logic behind the toolbox and its functions and settings.\
Apart from that, there will be dedicated pages to the main uses of BECHAMEL, which can be grouped into three categories:
* Decision-making: how to present a choice and how to apply online trial generation (notably, in a calibration)
* Emotion or mood inductions
* Other useful functions