Template: <br>
<Date> <br>
Attendance: <people’s names><br>
Absent: <people’s names> <br>
Note taker: <rotate person><br>
Notes: <bullet points><br>
Action items: <bullet points on what you will do, ideally linked to issues>

***
### Meeting #1: Team Division Presentation & Team Sync
**Attendance**: DallaliRim, YehJordan, benjaminsunliu, JenLys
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