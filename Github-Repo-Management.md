# What this page is about
Everything github repo related for the admins. Supposely you only need to set this up once every year or when you make a new repo.
# Branches rulesets

`main` and `dev` should be protected, for ruleset visit settings in repo --> rulesets --> rulesets then from top right click "new ruleset" --> import a ruleset. You can export it from this reop's `DevProtection` and `MainProtection`

Purpose: mainly so all stuff that goes into dev and main goes thorugh a PR so we can keep track of stuff and make sure things are tested before they go in Dev and Main.

In VS code, copy the entirety of `.github` folder over and change:
1. `CODEOWNERS` to present years' reviewers (might want to make a new team on github for that and add corresponding people)
Note: codeowners gets notified for all the PRs I think
2. Ask claude to bump the java versions of the yml files (yml files are the automated stuff that you can hook up on github for it to run I think and they run everytime you build for google-java style formatting).
3. Ask claude to update all other stuff that I might've not covered here inside `.github`.
4. Set up [dependency bumping](https://github.com/Team-6220/6220_2026/wiki/Dependency-bumping)

Note: you might have to look and change build.gradle here and there for the `.github` stff so that whenever we build it runs spotless, the google-java formatter.

Merge into main for comp-ready. Comp-ready means all systems are good, on the same page, and ready to go.
Quick note: Start with full manual operation of all subsystems and a very dumb auto so you have an ultimate backup. Then automate one subsystem at a time (or multiple if you have more than 1 person capable), merge them into dev, then do a final testing, then merge into main.

