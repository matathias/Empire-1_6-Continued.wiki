This page gives light development details for this fork of Empire, a mod for the Rimworld colony-sim video game.

# Branches
- **main**: based on the [main branch of littlertom's Empire repo](https://github.com/littlertom/Empire-1_6-Continued/tree/main), as of Jan 09 2026. Contains a handful of personal changes and fixes. Not intended for or written for public use.
- **merge-personal-changes**: based on the [main-pre-taxfix branch of littlertom's Empire repo](https://github.com/littlertom/Empire-1_6-Continued/tree/main-pre-taxfix). Combines my personal changes with the newest changes to Empre. Not intended for or written for public use
- **development**: also based on main-pre-taxfix, but with actual code contributions in mind. Intended to be used as a personal branch for testing changes that could potentially be merged into the main branch of the main repo, after the upcoming update
  - **dev-directory-rearrange**: rearranges the mod directory to put the binary in 1.6/assemblies, move the source code into a top-level Source directory, and move Defs, Textures, and Languages out of the Common directory.
    - **dev-dir_rearr-construction_desc**: changes the description of under-construction buildings in the build menu to show what building is under construction
    - **dev-dir_rearr-xenotype_menu**: adds a "Disable All Non-Baseliner" option to the Xenotype menu in the Faction Customization window. Intended to reduce clicking for modlists with many xenotypes. Potential future plan: change the xenotype menu to be a new window where each Xenotype can be checked/unchecked, instead of using a float menu.
    - **dev-dir_rearr-bugfix_tickinterval**: Fixes a bug where if empire faction creation is put off for a while, then once it's created, the player gets bombarded with a ton of taxes and events for the time that the faction didn't exist (Note: this bug is caused by code that accounts for time skipping. This isn't a normal Rimworld feature, and it doesn't seem like an Empire feature, so I'm not sure why this code even exists. Seems like it might be here to account for Empire's own debug actions, but it seems a little iffy to alter production code just to account for debugging in this way)
    - **dev-dir_rearr-settings_refactor**: A branch to refactor the FactionColonies and FactionColoniesMod classes, with the aim of pulling non-settings functions into their own utility classes, and referencing the class directly for settings values instead of hitting the LoadedModManager.
      - **dev-dir_rearr-set_ref-settlement_resource_defs**: A branch to rework settlements and resources to be defined through XML defs, with the hope of making them more easily extensible.
  - **dev-ui_rework**: Rework some of the UI, namely the settlement window.
  - **dev-caching_and_xenotypefilter**: Use more caching to improve performance, and improve the xenotype filter
  - **dev-UI_main_tab_rework**: Started as a rework of the main tab window, ended up including numerous fixes and reworks, including redoing the military windows and reworking the road builder to use an MST

# Ideas & Plans
Just listing here a couple of ideas that I hope to tackle eventually, with the aim of merging to the main mod, or for personal use otherwise.
## Major Changes
- **Settings refactor.** Move most of the helper-style functions in the FactionColonies class to their own static class, then use FactionColonies (as a ModSettings subclass) to store settings info. Refer to how I handle settings in my [GravLaunch Startup mod](https://github.com/matathias/GravshipLaunchWindup/blob/master/Source/GravshipLaunchWindup/Settings.cs). This would not require redoing the settings window itself, just moving some of the code and fields around.
  - Potential Benefits:
    - Easier/more performant access of settings fields: can get the field by referencing the class directly, instead of constantly having to pull the settings out of the LoadedModManager. Would reduce or eliminate the need for manual saving/writing, which can mitigate or eliminate bugs like the 1-day-tax interval bug.
    - Can also use this as an opportunity to refactor logging, to make debug/verbose logging toggleable in the settings
  - Potential drawback:
    - Is a refactor. Would break save compatibility, and comes with all of the bug risk inherent in refactoring code.
- **Make Settlements and Resources into Defs.** Currently Empire Settlements and Resources are entirely hard-coded. This gives them a certain amount of inflexibility: adding or even just tweaking functionality *requires* adding code and re-compiling. This can be especially troublesome for mod add-ons.
  - Potential Benefits:
    - Turning Settlements and Resources into Defs could make them more extensible and add-on friendly. They could also be more easily tweaked for game balance without having to recompile the entire binary. (And thus more easily patched by sub-mods, too).
    - Using Defs could be a good foundation for creating specialized settlement types, similar to Vanilla Outposts Expanded
  - Potential drawbacks:
    - Is a refactor. Would break save compatibility, and comes with all of the bug risk inherent in refactoring code.
- **Settlement Window Rework.** Just a general reworking of the UI to make it easier to use and to make certain information more clear, like how many workers have been allocated/are left over, or the full math behind resource production (currently, some math is hidden from the player, and there is no indication of exactly how much resource per worker you get. You have to do that math yourself). Could also implement some of the features present in an old screenshot on the discord server from 2022, showing a prior attempt at a settlement window rework.
  - Potential Benefits:
    - Improved UI makes for a better experience all around
    - Reworking the window could give room for deepening some of the tax, tithe, or building systems
  - Potential drawbacks:
    - Inevitably requires a lot of UI code changes, which are pretty fiddly. UI is also somewhat subjective, so what "improved UI" actually means is kinda *shrug*. I know what *I* want, but I don't know if other people want that
  - Other notes:
    - If go through with the settlement and resource def changes, then *some* amount of reworking of the settlement window will be necessary anyways
## Minor Changes
- Make merchant caravan pawn generation respect the faction's xenotypes