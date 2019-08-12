We will not release our project to any third party platform (e.g., PyPI). Instead, we just manually put our released source code to the website for users to download, so the procedure now seems rather straightforward. But it makes it hard for users to update the project when we have a new version released. Hopefully in the future we could have a better solution.
1. Run `python updateVersion.py` in the project directory. Input the new version number (generally by incrementing minor) and then confirm. Make sure that both `AISpace2` and `AISpace2-gh-pages` local repositories are in the same root folder. Make sure the new version number is larger than the currently released version. This will automatically update the version numbers specified in `/aispace2/_version.py`, `/js/package.json` and in `/install.html` (two occurrences) in `gh-pages` branch.

2. Push the changes in `master` branch about version update to GitHub.

3. Go to our [Releases](https://github.com/AISpace2/AISpace2/releases) page and click **Draft a new release**. Use the new version number as the tag and list user-facing changes.

4. Download the source code zip file under your new release. The file should be named `AISpace2-X.zip`, where X is the new version number. Put it under the `/assets/` direcroty in `gh-pages` branch, deleting the old one. This file will be the one to be downloaded by the users.

5. Push the changes in `gh-pages` branch about version update to GitHub.