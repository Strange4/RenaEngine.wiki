# Installation Requirements

## Docker (everyone)
Please take a look at [How to install docker](https://docs.docker.com/engine/)

## For local development
### CSharp 10.0
Please take a look at [How to install dotnet](https://dotnet.microsoft.com/en-us/download/dotnet)
### node + npm
Please take a look at [How to install node and npm](https://nodejs.org/en/download)
### Protobuf compiler
Please take a look at [How to install the protobuf compiler](https://protobuf.dev/installation/)
### This repository
Please clone [this repo](https://github.com/Strange4/RenaEngine/)!

# Running an example game
### Using Docker
At the root of the repository, run `docker compose up --build`. This should build everything
Navigate on your browser to `http://localhost:3000` and you should see the competition running!

If you want to test out the participants point of view. Take a look at the [[Participant-User-Manual]] to see how to participate in your own competition.

### Running Locally
Make sure you have everything installed above.

1. Navigate in your terminal to `/game-server/Rena/generated/Rena/generated/typescript/sdk-tools` and run `npm install`
2. Navigate to `/game-server/BattleshipServer` and 
	1. run `dotnet run --generate` to generate the participants SDK (skip if you don't need them)
	2. run `dotnet run` to run the game server.
3. In a new terminal, navigate to `/website` and
	1. run `npm install`
	2. run `npm run dev`

You now have the competition running on `http://localhost:3000`
### Modifying the running settings
You can take a look at `.env.example` to see a list of settings that are modifiable to be able to run the game.

Create a new file called `.env` and paste the modifications that you want to do there.

# Setting up players and settings

Once you have a game running as a host, you need to ensure that some settings are set so that participants can play.
1. Login as an admin using username `ADMIN` and the password to whatever you set in `.env` `change-me` by default
2. Enable starter SDK downloads
3. Create participant tokens and give them to teams so that they can start playing