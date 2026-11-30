`debug.keystore` signs the **test APK** (strip-night-apk) only. It is the standard
Android debug key (password `android`), kept here so every test build has the same
signature and installs over the previous one without wiping the save.

It is not the Play Store upload key, which stays in the repo secrets.
