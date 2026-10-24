The interaction website (or just website) is the one thing that allows users to cleanly interact with the Game Server. It must be able
# Requirements
- Use Typescript + React
- Use a webserver that allows us to write custom server side logic (NextJs, Express, Fastify, or other)
- Must be able to run inside docker

# Features
- Authenticate/authorize users in the home page using their token
- Allow users to stay logged in/logout
- Listen to server side events for games that are currently being played (you authenticate yourself via your cookie)

# Admin Page
The admin page is the page that is responsible for managing the game server as an administrator.

This page needs to:
- Create/Delete new participant tokens (post request to game server)
- Pause submissions of code
- Toggle leaderboard on/off
- Allow uploads of admin test agent as .zip files
- View the leaderboard and all of the latest saved games.
- Start the games  between participant agents 

# Participant Page
The participant page allows each participant to upload their code, queue in for testing their latest uploaded code against the admin test agent, and view a game that they are currently debugging on their computer.

# Communication Diagrams

```mermaid
sequenceDiagram

Website ->>+Server: POST /isAdmin (using bearer token)

Server-->>-Website: OK/NOT OK

```


## Role-Based Route Protection

Requests to `/admin` and `/participant` (and any page nested under them) pass through the Next.js proxy (`website/src/proxy.ts`) before the page renders. The proxy reads the `session_token` cookie and redirects based on the role in the token. Each page then checks the session again with `getSession()` as a second layer. Pages outside these two routes (e.g. `/test-feature`) are not covered by the proxy and must check the session themselves.

```mermaid
flowchart TD
    A["Request to /admin/* or /participant/*"] --> B["proxy.ts reads session_token cookie"]
    B --> C{"Cookie present and<br/>token format valid?"}
    C -- No --> L["Redirect to /login"]
    C -- Yes --> D{"Which route?"}
    D -- "/admin/*" --> E{"Role is admin?"}
    E -- No --> X["Redirect to /access-denied"]
    E -- Yes --> P["NextResponse.next()"]
    D -- "/participant/*" --> F{"Role is admin?"}
    F -- Yes --> H["Redirect to /admin"]
    F -- No --> P
    P --> G["Page calls getSession() and<br/>repeats the role check"]
    G --> R["Page renders"]
```

> Note: the token is currently only checked for its format (`ADMIN-{password}` or `PARTICIPANT-{number}-{password}`). Verifying the password against the game server is still a TODO in the login route.
