[website](http://www.ibroadlink.com/rm/)

## Integration

- [Python library](https://github.com/mjg59/python-broadlink)
- [Home Assistant component](https://home-assistant.io/components/switch.broadlink/)

## Mobile App

You'll need to the mobile app to do an initial setup, and some maintenance. It's not a great app, so you will probably not use it aside from that.

### MAC address

You'd think this was printed on the label, but no.

Swipe to the left to show the Device List. The mac address is shown right there.

### IP address

Not in the mobile app. Figure it out from your router or `nmap -n -sn 10.0.0.0/24` (it will list vendor as Broadlink, fortunately) 😂 

### Firmware updates

There are periodically firmware updates, and they only can be done through the mobile app.

- Swipe left to show the device list
- Tap device
- If you haven't added any remotes, it may prompt you to do so now. Ignore and tap back if that's the case
- Tap the gear icon, then 'Device info'
- Tape 'Firmware update'

## Device IR Code Database

- https://irdb.globalcache.com/Home/Database
   - sign up for account
   - find your device
   - find codes you want
   - receive email with the codes
   - convert to [base64](http://tomeko.net/online_tools/hex_to_base64.php?lang=en1)