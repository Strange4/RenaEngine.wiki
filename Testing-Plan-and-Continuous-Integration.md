Discuss how you will test your system. Discuss continuous integration strategy.

Discuss how code/pull-requests will be reviewed and approved

You will use GitHub Actions.


Our Team is using GitHub Actions.
Each sub-team of Rena Engine, be it the Website team, Server Team or Viewer Team, creates PRs for each component worked on. Before approving, each PR is meticulously studied. Below are the ways each team verifies their PRs and conducts tests + CI/CD:

Team Website:

Team Server:

Team Viewer:
Since PixiJS is widely used for our component and it is something new, we thoroughly verify the logic implemented to make sure that nothing breaks once the PR gets merged. Each member adds comments to explain their process and provides extra documentation + links to PixiJS notions and more such that the rest of the team can follow and get up to date with the notions used. Moreover, each implementation requires Jest tests with a coverage >81%. We also utilize SonarQube, which detects code replications and blocks merges if the code doesn't satisfy minimal criteria and %coverage.


For each Release, with the help of our Stakeholder, we will host small-scale testing sessions with 5-10 testers. Testers will be mandated to document their findings and complete a Feedback Form to help us improve our product. Each release test will be different and test different functionalities and criteria. What needs to be tested will be laid out in the Form.
