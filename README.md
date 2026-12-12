# another-team-dev.github.io

The organization's site. It exists for one file:

`.well-known/assetlinks.json` tells Android that the app **My home** (`dev.anotherteam.householdtracker`) belongs to this site, so the app opens
[Household Tracker](https://another-team-dev.github.io/household-tracker/app/) without the browser's address bar.

- The fingerprint in that file is the public fingerprint of the team's signing key. It is not a secret. The key itself is kept privately by the team and is never stored in a repository.
- If the app is ever signed with another key, add that key's fingerprint to the list in the file.
- `.nojekyll` makes GitHub Pages publish the `.well-known` folder as it is.

The app's code and documents: [another-team-dev/household-tracker](https://github.com/another-team-dev/household-tracker).
