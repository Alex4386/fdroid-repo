<p align="center">
  <img src=".github/banner.expanded.svg" alt="fdroid-repo: F-Droid repository for apps by Alex4386, built and signed from public sources" width="1280" />
</p>

The F-Droid repository at <https://fdroid.alex4386.me>: apps by Alex4386, built and signed from their public sources.

| App | Source |
| --- | --- |
| Inaba Yoke (`me.alex4386.inaba.yoke`) | [Alex4386/inaba](https://github.com/Alex4386/inaba/tree/main/apps/android) |

## Add it

Open <https://fdroid.alex4386.me> on the phone and tap **Add to F-Droid**, or add `https://fdroid.alex4386.me/repo` by hand with the fingerprint (SHA-256):

```
3b25fac0ecffdffa34c32bff21ee9ef1461407220f6b555dc6d578c2fb0c16d9
```

## How it is made

- **APKs:** inaba's release workflow builds the `fdroid` flavour, signs it with the app's key, and attaches it to the release as `inaba-yoke-<tag>.apk`.
- **The repository:** `.github/workflows/publish.yml` runs hourly and when started by hand. It takes the APKs of the newest three releases that have one, and the store listing from `apps/android/fastlane` at the newest one. It indexes them with fdroidserver (`config.yml`, `metadata/`), signs the index with the repository's key (the `FDROID_KEYSTORE` secret), and deploys to GitHub Pages. While no release has an APK yet, it publishes the repository with no app in it.
- **What is kept:** nothing built is kept in this repository; the releases hold the APKs.

Keep both keys (the app's and the repository's) for good: an app signed with another key cannot update an installed one, and a repository signed with another key is refused by the phones that added it.
