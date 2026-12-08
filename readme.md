# Token Action HUD Shadowdark

> **Fork for Foundry VTT 14 and Shadowdark 4.x.** The original module is by [chrpow](https://github.com/chrpow/fvtt-token-action-hud-shadowdark), based on Larkinabout's work. If you like it, consider supporting the original author by purchasing one of their [Shadowdark products](https://lettersfromthedark.com/).

Target versions: Foundry VTT 14.370, Shadowdark RPG 4.1.2, Token Action HUD Core 2.1.2 (checked against their source code).

## Changes in 3.0.0
- Wands, scrolls and NPC spells work with the new Shadowdark 4.x data.
- Class abilities without a stat no longer break the HUD.
- Item, talent and feature cards, and light sources, use the 4.x system methods.
- Attack and spell bonuses come from the system, so talents and effects are included.
- Thrown melee weapons roll as ranged attacks.
- NPC attacks with double near or near line ranges are listed.
- An error in one section no longer hides the whole HUD.

Token Action HUD Shadowdark is a repositionable HUD of actions for a selected token.

This is an add-on module to [Larkinabout's Token Action HUD Core](https://github.com/Larkinabout/fvtt-token-action-hud-core/). 

# Current Features
- Make rolls directly from the HUD instead of opening your character sheet.
- Move the HUD and choose to expand the menus up or down.
- Unlock the HUD to customise layout and groups per user, and actions per actor.
- Add your own macros, journal entries and roll table compendiums.

# Help Wanted
- If you speak German, Finnish, French, Korean, or Swedish, I'd love if you could help localize the module. Just pick the appropriate .json file in the "languages" folder and provide a localization of the English string. Please double-check your terminology with the official Shadowdark FVTT localization at https://crowdin.com/project/foundryvtt-shadowdark
# Installation

1. On Foundry VTT's **Configuration and Setup** screen, go to **Add-on Modules**
2. Click **Install Module**
3. In the Manifest URL field, paste: `https://github.com/carloswithe/fvtt-token-action-hud-shadowdark/releases/latest/download/module.json`
4. Click **Install** next to the pasted Manifest URL

## Required Modules

**IMPORTANT** - Token Action HUD Shadowdark requires the [Token Action HUD Core](https://foundryvtt.com/packages/token-action-hud-core) module (2.1 or later) to be installed, along with the [socketlib](https://foundryvtt.com/packages/socketlib) module it depends on.

## Recommended Modules
Token Action HUD uses the [Color Picker](https://foundryvtt.com/packages/color-picker) library module for its color picker settings.

# Support

For a guide on using Token Action HUD, go to: [How to Use Token Action HUD](https://github.com/Larkinabout/fvtt-token-action-hud-core/wiki/How-to-Use-Token-Action-HUD)

For questions, feature requests or bug reports, please open an issue.
Issues specific to the Shadowdark Hud should be submitted [here](https://github.com/chrpow/fvtt-token-action-hud-shadowdark/issues).

Pull requests are welcome. Please include a reason for the request or create an issue before starting one.

# Acknowledgements

Thank you to the Community Helpers on Foundry's Discord who provide tireless support for people seeking help with the HUD.

# License

Token Action HUD Shadowdark is an independent product published under the Shadowdark RPG Third-Party License and is not affiliated with The Arcane Library, LLC. Shadowdark RPG © 2023 The Arcane Library, LLC.

This Foundry VTT module is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) and this work is licensed under [Foundry Virtual Tabletop EULA - Limited License Agreement for module development](https://foundryvtt.com/article/license/).
