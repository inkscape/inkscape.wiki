Right now Launchpad/bazaar is the official place for the Inkscape source code, issues, and contributions. The code in the repository in the `bzr-original` branch is synced periodically to code in bazaar. This plan shows how to switch over to using GitHub for all development, it is still under discussion.

Work plan for MINIMAL VIABLE PRODUCT to start committing code to GitHub:

 - [x] Finish syncing history into `bzr-original`
 - [x] Update `master` with notes about what is going on and remove source code from `master`
 - [x] Synchronize tags (help needed)
 - [x] Add the latest release (and maybe others) binaries
 - [ ] Improve `.gitignore` and consider rewriting `bzr-original` history with it (replay each commit)

Plan to cutover and start developing using github:

 - [ ] Add a GitHub-friendly README.md to the `bzr-original` branch here
 - [ ] Take the latest git commit here and commit to bzr (the only difference will be `README.md', `.gitignore` and maybe `.gitattributes`) this is for historical/accountability purposes
 - [ ] Make Launchpad/bzr readonly
 - [ ] Delete the `master` branch here and rename `bzr-original` to `master`

Now commits are being made to GitHub. If you fix a bug from Launchpad, add like "FIXES 9999" to the commit text and manually mark that bug as fixed in Launchpad. This is a stable and doable development process. We can now accept pull requests from the community.

Some time in the far away future we may consider retiring Launchpad bugs in favor of GitHub issues. Follow is the work plan for this effort:

 - [ ] Migrate all LaunchPad bugs to GitHub
 - [ ] For each migrated bug, search commit history, mark as closed with a commit reference if "fixes ###" is found