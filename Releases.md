# Releases

Since we release our site changes as soon as they’re approved, we treat release notes more like Weekly Ships—they’re an announcement of what we’ve done recently.

Because we work in Github, we can take advantage of Github’s automated Release Notes features by tracking releases there.

We publish new release notes right after every sprint cycle.
We use semantic versioning for our release versions, which is formatted as vMAJOR.MINOR.PATCH (example: v2.5.8).

- **MAJOR** - uptick this number for redesigns or replatforming (rarest)
- **MINOR** - uptick this number for other changes, or releases containing both changes and bugfixes (most common)
- **PATCH** - uptick this number for bug fixes only

## How to make a new release

You must have admin rights to this repo in order to create new tags and publish new releases.

1. Go to the methods [releases page](https://github.com/18F/methods/releases)
1. Click "Create a new release"
1. Determine whether this sprint's work is a Major, Minor, or Patch release
1. Under "choose a Tag", enter the new version number and select "Create new tag on publish" (Example: `v2.5.9`).
1. Set Target as the `main` branch
1. Set the Release title as the new tag number (Example: `v2.5.9`)
1. For release notes, click "Generate Release Notes"
1. Refine and Reorganize notes into **Added**, **Changed**, and **Fixed** headings
1. Check box "Set as the latest release"
1. Publish release
