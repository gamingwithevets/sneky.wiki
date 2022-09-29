This page lists some game features, as of v1.3.0-dev3.

# Debugging Features
To unlock these features, the player must unlock De Snake Mode first by getting the Ultra Instinct form in Ultimate Snake mode.

## Turbo Mode
Holding down the Turbo mode key *(default: LEFT CTRL)* will instantly bring Sneky to 100% speed. In Angry Apple mode, Turbo mode brings Sneky and the Angry Apple's speed to 33.33%.

Turbo mode *cannot* be activated if the speed is already at 100% or over 33.33% for Angry Apple mode. *(planned; not fully added to the game)*

## AI Snake
Pressing the AI Snake key *(default: X)* will turn on AI Snake mode. In this mode, Sneky will control himself. He's not that good, but he gets the job done. A red square will also appear above the apple Sneky is targeting. Pressing the AI Snake key again will disable AI Snake mode, allowing the player to regain control of Sneky.

In Angry Apple mode, AI Snake mode is disabled, as Sneky is *already* controlling himself.

If AI Snake mode is activated at 100% speed, the "cheater" flag is set, which disables saving the high score, as that counts as "not playing the game yourself".

# Miscellaneous
### Dark Mode
Dark mode is a reference to the "dark mode vs. light mode" debate. It even uses the color from Discord's dark mode.

### Legacy Experience
The legacy experience makes the game look and feel of [the original Sneky prototype build](../../../sneky-og). This can be combined with dark mode to create the best play experience.

### Key Rebinding
Key rebinding or key remapping is a very rare feature in Pygame games and is in itself a reference to the same feature in lots of popular games.

In Settings > Controls, the player can find all the keys that can be remapped. The player can remap the keys at will, but control key binds cannot conflict which each other. *(planned; not implemented)*

### Holidays
Sneky has "holidays" which are activated based on the date.  For example, on January 19 the "GWE's birthday" holiday is activated.  
Holidays can control the game splashes and themes (see below).

The default holiday is "no holiday", which is when the date doesn't correspond to any holiday. The default holiday can be changed in the source code.

#### Splashes
Splashes are obviously a reference to [*Minecraft*](https://minecraft.net). The splashes appear based on RNG and the current holiday (see below).

There are two splash lists used: global splashes and holiday splashes. The global splashes can always appear regardless of holiday, while the holiday splashes are based on holidays. If there is no holiday, only one placeholder holiday splash is used: `8 ERROR.`, which is a reference to [some error messages in the original *Pokémon* Generation I games](https://bulbapedia.bulbagarden.net/wiki/Error_message#Error_codes).

#### Themes
Every time you load up Sneky, it checks the holiday to load a fitting theme. For example, on December 24th, the "Christmas" holiday is activated so Sneky loads the Christmas theme.  
Themes can change the look and feel of the game and can even change gameplay.