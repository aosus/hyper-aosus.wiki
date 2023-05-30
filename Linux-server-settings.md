## Hyper-aosus

the main aosus server which hosts all main aosus websites and services:
- OS: Debian 11 Bullseye

## docker don't stop containers when daemon is updating
https://docs.docker.com/config/containers/live-restore/

## Tailscale setup

```
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --ssh
```

Then login from **the main Aosus account**

## Auto updates

### Debian

Debian auto updates have been setup to apply upgrades at 12AM UTC+3, which is 21:00 in UTC.

<https://wiki.debian.org/UnattendedUpgrades>

steps to setup upgrades at 21:00 UTC time:

\- sudo systemctl edit apt-daily-upgrade.timer

add this between the comment lines

```
[Timer]

OnCalendar=

OnCalendar=21:00

RandomizedDelaySec=0
```

\- sudo systemctl restart apt-daily-upgrade.timer

\- sudo systemctl status apt-daily-upgrade.timer

check when the services is going to be activated

then follow this guide:

<https://linuxiac.com/how-to-set-up-automatic-updates-on-debian/>

**add "Docker:${distro_codename}" and "Tailscale:${distro_codename}" to allowed origins to update docker and Tailscale**