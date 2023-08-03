OperationsGateway is built using Yarn v3.2.0 with zero-install plug-n-play (PnP). This means packages are installed and referenced differently from how SciGateway runs using Yarn classic (v1 and node_modules).
Therefore, it's important your development environment is properly setup.

## Visual Studio Code

As usual, when cloning the repo, run:
```
yarn install
```
This will install zipped npm packages to .yarn/cache. By default, this means that VSCode can't resolve dependencies, resulting in red underlines everywhere. You should use a special Yarn SDK to ensure this works, along with an extension such as ZipFS that allows you to read files from zip archives. Follow the guide at https://yarnpkg.com/getting-started/editor-sdks

## @babel/runtime dependency errors

### Module not found

We have run into difficulties from the early days of OperationsGateway development where, occasionally, yarn is unable to find a specific dependency relating to @babel/runtime. The CI should not have these problems, this is usually a local issue. They may manifest similar to the below:

![image](https://user-images.githubusercontent.com/71134574/199708585-69298027-cc83-49a2-832d-477c2e8f1166.png)

This can sometimes be fixed by deleting the `node_modules` folder  - which since we're using Yarn PnP there's not a lot of stuff in there, but the stuff that is is related to babel and so `rm -rf node_modules` essentially "clears the cache" which can be broken by babel versions changing.

If that doesn't work, the next best solution we've found is to re-clone the repository. Yarn has clearly run into some caching problems and a new repo will always work.

### Cannot find [specific version]

We have also seen a similar error for @babel/runtime where the app seems to require a different version of the dependency than what is currently installed. You may get messages similar to the below:

![image](https://user-images.githubusercontent.com/71134574/207608713-20d74d34-3be2-4d07-a7b1-12a26a5a1966.png)

This is an issue with the global Jest cache stored elsewhere on your computer. Run:
```
yarn test --clearCache
```
to clear the cache.