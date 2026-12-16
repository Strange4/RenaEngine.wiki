# Iteration 1

## Overall summary

In Iteration 1, the team established project requirements, organized the wiki, and laid out foundational architectural documentation and repository structures. We divided into three specialized sub-teams, focusing on the Game Server, Game Viewer, and Interaction Website, alongside a dedicated game design team for test games to the project. Each sub-team successfully defined its user stories for the upcoming release and implemented baseline boilerplate setups for their respective components. This iteration successfully laid the groundwork for all teams to hit the ground running for full feature implementation in Iteration 2.

## Velocity and Contractor Estimate

Overall, we accomplished what we set out to achieve for this iteration: defining core system architecture, establishing team roles and workflows, and setting up working boilerplate code across all project components. Because architectural planning and stakeholder approvals required significant upfront effort, task breakdown and team assignments happened later than expected. However, all core objectives were met by the end of the sprint. Nothing was formally slipped to future iterations, though implementation momentum will scale up significantly in Iteration 2. Since issues and tasks were assigned this iteration, there is no associated velocity, as there were no story points from which to calculate the sprint's velocity.

**Contractor Estimate:**
* **Total Team Effort:** ~144 hours (12 team members × ~12 hours average covering setup, requirements, architecture, and design planning)
* **Standard Canadian Startup Agency Rate:** $70 CAD / hour (blended agency rate for Canadian tech startups, discounted to provide competitive edge)
* **Total Estimated Charge:** **$10,080 CAD**

## Retrospective

### What went well?

Communication inside teams was strong. Most people said this. Team members were responsive, especially when @-mentioned. People were keen to help each other. The sub-team structure was a great idea, and seems to be working great, from the start. Splitting into 3 sub-teams of 4 let us work in parallel, and the teams organized themselves and worked independently.
PRs and reviews went smoothly. Reviews were quick and gave useful comments, and commits and PRs moved without much friction.
The repo, the boilerplate (website, game server, container) and the issues were all set up nicely, such that it's easier to build upon them in the next iteration.

### What went wrong?

Though communication inside teams was strong, communication between sub-teams was weak. Teams didn't always know what the others were doing, which makes it hard to plan the parts that depend on each other. This was addressed verbally and will be addressed moving forward.
Tasks were split and assigned later than desired. Wiki tasks were included in this. The meeting to split teams and plan next steps was delayed, partly because the stakeholders and the professor had to approve the project first, so the end of the iteration was rushed. 
Architecture and docs were a bottleneck; proper planning is crucial, but led to delays before teams could hit the ground running. Everything had to be defined before work could start.
Moreover, some details still need to be made routine for the team: the issue workflow and the commit rules still need to be followed consistently.

### What improvements did/will you make?

To ensure a smoother execution in Iteration 2, the team will establish clear task ownership during initial sprint planning, assigning every task a designated owner from day one. Weekly sub-team meetings will be implemented to ensure team members are all up to date of their members' progress and delays, and immediate sync calls will be had whenever blockers arise. Beyond that, detailed system design diagrams, API contracts, and data formats will be finalized early in the cycle to ensure clear design, while larger ideation and documentation tasks will be broken down for bigger collaboration efforts. Finally, team members will maintain steady momentum by immediately flagging delays within their sub-teams and strictly adhering to established issue workflows and commit guidelines throughout the iteration.

## Breakdown by individual

#### @Strange4
- Created and designed software architecture
- Researched libraries, frameworks and infrastructure requirements
- Created initial design for game design idea for release 2 game
- Started work on SDK Generation
- Made short prototype demo of a subpar MVP for researching technologies

#### @kcrri
- Scaffolded website with Next.js, TypeScript and React as a backend-for-frontend, per the wiki
- Implemented preliminary interaction website authentication logic: format validation, role detection, session cookies (user tokens)
- Implemented placeholder routes and basic pages for the interaction website, for quicker building in the next iteration

#### @JenLys
- Served as the main contact with the stakeholder (CGD)
- Ensured that all legal documents were completed
- Organized and attended meetings with CGD (stakeholder approval meeting), and took meeting notes
- Wrote documentation for the collaborator user manual
- Co-authored the Live Viewer setup 
- Helped in overall repo wiki organization: added the "Diversity statement" and ensured the wiki contains all required pages & sections.
- Researched the tech stack that team-viewer will be using for the Game Viewer (i.e. PixiJS)

#### @DallaliRim
- Outlined & set team-viewer's user stories for the Game Viewer Epic [#6]
- Wrote documentation & added findings for the collaborator user manual
- Co-authored the Live Viewer setup 
- Researched the tech stack that team-viewer will be using for the Game Viewer (i.e. PixiJS)

#### @YehJordan
- Wrote documentation & aided in proper wiki setup for Game Viewer related pages
- Co-authored the Live Viewer setup 
- Researched the tech stack that team-viewer will be using for the Game Viewer (i.e. PixiJS)

#### @Dopyo
- Helped brainstorm game ideas to test the project
- Wrote meeting notes
- Outlined & set user stories for project wiki & documentation (Epic 5 & related user stories)
- Outlined & wrote 3 user personas
- Helped organize wiki & update README.md
- Provided quick & detailed PR reviews & comments
- Co-authored the Game Server setup

#### @Marian-Hristov 
- Outlined, designed and wrote documentation for the Game Server
- Co-authored the Game Server setup
- Wrote & set Game Server related User stories (3.1, 3.2, 3.3)

