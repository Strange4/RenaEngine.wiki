<!-- TODO: -->
<!-- i feel like we should expand on the compilation infra, we need to talk about what we're doing to mitigate bad compilations. We can mention how we will have restricted actions through the SDKs and how that helps us make our code free from compile errors. -->

<<<<<<< HEAD
<!-- We could also introduce cooldown compilation to make sure that the team's code gets compiled and runs on the test runs. What we could do is that the test batches have a time until when you can submit the code, then all of the code gets compiled (if we can find a way to batch compile multiple solutions that we know are gonna run against each other -->

=======
>>>>>>> 519fb4f2e21eac33bef34c24ad00585cf28051f6
The game server is the brains of the game operation. It manages running the simulations for the players. In order to save on compute, most of the simulation will be headless, that is they will run without a graphical aspect to them. We will have two types of runs: test runs against a bot made by the organizers and shared amongst all participants in order to help their development as well as scored runs that will be against either the environment of the game (PvE) or against other players' solutions (PvP).

# Requirements

- Being able to run multiple simulations at once
- Load balancing and queuing players' simulations
- Compile code and test player code in a safe and controlled environment
- Running headless simulations of test games: (Player VS test Bot), PVP (Player VS Player) and PVE (Player VS Environment) games, depending on the nature of the game.
- Matchmaking system for any amount of players
- Storing and replaying game sessions from events gathered between each client and server interaction.

# Player's Code

Players will have 3 SDKs (Software Development Kits) available to them to code in different languages: Python, C#, and Typescript. These SDKs will enable the participant to construct their best solution for the game offered by the hosts. The users will have access to a test solution with which they can go up against locally and manage the game session as they wish.

The role of the game server is to offer access to the "production" environment where their solutions will run. Since there's a discrepency of hardware between the participants and the hosts, there needs to be an option to run tests on the final hardware. Thus, the players will be able to run simulations of their solutions against their locally available test case as well as some extra ones only available on the server, which have their implementation publicized. The interactions between their solution and the test cases will be saved, enable participants to replay the simulations at will locally, to save server compute.

<<<<<<< HEAD
=======
## Compilation

The code each player submits will be compiled and monitered inside compilation containers with cooldown compilation to make sure that the team's code gets compiled and runs on the test runs. The players will only send their files and the server will take care of compilation their solution and bundling them together.

As explain in more details in [User Managment](#user-management), there will be test batches for which player will be able to queue. They will have up until a set amount before the test, for example 5 minutes, to submit their code so it can get compiled on time and we batch code that is going to run against each other in the same container.

>>>>>>> 519fb4f2e21eac33bef34c24ad00585cf28051f6
# Simulations

The goal is to have the simulations run separatly from the graphics. This enables to us to simply store the server and client interactions as a sequence of linear events or actions from either side. This makes the game "run" headless as we can simply refer to these saved events in order to reconstruct the session and offload the rendering to the user.

Running simulations will mean running uncompiled code that might break. In order to mitigate the risks, there will be a docker container pool architecture where pools for each support programming language are readily available. Containers are ideal in this situation as they are cheap to spin up, they offer constant communications and file transfers, and they offer a sandbox environment. The execution of each simulation will be limited to a predetermined game time set by the host.

<<<<<<< HEAD
=======
The pool management would be done with Kubernetes Pods where we can bundle containers for: 1-2 player's code depending on the nature of the game, logging/event storage, game session management for the games happening. This architecture would help us to bundle all the functionnality and infrastructure for running the game matches.

>>>>>>> 519fb4f2e21eac33bef34c24ad00585cf28051f6
# User Management

A load balance and a queue system will be needed in order for participants to be able to test their code on the host's infrastructure. Although most of the testing should be done on the participant's own hardware, it is good to offer the opportunity to run their solution on the host's hardware in order to fix any gaps in implementations.

Our solution is to have queued test batches in order to keep the servers under a specific load. Once the competition starts, we will give the participants the ability to sign up for upcoming test batch during their coding time using a priority queue.

## Matchmaking

Since one of the requirements is to be able to handle a great amount of player, we want to reduce minimize the amount of simulation to run once it is time to score players. Therefore, with huge amounts of players, we will run and ELO rating system similar to how chess rating works. The point is to have everyone go through a maximum amount of games against other players in order to get a ELO rating.

### Finals

Once an ELO rating is achieved, the players are ranked according to their rating from best to worst. Then, a group of 2^X top players are chose to compete in tournament elimination style games with an odd amount of rounds in order to produce a winner from each matchup. Thus, players progress through the brackets, and a winner is is declared in log(X) matches. The hosts will also be able to make the entire tournament or only certain brackets viewable by all the players at once. Following the design of [Simlations](#simulations), we will have the rounds simulated and then replayed live so that other players can view them.
