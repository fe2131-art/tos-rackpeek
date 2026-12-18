# rackpeek for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for rackpeek 2.3.0,
packaged unmodified from the official upstream Docker image.
Official site: https://timmoth.github.io/RackPeek/
Help / documentation: https://github.com/Timmoth/RackPeek
Source repository: https://github.com/fe2131-art/tos-rackpeek
Publisher: fe2131-art

## Package contents

The submitted package (`rackpeek-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `rackpeek-fe2131art.lang`, `rackpeek-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-rackpeek#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-rackpeek (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the packaged default contacts no third-party API in normal use. No telemetry, analytics or automatic update check was found in the upstream source at tag RackPeek-2.3.0. The discovery features (network scan, Docker, Proxmox, OPNsense) and git sync contact only services you configure, on your LAN. The web UI has no login; anyone on the LAN can view and edit the inventory, so use it on a trusted LAN only and never expose it to the internet. The inventory API (/api/inventory) and the MCP server (/mcp) require RPK_API_KEY; no key is set in this package, so they answer 503 and stay off. No Docker socket is mounted. This package is not affiliated with or endorsed by the RackPeek project.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the packaged default contacts no third-party API in normal use. No telemetry, analytics or automatic update check was found in the upstream source at tag RackPeek-2.3.0. The discovery features (network scan, Docker, Proxmox, OPNsense) and git sync contact only services you configure, on your LAN. The web UI has no login; anyone on the LAN can view and edit the inventory, so use it on a trusted LAN only and never expose it to the internet. The inventory API (/api/inventory) and the MCP server (/mcp) require RPK_API_KEY; no key is set in this package, so they answer 503 and stay off. No Docker socket is mounted. This package is not affiliated with or endorsed by the RackPeek project.
