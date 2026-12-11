Template: <br>
<Date> <br>
Attendance: <people’s names><br>
Absent: <people’s names> <br>
Note taker: <rotate person><br>
Notes: <bullet points><br>
Action items: <bullet points on what you will do, ideally linked to issues>

***
### Meeting #1: Team Division Presentation & Team Sync (Sept. 18, 2026)
**Attendance**: DallaliRim, YehJordan, benjaminsunliu, CanadianMaple-Syrup, JenLys
<br> 

**Absent**: NONE
<br>

**Note taker**: JenLys
<br>

**Notes**:
- For the first iteration, the team has planned to learn PixiJS since none are familiar with it and document it on the side to make it simpler for future project collaborators to follow along and be able to advance Rena Engine
- The way the rendering works has also been discussed:
<img width="1536" height="810" alt="image" src="https://github.com/user-attachments/assets/e9a4cf65-6cbc-4eb0-abae-ae13e16c308f" />
PixiJS works well with React, there's this component of PixiJS called Canvas--> this will hold the rendering.
In total, our team will have 2 Viewers: the Live Viewer (aka Standard Viewer) and the Playback Viewer.
At the start, we fetch the information about the game's setup, its texture, etc to render it to all participants linked to that game (Live Viewer)
The Live viewer is there for the participant to test out their code against the hosts' pre-coded agent. We take the actions from the server and render it. *The Live viewer page needs to have a scoreboard and must have the ability to be personalized (by the host/competition creator--- they need to enter the UI specs at the beginning (we fetch those during init))

Then there is a Competition mode. After the user submits their code, nothing will be rendered as we will try to save as much of the resources as possible. The user will see a loading screen. In this mode it's PvP (a user against another assigned user). The user will later be presented with a screen letting them download a file (TBD exact format) containing the list of game actions. The user will have the option to upload this file (likely JSON) and be presented with a Playable Viewer (takes in the actions from the file, reads them to render). This screen will show a play/pause/fast forward progression bar. The user will be able to play/pause etc the game replay to learn and improve for their next tournament game.

**Action items**: 
- Create a designated wiki sub-section for the documentation of PixiJS (collaborator User Manual)
- Create discussed user stories & split tasks for Iteration 1

***
### Meeting #2: Iteration 2+3 planning (Oct. 13, 2026)
**Attendance**: DallaliRim, YehJordan, benjaminsunliu, CanadianMaple-Syrup, JenLys
<br> 

**Absent**: NONE
<br>

**Note taker**: JenLys
<br>

**Notes**:
* Assigned story points for remaining 2.2.# Tasks and assigned points to new Issue 2.3 tasks
* <img width="1179" height="494" alt="image" src="https://github.com/user-attachments/assets/6969d238-25ce-4566-b1f8-2d627c8c8754" />
*  Wait before creating 2.3.6 as it's a testing task (see screenshot above)
*  For Release 1 we need to have a full Live Viewer (and maybe a bare bones Playback Viewer if we have enough time to advance task 2.4.1 and Issue 2.5)
*  At the end of Iteration 3 - Beginning Iteration 4 we will see if we can start tasks for the Playback Viewer --> if we can, do the following in this order Task 2.4.1 (come back to the rest of 2.4 after (the pause, play, etc is not a priority for Release 1)) and then start Issue 2.5
*  Whenever we use AI's help, mark that in the commit

**Action items**: 
- Each person will work on their assigned tasks for the upcoming iteration

### Meeting #3: Iteration 4 planning (Nov. 8, 2026)
**Attendance**: DallaliRim, YehJordan, benjaminsunliu, JenLys
<br> 

**Absent**: NONE
<br>

**Note taker**: JenLys
<br>

**Notes**:
* Assigned story points for all 2.4 Tasks 
* We also discussed a general look for the UI of the Playback Viewer to ensure that we are all on the same page
<img width="897" height="503" alt="image" src="https://github.com/user-attachments/assets/8ed7c9df-c9df-4b7b-a242-bc230614cbad" />

* Mauricio created an extra task for Pixel resolution--> (assigned to Jordan ) and he has worked on 2.5.1
* 2.5.2 is also TO DO, but there is a possibility that this got tackled in 2.5.1, so Mauricio will let us know

**Action items**: 
- Each person will work on their assigned tasks for the upcoming iteration/release

### Meeting #4 Iteration 5 planning 

**Date**: Nov. 23, 2026 from 3:00 PM to 4:00 PM

**Attendance**: YehJordan, benjaminsunliu, JenLys

**Absent**: DallaliRim

**Note Taker**: YehJordan

**Notes**:

- Discussion on refactoring possibilities following implementation concerns during release 1
- The game renderables should all be in a single container instead of 3 different containers separated by their Type.
- Discussion on how the map should be rendered for the dynamic viewer. The map will be sent to the viewer alongside other renderables instead of individually. However the map will always be sent first
- The mock scene is always being loaded, which is a nuisance during live game testing.  
- Creation of user story 2.8 and its tasks, which are focused on refactoring and improving the Viewer component and codebase
- Assigned the newly created tasks to the members of the Viewer team

**Action items**:
- Make the game renderable layering be based solely on the Z-index.
- Remove the Viewer’s reliance on the mock scene. 
- Improve user experience and usability of the Replay viewer component by adding an interactive tutorial.

### Meeting #5 Iteration 6 planning 

**Date**: Dec. 7th, 2026 from 5:00 PM to 6:00 PM

**Attendance**: YehJordan, benjaminsunliu, JenLys, DallaliRim

**Absent**: NONE

**Note Taker**: YehJordan

**Notes**:

- Discussions on the tasks to undertake, mainly related to the replay viewer and some server connections.
- Creation of a new User Story. #261 Load a saved game recording from the game server.
- Discussed this iteration's availabilities and future availabilities for next iteration.
- Separation of tasks and order of completion.




