## Naming conventions

Having a Room contain a Light with the same name will cause a little confusion in entities. if you have `Deck` room with `Deck` light, this will result in two entities:

- `light.deck`
- `light.deck_2`

One of them is the Room, and one is the Light, but who knows which one is which?

## Alexa Integration

Once you've pressed the button on the Hue Bridge when discovering with Alexa, it will always remember it, even if you try to Forget All, and re-Discover.

The only way to forget it permanently is to do a Factory Reset, which would require setting up all lights, rooms, scenes anew.
