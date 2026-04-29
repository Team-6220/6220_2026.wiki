We use dependabot for any non-wpilib specific stuff.

For vendordeps there's a workflow that checks for dependency once per week at wednesday 7pm. 

The action uses Sam's classic PAT (personal access) token stored in the repo's secret (a repo variable), making it appear like Sam made the PR (in order to trigger the build-and-test actions and the lint (needed to be able to get merged). Search up how to generate a PAT online and just go to settings for this repo --> Secrets and variables --> Actions --> add or update the repository secret