Template: <br>
<Date> <br>
Attendance: <people’s names><br>
Absent: <people’s names> <br>
Note taker: <rotate person><br>
Notes: <bullet points><br>
Action items: <bullet points on what you will do, ideally linked to issues>

# Sub-team Meeting Minutes

* [[Team Website Meeting Minutes]]
* [[Team Server Meeting Minutes]]
* [[Team Viewer Meeting Minutes]]

# General Meeting Minutes
* 2026-10-03: [Meeting #1: Team Division Presentation & Team Sync](https://github.com/Strange4/RenaEngine/wiki/Meeting-Minutes#meeting-1-team-division)
* 2026-11-07: [Meeting #3: Stakeholder Feedback and Documentation](https://github.com/Strange4/RenaEngine/wiki/Meeting-Minutes#meeting-3-stakeholder-feedback-and-documentation)

***
### Meeting #1: Team Division Presentation & Team Sync
**Attendance**: CanadianMaple-Syrup, YehJordan, Dopyo, JenLys, Marian-Hristov, nicolas-zampieri, SacciadisG, Strange4, lucaieraci, DallaliRim, benjaminsunliu, kcrri
<br> 

**Absent**: NONE
<br>

**Note taker**: SacciadisG
<br>

**Notes**:
- The larger project will be split into teams, with each team handling sub-projects that contribute to the overall project.
- Everyone’s team has a requirements documents that should be referred to. Teams will be pretty self-contained and work will be amongst team members. Scope of the work can be found in the project wiki. Naturally, other members can aid the other teams in their workload, under condition that their own team’s workload is complete or blocked.
- Each team will have one person elected to ensure that their team’s documentation/wiki follows project & professor standards.
- Strange4 will set some deadlines moving forward to keep things organized. Soft deadlines for the most part, but stricter deadlines for the MVP of each team’s sub-project (and thus for the MVP of the overall project).
- Two games will be created to test the feasibility of the project. Battleship will be used as a “test game” to test the baselines. However, a larger game will also be made; we haven’t decided what it’ll be yet - preferably we make our own game to encourage the usage of computer science fundamentals in participants’ solutions.
- Meeting with CGD is optional, but very welcomed. Date TBD; likely Oct. 10th.
- Aimed to have setup & prep work done for each team for Iteration 1 done by Monday, October 5th. 
- An “Epic 0” will be created for any boilerplate setup.
- Commit rules & formatting standards have been published. Check the discord to ensure that if you co-author substantially, you get your credit.

**Action items**: 
- Split the discord & project workload into teams.
- Communicate amongst sub-teams & create user stories for future workload.
- Create Epic 0 for setup.

### Meeting #2: Stakeholder approval of Iteration 1 & Game Ideas
**Attendance**: CanadianMaple-Syrup, YehJordan, Dopyo, JenLys,  Strange4, kcrri, Adam (CGD's president and our stakeholder)
<br> 

**Absent**:  Marian-Hristov, nicolas-zampieri, SacciadisG, lucaieraci, DallaliRim, benjaminsunliu
<br>

**Note taker**: JenLys

<br>

**Link to meeting recording (1h)**: https://drive.google.com/file/d/1rNbq-Whj2HDKc0D_fz0x8halgO7g9gyn/view?usp=sharing <br>

**Notes**:
- If we are working on a big feature, we need to inform Adamin advance such that he can have enough time to review
- In Projects create a Stakeholder Review column: pass any issue regarding a new feature, UI, big change for Adam to review it before it gets merged (no need to add small things, setups etc-- only important stuff for cgd to see)
- Adam will look over our issues and US and tag them "stakeholder approved"
- For the November Release we will code the **BattleShip **game in order to test out our engine.
    * When you spawn ships it must be fully on the grid (putting objects on the map)--- make it into a spawn function that can put them on the map
    * Ships cannot stack on top of each other (putting objects on the map)
    * Shots cannot be fired outside of the grid, can't hit the same place twice, We need to know if it's a hit or a miss
    * Need to keep track of the # of ships left in the game (to determine the winner)
    * Need to ensure object destruction once hit

- The second game will be the Ship Fish Sea thing with the boats and resources.
- To be better prepared for it, research: Frostpunk, World of Warcraft 3, and Age of Empires
    * The game will have 3 unit types the user will interact with: plunder, booze&food, and supplies. 
    * The player gets plunder whenever they raid a ship
    * To build a new ship the user needs to use # of booze&food and # of supplies units (quantities tbd)
    * We will have roaming AI ships filled with resources (the 3 unit types) that the users could attack to obtain. The AI roaming ships will vary in size (i.e. one carries more resources than the other)
    * Adam approves of the idea and the rest of the info about the game (found under [Game Ideas](https://github.com/Strange4/RenaEngine/wiki/Game-Ideas))

- The play testers won't be strict. They will just ensure that the engine works and that the game functions as intended (Release 1 -> BattleShip). Do not focus on the UI and the Music yet
- Adam wants to see a game forming by November. We need to start seeing the engine + the game elements inside as we are working (e.g. you make a 2d tile system--> next you start putting stuff on the map)

- The second game will be more complex as it contains movement. Make sure that all works well for Release 1 to keep going forward

**Action items**: 
- Work on divided tasks
- Create Stakeholder Review Column in Projects
- Research the listed games above (Frostpunk, World of Warcraft 3, and Age of Empires)
- Work on Battleship game to have it ready (no UI/ music-- just logic + seeing the thing work) by NOVEMBER 16

***
### Meeting #3: Stakeholder Feedback and Documentation
**Date**: November 7, 2026 at 2:00 PM
<br>

**Attendance**: Strange4, Marian-Hristov, CGD
<br>

**Absent**: NONE
<br>

**Note taker**: Strange4
<br>

**Notes**:
- CGD's main feedback was that the project needs substantially more polish.
- Documentation must be improved enough for Adam to run the project and test features independently.
- The team should prioritize making setup and testing instructions clear and accessible.

**Action items**:
- Increase the project's overall polish before stakeholder testing.
- Improve the developer and user documentation so Adam can run all components and test the system on his own.