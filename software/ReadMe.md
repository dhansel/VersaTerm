## Uploading the VersaTerm firmware to the Raspberry Pi Pico

Uploading firmware to the Raspberry Pi Pico is easy:
- Press and hold the button on the Raspberry Pi Pico (there is only one) 
- While holding the button, connect the Raspberry Pi Pico via its micro-USB port to your computer
- Release the button
- Your computer should recognize the Pico as a storage device (like a USB stick) and mount it as a drive
- Copy the [VersaTerm.uf2](VersaTerm.uf2) file to the drive mounted in the previous step

## Building the VersaTerm firmware from source

### Requirements
- CMake 3.13 or later
- GCC (cross-)compiler: arm-none-eabi-gcc
- A native C++ compiler and Python 3 (the pico-sdk builds the host tools pioasm and picotool)
- picotool 2.3.1 or later (optional). If picotool is not installed the pico-sdk downloads and builds
  it while configuring, which requires network access. To share one build between projects add
  `-DPICOTOOL_FETCH_FROM_GIT_PATH=/some/directory` to the cmake command line.

VersaTerm is built against **pico-sdk 2.3.1** and **PicoDVI** from master. Both are pinned as git
submodules in `software/lib` and there is nothing to patch or configure by hand.

See [Building on Fedora](#building-on-fedora) below for Fedora-specific package names.

### Getting and building the source

```
git clone https://github.com/dhansel/VersaTerm.git
cd VersaTerm/software/lib
git submodule update --init
git -C pico-sdk submodule update --init lib/tinyusb
cd ..
mkdir build
cd build
cmake .. -DPICO_SDK_PATH=../lib/pico-sdk -DPICO_COPY_TO_RAM=1
make
```

The `git -C pico-sdk submodule update --init lib/tinyusb` command fetches only the TinyUSB submodule
of the pico-sdk, which is the only one VersaTerm needs. Initializing *all* pico-sdk submodules
(lwip, btstack, mbedtls, cyw43-driver) would work as well but downloads a few hundred MB.
pico-sdk 2.3.1 pins TinyUSB at release 0.18.0, which is the version needed for keyboards with
integrated USB hubs.

This should create file VersaTerm/software/build/src/VersaTerm.uf2<br>
Follow the "Uploading firmware to Raspberry Pi Pico" instructions above to upload the .uf2 file to the Pico.

### Building on Fedora

(verified on Fedora 45 with pico-sdk 2.3.1)

Install the build tools and the Arm cross toolchain:

```
sudo dnf install git cmake make gcc gcc-c++ python3 \
    arm-none-eabi-gcc-cs arm-none-eabi-gcc-cs-c++ arm-none-eabi-newlib
```

Fedora package names differ from Debian/Ubuntu ones: there is no package literally called
`arm-none-eabi-gcc` - the cross C compiler ships in **arm-none-eabi-gcc-cs** (installing the
`arm-none-eabi-gcc` binary), **arm-none-eabi-gcc-cs-c++** adds `arm-none-eabi-g++` plus the cross
libstdc++ (headers and `-lstdc++`), and **arm-none-eabi-newlib** provides newlib including
`nosys.specs`.

Full sequence from a clean checkout on Fedora:

```
sudo dnf install git cmake make gcc gcc-c++ python3 \
    arm-none-eabi-gcc-cs arm-none-eabi-gcc-cs-c++ arm-none-eabi-newlib

git clone https://github.com/dhansel/VersaTerm.git
cd VersaTerm/software/lib
git submodule update --init
git -C pico-sdk submodule update --init lib/tinyusb
cd ..
mkdir build
cd build
cmake .. -DPICO_SDK_PATH=../lib/pico-sdk -DPICO_COPY_TO_RAM=1
make -j$(nproc)
```

No patches or environment variables are needed. The build is warning-free apart from one false
positive in `src/config.c` (`-Wstringop-overflow` on the graphics character mapping editor, where
the index is provably within range).

## Some solutions to compile issues

A big thank you to user [unclouded](https://github.com/un-clouded) who reported a number of compile-time 
issues and their solutions:

When it said to me:

    arm-none-eabi-gcc: fatal error: cannot read spec file 'nosys.specs': No such file or directory

I replied:

    apt install libnewlib-arm-none-eabi

And when it said:

    fatal error: cassert: No such file or directory

I retorted:

    apt install libstdc++-arm-none-eabi-dev

And then it complained that:

    /usr/lib/gcc/arm-none-eabi/12.2.1/../../../arm-none-eabi/bin/ld: cannot find -lstdc++: No such file or directory

And I spake thusly:

    apt install libstdc++-arm-none-eabi-newlib

On Fedora the equivalent commands are (single package for all three cases):

    sudo dnf install arm-none-eabi-newlib arm-none-eabi-gcc-cs arm-none-eabi-gcc-cs-c++
