# Pull Request Checklist
Following a procedure will make pull requests straightforward for both the contributor and the reviewer.

## For Contributors
- [ ] Create a distinct branch for your pull request using the following naming convention: `<username>-<feature-name>`
- [ ] Describe the feature(s) you are adding.
- [ ] For each file you have added or made changes in, describe and list the changes you have added or made.
- [ ] List the tests you have added and how to run them.
- [ ] Report the expected test results. Whether the tests should pass or fail.
- [ ] Please perform a cursory check to make sure no unintentional changes are being requested.

## For Reviewers
- [ ] Review comments and source code to gain understanding of requested changes.
- [ ] Does the code meet the requirements of the feature being added?
- [ ] Checkout the associated branch on your local machine. First ensure your repo is up to date:
```bash
git checkout main
git pull
git checkout <branch-name>
```
- [ ] Manually test the proposed features.
- [ ] Report any failing tests and request changes.
- [ ] Run metric tools locally and check any GitHub workflows to ensure quality standards are met.
- [ ] Review code and notify the contributor if you see:
    * Unused code (including libraries, imports)
    * Leftover comments
    * Code that does not adhere to our style conventions
- [ ] If no revisions are required, leave a comment signifying a passed review and approve the pull request. 
- [ ] **Do not merge the pull request yourself.** Send a notification to the contributor and let them merge the pull request themselves.