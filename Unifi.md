## Unifi Controller

This is how I was running the controller when I had it in docker (now it runs on CloudKey Gen2 Plus)

```yaml
unifi:
  image: jacobalberty/unifi:stable
  restart: always
  ports:
    - "8080:8080"
    - "8443:8443"
    - "6789:6789"
    - "3478:3478/udp"
    - "10001:10001/udp"
    - "1900:1900/udp"
```

## Map

Use the Map feature to place your devices to see your coverage, and place "virtual" devices to figure out how to fill out dead zones.

If you don't already have a floor plan, [magicplan](https://www.magicplan.app/) makes it easy to get started using just a smart phone. Note: you may need to pay a premium to be able to export it as an image to use with Unifi.

## Multicast

Some things really need multicast to work properly, like [[PlayStation]] remote play and [[Sonos]].

```
Disabling the Multicast Filter

From within the Unifi controller:

Click on the Settings gear icon on the lower left corner of the screen

Click on Wireless networks.

Click edit next to the network SSID  

Expand the Advanced Options section

5. Make sure "Block LAN to WLAN Multicast and Broadcast Data" is unchecked
 

Disabling the Multicast Filter Part 2 - "Auto-Optimize Network"

Since Version 5.10.12 The Unifi Controller has an new feature "Auto-Optimize Network" this feature
a ) Connects high performance clients to 5 GHz only for all Wi-Fi Networks &
b) Blocks multicast and broadcast traffic for high density Wi-Fi networks

This feature should be turned off when used with a Sonos system .
 
You can disable the Auto-Optimize Network feature under the site settings.

Settings > Site > Auto-Optimize Network
```

Courtesy of @fermion in from an exchange with Sonos support

## Resources

- [DuckDNS configuration on USG](https://community.ubnt.com/t5/UniFi-Wireless/DuckDNS-configuration-on-USG/td-p/1609888)
- [DNS based LetsEncrypt Certificates on Cloud Key](https://atomicit.ca/kb/articles/how-to-use-lets-encrypt-ssl-certs-with-unifi-cloud-key/)
- [Adding static DNS entries to USG](https://community.ui.com/questions/USG-static-host-record-in-DNS-forwarder/0b62ff8e-3fea-402a-9153-0df76f2b6de8)
- [UniFi - Introduction to Antenna Radiation Patterns](https://help.ubnt.com/hc/en-us/articles/115012664088)
- [UniFi - UAP Antenna Radiation Patterns](https://help.ubnt.com/hc/en-us/articles/115005212927-UniFi-UAP-Antenna-Radiation-Patterns)

