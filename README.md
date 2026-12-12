# vouchervault for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for vouchervault 1.32.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/l4rm4nd/VoucherVault
Help / documentation: https://github.com/l4rm4nd/VoucherVault
Source repository: https://github.com/fe2131-art/tos-vouchervault
Publisher: fe2131-art

## Package contents

The submitted package (`vouchervault-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `vouchervault-fe2131art.lang`, `vouchervault-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-vouchervault#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-vouchervault (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: voucher data is not sent anywhere by default. Optional features connect out only when you configure them: currency conversion sends your own Fixer.io API key to data.fixer.io (only if you enter a key and use mixed currencies), expiry notifications go to the Apprise URLs you configure, and your browser loads fonts from fonts.googleapis.com / fonts.gstatic.com and, for items with a logo slug, a logo image from img.logo.dev. Your voucher data, uploads and the generated secrets stay in the app data folder only. Root-start exemption: the container starts as root only so the wrapper can create the generated secret files and fix data folder ownership to www-data (uid 33); migrations, the daily expiry check and the uWSGI server are then dropped with setpriv to the unprivileged www-data user (uid 33).

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: voucher data is not sent anywhere by default. Optional features connect out only when you configure them: currency conversion sends your own Fixer.io API key to data.fixer.io (only if you enter a key and use mixed currencies), expiry notifications go to the Apprise URLs you configure, and your browser loads fonts from fonts.googleapis.com / fonts.gstatic.com and, for items with a logo slug, a logo image from img.logo.dev. Your voucher data, uploads and the generated secrets stay in the app data folder only.
