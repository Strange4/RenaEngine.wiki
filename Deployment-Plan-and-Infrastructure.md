# Deployment Plan
As it stands, RenaEngine will never be deployed by itself as it is a game engine and infrastructure behind a competition rather than a whole application. To successfully deploy, it requires a game to be made that conforms to what our engine expects (2D, grid based, turn based, etc.). This game is fully up to a user's discretion and can be made to be whatever they desire; however, to get a better understanding of how our project works, we currently provide a BattleShipServer which has implemented the simple game of BattleShip.

Our deployment plan is as follows:
- Release to the stakeholder each stakeholder signoff meeting
- November 13th (testing with selected users): Small live test session with members of CGD
- By Release 2 (beta): Larger test with more participants (possibly with a prototype of our final game)
- By Release 3 (Full release): CGD hosted competition with our final polished game

Each deployment will be run on computers at the university's campus allowing participants to connect via the internet. This means there will be no traditionaly CD pipeline as there is no continuous ongoing competition/event.

## Deployment Record
### November 13th - First Live Playtest
On November 13th we held our first successful playtest with a total of 6 participants (out of which only 4 gave written feedback) which was recorded [here](https://docs.google.com/spreadsheets/d/12byBVQWSTGQyc2BdMx516qXYOq0Mm17xzLQ--vXL-t8/edit?gid=1921495248#gid=1921495248)
It was held in lab H.962 on campus computers where some participants connected via their laptops using a commit slightly behind our current release

## Deployment Diagram
```mermaid
flowchart LR
    subgraph client["«device»<br/>Admin / participant computer"]
        subgraph browser["«executionEnvironment»<br/>Web browser"]
            ui["«artifact»<br/>website pages<br/>(React + PixiJS)"]
        end
        subgraph node["«executionEnvironment»<br/>Node.js"]
            pbot["«artifact»<br/>participant bot<br/>(SDK main.ts + runner.ts)"]
        end
    end

    subgraph host["«device»<br/>Campus computer (Docker host)"]
        subgraph webC["«executionEnvironment»<br/>website container"]
            webArt["«artifact»<br/>Next.js server"]
        end
        subgraph vol["«storage»<br/>website-data volume"]
            db[("«artifact»<br/>rena.db<br/>(SQLite)")]
        end
        subgraph gsC["«executionEnvironment»<br/>game-server container"]
            gsArt["«artifact»<br/>BattleshipServer<br/>(Rena engine)"]
            gsFiles["«artifact»<br/>generated SDKs (./sdks)<br/>uploaded bots (./uploads)"]
        end
        dockerd["«executionEnvironment»<br/>Docker daemon"]
        subgraph hbC["«executionEnvironment»<br/>house-bot container [0..*]"]
            hbArt["«artifact»<br/>typescript_bot.zip"]
        end
    end

    browser ---|"«protocol» HTTP, SSE<br/>:3000"| webC
    webC -. "«use» /app/data (DB_PATH)" .-> vol
    webC ---|"«protocol» HTTP (settings, SDK downloads, code uploads), SSE<br/>game-server-network :5000"| gsC
    node ---|"«protocol» WebSocket, protobuf<br/>:5000"| gsC
    gsC ---|"«protocol» Docker Engine API<br/>/var/run/docker.sock"| dockerd
    dockerd -. "«create»" .-> hbC
    hbC ---|"«protocol» WebSocket, protobuf<br/>host.docker.internal:5000"| gsC
```


## Template to follow
You should also have a deployment diagram and release strategy. You should also have a deployment plan and record. 
Release to stakeholder (at each signoff)
Release to family and friends (get them to try it out)
Alpha release (release to stakeholder’s trusted clients)
Beta release (wider but still limited to a set of early users)
Full release (only exceptional teams will have a general release, but everyone should have a plan for the stakeholder to go forward with)
