## Rules

- At least one reviewer from the OZ’s maintainers team must be assigned. If the issue under review is too complex or important, more than one reviewer could be assigned.
- The reviewer will be assigned by the OZ’s maintainers team. A maintainer can be self-assigned as a reviewer voluntarily or they can be agreed during the closeathon meetings.
- The reviewer in charge must be declared explicitly in the *Reviewers* section of each PR providing visibility to the rest of the team and the developer.
- The reviewer must take care of how the PR evolves till it gets merged or closed. This means, giving feedback on requested changes and recommendations, and being available to help the developer if needed. 
- The reviewer must ensure that the labels actually reflect the real status of the PR to provide visibility.
- The reviewer must ask another maintainer to merge the PR once approved.
- If the PR updates the solidity version, it should not be released until a month has passed since that solidity version was released.

## How to use Github reviews 

**Approve**: Reviewers must submit a review as approved if and only if those changes can be merged into the base branch. 

**Comment**: Reviewers should submit comments to discuss, provide recommendations, or ask questions about the new code proposed by the developer. 

**Request changes**: Reviewers must submit review requesting changes if and only if the code proposed by the developer presents a bug or an issue. For example when the changes don’t include tests to ensure new functionality, if it doesn’t follow sth that has already been agreed by the maintainers team or the community, if it misleads OZ’s intention, etc.
