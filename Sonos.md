## Tasks

- [Rename Rooms](https://en.community.sonos.com/controllers-software-228995/rename-rooms-42273)

## Networking

If using Unifi, make sure to allow multi-AP multicast:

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