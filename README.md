# t3-artifacts-test

Temporary test repository for verifying which GitHub Actions artifacts appear in the T3 Code PR viewer **Artifacts** tab.

Artifacts uploaded on PRs:
- `v7-archive-true-apk`: `upload-artifact@v7`, `archive: true`, `sample.apk`
- `v7-archive-false-apk`: `upload-artifact@v7`, `archive: false`, `sample.apk`
- `v7-archive-false-txt`: `upload-artifact@v7`, `archive: false`, `hello.txt`
- `v7-archive-true-txt`: `upload-artifact@v7`, `archive: true`, `hello.txt`
- `v7-archive-false-json`: `upload-artifact@v7`, `archive: false`, `report.json`
- `v7-archive-false-png`: `upload-artifact@v7`, `archive: false`, `image.png`
- `v7-archive-false-html`: `upload-artifact@v7`, `archive: false`, `page.html`
- `v7-archive-false-zip`: `upload-artifact@v7`, `archive: false`, `bundle.zip`
- `v7-archive-false-targz`: `upload-artifact@v7`, `archive: false`, `bundle.tar.gz`
- `v7-archive-true-dir`: `upload-artifact@v7`, `archive: true`, directory (`multi/`)
- `v4-default-apk`: `upload-artifact@v4`, `sample.apk`
- `v4-default-txt`: `upload-artifact@v4`, `hello.txt`

PR trigger commit.
