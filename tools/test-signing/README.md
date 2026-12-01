# Test signing key (DS Forever Test only)

`dsforever-test.jks` signs the side-by-side **DS Forever Test** builds (package `app.dsforever.companion.test`, made by
`.github/workflows/test-apk.yml`). It is public on purpose and only for those test builds: with one fixed key, each new test build
installs as an update over the last one instead of needing an uninstall. It is NOT DS Forever's real key and must never sign the
real app (`app.dsforever.companion`). Password: `dsforevertest`, alias `dsftest`.
