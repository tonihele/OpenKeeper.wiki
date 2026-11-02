# Bugs

1. Due to a bug in the main game, the hero stone bridge was built the same way like the wooden bridge (which led to a wrong arrangement of the arches) [More Info & Screenshot](https://github.com/tonihele/OpenKeeper/pull/75#issuecomment-127011260)

1. If digging a tile is canceled in the moment imps try to dig it, the imps bug out while trying to reclaim it. They rotate 90 degrees back and forth, which looks like a dance. Reclaiming takes way longer but also brings more experience points (good if you want to level up the imps)

# Trivia

This section is more like a list of things we found so far hidden in the game.

1. The 3d background in the main menu is actually a Dungeon Keeper 2 map! It can be accessed via the `-level FrontEnd3DLevel` parameter. [More Info & Screenshots](https://github.com/tonihele/OpenKeeper/issues/5#issuecomment-70713709)

2. An experimental bumpmapping option was implemented. The water looks butt-ugly. [More Info & Screenshots](https://github.com/tonihele/OpenKeeper/issues/60)

3. There are several unused textures, models and screenshots (propably taken in mid-development).
  * Several template textures for the campaign level selection
  * Developer Screenshots ([Screenshot](https://raw.githubusercontent.com/ufdada/dk2-tools/master/Screens/dev-screens.PNG)):
    * A screenshot of the level selection in development (textures not final, no secret levels)
    * A screenshot of the main menu without text
    * Several screenshots of the models used for the mpd progress 
  * The mpd level selection should have been the same way as the campaign (a table with models to click). The models are still there, but unfinished.[Screenshot of all parts put together](https://raw.githubusercontent.com/ufdada/dk2-tools/421dc4dd8408c167c1781fb92c09811d3a7da419/Screens/mpd_maps.png). The MPD Table would've been placed behind the Jail (there is a Camera Transition going there). Also with camera paths to Main menu, Multiplayer and Options.
  * A huge amount of Dungeon Keeper I sprites (238 to be exact) with some weird placeholder icons (like hand drawn numbers) are still there
  * A *.psd (Adobe Photoshop) file for the title screen (although it seems it was just for adding the mature logo)
  * Placeholder graphics for the main menu controls (slider, button, etc.) [compilation of all controls](https://raw.githubusercontent.com/ufdada/dk2-tools/master/Screens/dev-controls.PNG)
  * Remains of a 2d menu, which was probably meant for older computers, the parameter ingame still exists but it shows only a black screen. [Screenshot of the campaign map put together](https://raw.githubusercontent.com/ufdada/dk2-tools/421dc4dd8408c167c1781fb92c09811d3a7da419/Screens/2d-map-normal.png)
  * A Torture chamber model called "torture_pendulum" [Screenshot](https://raw.githubusercontent.com/ufdada/dk2-tools/421dc4dd8408c167c1781fb92c09811d3a7da419/Screens/torture_pendulum.png). Since there a sound files containing FE in its name (for FrontEnd) it could even mean that this was a model for the main menu.

4. The multiplayer was going to have clan support and matchmaking. Both were scrapped but the translations can still be found in the text files.

5. The gui should have had an expert mode, which probably should unveil things like the number of creatures for every task (training, torture and so on..). The icons can still be found in the assets.

6. There are text and spech files as well as effects and a map thumbnail for a gokart mode. The text/speech files are kind of like rally instructions (sharp corner left, over lava etc.). The map would have looked like this (reconstruced of the map thumbail):
<img width="1054" height="1053" alt="grafik" src="https://github.com/user-attachments/assets/e39f7aed-112f-4b3f-99b7-8e19481de706" />
Maybe because of the small size and tight corridors it was removed from the game. There was no working code find in the current 1.70 game executable.
