<a target="_blank" href="https://www.amazon.com/gp/product/B078W1JVYK/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B078W1JVYK&linkCode=as2&tag=classactcompu-20&linkId=4a45850e2d2af2bf24becfd9326f3fda"><img src="https://images-na.ssl-images-amazon.com/images/I/51TaSsz8scL._SL1334_.jpg" title="Broadlink 2018 New RM33 RM Pro+ WiFi Smart Home Hub, IR RF All in One Automation Learning Universal Remote Control Compatible for Apple Android Smartphone (RM33 RM Pro+)"/></a><img src="//ir-na.amazon-adsystem.com/e/ir?t=classactcompu-20&l=am2&o=1&a=B078W1JVYK" width="1" height="1" border="0" alt="" style="border:none !important; margin:0px !important;" />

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