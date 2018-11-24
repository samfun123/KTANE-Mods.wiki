# Features
* Picks the smallest case that fits the number of modules on the bomb.
* Adds a new modes to solve bombs: Time Mode and Zen Mode. See the [Modes](#Modes) section below.
* Adds two separate HUDs, one showing the bomb status and the other showing edgework.
* Allows the player to hide table of contents entries in the Mission Binder. See the [HideTOC](#Settings) setting.
* Adds the ability to turn the Mods Only key on by default.
* Fixes the URL that the module Foreign Exchange Rates uses since the old one no longer works.
* Adds the ability to instantly skip the gameplay loading screen.
* Sets the fade time to be the same between scenes.
* Adds logging for Probing.
* Fixes Word Scramble so that the word "papers" is accepted.
* Removes the maximum time limit in the freeplay briefcase.
* Makes the minimum number of modules in the freeplay briefcase to 1.
* Centers the status lights on modules.

# Settings
The settings can be found in a file called "TweakSettings" in your "Modsettings" folder.
* **FadeTime** (Default: `1`) - The number seconds should it take to fade in and out of scenes. If the is negative then the game default's will not be changed.
* **InstantSkip** (Default: `true`) - If the gameplay loading screen be skipped as soon as possible.
* **BetterCasePicker** (Default: `true`) - If the smallest case that fits should be picked instead of a random one.
* **EnableModsOnlyKey** (Default: `false`) - Turns the Mods Only key to be on by default.
* **FixFER** (Default: `false`) - Changes the URL that is queried by Foreign Exchange Rates since the old one is no longer operational. See the module’s [manual](https://ktane.timwi.de/HTML/Foreign%20Exchange%20Rates.html) for the new URL.
* **BombHUD** (Default: `false`) - Adds a HUD in the top right corner showing information about the currently selected bomb.
* **ShowEdgework** (Default: false) - Adds a HUD to the top of the screen showing the edgework for the currently selected bomb.
* **HideTOC** (Default: `[]`) - Hides table of contents entries that match the specified patterns. Patterns can use an * to match any number of characters and a ? to match any single character. The pattern must match the whole entry and is case-insensitive. Patterns must be comma separated. Example:
```json
{
    ...
    "HideTOC": [
        "Probing",
        "Hexi*",
        "*Translated*"
    ]
    ...
}
```
* **Mode** (Default: `"Normal"`) - Sets the mode for the next bomb. Acceptable values are "Normal", "Time" and "Zen". The [Bomb Creator](https://steamcommunity.com/sharedfiles/filedetails/?id=1224340893) mod allows you to change the current mode. See the [Modes](#Modes) section below.

**NOTE:** If you enable BombHUD, ShowEdgework or use a Mode other than Normal you won't be able to set records on leaderboards or change your stats.

# Modes
* **Time Mode** is a different way to solve bombs that gives you time as you solve modules. When you solve a module it's point value is multiplied by the multiplier and then that number of seconds is added to your timer. As you solve modules your multiplier goes up with each solve, but if you get a strike your multiplier is reduced and you lose a percentage of your time.
* **Zen Mode** is another way to solves bombs in which strikes never explode the bomb and the timer counts up instead. You can configure it so that if you get a strike the timer speeds up and/or it gives a time penalty. You can use this mode to practice or to race against someone else to see who can solve a bomb faster.

# Mode Settings
The settings for all the modes are found in a file called "ModeSettings" in your "Modsettings" folder.
An [editor](https://ktane.timwi.de/More/Mode%20Settings%20Editor.html) has been created so you can modify this file easily. It contains the following settings:
* **TimeModeStartingTime** (Default: `5`) - The number of minutes on the timer when you start a bomb.
* **TimeModeStartingMultiplier** (Default: `9`) - The initial multiplier.
* **TimeModeMaxMultiplier** (Default: `10`) - The highest the multiplier can go.
* **TimeModeMinMultiplier** (Default: `1`) - The lowest the multiplier can go.
* **TimeModeSolveBonus** (Default: `0.1`) - The amount added to the multiplier when you solve a module.
* **TimeModeMultiplierStrikePenalty** (Default: `1.5`) - The amount subtracted from the multiplier when you get a strike.
* **TimeModeTimerStrikePenalty** (Default: `0.25`) - Percent of the time subtracted when you get a strike.
* **TimeModeMinimumTimeLost** (Default: `15`) - Lowest amount of time that you can lose when you get a strike.
* **TimeModeMinimumTimeGained** (Default: `20`) - Lowest amount of time you can gain when you solve a module.
* **ZenModeTimePenalty** (Default: `0`) - The base amount of minutes to be penalized for getting a strike.
* **ZenModeTimePenaltyIncrease** (Default: `0`) - The number of minutes to add to the penalty each time you get a strike after the first.
* **ZenModeTimerSpeedUp** (Default: `0.25`) - The rate the timer speeds up when you get a strike. For example, if this value is 0.25 then the timer speeds up to 1.25x for the first strike, 1.5x for the second, etc.
* **ZenModeTimerMaxSpeed** (Default: `2`) - The maximum rate the timer can be set to. For example, 2 is twice as fast as the normal timer.
* **ComponentValues** (Default: `{}`) - The point value for each module specified by its module ID.
```json
{
    ...
    "ComponentValues": {
        "MemoryV2": 5.0,
        "HexiEvilFMN": 7.0,
        "SkewedSlotsModule": 10.0,
        "CheapCheckoutModule": 12.0
    }
    ...
}
```
* **TotalModulesMultiplier** (Default: `{}`) - The bonus points awarded for solving a module. This value is multiplied by the number of modules on the bomb. This feature is especially suitable for modules like Forget Me Not or Souvenir.
```json
{
    ...
    "TotalModulesMultiplier": {
        "MemoryV2": 0.5,
        "HexiEvilFMN": 1.5
    }
    ...
}
```