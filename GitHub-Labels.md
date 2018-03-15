We use a standard set of labels across all the project. The labels have a prefix like `is:` or `pri:` with the idea that you will usually have only one label with a particular prefix. We're trying to keep things simple, so the set of labels relatively small. Please consult with the rest of the team before adding any more.

When using labels, don't stress about whether something is a bug or an enhancement, normal versus low priority, etc. Just pick one. If things change later, the label can be changed as well. This is intended to help us, not to create extra work.

The prefixes indicate the general type of label, as described below.

### What it is

Labels starting with **is:** indicate the nature of the issue. One should be selected, based on the judgment of the committer who assigns the label. If there is no **is:** label, then we presumably don't know what the item is and should not be working on it!

* **is:bug** Something that isn't working as designed.
* **is:docs** Solely pertaining to documentation or sample code.
* **is:enhancement** An addition or improvement to an existing feature.
* **is:feature** An entirely new feature.
* **is:question** Just a question - we discourage these as issues but they do happen.
* **is:build** Something to do with how we build the software, scripts, etc. Includes packaging releases.
* **is:refactor** What it says: refactoring that is needed.

In rare cases, you may select two `is:` prefixes. If you do, please comment explaining why. One reason to do it is when an issue may be resolved as a bug in the short term - perhaps by removing a menu option - and as a new feature in the long term.

### Priority

Labels starting with **pri:** indicate the priority of an issue. Pick just one, please. Priority may, of course, change over time, as items become more or less important to us. If no priority is assigned, we shouldn't be working on it.

* **pri:high** High priority - implement as soon as possible.
* **pri:normal** Standard priority - implement when we can.
* **pri:low** Low priority - implement later or not at all.

### Status
Labels starting with **status:** indicate the status of the issue. Right now we only use it when the issue is closing or under review for merging. If we need more, we can add other labels later, but the best thing would be to not have so much work in progress that we need to categorize it!

* **status:review** The work called for is done and the code is awaiting review prior to merging.
* **status:done** The work called for is done, the code was reviewed and merged and the issue is closed.
* **status:duplicate** The issue is closed a duplicate of another issue. A comment should indicate the issue number.
* **status:notabug** The issue (generally a bug) is closed as not valid or the feature already exists. There should be an explanatory comment.
* **status:wontfix** The issue is closed as something we don't intend to implement. It may be out of scope for the project or inconsistent with the values and priorities of the project. There should be an explanatory comment.

