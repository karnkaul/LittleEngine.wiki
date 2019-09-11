## ThirdParty

`LittleEngine` depends on a handful of external libraries, some of which in turn have their own external dependencies, and the entire tree must be built/present for `LittleEngine` to be successfully configured and built.

### Dependency tree:
| **Project**         | **Win64**           | **Linux**         | **MacOSX**                |
| --------------------|---------------------|-------------------|---------------------------|
| **LittleEngine**    | physfs-static       | physfs-static     | physfs-static             |
|                     | sfml-audio          | sfml-audio        | sfml-audio                |
|                     | sfml-graphics       | sfml-graphics     | sfml-graphics             |
|                     | sfml-system         | sfml-system       | sfml-system               |
|                     | sfml-window         | sfml-window       | sfml-window               |
|                     | -                   | pthread           | -                         |
|                     | -                   | X11               | -                         |
|                     | -                   | Xrandr            | -                         |
| **PhysicsFS**       | -                   | -                 | IOKit.framework           |
| **SFML**            | flac                | flac              | FLAC.framework            |
|                     | freetype            | freetype          | freetype.framework        |
|                     | ogg                 | ogg               | ogg.framework             |
|                     | openal32            | openal32          | OpenAl.framework          |
|                     | vorbis              | vorbis            | vorbis.framework          |
|                     | vorbisenc           | vorbisenc         | vorbisenc.framework       |
|                     | vorbisfile          | vorbisfile        | vorsbisfile.framework     |
|                     | opengl32            | opengl32          | -                         |
|                     | gdi32               | X11               | -                         |
|                     | winmm               | Xrandr            | -                         |
|                     | -                   | udev              | -                         |
|                     | -                   | GL                | -                         |
