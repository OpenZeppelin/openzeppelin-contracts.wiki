# RELEASE TRAIN

## Development
- Every development branch must part from `development`
- Every development branch must be named as `feature/…`,  `bug/…`, `refactor/…`, etc
- Every development PR must be merged against `development` once is ready
- Development branches must be deleted once merged

## Release
- A release branch must be created from `development` pointing to the last commit that we expect to include in the release
- A release branch must be named as `release/vX.X.X`
- Once the release branch is ready, a PR must be opened against `master`
- A release branch must be audited before merging
- Once merged against `master`, a tag `vX.X.X` must be created pointing to the merge commit in `master`
- Finally the release branch must be merged into `development`
- Release branches should be deleted once merged
- The release tag must be published

## Hotfix
- Hotfix branches must be opened from `master`
- Once the hotfix branch is ready, a PR must be opened against `master`
- Ideally the hotfix should be audited before merging
- Once merged against `master`, a tag `vX.X.X` should be created pointing to the merge commit in `master`
- Finally the hotfix branch must be merged into `development`
- Hotfix branches must be deleted once merged

## Versioning
Are we going to use minor and major versions strictly? 

## When/Who 
- Every 4 weeks
- OpenZeppelin core team members @frangio and @maraoz with a side backup
