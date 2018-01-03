This repository uses Github to track all issues, pull requests and development in general. It also conforms to a few higher level conventions which are specified below. Basically, label groups are used to convey additional meaning:

* Status labels: `Inbox`, `Backlog`, `Next`, `In Progress`, `Review`, `Done`
* Type labels: TODO
* Topic labels: TODO
* Difficulty labels: TODO

## Visualization Tools
Tools can be used to facilitate visualization and manipulation of the issue tracker's items in different ways. However, none of these tools are a requirement and merely add to the issue tracker's GUI. Anything that can be done with the tools can be done without them, directly in Github.

* Waffle.io: Presents issues and pull requests in column view, each column representing a `Status` label. 

## Status labels automation with waffle

TODO:
State what waffle does automatically: https://intercom.help/waffleio/automatic-work-tracking/auto-work-tracking-basics/recommended-workflow-using-pull-requests-automatic-work-tracking

## Mantainers vs Contributors

TODO
collaborator = mantainer = has write access
contributor = does not have write access

## Labels

### Status labels
`Status` labels represent the current state of an issue or pull request in the issue tracker's release cycle pipeline. This is similar to an agile board, where items traverse the pipeline from left to right, from an entry point such as `Inbox`, all the way to `Done`, where they make it into the next release.

#### Inbox (status label)
New issues or pull requests can be created by anyone and are always created with the `Inbox` label, no matter if they were created by maintainers or by contributors. Maintainers are expected to review all issues in this state and move them either to (a) the `Next` state if they are to be addressed in the next release cycle, (b) to `Backlog` if they are to be addressed in a future release cycle, or (c) immediately close them if they are invalid.
NOTE: Pull requests created by maintainers are created with the `Review` state instead.

#### Backlog (status label)
Issues or pull requests that have been accepted by maintainers to be part of a future release cycle.

#### Next (status label)
Issues or pull requests that have been selected by maintainers to be addressed and resolved within the next release cycle.

#### In Progress (status label)
Issues or pull requests that are currently being addressed by maintainers.

#### Review (status label)
Issues that have been addressed and are awaiting review, or pull requests that have been created by maintainers.

#### Done (status label)
Issues or pull requests that have been resolved and reviewed and will be included in the next release.

### Status label flow examples

* 