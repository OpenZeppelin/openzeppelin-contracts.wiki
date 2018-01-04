## Methodology

This repository uses Github to track all issues, pull requests and development in general. It also conforms to a few higher level conventions which are specified below. In short, label groups are used to convey additional meaning in the following **label categories**:

* ***"Status"*** labels: **`inbox`**, **`backlog`**, **`next`**, **`in progress`**, **`review`**, **`done`**
* ***"Type"*** labels: **`bug`**, **`enhancement`**, **`feature`**, **`chore`**
* ***"General"*** labels: **`help wanted`**, **`wontfix`**, **`good first issue`**, **`research`**, **`discussion`**, **`need more details`**, **`changes requested`**, **`further review requested`**

## *"Status"* label category
These labels represent the current state of an issue or pull request in the issue tracker's release cycle pipeline. This is similar to an agile board, where items traverse the pipeline from left to right, from an entry point such as **`inbox`**, all the way to **`done`**, where they make it into the next release.

#### `inbox`

New issues or pull requests can be created by anyone and are always created with the **`inbox`** label, no matter if they were created by maintainers or by contributors. Maintainers are expected to review all issues in this state and move them either to (a) the **`next`** state if they are to be addressed in the next release cycle, (b) to **`backlog`** if they are to be addressed in a future release cycle, or (c) immediately close them if they are invalid.
NOTE: Pull requests created by maintainers are created with the **`review`** state instead.

#### `backlog`
Issues or pull requests that have been accepted by maintainers to be part of a future release cycle.

#### `next`
Issues or pull requests that have been selected by maintainers to be addressed and resolved within the next release cycle.

#### `in progress`
Issues or pull requests that are currently being addressed by maintainers.

#### `review`
Issues that have been addressed and are awaiting review, or pull requests that have been created by maintainers.

#### `done`
Issues or pull requests that have been resolved and reviewed and will be included in the next release.

## *"Type"* label category
These labels provide additional information about the nature of the issue and indicate the scope in which the relevant changes are to be made.

#### `bug`
An unexpected/unwanted behavior in the current implementation.

#### `enhancement`
A tidy/up or refactor on the current implementation that does not add new functionality but improves current functionality.

#### `feature`
A new feature or feature request that is currently not implemented.

#### `chore`
A maintenance task that doesn't directly relate to the code in the repository, but everything that surrounds it.

## *"General"* label category
These labels provide yet another layer of information that provide context to a particular issue or pull request and do not attain to a particular group or category but rather traverse all issues horizontally.

#### `help wanted`
An issue or pull request that isn't scoped in the current release cycle because of time restraints, but which is ready to be fixed, reviewed, etc. 

#### `wontfix`
An issue or pull request that is closed as invalid, or has been rejected for a particular reason.

#### `good first issue`
An issue or pull request that is a great opportunity for someone wanting to learn or become familiar with the code in the repository.

#### `research`
An issue that is on hold or not ready for development because further research is needed in order to define a resolution path.

#### `discussion`
An issue that is on hold or not ready for development because a discussion and/or decision making is necessary in order to define a resolution path.

#### `need more details`
An issue that is on hold or not ready for development because additional details from the situation are needed.

#### `changes requested`
A pull request that has been reviewed but is yet not merged because further changes have been requested to the PR's author.

#### `further review requested`
A pull request which, after being presented and iterated with additional changes, is again ready for review and merging.

## Issue Tracker Examples

#### Issue created by a contributor, resolved by a maintainer
1. A contributor creates issue #42, which automatically gets labelled with **`inbox`**.
2. A maintainer sees the issue and moves it to **`next`**.
3. The maintainer creates the branch "xxx-#42" and pushes it to the remote, which causes issue #42 to move to **`In Progress`**.
4. The maintainer finishes the work and creates a pull request, which gets merged with the issue and is moved to **`review`**.
5. Another maintainer reviews the pull request and merges it. The issue is now **`done`**.

#### Issue created by a contributor, resolved by another contributor.
1. A contributor creates issue #42, which automatically gets labelled with **`inbox`**.
2. A maintainer sees the issue and moves it to **`backlog`**, but also marks the issue as **`good first issue`**.
3. Another contributor also sees the issue and decides to fix it by creating a pull request #72, which contains "fixes #42" in it's description.
4. Issue #42 gets merged with #72, both in **`inbox`**.
5. A maintainer sees what has happened and decides to include this in **`next`**.
6. The maintainer is ready to review the pull request and moves it to **`review`**.
7. The maintainer accepts the pull request, merges, and both the issue #42 and the pull request #72 move to **`done`**.

## Visualization Tools
Tools can be used to facilitate visualization and manipulation of the issue tracker's items in different ways. However, none of these tools are a requirement and merely add to the issue tracker's GUI. Anything that can be done with the tools can be done without them, directly in Github.

#### Waffle.io 
Presents issues and pull requests in column view, each column representing a `Status` label. Facilitates "moving" issues between the ***"Status"*** labels. Also automates moving, merging etc y specific situations by things like including a reference to the issue no. in the name of the branch. See more: [waffle.io: automation](https://intercom.help/waffleio/automatic-work-tracking/auto-work-tracking-basics/recommended-workflow-using-pull-requests-automatic-work-tracking).

## Glossary

* ***Maintainer***: someone who has write access to the repository.
* ***Contributor***: someone who doesn't have write access to the repository.
