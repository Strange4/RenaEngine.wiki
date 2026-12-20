Use this as your guide on how to run and manage your own competition.

Make sure you take a look at [[Installation-Requirements]] to verify that you can run the game engine. Afterwards, you can [create your own game]([[Game-Dev-User-Manual]]) or modify the game given in this example.

# Running an example game
[This repo](https://github.com/Strange4/RenaEngine/) comes with an example [Battleship Game](https://en.wikipedia.org/wiki/Battleship_(game)) to give a feel on how to run a game (and how to develop it).

In this guide you will run the Battleship game but the guide should work for any game.

### Settings
Create a file called `.env` at the root of the repository. This file will be your main settings file for running the competition.

[Take a look at the `.env.example` file](https://github.com/Strange4/RenaEngine/blob/main/.env.example) in the root of the repository. It contains example settings that you can configure. The values shown are defaults that you can override in the `.env` file.

> Hint: You can copy and paste the `.env.example` into `.env` for a quick start.
### Docker setup
In your `.env` file, you *must* set the variable `DOCKER_GID` to the Docker group ID on your machine.

**On Windows (WSL)**
1. The `DOCKER_GID` is 0

**On Linux**
1. Open a terminal
2. Type  `stat -Lc '%g' /var/run/docker.sock`
3. The number is your `DOCKER_GID`. Replace that number in your `.env` file.

### Picking which game to play

[Take a look at the `.env.example` file](https://github.com/Strange4/RenaEngine/blob/main/.env.example) in the root of the repository. It contains example settings that you can configure. The values shown are defaults that you can override in the `.env` file.

> Please note that modifying `.env.example` **does nothing** because you must create a `.env` file to apply the settings.

In the `.env` file, you can modify the variable `GAME_PATH` to the relative path of your game. By default this is the battleship game but you may want to run another one.

### Running Using Docker

At the root of the repository, run `docker compose up --build`. This should build everything
Navigate on your browser to `http://localhost:3000` and you should see the competition running!
### Running Locally
Most competitions should  be run with [Docker](#using-docker). But you may want to run the competition locally to have a bit more control and see how this engine works.

Please ensure that you have all the installation requirements for making a game ([[Installation-Requirements#For Making a Game]]).

1. Set the `RenaOptions__TSProtoPath` variable in your `.env` depending on your OS (take a look at [`.env.example`](https://github.com/Strange4/RenaEngine/blob/main/.env.example)).
2. Open a terminal and navigate to `/game-server/Rena/generated/typescript/sdk-tools`, then run `npm install`.
3. Navigate to `/game-server/BattleshipServer` (or whichever game you want to play) and
	1. run `dotnet run --generate` to generate the participants SDK (skip if you don't need them)
	2. run `dotnet run` to run the game server.
4. In a new terminal, navigate to `/website` and
	1. run `npm install`
	2. run `npm run dev`

You now have the competition running on `http://localhost:3000`

# Creating users
To have anyone play (including yourself) you need to create a user for that player.

To create a user:
1. Log in as an administrator
2. On the dashboard, click "GENERATE TOKEN"
3. Copy the token and give it to a participant.
# Playing your own game
If you'd like to play your own game, you can play-test against the house bot by writing your own bot.
1. Navigate to `http://localhost:3000` and login as admin (or any other created user)
2. Download the SDK of your choice.
3. Start programming.
4. Look at the `README.md` included with the downloaded SDK to learn how to run your bot
5. Navigate to the live viewer to see how you fare against the house bot!

# Allowing participants to participate

To allow participants to participate in your competition you need:
1. Create users for each participating team (that all submit the same bot)
2. Give them the URL of the server you just started
### URL Setup

Participants need to know where the server is hosted in order to connect to it.

To find your IP address (or server location):

**On a local network**
- Windows: See [How to find my local PC ip address](https://learn.microsoft.com/en-us/answers/questions/3170099/finding-my-ip-address)
- Linux: Open a terminal and run `hostname -I`

After you've found your ip address, (or url if the computer is behind a DNS), announce this URL to the participants so they can navigate to the website.