#### @benjaminsunliu 
- Planned the tentative backlog of the Game Viewer for this release
- Outlined & created issues & tasks for the first epic of the Game Viewer
- Added baseline setup page for the Live Viewer & added PixiJs setup
- Outlined & wrote documentation for the Game viewer & Pixijs
- Researched the tech stack that team-viewer will be using for the Game Viewer (i.e. PixiJS)
- Peer-reviewed project documentation & wiki pages

#### @CanadianMaple-Syrup 
- Co-authored the Game Server setup
- Outlined & setup reusable issue templates 
- Outlined & setup project board workflows
- Outlined & set several epics & user stories (setup & sub-parts)

#### @lucaieraci 
- Designed & co-authored the interaction website setup (basic placeholder routes, auth and logic)
- Discussed & co-authored interaction website testing (Jest) setup
- Fixed folder structure on existing website setup code to meet cross-teams demands between website & game-viewer teams.

#### @nicolas-zampieri 
- Designed & co-authored the interaction website setup (basic placeholder routes, auth and logic)
- Discussed & co-authored interaction website testing (Jest) setup

#### @SacciadisG
- Designed & co-authored the interaction website setup (basic placeholder routes, auth and logic)
- Discussed & co-authored interaction website testing (Jest) setup
- Outlined & set user stories for interaction website (Epic 1, US 1.1, 1.2, 1.3, 1.4, 1.5) and associated tasks
- Took meeting notes for team-wide group meeting (and meeting minutes)
- Wrote iteration 1 notes

#### Generated Release Notes
```markdown
## What's Changed
* Update README.md by @JenLys in https://github.com/Strange4/RenaEngine/pull/1
* Update issue templates by @CanadianMaple-Syrup in https://github.com/Strange4/RenaEngine/pull/2
* Added link to project board and wiki TOC by @Dopyo in https://github.com/Strange4/RenaEngine/pull/33
* 31 011   setup boilerplate game server code by @CanadianMaple-Syrup in https://github.com/Strange4/RenaEngine/pull/35
* 32 012   setup container for game server by @CanadianMaple-Syrup in https://github.com/Strange4/RenaEngine/pull/39
* 19 0.2 initialize website with Next.js and TypeScript by @kcrri in https://github.com/Strange4/RenaEngine/pull/42
* Setup Game Viewer Page by @benjaminsunliu in https://github.com/Strange4/RenaEngine/pull/65

## New Contributors
* @JenLys made their first contribution in https://github.com/Strange4/RenaEngine/pull/1
* @CanadianMaple-Syrup made their first contribution in https://github.com/Strange4/RenaEngine/pull/2
* @Dopyo made their first contribution in https://github.com/Strange4/RenaEngine/pull/33
* @kcrri made their first contribution in https://github.com/Strange4/RenaEngine/pull/42
* @benjaminsunliu made their first contribution in https://github.com/Strange4/RenaEngine/pull/65

**Full Changelog**: https://github.com/Strange4/RenaEngine/commits/Iteration1
```

# Iteration 2

## Overall summary

In Iteration 2, the team successfully transitioned from initial repository setup to core feature delivery across the Game Server, Game Viewer, and Interaction Website components. Key accomplishments included launching automated SDK generation, container orchestration pipelines, generic scene rendering with PixiJS, and complete end-to-end user authentication and authorization. Additionally, the team integrated CodeCov and SonarQube into continuous integration workflows while finalizing user documentation and aligning directly with the project stakeholder. This iteration established cross-component contracts and built a solid, testable foundation ready for Release 1 testing.

## Velocity and Contractor Estimate

The team maintained strong momentum throughout Iteration 2, successfully fulfilling all primary feature objectives and integrating sub-team deliverables ahead of scheduled stakeholder testing. Despite minor friction caused by team vacations, dependent task blockers, and late pull request reviews, team members adapted effectively and met all core sprint commitments on time.

Contractor Estimate:

Total Team Effort: ~192 hours (12 team members × ~16 hours average covering core feature implementation, CI/CD integration, SDK generation, rendering logic, auth flows, and cross-team meetings)
Standard Canadian Startup Agency Rate: $70 CAD / hour (blended agency rate for Canadian tech startups, discounted to provide competitive edge)
Total Estimated Charge: $13,440 CAD

## Retrospective

### What went well?

Communication and autonomy within individual sub-teams remained strong throughout the sprint, enabling members to take direct ownership of complex features like SDK generation and authentication state handling. Splitting large epics into smaller, focused tasks allowed development to proceed concurrently and be merged incrementally. When cross-team questions arose, sub-team leads stepped up to provide guidance and maintain alignment. Direct collaboration with the project stakeholder also helped refine the engine's long-term vision, while the integration of automated CI tools like SonarQube and CodeCov significantly reinforced overall code quality.

### What went wrong?

Sprint planning and task distribution occurred later than desired, leaving some members uncertain about their specific workloads until mid-iteration. Pull request reviews frequently stalled or piled up near the end of the sprint, creating unnecessary pressure before release deadlines. Sequential task dependencies caused temporary work blocks, and infrequent merges from the main branch led to a handful of merge conflicts. Furthermore, several architectural edge-cases deferred in previous sprints re-emerged as active blockers during implementation.

### What improvements did/will you make?

Building on the retro action items identified in Iteration 1, the team successfully put several key improvements into practice during Iteration 2. We established regular weekly sub-team syncs to track member progress, held calls whenever blockers arose, and engaged with the stakeholder to establish clear scope expectations. Moving forward into Iteration 3, the team will focus on several operational refinements to better streamline delivery:

