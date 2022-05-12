OperationsGateway is built using Yarn v3.2.0 with zero-install plug-n-play (PnP). This means packages are installed and referenced differently from how SciGateway runs using Yarn classic (v1 and node_modules).
Therefore, it's important your development environment is properly setup.

## Visual Studio Code

As usual, when cloning the repo, run:
```
yarn install
```
This will install zipped npm packages to .yarn/cache. By default, this means that VSCode can't resolve dependencies, resulting in red underlines everywhere. You should use a special Yarn SDK to ensure this works, along with an extension such as ZipFS that allows you to read files from zip archives. Follow the guide at https://yarnpkg.com/getting-started/editor-sdks