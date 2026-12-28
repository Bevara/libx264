# libx264
This filter encodes a raw YUV420 video PID to H.264/AVC by calling libx264.

## Timestamps

The encoder makes no B pictures, so each output picture keeps the
presentation time of the decoded picture it encodes. A source whose MP4 edit
list skips the composition offset of its B pictures - what FFmpeg writes for
almost every H.264 or HEVC file with B pictures - reaches the encoder as a
negative delay on the pid. Since 1.0.11 that delay is applied to the
timestamps here, and the pictures it hides are dropped; until 1.0.10 it was
passed on, and the muxer applied it a second time after moving the first
decode time to 0, which cut the first pictures of the output (two, for three
B pictures).

## Rate control

By default the encoder keeps a constant quality (`crf`, 23), whatever the size
of the picture. A `bitrate` in kbit/s can be asked for instead. Until 1.0.14 it
aimed at 1000 kbit/s, and counted the duration of the pictures in the wrong
unit when the clock of the source was not the numerator of its frame rate, as
in Matroska and WebM: the video came out far too small or far too large.

## Requirements

[CMake](https://cmake.org/) is used as a build system. To install it, follow
[Debian build instructions](developing_in_debian.md).

[Emscripten SDK](https://emscripten.org/) is required for building
WebAssembly artifacts. To install it, follow the
[Download and Install](https://emscripten.org/docs/getting_started/downloads.html)
guide:

```bash
cd $OPT

# Get the emsdk repo.
git clone https://github.com/emscripten-core/emsdk.git

# Enter that directory.
cd emsdk

# Download and install the latest SDK tools.
./emsdk install latest

# Make the "latest" SDK "active" for the current user. (writes ~/.emscripten file)
./emsdk activate latest
```

## Building the accessor

```bash
# Setup EMSDK and other environment variables. In practice EMSDK is set to be
# $OPT/emsdk.
source $OPT/emsdk/emsdk_env.sh

# Assuming you are in the root level of the cloned repo :
emcmake cmake .
emmake make
```

Once built, you can use and distribute vorbis_1.wasm with your universal tags.

## Documentation

For more details, please visit our documentation at https://bevara.com/documentation/develop/.
