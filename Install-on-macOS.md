#### Build VLC

Follow the build instructions found at https://wiki.videolan.org/MacOSCompile.

#### Set library paths

The `LIBRARY_PATH` and `LD_LIBRARY_PATH` environment variables may have to be set in order to make the Go build tools aware of the location of the newly built `libVLC` shared library.
```bash
# Replace <VLC_BUILD_DIR> with the absolute path of the build directory created in the first step.
export LIBRARY_PATH=$LIBRARY_PATH:<VLC_BUILD_DIR>/vlc_install_dir/lib
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:<VLC_BUILD_DIR>/vlc_install_dir/lib
```