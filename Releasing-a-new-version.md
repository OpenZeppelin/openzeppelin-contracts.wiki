# Update documentation

The docs in https://openzeppelin.org/api/ need to be updated for the new release. To do this, checkout the [openzeppelin-docs](https://github.com/OpenZeppelin/openzeppelin-docs) project, and run `npm run bump-docs -- vX.Y.Z`. This will checkout the zeppelin-solidity repo at that tag, and generate the new docs in the `docs/website/build` project.

After that, rsync the contents of that folder into the `api` directory in the server where the OpenZeppelin website is hosted.