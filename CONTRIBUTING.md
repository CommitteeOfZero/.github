# Contributing

In this document we lay out some guidelines to follow when opening issues or PRs to any of our open-source projects.


## Pull Requests

- If you intend to use AI when working on a PR, please be sure to read our [AI policy](./AI_POLICY.md) first.


### Submitting PRs

- When adding a new feature, be sure to create an issue or contact us beforehand to tell us what you intend to add. We may have comments on how we would like the feature to be implemented, or tell you beforehand that the feature would not be accepted as a PR in the first place.
- For particularly large PRs, please also contact us before you start making sweeping changes.
- Do not submit multiple unrelated changes under one PR; split them into separate PRs.
- Only submit a PR once it's ready for review; not when it's still work-in-progress.
- Test all your changes, not just for your intended features/fixes, but also for any regressions that your code may have introduced. If some target or aspect is not tested, please mention so in the PR description so that we may do it for you.
- In the PR description, briefly describe what your PR changes and why.
- Attach any relevant issues to your PR.


### Writing PRs

- Try to keep your Git history clean.
    - Avoid merge commits and prefer rebasing your branch.
    - Make sure each commit compiles.
    - Try to make it so each commit is an atomic change (within reason).
    - Write descriptive commit names.
- When addressing feedback, do not amend commits and force-push, but instead create additional fixup-commits. This helps the reviewers keep track of changes. We may ask you to rebase and squash these commits once the PR is accepted.
- Adhere to the code style of whatever repository you are working on.
