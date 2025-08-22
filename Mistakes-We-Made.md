1. Merge without Squash

During development, one pull request was merged into main using the regular merge option instead of “Squash and Merge.” This resulted in multiple individual commits being added to the main branch rather than a single squashed commit.

Cause:
We forgot to select the squash option when merging the pull request.

Impact:
The commit history for that PR is more detailed/noisy than intended.
No functional issues were introduced — only the history format was affected.

Lesson Learned:
Always double-check the merge option before completing a pull request.
In the future, we will use “Squash and Merge” consistently to keep the main branch history clean.

2. Initial Commits

3. Issues