First, team members will establish task assignments and map out dependencies during planning at the very start of the sprint so everyone has clear task ownership from day one. Moreover, developers will open draft pull requests early in the cycle and maintain a steady daily review cadence to prevent late-sprint bottlenecks. Finally, team members will regularly merge main into active feature branches to avoid merge conflicts and promptly close completed issues to maintain accurate project board tracking.

## Breakdown by individual

#### @Strange4
- Created dynamic typing for typescript SDK at build time (i.e. 3.1.1)
- Created downloadable SDK via HTTP server (i.e. 3.1.2)
- Implemented CodeCov code coverage analysis, alongside CanadianMaple-Syrup, in the website and game server CI pipelines.

#### @kcrri
- Cleaned up the login page code to make it easier to read and maintain. (#40)
- Improved how the system checks whether the person logging in is an admin or a participant. (#41)
- Updated the server so the website can ask who is logged in and get back their role (admin or participant) and ID. (#43)
- Updated the website server-side to remember who is logged in, update right after login, and forget the user on logout. Also fixed a bug where old login information could briefly show the wrong user. (#44)
- Finished the logout feature by adding a test that confirms it signs the user out properly. (#45)
- Added automated tests for the login and logout flows.
- Reviewed and approved teammates' changes, then merged them into the main project.

#### @JenLys
- Set up Renderable type definitions for any generic game viewer. 
- Updated & filled out several wiki docs/pages (User manual, budget, ...)
- Served as the main contact with the stakeholder (CGD)

#### @DallaliRim
- Implemented a local mock scene demo with sprites, layering so the LiveViewer can render a generic scene (#83)
- Met with team-viewer sub-team to further discuss task breakdown & split
- Further researched the team-viewer tech stack (specifically how to render a scene, layering, positioning and sizing)

#### @YehJordan
- Implemented the rendering logic for received assets for the Live Viewer component. The live viewer can now display loaded assets and can change the size of the tiles of a game according to the parameters given to it. 
- Met with team-viewer sub-team to further discuss task breakdown & split
- Further researched the team-viewer tech stack (specifically how to properly render assets for the live viewer)

#### @Dopyo
- Added Game models
- Added PlayerAction, PlayerState definition, and BattleshipEnums, and function to properly handle these objects
- Implemented Game logic class that handles ship placement logic and action turn logic (#92)
- Designed & added tests for ship placement logic and game actions
- Wrote Design Class Diagram for the BattleshipGame 
- Wrote User story 3.5 and wrote task issues for them
- Thoroughly reviewed several PRs for sonarqube setup, codecov generation & the typescript type generation

#### @Marian-Hristov 
- Implemented & set up container orchestration. 
- Ensured the orchestrator can now create containers from an image, start, stop, and delete them (task 3.2.1)

#### @benjaminsunliu 
- Aided in planning & organizing the backlog; Created issues for next iterations & assigned tasks efficiently
- Further added to the implementation of the PixiJs viewer (#79)
- Implemented asset loading support & layer ordering for the Liveviewer (#80, #82)
- Thoroughly reviewed PRs of the LiveViewer

#### @CanadianMaple-Syrup 
- Created initial overall architecture diagrams to help illustrate the connection & communication of the project
- Coordinated the understanding between project sub-teams
- Ensured proper github issue workflows were followed.
- Setup the initial CI pipeline for the game server to build, test, and analyze game server code. 
- Implemented CodeCov code coverage analysis, alongside Strange4, in the website and game server CI pipelines.
- Setup a separate SonarQube workflow to analyse each PR for possible code smells, and any other potentially harmful practices.
- Thoroughly reviewed several PRs of sub-team

#### @lucaieraci 
- Implemented role-based route protection for the interaction website (PR #89, merged Oct 19).
- Added a Next.js proxy that checks the session cookie before /admin and /participant pages load.
- Kept the page-level session checks as a second layer of protection.
- Added a basic /access-denied page, to serve as a scaffold for #54.
- Wrote unit tests for the redirects, the routes the proxy covers, and the access denied page.
- Participated in PR reviews for the interaction website team (eg. kcrri's PR #77).

#### @nicolas-zampieri 
- Added an admin toggle to manage features and added a /test-feature page that can be enabled or disabled to ensure proper functionality.
- Added APIs to read and update feature settings, with admin-token protection for updates.
- Implemented thread-safe feature storage and configurable defaults.
- Updated Docker Compose and ensured that the website and game server work together.

#### @SacciadisG
- Implemented access denied pages & loading states for the interaction website (#54)
- Thoroughly reviewed all of the interaction-website team's PRs
- Took meeting notes for interaction-website (smaller) team meeting
- Wrote Iteration 2 release notes

# Iteration 3

## Overall summary

In Iteration 3, the team focused on building core cross-component features for our upcoming stakeholder demo. Key accomplishments include creating the participant token management UI for the website, implementing Server-Sent Events (SSE) for streaming renderables, setting up initial websocket connections for games, and delivering the participant SDK download features. Across the Game Server, Game Viewer, and Interaction Website teams, work progressed on real-time rendering pipelines, room management, container orchestration, and UI feature toggles. Despite schedule conflicts with university midterms, the team delivered solid end-to-end features and laid the foundation for live gameplay integration.

## Velocity and Contractor Estimate

Despite midterm exams and dependencies between team tasks, the team kept solid momentum across all sub-teams. Features were completed and merged with 100% test coverage and careful code reviews. To keep work flowing smoothly, a few dependent tasks were moved to Iteration 4 once it became clear time was short. The team successfully finalized some key architectural interfaces, such as websocket communication flows, renderable processor logic, and SDK download routes, giving us a clearer path to an MVP in the next sprint.

**Contractor Estimate:**
- **Total Team Effort:** ~144 hours (12 team members × ~12 hours average covering feature development, cross-team reviews, architecture updates, and demo prep)
- **Standard Canadian Startup Agency Rate:** $70 CAD / hour (blended agency rate for Canadian tech startups, discounted to stay competitive)
- **Total Estimated Charge:** **$10,080 CAD**

## Retrospective

### What went well?

Communication and pull request reviews were strong across all sub-teams this iteration. Code reviews were thorough, quick, and helpful: catching layout bugs, confirming security checks, and spotting missing connections early. Team members helped each other out, stepping in to extend features, clean up requirements, and work around midterm schedules. On top of that, cross-team planning on workflows helped us avoid duplicate work.

### What went wrong?

Midterm exams caused scheduling delays and created bottlenecks when tasks depended on work from other people. Cross-team decisions on data storage were also disconnected early on, and still ongoing. Lastly, despite overall strong communication, there were some wiki updates and documentation changes that were made mid-sprint without notifying everyone, which caused minor confusion and extra refactoring.

### What improvements did/will you make?

To run more smoothly in future iterations, the team will clearly mark "blocked by" and "blocking" relationships on GitHub issues during sprint planning. We will also leave key turning-point tasks unassigned so anyone who becomes free can pick them up. We will set clear inner-sprint deadlines for foundational tasks so delays don't block downstream work. Finally, data models and API contracts will be fully decided and posted on the wiki before coding starts, and we will establish a clear process to notify the team whenever decisions change.

## Breakdown by individual

#### @Strange4
- Created endpoint for uploading zip files of user made code (Issue 3.2.6)
- Added codeowners to github to manage code owned by teams (Issue 0.4.5)
- Communicated with CGD stakeholder, planning meeting date

#### @kcrri
- Researched database options for the project and compared them on how well they fit the data and how easy they are to set up in Docker.
- Co-authored, alongside nicolas-zampieri, the SDK download PR (#115), which adds a feature-flagged, participant-only download proxy and an SDK download panel on the participant page

#### @JenLys
- Created the LLL issue for the Team Viewer team
- Delivered artifacts (operation contracts & wiki docs) for the creation and update logic for the Renderer 
- Implemented a PR implementation fix (required based for all other interdependent issues)
- Communicated with CGD stakeholder, planning meeting date, alongside Strange4

#### @DallaliRim
- Added removal of sprites in the Live Viewer (Task 2.3.4)
- Connected the change processor to the Live Viewer with the remove handler
- Added tests for removal in the renderer, the change processor and the Live Viewer
- Thoroughly reviewed teammates' PRs (eg. PR 154)
- Researched PixiJS in depth; logged how PixiJS handles removing objects from a scene (destroy(), containers, and how textures are cached and shared between sprites), and the RenderableChange removal behaviour in the Game Viewer Requirements.

#### @YehJordan
- Added a 'Rotation' variable to the GameRenderable interface to meet updated Game Viewer requirements 
- Modified appropriate code using said interface to properly use the new variable.
- Implemented a renderable processor allowing the Game Viewer to properly process the renderables.

#### @Dopyo
- Connected BattleshipGame to RenaEngine using IGame interface, implementing GetInitial and DoAction
- Implemented CollectRenderables to convert ship placements, rotations, and hit/miss markers into 2D viewer coordinates
- Implemented Renderable.cs models matching the game viewer specification (MAP, OBJECT, DECORATION)
- Designed & implemented RenderableBroadcaster and added the `/render/stream/{playerId}` Server-Sent Events (SSE) endpoint
- Wrote unit and integration tests for rendering pipelines and SSE streaming
- Outlined US 3.6 for Renderable Streaming & Replay Management
- Thoroughly reviewed teammates' PRs (eg. PRs regarding Room Management & ZIP Upload Endpoint)

#### @Marian-Hristov 
- Refactored Docker Image and Container Services, abstracting & simplifying image & container services. Work to be continued in iteration 4.
- Added build arguments for images and env. variables for containers, ensuring proper containerization
- Implemented a bugfix for the dotnet CI (#121)

#### @benjaminsunliu 
- Thoroughly reviewed teammates' PRs relating to the Live Viewer.
- Implemented renderable creation logic for the Live Viewer (#85)
- Coordinated with teammates to redistribute tasks based on availability, ensuring continuous productivity

#### @CanadianMaple-Syrup 
- Expanded upon the initial sequence diagram for websocket communication and solidified its overall use, alongside Strange4
- Ensured proper github issue workflows were followed for the server team.
- Implemented the websocket connection endpoint to allow user to connect to the server
- Implemented the initial game room manager that will allow games to be run from the server
- Thoroughly reviewed teammates' PRs

#### @lucaieraci 
- Built the participant token management interface for admins (#118):
- Added a website-side participant token store, alongside tests for the store, table, copy button and page
- Added a route protection diagram to the Interaction Website Requirements wiki page (#52)
- Participated in PR reviews for the website team (eg. reviewed PR 150)

#### @nicolas-zampieri 
- Built a participant-facing SDK download interface for TypeScript, C#, and Python.
- Created a secure Next.js proxy route for downloading SDK archives from the game server.
- Streamed ZIP archives without buffering them in website-server memory, alongside the addition of appropriate download and security response headers.
- Designed a reusable language registry to simplify adding future SDK languages.
- Added unit tests for the UI, proxy, authorization, feature gating, language validation, and error handling.
- Participated in PR reviews for the website team

#### @SacciadisG
- Implemented SQLite foundation for the website, as a placeholder while database discussions are underway (#150)
- Co-authored, alongside nicolas-zampieri, the SDK download PR (#115), adding a participant-only download proxy & SDK download panel component & logic.
- Thoroughly reviewed all of the interaction-website team's PRs
- Took meeting notes for interaction-website team meetings 
- Wrote Iteration 3 release notes

# Iteration 4 (Release 1)

## Overall summary

In Iteration 4, the team brought every component together for Release 1 and our first live playtest with the stakeholder (CGD). The Game Server can now run live games between participant bots in Docker through a matchmaker and game rooms, accept uploaded code, and stream renderables per player over SSE. The Game Viewer gained a dynamic, window-aware live viewer and a full replay viewer with play/pause, step and speed controls. The Interaction Website added participant code uploads, a SQLite foundation for users and tokens, participant token generation, a restyled dashboard and navigation to the live viewer. The playtest ran with real players and showed both the potential of the platform and the gaps we need to close: onboarding, player-facing error messages, logging and an easier Docker setup.

## Velocity and Contractor Estimate

The team delivered a working end-to-end demo for the playtest, which was the main goal of this release. Velocity was lower than the amount of work planned, and some teams missed their feature deadlines. Several tasks were completed or merged on the last days of the iteration, and a few were carried into Iteration 5: token revocation (#120) and login against the database (#144) are still to do. Release deliverables like the wiki, presentation and AI declarations were finished on the final day.

**Contractor Estimate:**
- **Total Team Effort:** ~240 hours (12 team members × ~20 hours average covering feature development, integration for the live demo, playtest organization, release documentation and the presentation)
- **Standard Canadian Startup Agency Rate:** $70 CAD / hour (blended agency rate for Canadian tech startups, discounted to stay competitive)
- **Total Estimated Charge:** **$16,800 CAD**

## Retrospective

### What went well?

The project was stable enough to run a playtest with real people, and players wanted to keep playing and see how their solutions did. Team members were understanding of deadlines and pushed to get the demo ready, with several people working extra hours on the final integration. Cross-team communication was strong, and work was sequenced so that others could build on it early: the replay controller was merged early enough for play/pause and speed controls to be built on top of it. Reviews stayed thorough and quick across all sub-teams.

### What went wrong?

Release deliverables were left until the last day. The wiki, presentation, release notes and AI declarations were all finished at the end, which added a lot of stress, and not everyone was available on that last day to help. Some feature deadlines were missed because velocity wasn't high enough for the amount of work. Blocking dependencies were still an issue: for example, participant token generation waited on the SQLite foundation for most of the iteration. The playtest also showed that the platform isn't beginner-friendly without a guide, that players need clear error messages and a way to see a game before writing code, that unrecoverable errors end games too harshly, and that we don't have enough logging to debug in production. Running the full project locally still takes too many setup steps.

### What improvements did/will you make?

Building on last iteration's action items, teams used "blocked by" relationships and early merges to unblock dependent work. For Iteration 5, we will go through the release rubric at the start of the iteration and assign one person to track non-code deliverables such as the wiki, presentation and AI declarations. AI declarations will be added to each file and PR as it is written. The presentation will be started as a group at least one week before release, and we will hold a code freeze at least 24 hours before the end of an iteration. We will set feature deadlines and a velocity expectation for each team, and make Docker work for all teams so anyone can run and playtest the game in a few steps. Finally, we will use the playtest feedback to prioritize a player guide, better error messages and logging.

## Breakdown by individual

#### @Strange4
- Coordinated with Concordia IITS to reserve the room for the playtest and tested the playtest environment
- Created the endpoint for uploading participant code as a ZIP file (#148)
- Implemented the live SSE event consumer for the Game Viewer (#178)
- Added multiplayer live game viewer support on the server, broadcasting renderables per player (#193)
- Co-implemented the GameRoom that runs live games, alongside CanadianMaple-Syrup
- Thoroughly reviewed teammates' PRs

#### @kcrri
- Co-implemented participant code uploads and the associated proxy API route, alongside nicolas-zampieri (#207)
- Implemented file size validation, token validation and a body size limit for uploads, with improved error handling
- Styled the upload panel and integrated it with the CodeUploadPanel component
- Added tests for upload error mapping and game server URL edge cases
- Documented the ZIP structure constants and the file selection and upload functions

#### @JenLys
- Implemented renderable update logic (#161) and animations between updates (#166) for the Live Viewer
- Implemented playback speed controls for the replay viewer (#187)
- Created full documentation on how the Viewer module works, linked from the wiki ([Viewer module documentation](https://docs.google.com/document/d/1xGpO7zDw0lCEWF8X20zHjGEZWEc1giiuH_dLe2zoAWU/edit?usp=sharing))
- Updated the Game Viewer Requirements wiki page to match the renderable operation contract artifacts
- Added missing wiki pages: Diversity Statement, Budget, and [User Consent and End-User License Agreement](https://github.com/Strange4/RenaEngine/wiki/User-Consent-and-End-User-License-Agreement)
- Wrote LLL documentation in the wiki
- Spearheaded the slides for the Release 1 presentation
- Served as the main contact with CGD and helped run the playtest with real players

#### @DallaliRim
- Implemented the replay controller (#183, task 2.4.1): a controller to manage playback of a recorded game and a recorded change source to replay a finished game's changes
- Added the replay viewer page with a styled playback control bar
- Added tests for the replay controller, recorded change source, replay viewer and playback controls
- Added AI contribution declarations to her files and her section of AI_USAGE.md (#215)
- Helped CanadianMaple-Syrup create diagrams for the wiki
- Reviewed teammates' PRs (eg. PR #208)

#### @YehJordan
- Made the Game Viewer component dynamic based on the browser window and game map (#181)
- Added play/pause controls for watching replays (#205)

#### @Dopyo
- Moved renderable diffing from Battleship into RenaEngine and added history tracking of game renderables (#185)
- Improved the robustness of failing actions in Battleship (#191)
- Helped create a `/test` endpoint demonstrating a running Battleship game (#178)
- Created the map and hit/miss assets for Battleship to make the game renderables more visually appealing

#### @Marian-Hristov
- Connected container deletion to the Docker service so containers are cleaned up once they're no longer needed (#169)
- Enhanced the Docker usage flow so `docker compose up --build` and `docker compose down` fully start and clean up the application, making it easier for hosts to run the game server (#195)

#### @benjaminsunliu
- Implemented renderable creation logic for the Live Viewer (#154)
- Implemented backward and forward step controls for the replay viewer (#208)
- Added AI declarations to the replay and change processor files
- Thoroughly reviewed teammates' PRs relating to the Live Viewer

#### @CanadianMaple-Syrup
- Implemented the initial MatchMaker to spin up Docker bots for live testing, and co-implemented the GameRoom that runs live games, alongside Strange4 (#165)
- Improved the house bot (#190) and fixed the mock scene blocking games (#201)
- Created class and deployment diagrams with DallaliRim, added missing wiki sections, and helped make the presentation
- Kept the team on track with GitHub workflows and AI usage declarations (#215)
- Thoroughly reviewed teammates' PRs

#### @lucaieraci
- Implemented participant token generation (#119, PR #217):
  - Added a user store on the SQLite `users` table that creates `PARTICIPANT-{id}-{secret}` tokens with 192-bit random secrets and stores only their SHA-256 hashes
  - Added an admin-only `POST /api/admin/tokens` route
  - Moved the participant token table from the JSON store onto SQLite
  - Added a "Generate token" dialog that shows each token only once
- Tested token generation end to end in Docker, including checking the database directly and confirming tokens persist across restarts
- Reviewed, tested locally and approved the SQLite foundation PR (#150)
- Wrote the LLL spike on server-generated token security (#206)
- Updated AI contribution declarations for his earlier PRs (#89, #128)
- Wrote the Iteration 4 release notes

#### @nicolas-zampieri
- Co-implemented participant code uploads across the Interaction Website and Game Server, alongside kcrri (#207)
- Added the upload interface, a secure Next.js proxy, authentication and participant identification
- Implemented file size, ZIP format and top-level `main.ts` validation with clear error messages
- Added tests for uploads, validation, authentication and server integration
- Addressed PR feedback on security, ZIP handling, code organization, formatting and Docker execution
- Documented his learning on secure file transfers and Next.js service integration in an LLL spike

#### @SacciadisG
- Implemented the SQLite foundation and Docker volume for the website (#150)
- Restyled the login and access-denied pages (#167), participant dashboard (#186) and admin dashboard (#188)
- Added navigation elements to the live viewer from the website (#197)
- Created and recorded the Release 1 presentation video, alongside JenLys
- Added AI declarations to the website's app, server and shared files (#215)

# Iteration 5

## Overall summary

In Iteration 5, the team focused on several areas of planning ahead & refactoring, namely refactoring the Game Viewer, implementing replay saving and playback on the server, and rolling out UI updates across the Interaction Website. Despite heavy schedules from end-of-semester exams and final project deadlines, the team delivered key improvements—including real game data integration in the viewer, replay tutorial screens, websocket message chunking, and new admin and participant dashboard components. Some live viewer features were intentionally deferred to Iteration 6 while cross-team requirements are finalized, keeping the codebase clean and ready for upcoming releases.

## Velocity and Contractor Estimate

Due to busy end-of-semester schedules and final exams, team availability was lower than in previous sprints, resulting in fewer hours logged overall. However, by prioritizing core refactoring, replay mechanics, and essential UI controls, the team maintained steady progress and merged well-tested updates across all sub-teams. Several complex live-viewing tasks were pushed to the next iteration to allow for proper cross-team alignment once exam schedules clear up.

**Contractor Estimate:**
- **Total Team Effort:** ~108 hours (12 team members × ~9 hours average covering codebase refactoring, replay features, UI updates, PR reviews, and release planning)
- **Standard Canadian Startup Agency Rate:** $70 CAD / hour (blended agency rate for Canadian tech startups, discounted to provide competitive edge)
- **Total Estimated Charge:** **$7,560 CAD**

## Retrospective

### What went well?

Planning and task distribution worked smoothly across the sub-teams this iteration. Leaving blocking tasks unassigned allowed team members to pick up work flexibly as their schedules opened up. Code reviews continued to be thorough and effective, catching subtle issues like slice offset bugs in message chunking, refining timeout behaviors, and ensuring CSS units scaled properly. Even with heavy end-of-semester exam schedules, the team stayed communicative, adapted priorities when features were unclear, and stepped into organizational roles to keep project milestones on track.

### What went wrong?

End-of-semester exams and final project deadlines severely limited team availability, slowing overall output and delaying documentation updates. Despite good overall communication, some ambiguity around cross-team requirements—specifically how live game connections, player disconnects, and replay delivery should work between the Server and Viewer—led us to defer parts of the live viewer features. Furthermore, skipping full Jest test runs on CSS-only pull requests and renaming active branches caused minor regressions and split PR review histories.

### What improvements did/will you make?

To prevent visual regressions and broken workflows, the team will run the full Jest test suite alongside builds for every website PR—including CSS-only changes—and perform visual checks on shared pages before merging overlapping style updates. We will also avoid renaming branches with open PRs. To clear up cross-team ambiguity, we will finalize technical decisions—such as player disconnect handling and server-to-viewer replay streaming—and document them in issues or meeting minutes before writing code. Finally, we will hold regular team syncs, improve local setup documentation, and align UI palette updates across sub-teams early on.

## Breakdown by individual

#### @Strange4
- Thoroughly reviewed PRs 
- Prepared meetings with CGD to focus next sprints and expectations
- Started creating and formalizing different types of tournament styles

#### @kcrri
- Refactored styles across the app for a more cohesive design, including global styles, admin, login, participant, access-denied, the top bar, and switch components
- Refactored button styles across components for consistency
- Restyled the file selector button in the code upload panel
- Made the loading spinner dimensions and border responsive
- Fixed the contrast of the disabled replay play icon
- Enhanced live viewer styles and background
- Reviewed team-website PRs

#### @JenLys
- Worked on refactoring the Replay viewer
- Implemented a Guided Tutorial screen for the user #232

#### @DallaliRim
- Removed the mock scene from the Live Viewer and Replay Viewer so they use real game data instead. Mock scene is still kept for e2e testing
- Refactored the viewer so it skips bad SSE messages instead of crashing
- Went over Strange4's server/viewer tests and added missing ones (SSE route, renderable handlers, SSE change source, scene source, Live Viewer and Replay Viewer)

#### @YehJordan
- Refactored map initialization method in the viewer component’s renderer.
- Thoroughly reviewed JenLys and benjaminsunliu’s PRs

#### @Dopyo
- Implemented replay saving for saving replay file to disk
- Implemented replay playback endpoint for retrieving replay file
- Thoroughly reviewed PRs

#### @Marian-Hristov
- Worked on & integrated #241 Stop a game when there's no players in it
- Implemented stopping a game when all the players have left the room
- Added the TimeProvider for time sensitive tests; adds timeout for players to make then disconnect from websocket

#### @benjaminsunliu
- Planned, created and assigned task issues for US 2.5 Watch a Live Game
- Planned, created and assigned task issues for US 2.8 Refactor Game Viewer
- Implemented Handle Start and End Recording States #175
- Implemented Refactor Renderable Layer Management#229
- Reviewed PR’s of the Game Viewer

#### @CanadianMaple-Syrup
- Made the websocket communication more compatible by having it split up messages into smaller chunks before sending them.
- Provided in-depth reviews for PRs, namely the stopping of empty games & the implementing of replay saving PRs.
- Planned alongside the server team on how to catch up on work and get ahead during the winter break, ensuring a smooth Release 2.

#### @lucaieraci
- Improved layout of admin dashboard, particularly by capping size of participant token table
- Implemented "upload test agents" UI component to admin dashboard

#### @nicolas-zampieri
- Refactored feature toggling for admins
- Implemented on/off admin feature toggling for controlling participant code submission 

#### @SacciadisG
- Thoroughly reviewed PRs
- Participated in mid-capstone team meeting to ensure proper planning going forward
- Planned iterations 5 & 6 moving forward for the website team
- Implemented reusable 'past games list' UI component to showcase past games for replay & integrated it onto participant dashboard

# Iteration 6

## Overall summary

In Iteration 6, the team focused on closing out the replay flow, building tooling for running competitions, and tightening up the server's architecture and local development setup. Even with finals, the team delivered some important elements: three tournament matchmakers, a host user manual, a reusable leaderboard component, a reusable Replay Viewer button, loading and error states in the Replay Viewer, connection status on the Live Viewer, cancellation tokens for websocket connections, and language factories on the server. Testing the game more widely also showed us three major missing features (participant docs on the website, better error feedback in the participant SDK, and a more complete event system), which now feed into planning over the winter break. Dates for the Release 2 and 3 playtests are booked, and the Release 2 lab session is set for January 29th from 2pm till 8pm in the same lab room as before.

## Velocity and Contractor Estimate

Due to busy end-of-semester schedules and final exams, team availability was down again just as in the last iteration, resulting in fewer hours logged overall. However, by prioritizing core refactoring, replay mechanics, etc, the team maintained steady progress and merged well-tested updates across all sub-teams. There were also no blocking tasks, and work was merged steadily across all sub-teams. Larger follow-ups, such as wiring the replay button into the past games list and putting the leaderboard on the dashboards, were split into their own tasks for the upcoming iteration since the break would give our team more "wiggle-room" as it is longer.

**Contractor Estimate:**
- **Total Team Effort:** ~102 hours (12 team members × ~8.5 hours average covering codebase refactoring, replay features, UI updates, PR reviews, and release planning)
- **Standard Canadian Startup Agency Rate:** $70 CAD / hour (blended agency rate for Canadian tech startups, discounted to provide competitive edge)
- **Total Estimated Charge:** **$7,140 CAD**

## Retrospective [AI helped me summarize this part, rest assured- more than half is human-written]

### What went well?

Planning around exams paid off. Tasks were assigned based on each member's availability, sub-teams set in-sprint deadlines for PRs and reviews, and everyone finished their assigned work without blocking anyone else. Members kept sharing when they could work, which made scheduling reviews easier. Code reviews stayed specific and useful. For example, a review of the leaderboard component caught an O(n²) ranking loop, which was rewritten into a single pass before merging. Small, focused PRs like the Replay Viewer button were reviewed and merged within about an hour. Playtesting the game also turned out to be valuable: it showed us three major missing features to prioritize next. Finally, we coordinated with our stakeholder and Concordia's IITS so the Release 2 and 3 playtests are already scheduled.

### What went wrong?

End-of-semester exams and final project deadlines severely limited team availability, slowing overall output and delaying documentation updates. For some teams, PRs stayed open longer than they should have. Pushing fixes to a PR also dismissed existing approvals, which forced extra review rounds. The 2.9 replay chain (#263 → #264 → #265 → #281) depended on earlier tasks landing first, which made it hard to finish the last pieces early, and the past games list Replay button is still disabled. Local setup issues also got in the way of feature work: a missing replay directory with the wrong permissions kept the game server from starting, and the example environment file left a port placeholder in the game server URL. Finally, the server testing manual reached the Viewer team after most of their tasks were done, and the leaderboard still uses placeholder data because game results aren't tracked yet.


### What improvements did/will you make?

Provided that the team will soon enter Winter break and will have more time on its hands we plan to advance on our tasks, reviewing PRs within 24hours of them being made. For future iterations, we'll scale sprint scope to the time we actually have during known busy periods, and check parent-story dependencies before starting dependent tickets. We also hope to add a Docker smoke test to CI and a configuration test that checks the example environment file resolves to the correct game server URL. Moreover, as an improvement for better clarity, we plan on creating roadmaps for the server and viewer teams covering the longer winter-break iteration, starting with the remaining bug fixes and QOL items in #164. We'll also clearly define the Viewer team's upcoming responsibilities as members move to other sub-teams. Lastly, we'll open follow-up issues so nothing is forgotten (wiring ReplayViewerButton into PastGamesList, showing the leaderboard on the dashboards with an admin Show/Hide toggle, and using real scores once game results are tracked), and get more of the team playtesting the game now that everyone knows how to play.
## Breakdown by individual

#### @Strange4
- #133 created 3 different kinds of matchmakers for the tournaments
- #270 added a comprehensive user manual for the hosts of a competition
- Added url fetching for websocket connections in the SDK for participants
- Combined settings from all different aspects of the engine to make it easier to run
- General bug fixes

#### @kcrri
- Added participant token checks so the server confirms the session token is registered and active
- Added a body size limit that stops reading oversized uploads early
- Added tests in submission.test.ts (71 lines)

#### @JenLys
- Reviewed Viewer team PRs
- Worked on and implemented the Display of Loading, not-found, and other error state messages for the user interacting with the Replay Viewer to view playbacks #265
- Coordinated with the stakeholder to book dates on the calendar for testing dates (play tests) for Release 2 and 3
- Coordinated the reservation of a lab room with Concordia's IITS for Release 2 testing (January 29th)

#### @DallaliRim
-Reviewed Viewer team PRs
-Worked on and implemented Fetch the recording and pass it to the Replay Viewer #264

#### @YehJordan
-Reviewed Viewer team PRs
-Worked on and implemented Replay API route #263

#### @Dopyo
- Prevents host bots from creating test rooms when a human disconnects
- PR reviews

#### @Marian-Hristov
- Worked on & integrated #276 Add Factories for diff build context strats
- Added LanguageFactory for aggregation of language features (build context strategy, SDK generation)

#### @benjaminsunliu
- Worked on portraying the status of the connection between the live view renderer and the server's SSEs on the live viewer component
- Reviewed PRs made by the viewer team

#### @CanadianMaple-Syrup
- Reviewed PRs
- Added cancellation tokens to connections for proper connection management
- Added meaningful design decisions for which patterns to use in our server

#### @lucaieraci
- Create the follow-up tasks for #49: put the leaderboard on the participant and admin dashboards, add the admin Show/Hide toggle, and replace the placeholder data with real scores once the game results are tracked.
- Make sure the local admin override from #274 is never turned on outside localhost, and remove it once #219 is merged.
- Address review comments before asking for approvals, or warn reviewers that pushing a fix will dismiss their approval.

#### @nicolas-zampieri
- Fixed the admin dashboard feature toggle bug that caused `403 Forbidden` errors in the local Docker environment. ([#273](https://github.com/Strange4/RenaEngine/issues/273))
- Implemented local admin authorization while preserving backend authentication using `ADMIN_TOKEN`.
- Updated Docker Compose to restrict both services to localhost for local development.
- Resolved a game-server Docker startup issue by creating the replay directory with the correct permissions.
- Added unit tests coverage for all implementation
- Reviewed and merged the reusable leaderboard component ([#280](https://github.com/Strange4/RenaEngine/pull/280))
- Reviewed the website changes for the host onboarding PR ([#278](https://github.com/Strange4/RenaEngine/pull/278))

#### @SacciadisG
- Met with website team & coordinated issues and work items until release 2
- Thoroughly reviewed PRs
- Co-authored alongside Marc