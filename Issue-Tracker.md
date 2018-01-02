## Visualization Tools
Tools can be used to facilitate visualization and manipulation of the issue tracker's items in different ways. However, none of these tools are a requirement and merely add to the issue tracker's GUI. Anything that can be done with the tools can be done without them, directly in github.com.

### Waffle.io
Presents issues and pull requests in column view, each column representing a `Status` label. 

## Labels

### Status labels
`Status` labels represent the current state of an issue in the issue tracker's pipeline. Issues first appear in the `Inbox` state, are accepted into the `Backlog` or `Next` state, go to the `Review` state and are finally resolved in the `Done` state.

### Inbox status label
Newly created issues or pull requests that are waiting to be introduced in the issue tracker pipeline at a given state. These items will be reviewed by the maintainers and considered for the `Backlog` or the `Next` state if they are to be included in the next release cycle. Maintainers can also reject the items.

### Backlog status label
Issues or pull requests that have been accepted in the pipeline but are not currently included for the next release cycle. Contributors are welcome to address these issues, but issues in the `Next` state are of higher priority.

### Next status label
Issues or pull requests that have been selected to be addressed and resolved within the next release cycle.

### In Progress status label
Issues or pull requests that are currently being addressed. Resolved issues spawn PRs in the `Review` state.

### Review status label
Issues that have been addressed and are awaiting review.

### Done status label
Issues that have been resolved and reviewed and will be included in the next release notes.
