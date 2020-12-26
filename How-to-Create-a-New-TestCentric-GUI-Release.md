This page describes how we create a release, starting at the
point where all issues to be included in the release,
have been closed and the code merged to `main`. The current
code in `main` serves as the basis for the release.

## Milestone

In order to begin the release process, there should already be
be a milestone named for the release. For example, if we are 
releasing version 1.5.0, the milestone must be named `1.5.0`
Note that the name is required to be the same as the release
version, with three components. Our scripts depend on this.

All closed and merged issues to be included in the release must
be part of the milestone. Any remaining open issues should be
transferred to the next milestone before beginning this process
since the milestone will eventually be closed by the script.

The milestone description will appear in the release that is
created on GitHub. You should edit it to say whatever you want
the release notes to say about the release in general. Start it
with a blank line to separate it from text that precedes it.

**Note:** This process does not yet support pre-releases, like
`1.5.0-beta2`. Such releases would have to be done manually.
This is not a serious problem since we do not normally do alpha
or beta releases for this project.

## Release Branch Creation

We use a release branch to isolate the process of creating the release
from more substantive changes like bug fixes and new features. However,
as currently designed, the process requires that `main` remain unchanged
from the time the release branch is created up to the publishing of the
new release. This would not be workable in a larger project but has so
far worked for us.

1. Create a new local branch named "release-{milestone}",
   like `release-1.5.0`.

2. Make any changes needed for the release, add and commit them.
   Currently, the main change is to update `CHANGES.txt` to reflect
   the content of the release. This may be automated in future.

3. Push the new branch, for example: `git push -u origin release-1.5.0`.
   An AppVeyor build is triggered. In case of failure, fix and repeat
   until it is successful.

4. The AppVeyor build creates a draft release on GitHub. Check it to see
   that all closed issues appear and that the text is correct. No assets
   have been added at this point. If necessary, repeat steps 2 through 4
   on the release branch until everything is correct.

5. At a final step before merging the release branch into `main`, you may
   edit the draft release text in any way you like. This is sometimes
   simpler than changing the milestone text.

## Production Release

6. Create a PR for the release branch and wait for the CI build to
   complete. Merge the PR into `main`. This will trigger a build on
   `main` and produce a `dev` release on MyGet. `main` now has all the
   changes from the release branch.

7. Go to the draft release on GitHub and click Publish. This will
   tag the release on `main` and trigger a final production build.

8. The production build uploads all packages to NuGet and Chocolatey
   and adds them as assets on the GitHub release. The milestone is
   closed and all the issues have comments added indicating the
   release in which they were resolved.

9. Update the Release Notes on the website.

10. Notify users of the new release.

## Limitations

1. This process does not yet support milestones with a pre-release
   suffix, like 1.5.0-beta2. This will be a future enhancement.

2. The CHANGES.txt file must currently be updated manually.

3. The Release Notes on the website must currently be updated manually.

4. User notification is currently manual.
