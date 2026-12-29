# monerod for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for monerod 0.18.3.4,
packaged unmodified from the official upstream Docker image.
Official site: https://www.getmonero.org/
Help / documentation: https://github.com/sethforprivacy/simple-monerod-docker
Source repository: https://github.com/fe2131-art/tos-monerod
Publisher: fe2131-art

## Package contents

The submitted package (`monerod-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `monerod-fe2131art.lang`, `monerod-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-monerod#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the BSD-3-Clause licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-monerod (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no automatic update checks. The node talks to Monero peers (P2P, outbound only; inbound P2P is not published) and DNS seeds to discover them; that is the function of the app. Initial sync downloads the whole Monero chain (about 295 GB) once; pruning keeps disk use near 60-70 GB. The restricted RPC on port 19745 is unauthenticated read-only by upstream design (node height, chain info, fee estimates and wallet lookups); it refuses mining, node control, peer lists and shutdown. The full RPC stays on loopback (127.0.0.1:18081) and is not published. There is no login. Plain HTTP by design; trusted LAN only. It runs as a non-root user (1000:1000). The image is the author’s Hub build of Monero 0.18.3.4 (2024-12-12); Monero itself is at 0.18.5.5 and the author’s newer builds are GHCR-only. This package is not affiliated with or endorsed by the Monero Project.

## Licence

Upstream licence: BSD-3-Clause
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no automatic update checks. The node talks to Monero peers (P2P, outbound only; inbound P2P is not published) and DNS seeds to discover them; that is the function of the app. Initial sync downloads the whole Monero chain (about 295 GB) once; pruning keeps disk use near 60-70 GB. The restricted RPC on port 19745 is unauthenticated read-only by upstream design (node height, chain info, fee estimates and wallet lookups); it refuses mining, node control, peer lists and shutdown. The full RPC stays on loopback (127.0.0.1:18081) and is not published. There is no login. Plain HTTP by design; trusted LAN only. It runs as a non-root user (1000:1000). The image is the author’s Hub build of Monero 0.18.3.4 (2024-12-12); Monero itself is at 0.18.5.5 and the author’s newer builds are GHCR-only. This package is not affiliated with or endorsed by the Monero Project.
