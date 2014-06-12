## Prerequisites

You need a complete android development environment ready to develop native apps. That means you have:
* Android SDK
* Android NDK
* The [ant tool](http://ant.apache.org/)

Use Google to figure out how to install that and make sure the appropriate executables from the above are in your path variable. You should also be running some flavor of Linux.

## Building libretro cores
```bash
git clone https://github.com/libretro/libretro-super.git
cd libretro-super
./libretro-fetch.sh              # can fail on fork() calls, repeat until all are up to date
./libretro-build-android-mk.sh   # some cores may fail to compile (g++ "Argument list too long" error)
                                 # see https://github.com/libretro/libretro-super/issues/10
```

## Building RetroArch
The RetroArch repo is fetched into the `libretro-super` folder as `retroarch` by `./libretro-fetch.sh` above.
```bash
cd retroarch/android/phoenix
android update project --path .
android update project --path libs/googleplay/
android update project --path libs/appcompat/
```
Now edit `local.properties` to point to the location of your ndk directory by adding a line like this: `ndk.dir=/complete/path/to/android-ndk-r9d`
```bash
mkdir -p assets/cores
cp ../../../dist/android/armeabi-v7a/* assets/cores/ #replace armeabi-v7a here by mips or x86 for those targets
cp -r ../../../dist/info/ assets/
ant clean
ant debug
```
If all goes well, this will spit out an .apk, `bin/retroarch-debug.apk`. Put it on your device with
```bash
adb -d install bin/retroarch-debug.apk
```
Use `install -r` if you're reinstalling over an existing install.