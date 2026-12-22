# dnsmasq for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for dnsmasq 2.93,
packaged unmodified from the official upstream Docker image.
Official site: https://thekelleys.org.uk/dnsmasq/
Help / documentation: https://github.com/dockur/dnsmasq
Source repository: https://github.com/fe2131-art/tos-dnsmasq
Publisher: fe2131-art

## Package contents

The submitted package (`dnsmasq-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `dnsmasq-fe2131art.lang`, `dnsmasq-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-dnsmasq#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT AND GPL-2.0-only OR GPL-3.0-only licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-dnsmasq (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no update check. The only outbound traffic is the DNS queries it forwards to the upstream resolvers you configure (DNS1-DNS4, Cloudflare 1.0.0.1 and 1.1.1.1 by default; Cloudflare resolvers run on a global anycast network, so the answering server is the one nearest the NAS and its region varies). Only the queried DNS name is sent, nothing else. DNS-only: no DHCP, no port 67, no NET_ADMIN. It runs as a non-root user (1000:1000). There is no web UI and no authentication: anyone who can reach port 19683 can use this DNS server, so keep it on a trusted LAN only and never expose it directly to the internet. The plain HTTP Open link is the DNS protocol, not a website.

## Licence

Upstream licence: MIT AND GPL-2.0-only OR GPL-3.0-only
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no update check. The only outbound traffic is the DNS queries it forwards to the upstream resolvers you configure (DNS1-DNS4, Cloudflare 1.0.0.1 and 1.1.1.1 by default; Cloudflare resolvers run on a global anycast network, so the answering server is the one nearest the NAS and its region varies). Only the queried DNS name is sent, nothing else. DNS-only: no DHCP, no port 67, no NET_ADMIN. It runs as a non-root user (1000:1000). There is no web UI and no authentication: anyone who can reach port 19683 can use this DNS server, so keep it on a trusted LAN only and never expose it directly to the internet. The plain HTTP Open link is the DNS protocol, not a website.
