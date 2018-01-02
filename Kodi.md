## Distro

- [OSMC](https://osmc.tv)
  - [installation video](https://www.youtube.com/watch?v=DROV2wVdvQg)
- [LibreElec]()

## Hostname

In addition to accessing by IP, it will make a `.local` address you can connect to over SSH, VNC, HTTP, etc. The default would be `osmc.local`.

This can be changed "in the usual way", ie edit `/etc/hostname`, and restart.

## SSH

The default username / password is `root`/`libreelec`

## Server setup

Some random things to do once it's up and running:

- [Install VNC](https://discourse.osmc.tv/t/howto-install-a-vnc-server-on-the-raspberry-pi/1517)
- [Change default user password](https://discourse.osmc.tv/t/change-username-and-password/1021/8)
- `sudo apt-get install screen vim`
- [Setup VNC server on Kodi using Raspberry Pi3](https://mrmodder.com/setup-vnc-server-on-kodi-using-raspberry-pi3/)

## Kodi setup & automation

- [use jsonrpc to repeat video](https://forum.kodi.tv/showthread.php?tid=157982)

## CEC debugging

Not that I got it working reliably for turning off...:

- http://kodi.wiki/view/Raspberry_Pi_FAQ#TV_is_not_detected_unless_powered_on_first
- https://raspberrypi.stackexchange.com/questions/8698/how-can-my-raspberry-pi-turn-on-off-my-samsung-tv
- https://community.home-assistant.io/t/turning-a-tv-on-off-via-kodi-cec-libreelec-no-hass-device-attached/5944

## Addons

- [Youtube](https://kodi.tv/addon/plugins-video-add-ons/youtube)
- [AppTV UI Sounds](https://kodi.tv/addon/gui-sounds/apptv-ui-sounds)
- [script.json-cec](https://github.com/joshjowen/script.json-cec)
- [kodi.screensaver.pimon](https://github.com/timker/kodi.screensaver.pimon)

## Skins

[Browse skins](http://xbmc-skins.com/skins/versions/v17-krypton-43)

Several of these don't support mouse support, which is annoying over VNC. Many also have big images for background, which again, is annoying over VNC.

"Box" is pretty minimal, supports mouse, and doesn't take too long to view over VNC