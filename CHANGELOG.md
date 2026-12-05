# Changelog

## Canopy (5 December 2026)
Five more apps Umbrel users asked for that aren't in any Umbrel store:
- **New app: Traccar 6.18.1**, a live map and trip history for phones, cars and GPS trackers, on port 7426. Trackers and the Traccar Client app report to port 7431. Asked for on umbrel-apps (#6115).
- **New app: Spliit 1.30.0**, which tracks shared costs for trips and roommates and works out who owes whom, on port 7427. Asked for on umbrel-apps (#4959).
- **New app: Cleanuparr 2.11.3**, which removes stalled, slow and malware downloads from Sonarr, Radarr and your torrent client, on port 7428. Works with YAMS. Asked for in Umbrel's app-request thread.
- **New app: Qdrant 1.20.3**, a vector database for AI search, on port 7429, protected by an API key shown on its App Store page. Asked for on umbrel-apps (#4229).
- **New app: LiteLLM 1.112.2**, one OpenAI-compatible API in front of Ollama and 100+ AI providers, on port 7430. Asked for on umbrel-apps (#5605).
- All five install and run on amd64 and arm64.

## Canopy (28 November 2026)
Four apps Umbrel users asked for that aren't in Umbrel's own store:
- **New app: TeslaMate 4.5.0**, a data logger for your Tesla with 24 Grafana dashboards for drives, charging, efficiency and battery health, on port 7419 (dashboards on 7423). Asked for on umbrel-apps (#481).
- **New app: Metabase 0.65.7.4**, charts and dashboards from your databases without code, on port 7417. Asked for in Umbrel's app-request thread.
- **New app: Unmanic 0.4.1**, which converts and shrinks your media library in the background (for example to H.265), on port 7418. It sees your Downloads folder, so it works on YAMS libraries. Asked for on umbrel-apps (#806).
- **New app: UniFi Network 10.6.109**, the controller for Ubiquiti access points, switches and gateways, on port 7422. Devices check in on port 8080. Asked for in Umbrel's app-request thread.
- All four install and run on amd64 and arm64.

## Grist 1.7.22-1 (23 November 2026)
- **Fixed:** on some machines (seen on arm64), Grist's check for its formula sandbox could hang, so Grist never started. The check now gives up after 30 seconds and Grist starts without the sandbox.
- Grist and Listmonk now show screenshots on their Umbrel App Store pages.

## Canopy (23 November 2026)
- **New app: Grist 1.7.22**, spreadsheets that work like a database (an Airtable alternative), on port 7416. It opens behind your Umbrel login with no separate account, and runs formulas in Grist's gVisor sandbox when your Umbrel supports it.
- **New app: Listmonk 6.2.0**, newsletters and mailing lists (a Mailchimp alternative), on port 7415. Sign in with the username and password shown on its App Store page.
- Both were asked for in Umbrel's app-request thread and aren't in Umbrel's own store.

## Canopy (18 November 2026)
- **Screenshots in the App Store:** YAMS, Bigcapital, Gatus and RustFS now show a screenshot gallery on their Umbrel App Store pages, like the official store's apps.

## Bigcapital 0.25.45-2 (November 2026)
- The app's terminal now opens Bigcapital's server (with its command-line tools) instead of the web proxy.

## Bigcapital 0.25.45-1 (November 2026)
- **Fixed:** sign-up and sign-in failed with a stuck spinner. Redis ran as root but couldn't save to its data folder on Umbrel, so it refused writes and Bigcapital's server answered every request with an error. Redis now runs as Umbrel's user, like the file storage already did. There's no default login: your first visit shows sign-up.

## Canopy (13 November 2026)
- **New app: Bigcapital 0.25.45**, open-source accounting, invoicing and inventory for small businesses (a self-hosted QuickBooks/Xero alternative), on port 7414. Not on any other Umbrel store.

## YAMS 1.5.3 (November 2026)
- **Fixed:** the home-screen widgets still showed only dashes. umbrelOS converts the `refresh` time in every widget update and fails the widget when it's missing; YAMS now sends it. (1.4.5 fixed how umbrelOS reaches the widgets; this fixes what it does with the answer.)

## Canopy (November 2026)
- **New app: Gatus 5.38.0**, an uptime monitor and status page, on port 7413 ([#9](https://github.com/Deepshah0308/canopy-umbrel-store/issues/9)). The other Umbrel package is on 5.13.
- The website and `apps.json` now show each app's port ([#3](https://github.com/Deepshah0308/canopy-umbrel-store/issues/3)).
- README and docs: a short troubleshooting section for the common first-week problems ([#4](https://github.com/Deepshah0308/canopy-umbrel-store/issues/4)).

## YAMS 1.5.1 (November 2026)
- **Fixed:** for people who moved from the old YAMS store, Prowlarr could keep two FlareSolverr entries pointing at the old app, and Prowlarr's "names must be unique" rule made every repair fail, so Cloudflare-protected indexers never worked. YAMS now removes the duplicate and re-points FlareSolverr within 10 minutes (or right away with **Quick fixes → Connect Prowlarr to your apps**).
- **Fixed:** the **Open Seerr** button overlapped Seerr's switch.

## YAMS 1.5.0 (November 2026)
- **Search through the VPN:** a switch under **VPN check** sends Prowlarr's indexer searches and FlareSolverr through the VPN, for internet providers that block indexer sites ([#11](https://github.com/Deepshah0308/canopy-umbrel-store/issues/11)). If the VPN drops, searches pause instead of going around it.

## YAMS 1.4.6 (November 2026)
- Jellyfin can use your Umbrel's graphics card for hardware transcoding on umbrelOS 2.1 or newer ([#5](https://github.com/Deepshah0308/canopy-umbrel-store/issues/5)).

## YAMS 1.4.5 (November 2026)
- Fixed the home-screen widgets showing only dashes, and Umbrel's terminal failing with "container is not running".

## RustFS (October 2026)
- **New app: RustFS 1.0.3**, fast S3-compatible object storage. Web console on port 7411, S3 API on 7412. Each Umbrel gets its own secret key; the other Umbrel package is on 1.0.0-alpha.71 with a key shared by every install.

## Canopy (October 2026)
The YAMS store became **Canopy**, a store for apps Umbrel doesn't have yet, kept on their latest versions.
- **10 new apps:** Netdata, JDownloader 2, openHAB, SiYuan (all badly out of date elsewhere), plus linkding, Miniflux, NZBGet, Feishin, ByteStash and Mylar3 (on no other Umbrel store).
- **Daily update bot:** finds new releases, checks they run on amd64 and arm64, installs each one the way umbrelOS does, and ships it, or opens a pull request for major versions and failures.
- **Store checks** on every pull request: store rules, pinned images, both CPU architectures, no port clashes with Umbrel's official store or popular community stores, no duplicates of official apps, and an install test for each changed app.
- New website with every app's current version.

## YAMS 1.4.0
- **Extras:** Seerr, Lidarr, Recyclarr, Unpackerr and Decluttarr, each switched on from the dashboard and connected automatically. Off, they use almost no memory.
- **Fixed:** Sonarr and Radarr refused to save qBittorrent while the VPN wasn't set up yet, so new installs could end up without a download client. It's now saved switched off and switched on as soon as qBittorrent runs.
- Restoring a backup from the old `yams-media` app re-points Bazarr, Prowlarr's FlareSolverr and every other connection at the new containers.
- First-run setup, the 10-minute checks and Quick fixes no longer race each other into duplicate entries.
- App id is now `canopy-yams` (store id `canopy`). Back up, uninstall the old YAMS, install from Canopy and restore.

## 1.3.0
- **Security hardening.** The media apps moved to a private network other Umbrel apps can't reach. The dashboard's controls are only served to the router (behind your Umbrel login), and every command must come from the dashboard page, blocking cross-site requests. Security headers on every page.
- **Change password** updates Jellyfin, qBittorrent, Sonarr and Radarr together. The password is hidden on the dashboard until you press **Show**.
- A secret scan in the test suite fails the build if a password, VPN key or API key is ever committed.
- **Update apps yourself.** The dashboard checks Docker Hub for newer versions and updates every app with one click, or automatically each week. It backs up your settings first and rolls back any app that won't start.
- **Quick fixes:** connect Prowlarr or qBittorrent to Sonarr and Radarr, fix library folders, rescan Jellyfin, search for missing episodes and movies, reconnect the VPN, or fix everything at once.
- Prowlarr is now linked to Radarr as well as Sonarr, using each app's own form, and the links are re-checked every 10 minutes.
- GitHub Pages install guide, contributing guide, automated tests and CI.

## 1.2.2
- Sonarr and Radarr reliably get qBittorrent as their download client, re-checked and repaired every 10 minutes.

## 1.2.1
- Fixed qBittorrent failing to start ("unable to exec /app/qbittorrent-nox").

## 1.2.0
- Backups, like `yams backup`: on demand or automatic, with one-click restore.

## 1.1.0
- Logs, restart and VPN check for every app; update check; download list; home-screen widgets.
- qBittorrent waits for the VPN tunnel itself rather than gluetun's health check.

## 1.0.1
- New app icon. qBittorrent is pulled from Docker Hub.

## 1.0.0
- First release.
