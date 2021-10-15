Goal of this tutorial is to get a developer setup and run wargus without installation.

Get current building information from the  maintained Travis CI build file:
.travis.yml

So first install the dependency packages for building (tested on Ubuntu 20.04 and RetroPie):

> sudo apt-get install python3 python3-pip cmake libsdl2-dev libsdl2-mixer-dev libsdl2-image-dev liblua5.1-0-dev libtolua++5.1-dev libtolua-dev libtheora-dev libvorbis-dev libogg-dev libmng-dev libpng-dev zlib1g-dev

clone the stratagus source on change to this folder

> cmake CMakeLists.txt
- check if the needed switches are activated (-D) otherwise run again with the needed switches
- -DENABLE_DEV=ON is helpful in case you provide bug reports (but please note the binary is then stratagus-dbg instead of stratagus
> make

clone the wargus source code and change to this folder

> cmake CMakeLists.txt -DSTRATAGUS=/path/to/binary/stratagus -DSTRATAGUS_INCLUDE_DIR="/path/to/folder/stratagus/gameheaders"
- in case you activated stratagus debug options -DENABLE_DEV=ON please use stratagus-dbg binary
- insert in -DSTRATAGUS_INCLUDE_DIR the correct folder to your stratagus gameheaders fir
> make



