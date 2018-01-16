## Methodology

This repository uses Github to track all issues, pull requests and development in general. It also conforms to a few higher level conventions which are specified below. In short, label groups are used to convey additional meaning in the following **label categories**:

* ***"Status"*** labels: **`backlog`**, **`on-hold`**, **`next`**, **`in progress`**, **`review`**
* ***"Type"*** labels: **`bug`**, **`enhancement`**, **`feature`**, **`chore`**, **`question`**
* ***"General"*** labels: **`help wanted`**, **`wontfix`**, **`invalid`**, **`good first issue`**, **`research`**, **`discussion`**, **`need more details`**, **`changes requested`**, **`further review requested`**

## *"Status"* label category
These labels represent the current state of an issue or pull request in the issue tracker's release cycle pipeline. This is similar to an agile board, where tickets traverse the pipeline from left to right, from an entry point such as **`inbox`**, all the way to **`done`**, where they make it into the next release.

#### `backlog`
Issues or pull requests that have been accepted by maintainers to be part of a future release cycle.

#### `on-hold`
Issues or pull requests that are waiting for something external to our project to move on. Details about what is needed must be commented on the thread.

#### `next`
Issues or pull requests that have been selected by maintainers to be addressed and resolved within the next release cycle.

#### `in progress`
Issues or pull requests that are currently being addressed by maintainers.

#### `review`
Issues that have been addressed and are awaiting review, or pull requests that have been created by maintainers.

## *"Type"* label category
These labels provide additional information about the nature of the issue and indicate the scope in which the relevant changes are to be made.

#### `bug`
An unexpected/unwanted behavior in the current implementation.

#### `enhancement`
A tidy-up or refactor on the current implementation that does not add new functionality but improves current functionality.

#### `feature`
A new feature or feature request that is currently not implemented.

#### `chore`
A maintenance task that doesn't directly relate to the code in the repository, but everything that surrounds it.

#### `question`
A question about using OpenZeppelin.

## *"General"* label category
These labels provide yet another layer of information that provide context to a particular issue or pull request and do not attain to a particular group or category but rather traverse all issues horizontally.

#### `help wanted`
An issue or pull request that isn't scoped in the current release cycle because of time restraints, but which is ready to be fixed, reviewed, etc. 

#### `wontfix`
An issue or pull request that has been deemed out of scope, or has been rejected for a particular reason.

#### `invalid`
An issue or pull request that is closed as invalid.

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
1. A contributor creates issue #42.
2. A maintainer sees the issue and moves it to **`next`**.
3. The maintainer creates the branch "xxx-#42" and pushes it to the remote, which causes issue #42 to move to **`In Progress`**.
4. The maintainer finishes the work and creates a pull request, which gets merged with the issue and is moved to **`review`**.
5. Another maintainer reviews the pull request and merges it, closing the issue.

#### Issue created by a contributor, resolved by another contributor.
1. A contributor creates issue #42.
2. A maintainer sees the issue and moves it to **`backlog`**, but also marks the issue as **`good first issue`**.
3. Another contributor also sees the issue and decides to fix it by creating a pull request #72, which contains "fixes #42" in it's description.
4. Issue #42 gets merged with #72, both in **`inbox`**.
5. A maintainer sees what has happened and decides to include this in **`next`**.
6. The maintainer is ready to review the pull request and moves it to **`review`**.
7. The maintainer accepts the pull request, merges, and both the issue #42 and the pull request #72 are closed.

## Visualization Tools
Tools can be used to facilitate visualization and manipulation of the issue tracker's tickets in different ways. However, none of these tools are a requirement and merely add to the issue tracker's GUI. Anything that can be done with the tools can be done without them, directly in Github.

#### Waffle.io 
Presents issues and pull requests in column view, each column representing a `Status` label. Facilitates "moving" issues between the ***"Status"*** labels. Also automates moving, merging etc y specific situations by things like including a reference to the issue no. in the name of the branch. See more: [waffle.io: automation](https://intercom.help/waffleio/automatic-work-tracking/auto-work-tracking-basics/recommended-workflow-using-pull-requests-automatic-work-tracking).

Despite waffle columns being associated with ***"Status"*** labels, there is no `inbox` or `done` labels. The former is represented by tickets not being assigned any ***"Status"*** label and the latter to tickets that are closed.

## Ticket resolution policies
* If an issue presents an idea, the idea is discussed and a conclusion is reached, then the issue can be closed. If the conclusion involves an implementation, a new issue can be created with the corresponding specifications.
* If a discussion becomes inactive, the participants should be pinged. If 1 month has passed from the last ping, the issue can be closed.
* If a discussion doesn't seem to produce consensus, it can be closed after 1 month of inactivity.

## Glossary

* ***Maintainer***: someone who has write access to the repository.
* ***Contributor***: someone who doesn't have write access to the repository.
* ***Ticket***: an issue or a pull request.
