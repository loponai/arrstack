# SparkBox

**One command turns a NAS, a mini PC, a Linux machine, a Windows PC or a Mac into an automated home media server and private cloud, with the apps already connected to each other.**

SparkBox installs Jellyfin, Sonarr, Radarr, Prowlarr, Bazarr, Seerr and a downloader behind a VPN, plus 70+ other self-hosted apps, on hardware you already own. Then it does the part that normally takes a weekend: it connects the apps to each other, and you manage everything from one dashboard.

**Website, downloads and guides: [tomsparkbox.com](https://tomsparkbox.com)**

![SparkBox: an automated home media server in one command. Three dashboard themes shown side by side, with continue watching, recently added posters and app health](images/hero.png)

*Shown: the Theater theme, one of the dashboard themes that come with SparkBox Legend.*

## Install

On a Linux machine, a UGREEN NAS or a VPS:

```bash
curl -fsSL https://get.tomsparkbox.com/install.sh | sudo bash
```

On Windows 10 or 11, or on an Apple silicon Mac, use the installer from [tomsparkbox.com](https://tomsparkbox.com). The [install guide](https://tomsparkbox.com/docs) covers requirements and removal.

## What it sets up

### An automated media server

![What happens after someone clicks Request: Seerr takes the request, Prowlarr searches, qBittorrent or SABnzbd downloads behind a VPN, Radarr and Sonarr name and file it, Jellyfin plays it](images/how-it-works.png)

Someone in the house opens the request page, searches for a movie or a show and clicks Request. From there the apps pass the job along by themselves until it appears in Jellyfin with its poster, ready to play on a TV, a phone or a browser.

| App | Its job |
| --- | --- |
| Seerr | The request page for the household |
| Radarr and Sonarr | Track movies and shows, rename and sort the files |
| Prowlarr | Searches the sources you add |
| qBittorrent or SABnzbd | The downloader, running behind a VPN container (Gluetun) |
| Bazarr | Subtitles |
| Jellyfin, Plex or Emby | Plays your library on every device (Jellyfin gets the most automatic setup) |

Setting this up by hand means installing each app, then copying API keys, paths, ports and passwords between them until they all agree. SparkBox does that wiring for you. The first install takes about 5 minutes and the wiring takes 90 seconds to 3 minutes after that.

Full walkthrough: [How to set up an automated home media server](https://tomsparkbox.com/guides/automated-arr-stack).

What is still your job: adding at least one search source in Prowlarr, and what you put in your library. SparkBox provides no content and does not pick, name or recommend any source. Use it for content you are entitled to.

### The rest of a home server

More than 70 apps are one click each from the dashboard's App Store, for example:

- **Photos:** Immich, PhotoPrism
- **Files and documents:** Nextcloud, Syncthing, Paperless
- **Passwords:** Vaultwarden
- **Ad blocking for the whole network:** Pi-hole, AdGuard Home
- **Music, audiobooks and books:** Navidrome, Audiobookshelf
- **Smart home:** Home Assistant
- **Away from home access:** Tailscale

![The SparkBox App Store, where each app is turned on with a switch](images/app-store.png)

### One dashboard

![The SparkBox dashboard overview, showing app health, running containers and VPN status](images/dashboard-overview.png)

![Twelve of the SparkBox dashboard looks in a grid. SparkBox Legend comes with 13](images/looks.png)

The dashboard shows what is running and what is healthy, installs and removes apps, applies updates and runs backups. SparkBox connects the apps, backs them up and keeps them updated.

## Where it runs

SparkBox runs on mainstream Linux with Docker. The installer detects the distribution family and uses its own package manager.

- **Debian family:** Debian, Ubuntu, Linux Mint, Pop!_OS, and UGOS Pro on a UGREEN NAS
- **RHEL family:** Fedora, RHEL, CentOS, Rocky, AlmaLinux, Oracle Linux, Amazon Linux
- **Arch family:** Arch, Manjaro, EndeavourOS, ArcoLinux, Garuda
- **Windows 10 (version 2004 or newer) and Windows 11:** the Windows installer runs SparkBox inside WSL2
- **Apple silicon Macs (macOS 13 or newer):** the Mac installer runs SparkBox in a private Linux virtual machine

For the media server, plan on 8 GB of memory or more, and 16 GB if the same machine also runs a photo library.

## What it is not

Said plainly, because the wrong tool wastes your evening:

- It is **not a NAS operating system**. It does not manage RAID, ZFS or Btrfs, and it does not provide SAMBA or virtual machines. Your existing system keeps handling storage. If you want RAID or virtual machines managed from a GUI, look at ZimaOS, TrueNAS or Unraid.
- It does **not replace what is already on the machine**. It installs next to it, and `sudo sparkbox uninstall` removes it and keeps your files.
- It is **not a Docker replacement** or a general container manager.
- It is **not the largest app catalogue**. The catalogue is curated on purpose.

If your question is "what is the easiest way to self-host on a machine I already own, without wiping it", that is what SparkBox is for. If you want the most configurable option, or the building is the hobby, build it by hand. The guide above has a section on when that is the better choice.

## Free and paid

The core software and the app catalogue are free to install and run. **SparkBox Legend** is an optional one-time purchase that adds SparkBox Media (one built-in media engine in place of several separate apps), Tom AI (an assistant in the dashboard that inspects your own server, proposes a repair and checks the result after you approve it), the phone app and more. Details: [tomsparkbox.com/backer](https://tomsparkbox.com/backer).

## Help

- [Guides](https://tomsparkbox.com/guides/): more than 240 setup and troubleshooting guides, including fixes for Jellyfin, Sonarr, Radarr, Prowlarr, qBittorrent, Plex, Immich and Nextcloud that apply to any setup, not only SparkBox
- [Community forum](https://demox.world/d/sparkbox): where questions are answered
- [Changelog](https://tomsparkbox.com/changelog): every release

Comparisons:

- [SparkBox vs HolyArrs](https://tomsparkbox.com/guides/sparkbox-vs-holyarrs)
- [Umbrel vs SparkBox](https://tomsparkbox.com/guides/umbrel-vs-sparkbox)
- [Alternatives to Sonarr and Radarr](https://tomsparkbox.com/guides/sonarr-radarr-alternatives)

## About this page and the code

This repository is the public page for SparkBox. It holds no source code, and SparkBox is not an open source project. SparkBox is a full time job, not a weekend project: it has had 1,200+ updates since April, a lot of them straight from people's bug reports and support tickets, and the troubleshooting knowledge built from those reports is our own. Keeping the code closed is what pays for that work. The apps it installs are the upstream projects, unmodified, and most of them are open source. The credit for those apps belongs to their maintainers.

SparkBox grew out of the manual Docker Compose stack from Tom Spark's video, which used to live in this repository. SparkBox now does that setup for you, so the manual files have been retired.

SparkBox updates are posted under [Releases](https://github.com/loponai/arrstack/releases). Questions and bug reports go to the [community forum](https://demox.world/d/sparkbox), so they get an answer.
