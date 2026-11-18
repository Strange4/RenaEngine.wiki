For each library, framework, database, tool, etc


Below is a non-exhaustive list of Engineering Tools used:
* Version Control: GitHub with branch protection rules and mandatory code reviews
* Project management: GitHub projects
* CI Pipeline: GitHub Actions for running automated builds, tests and formatting
* Quality: Codecov for enforcing 80% patch coverage. SonarQube for static analysis
* IDEs: Visual Studio 2026 for engine code, VS Code for game viewer and website code

List of frameworks and libraries used-- along with a justification as to why we chose them
* NET 10 / ASP.NET Core: Chosen for speed but also because we expect most game developers to want to write their game in C# rather than other languages.
* Protocol Buffers (Protobuf): Chosen for high speed serialization for bot communication
* Raw C# Websockets: We opted to not use SignalR to be compatible with more client side languages
* Docker.Net: Since we’re using docker to containerize our application, it was a no-brainer for our client containers to be the same 
* Next.js / React: chosen because they provide a component-based UI, file-based routing, and server route handlers in one framework, which suits the login and session pages and API routes this project needs.
* PixiJS: It is a fast and lightweight 2D rendering library, chosen because we want to display player’s games on the web and it supports WebGL.