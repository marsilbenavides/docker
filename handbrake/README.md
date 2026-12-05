# HandBrake Build Environment

## Purpose
This workspace provides a Docker-based environment for building the HandBrake transcoder. The goal is to produce a standalone binary that can be extracted from the container, allowing for a portable build without needing the full build environment on the host machine.

## Design Choices
- **Base Image:** Debian Trixie (testing) is used to provide a modern set of build tools and libraries.
- **Optimization:** `CFLAGS` and `CXXFLAGS` are set to `-O3 -march=native` to ensure the resulting binary is highly optimized for the build machine's architecture.
- **Configuration Flags:**
    - `--enable-gtk`: Includes the GTK interface.
    - `--enable-x265`: Enables the x265 encoder.
    - Hardware acceleration (NVENC, NVDEC, QSV, AMF) is disabled to ensure compatibility across different hardware setups during the build phase.
- **Build Process:** The Dockerfile uses a multi-step configuration process to verify that all required libraries and features are correctly detected before starting the compilation.

## How to Build
To build the HandBrake binary, use the following command:

```bash
docker build --build-arg HANDBRAKE_GIT_URL=<URL> -t handbrake-builder .
```

## How to Extract the Binary
Once the build is complete, you can run the container and copy the binary out:

```bash
docker run --rm -v $(pwd):/output handbrake-builder cp /tmp/handbrake/bin/HandBrake /output/
```

## Desktop Integration
To set up the desktop shortcut, first create the directory and copy the logo:

```bash
mkdir -p $HOME/Programs/Handbrake
cp logo.png $HOME/Programs/Handbrake/
```

Then, create the GNOME desktop entry:

```bash
cat <<EOF > ~/.local/share/applications/Handbrake.desktop
[Desktop Entry]
Name=HandBrake
Type=Application
Exec=$HOME/Programs/Handbrake/ghb
Terminal=false
Icon=$HOME/Programs/Handbrake/logo.png
Comment=Video Transcoder
EOF
```

## Useful Commands
- **Check build status:** `docker logs <container_id>`
- **Rebuild from scratch:** `docker build --no-cache ...`
