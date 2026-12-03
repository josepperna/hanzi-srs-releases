# Hanzi SRS releases

Unsigned iOS builds of Hanzi SRS, and a SideStore source that serves them. They're published automatically when a version tag is pushed to the (private) app repo.

## Install with SideStore

In SideStore, open **Sources → +** and add:

```
https://raw.githubusercontent.com/josepperna/hanzi-srs-releases/main/apps.json
```

Then install Hanzi SRS from the source. SideStore shows new versions under **My Apps → Updates**.

## How publishing works

The app repo's release workflow pushes `HanziSRS.ipa` and `release.json` to the `upload` branch here. [`publish.yml`](.github/workflows/publish.yml) then attaches the IPA to a GitHub Release, adds the version to `apps.json`, and deletes the branch.
