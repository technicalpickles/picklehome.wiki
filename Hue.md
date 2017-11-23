## Naming conventions

Having a Room contain a Light with the same name will cause a little confusion in entities. if you have `Deck` room with `Deck` light, this will result in two entities:

- `light.deck`
- `light.deck_2`

One of them is the Room, and one is the Light, but who knows which one is which? To avoid this, it's best to prefix lamp names with the room they are in, so they can be individually addressed, and include a 'light' or 'lamp'.

For the previous example, the room should be named `Deck`, and the light `Deck light`, which results in these entities:

- `light.deck` - the Hue room
- `light.deck_light` - the individual light

## Alexa Integration

Once you've pressed the button on the Hue Bridge when discovering with Alexa, it will always remember it, even if you try to Forget All, and re-Discover.

The only way to forget it permanently is to do a Factory Reset, which would require setting up all lights, rooms, scenes anew ([reference](https://www.reddit.com/r/amazonecho/comments/3p05nj/how_can_i_disconnect_my_hue_bridge_from_my_echo/)).

## Utilities

[iConnectHue](http://iconnecthue.com/):

> Philips Hue lights are more fun with iConnectHue – the best iPhone- and iPad app to manage your Hue-Lights. Play with colors, effects and animations easy as pie! Enhance switches like Hue Tap, Hue Dimmer and Motion Sensor with multiple functions such as brightness, presets, switch on/off or even optional color-animations. iConnectHue can use intelligent timers to activate Hue-Lamps at sunrise, sunset or any defined time – you can even let a timer recognize if you are at home. A sleep timer is ready to go with just two taps! The group-feature comes in handy to organize multiple Hue-Systems. iConnectHue brings you an ultimate feature-set packed in a clean and intuitive interface to give you a fantastic user-experience with Philips Hue.
