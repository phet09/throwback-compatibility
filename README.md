# Throwback Compatibility

Old iPhone and iPad games that have problems on iOS 10.

**Website:** https://OWNER.github.io/REPO/ (see "Set up" below)

Open the site, drop an `.ipa` on it to read the app name, package, version and device family from its Info.plist (the file is read in your browser and is not uploaded), then continue on GitHub to submit the report as an issue.

You can also add a report directly: *Issues -> New issue -> Game report*.

## Set up (once, for the owner)

1. Create a public repository and upload everything in this folder (keep the `.github` and `docs` folders).
2. *Settings -> Pages -> Build and deployment*: Source **Deploy from a branch**, Branch **main**, Folder **/docs**.
3. If the site is not served from `OWNER.github.io/REPO`, open `docs/index.html` and set `REPO.owner` and `REPO.name` near the top of the script (search for `var REPO`).
4. Create the label `game-report` once (*Issues -> Labels -> New label*), so the list on the site can find the reports.
