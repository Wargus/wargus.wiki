Goal of this tutorial is to get a developer setup and run wargus without installation.

# Prerequisites
## Building of stratagus
It is required to build stratagus first by following one of the following links

- [Building Stratagus on Linux](https://github.com/Wargus/stratagus/wiki/Building-on-Linux)

- [Building Stratagus on macOS](https://github.com/Wargus/stratagus/wiki/Building-on-macOS)

## Copy of the game WarCraft II
It is necessary to have either:
- The [GOG](https://www.gog.com/game/warcraft_2_battlenet_edition) edition of the game (highly recommended).
- The CD version of the game.


# Building of wargus
Clone the wargus source code and change directory

`git clone https://github.com/Wargus/wargus.git && cd wargus/`

Inside the folder run `cmake` with the following arguments:

`cmake CMakeLists.txt -DSTRATAGUS=/path/to/binary/stratagus -DSTRATAGUS_INCLUDE_DIR="/path/to/folder/stratagus/gameheaders"`
* `-DSTRATAGUS=/path/to/binary/stratagus` Is the path to the stratagus binary built from the source.
* Insert in `-DSTRATAGUS_INCLUDE_DIR` the correct folder to your stratagus gameheaders
* In case you activated stratagus debug options `-DCMAKE_BUILD_TYPE=Debug` please use stratagus-dbg binary

After this just run the `make` command

## Data extraction process for Warcraft II
Inside the wargus directory execute the `./wargus` command. Follow the dialog process and point to your Warcraft CD or folder.

## Running Wargus
Inside the wargus folder simply run the command `wargus`.

The default directory for data is `$HOME/.stratagus/data.Wargus` or `$HOME/.local/share/stratagus/data.Wargus`

