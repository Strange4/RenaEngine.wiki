# Testing Strategy

The game server uses NUnit unit and integration tests. The website uses Jest for unit tests and has Playwright end-to-end tests. Run the tests relevant to your changes before opening a pull request.

From the repository root, run the server tests with .NET 10:

```bash
cd game-server
dotnet restore
dotnet build --configuration Release
dotnet test --configuration Release --filter "TestCategory!=SDKGeneration"
```

The CI test workflow excludes the `SDKGeneration` category. To check C# formatting, run:

```bash
cd game-server
dotnet tool restore
dotnet csharpier check .
```

Run website tests and build with Node.js 24:

```bash
cd website
npm ci --ignore-scripts
npm rebuild better-sqlite3
npm test -- --ci --coverage
npm run build
```

Playwright tests are available with `npm run test:e2e`; they are not currently run by the website CI workflow.

# Continuous Integration

GitHub Actions runs checks on pull requests and pushes to `main`. Website and server workflows are path-filtered to their respective directories and workflow files. The server workflow restores and builds the solution, runs tests (excluding `SDKGeneration`), and uploads coverage to Codecov. The website workflow installs dependencies, runs Jest with coverage, builds the site, and uploads coverage to Codecov. Separate workflows run CSharpier formatting checks and SonarQube analysis.

The pull-request template requests at least 80% test coverage, passing tests, and manual testing where applicable. Codecov receives coverage reports; the workflow files do not themselves show an enforced coverage threshold.

# Pull Requests and Reviews

Pull requests should include or update relevant tests and pass CI. Reviewers check test coverage and code quality before approving.

# Release and Usability Testing

For each release, work with the stakeholder to run a small playtest with 5–10 testers. Define the features and tasks to evaluate, collect feedback using a form, and record observed issues and follow-up work. Each release should test relevant new functionality and criteria. The current CI workflows do not define dedicated performance or security test suites.
