## Merge without Squash

During development, one pull request was merged into main using the regular merge option instead of “Squash and Merge.” This resulted in multiple individual commits being added to the main branch rather than a single squashed commit.

This was due to forgetting to press "Squash and merge".
This led to commit history for that PR being more detailed/noisy than intended.
No functional issues were caused — only the history format was affected.

Lesson Learned:
Always double-check the merge option before completing a pull request.
In the future, we will use “Squash and Merge” consistently to keep the main branch history clean.

## Bad Headers for Initial Pull Requests

Some of our initial commits do not include the tag ([FEATURE], [FIX] or [DOC].

Commit f8159bd
Reorganised component locations. Header placed at the top and scoreboard placed on the left hand side of the in game page (#24)
Commit 12897ce
Filled out contributing guidelines.

This was caused due to just forgetting to add the tag in the header as we were not used to committing in this format.
No functional issues were caused due to this but the history does not look clean as the two commits above do not follow the format of the rest of the headers.

## Issues for Initial documentation

We did not create issues to track the creation of initial documentation.
We did not realize the importance of creating issues which now we know - keeping records, shows clear accountability, and progress tracking.

As we started to develop the actual project, we created issues which made it easier and clearer for us to go through the project.


## Did not use Custom Issue Templates

We did not realize that we were supposed to use custom issue templates when creating issues.
After realizing we added custom issue templates and added issues for the second part of this project.

## A2 Mistakes

Following A1 feedback, we often used the regular merge option rather than the required "Squash and Merge" option. Following this feedback, during A2, we made an effort to ensure our pull requests were "squashed and merged," however, a couple of our pull requests were mistakenly merged using the regular merge option method. We learned to always double-check before merging a pull request to keep our main branch history clean.