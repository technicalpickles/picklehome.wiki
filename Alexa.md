## Routines

There seems to be a limitation on what Smart Home things you can control from a routine. Devices sure, but scenes, it seems only `ACTIVITY_TRIGGER` are controllable, not `SCENE_TRIGGER`

## Smart Home Groups

The [Alexa docs for creating smart home groups](https://www.amazon.com/gp/help/customer/display.html?nodeId=201749250) gives a good overview. Of particular interest:

- turn on a group with a single command
- add an echo to a group to make it smart enough so when that echo hears "turn off lights", only affects the group's lights

These groups can't exist without devices (ie you need at least 1 to create a group), which means "Forget All Devices" ends up removing all your groups

### Naming Conventions

Ideally, groups should have logical names of the rooms they are in, ie Kitchen, Media Room, etc. The problem is that most smart devices also call themselves the name of the room (ie lights in Media Room respond to Media Room Lights), and that names of groups AND devices must be unique. There's a few tricks for around this:

- use the Alexa to rename Echos so they include the name Echo in them (ie Kitchen Echo instead of Kitchen, or Nursery Echo Dot instead of Nursery)
- if the desired name is a device exposed by homeassistant, it's possible to adjust either the friendly name or the Alexa-expose named. In either case, the device can be suffixed with what it is, ie Media Room Lights instead of Media Room
- devices can be renamed from Alexa, and you can shuffle them around a bit. ie:
  - rename Kitchen to Kitchen Sonos
  - create group Kitchen

The downside to the last example is that "Forget All" devices is that you'd have to do the name shuffling again.

## Names to avoid

- Outside
  - ie don't name a light group "Outside", because then asking "alexa, what's the weather outside" will not work 😅 
  - alternative: exterior