1. Merge without Squash

During development, one pull request was merged into main using the regular merge option instead of “Squash and Merge.” This resulted in multiple individual commits being added to the main branch rather than a single squashed commit.

This was due to forgetting to press "Squash and merge".
This led to commit history for that PR being more detailed/noisy than intended.
No functional issues were caused — only the history format was affected.

Lesson Learned:
Always double-check the merge option before completing a pull request.
In the future, we will use “Squash and Merge” consistently to keep the main branch history clean.

2. Initial Commits

Some of our initial commits do not include the tag ([FEATURE], [FIX] or [DOC].

Commit f8159bd
Reorganised component locations. Header placed at the top and scoreboard placed on the left hand side of the in game page (#24)
Commit 12897ce
Filled out contributing guidelines.

This was caused due to just forgetting to add the tag in the header as we were not used to committing in this format.
No functional issues were caused due to this but the history does not look clean as the two commits above do not follow the format of the rest of the headers.