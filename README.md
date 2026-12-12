# GGFreakingSpotify for Android: updates

This repository holds only the finished Android builds of GGFreakingSpotify, published by its build
pipeline. It contains no source code. The app checks the newest release here and installs it from
Settings → Updates.

## What each release contains

- `GGFreakingSpotify.apk`: the app.
- `update.json`: a signed description of the release (version, file name, size and SHA-256 checksum).

The app installs a release only when:
- `update.json` is signed with the GGFreakingSpotify update key;
- the version is newer than the one you have;
- the download matches the signed size and checksum.

Android also checks that every version is signed with the same app key, so an update installs over
your current app and keeps your music and settings.

A published version is never replaced; every change gets a new version number.

## Installing by hand

Download `GGFreakingSpotify.apk` from the newest release on your phone and open it. If you're on
version 3.15.1 or older, the app's own updater still finds the next version.
