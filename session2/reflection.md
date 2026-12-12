# Session 2 Reflection

Name: Mishell
Student ID: 97519

## Q1. How do Issues and pull requests together support change control?

The Issue records why a change is needed and what counts as done, while the pull request holds the actual change and the discussion about it. In my repository, Issue #1 set out the acceptance criteria for the traceability template, and pull request #2 carried the commit, my review comment and the merge. Because the commit message said "refs #1" and the pull request said "Closes #1", GitHub linked all three together and closed the Issue automatically when the pull request was merged. This means anyone can later trace the change from its reason, through the review, to the exact merge commit.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

The conflict happened because branch-a and branch-b were both created from the same base commit and both changed the same line in session2/conflict-demo.md, one to "staging" and the other to "production". After branch-a was merged into main, Git could not decide which version of that line was correct when merging branch-b, so it stopped and asked me to choose. A team can reduce such conflicts by keeping branches short-lived, merging small changes often, and running git pull before starting new work. Agreeing early on who owns which file or setting also helps, so that two people do not edit the same lines at the same time.

## Q3. What would be lost if people merged straight into main without a pull request?

Without a pull request there would be no review, so mistakes could go straight into main, which is the version everyone else depends on. The link between a change and its reason would also be lost, because nothing would connect the commit to an Issue or close the Issue when the work is done. There would be no record of who checked the change, what comments were made, or why it was accepted. In software maintenance, this makes it much harder to understand old changes or to find out where a problem came from.
