**WARNING: Due to Apple dropping OpenGL support rendering on macOS is currently unsupported. We still support UnitTests on macOS. The support will return with the new renderer implementation that is WiP right now.**

1. Fork necessary repositories:
    * Engine at https://github.com/KNTGPolygon/PolyEngine
    * Example projects at https://github.com/KNTGPolygon/PolyEngineExamples
2. Clone those repositories to your Mac
3. Install:
    * Xcode + command line developer tools
    * Homebrew from [here](https://brew.sh/index_pl).
4. Install following packages from homebrew:
    * pkgconfig
    * sdl2
    * qt5
    * assimp
    * freetype
    * libogg
    * libvorbis
    * bullet
    * libepoxy
    * cmake
5. Download Box2D from [here](https://github.com/erincatto/Box2D/releases/tag/v2.3.1) and install it:
    * `cd Box2D/Build`
    * `cmake -DBOX2D_INSTALL=ON -DBOX2D_BUILD_SHARED=ON -DBOX2D_BUILD_EXAMPLES=OFF ..`
    * `make`
    * `sudo make install`
6. Download SOIL from [here](https://github.com/kbranigan/Simple-OpenGL-Image-Library) and install it:
    * `make`
    * `sudo make install`
    * `sudo mkdir /usr/local/include/SOIL`
    * `sudo mv /usr/local/include/SOIL.h /usr/local/include/SOIL/SOIL.h`
7. Use cmake to create raw engine solution file or use `ProjectTool.py` script to create solution file for game project. That's it.

**TODO write `ProjectTool.py` script tutorial.**