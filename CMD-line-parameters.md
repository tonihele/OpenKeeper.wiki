# Command line parameters
We plan to support the Dungeon Keeper II original command line parameters. The ones that make sense that is.
## Implemented parameters
* `-record <folder (optional)>`, streams the session to video and stores it to the specified folder. If no folder is specified, the video is stored to your home directory under `.OpenKeeper`
* `-level <level>`, loads the given level, the level must be in the DK II folder, and must not contain the file extension (i.e. `-level level1`)
* `-nomovies`, disables the intro movies (great when debugging)
* `-debug`, enables debug features (useful for developing)