# FamilyBeacon downloads

Approved, signed Android builds of FamilyBeacon, published as GitHub Releases.

This repository is a **distribution channel only**. It contains no application source code,
no signing keys, no credentials and no family or location data. The application source stays
in a separate private repository.

## How a build gets here

1. Codemagic compiles and signs the release APK, and verifies the compiled version with
   `aapt2` before publishing the artifact.
2. An administrator creates a draft release here (tag `v<version>-build<versionCode>`) and
   attaches the signed file, named `FamilyBeacon-v<version>-build<versionCode>.apk`.
3. The administrator publishes the release. Only then is the file reachable without signing in.
4. In the FamilyBeacon release manager, the administrator presses **Check upload**. The app reads
   the download URL and SHA-256 back from the published asset and stores them on the release.
5. The administrator approves the release in the app. Only then does it appear on the
   installation page.

Nothing is offered to the family until steps 3 and 5 are both done.

## Verify a download

Every release page shows the file's SHA-256 digest. On a computer:

```
sha256sum FamilyBeacon-v1.4-build5.apk
```

The value must match the checksum shown on the installation page before you install.
