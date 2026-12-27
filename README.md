# greptimedb for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for greptimedb 1.3.2-1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/GreptimeTeam/greptimedb
Help / documentation: https://docs.greptime.com/
Source repository: https://github.com/fe2131-art/tos-greptimedb
Publisher: fe2131-art

## Package contents

The submitted package (`greptimedb-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `greptimedb-fe2131art.lang`, `greptimedb-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-greptimedb#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-greptimedb (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no third-party API calls and sends no data off the NAS. The upstream database's anonymous usage telemetry -- which, if enabled, would POST OS, version, CPU architecture, running mode, git commit, node count, installation UUID and uptime range every 30 minutes to https://telemetry.greptimestats.com/db/otel/statistics (region not published by upstream) -- is explicitly disabled with GREPTIMEDB_STANDALONE__ENABLE_TELEMETRY=false (startup log shows enable_telemetry: false). No other external endpoint is contacted; only ingestion targets configured by the user would be contacted. Review note (T1): Trivy 0.77.0 in-app scan found 1 distinct CVE (HIGH 1, CRITICAL 0): CVE-2026-136270 (glibc 2.35-0ubuntu3.18, fixed in 2.35-0ubuntu3.19 upstream; the fix requires an upstream image rebuild). 1.3.2 is the latest stable image at submission time; v1.3.3 (released 2026-12-18) lists no CVE fixes.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no third-party API calls and sends no data off the NAS. The upstream database's anonymous usage telemetry -- which, if enabled, would POST OS, version, CPU architecture, running mode, git commit, node count, installation UUID and uptime range every 30 minutes to https://telemetry.greptimestats.com/db/otel/statistics (region not published by upstream) -- is explicitly disabled with GREPTIMEDB_STANDALONE__ENABLE_TELEMETRY=false (startup log shows enable_telemetry: false). No other external endpoint is contacted; only ingestion targets configured by the user would be contacted. Review note (T1): Trivy 0.77.0 in-app scan found 1 distinct CVE (HIGH 1, CRITICAL 0): CVE-2026-136270 (glibc 2.35-0ubuntu3.18, fixed in 2.35-0ubuntu3.19 upstream; the fix requires an upstream image rebuild). 1.3.2 is the latest stable image at submission time; v1.3.3 (released 2026-12-18) lists no CVE fixes.
