## Purpose

RGUI is a simple built-in GUI for RetroArch. It is designed to allow
the console experience, where everything is controlled from a joypad.
It focuses on being useful, and not particularily flashy.
It was originally introduced in the Wii port of RetroArch. It has been refitted to serve as the default UI in RetroArch and is now present on Wii, PC and mobile ports.

RGUI is currently only supported on hardware accelerated video drivers (OpenGL / D3D9).
Trying to use RGUI with SDL or XVideo drivers will probably crash, or show you a black screen.

From command-line, RetroArch has a simple lifecycle, you start up a game and exit. Starting a new game, you would need to start RetroArch again.
RGUI adds a layer on top of this model.

![RGUI startup screen](rgui/rgui.png)

## Features

While RGUI cannot configure absolutely everything,
it can do the most common things you would want to do while using RetroArch.

- Selecting libretro core
- Load a game
- Tweak per-libretro core options (e.g. colorization in GameBoy)
- Load game from history (previous games played)
- Save/load savestates
- Configure shaders
- Configure aspect ratios
- Configure integer scale
- Toggle fullscreen
- Swap disk images (needed for PlayStation, see notes below!)
- Take screenshots
- Enable/disable real-time rewind 
- Simple input configuration
- Mute/unmute audio
- Exit RetroArch (yes, sadly :p)

While you are changing settings in runtime, they are not saved to disk afterwards on PC.
By design, the config file is considered immutable as it is likely maintained by the user.

## Entering the menu

By default on PC, the F1 button will enter the menu.
To exit the menu, use F1 or `Resume Game`.
To start immediately in RGUI without any game or core loaded, use
the `--menu` command line option. As a special case, if no arguments are received, it is treated the same as running `retroarch --menu`.

Menu toggle button can be mapped to joypad as well, see option `input_menu_toggle` option in `retroarch.cfg`.

## Navigating the menu

RGUI is controlled like any other libretro core.
Regular input binds will apply, and binds here are defined in terms of the RetroPad, RetroArch's joypad abstraction.

- **A button** (Default PC: X): Accept/OK
- **B button** (Default PC: Z): Back/Cancel
- **Start** (Default PC: Return): Go to main settings menu
- **Select** (Default PC: Right shift): Set a setting to default
- **Up/Down D-pad** (Default PC: Up/Down keys): Browse settings/files
- **Left/Right D-pad** (Default PC: Left/Right keys): Toggle settings, or browse several items at once in file browser.

## Starting a game
To load a game you need a libretro core to use, and a ROM.
Selecting `Core` from top menu, you can browse for a libretro implementation.
Where the browser starts depends on your `libretro_path` config.
If blank, it will start in root (tedious to browse). If `libretro_path` is a directory,
RGUI will use that as top folder. If `libretro_path` is a full path, it will start in the folder where the file is.

Libretro cores are dynamic libraries (dll/so/dylib), and must be built or downloaded from somewhere else.
On Windows, cores for x86 and x86_64 can be downloaded from RetroArch-Phoenix's updater.
If you want to build from source, or have a look at what's available, see [Libretro organization](https://github.com/libretro/). In particular, check out [libretro-super](https://github.com/libretro/libretro-super).

After loading a libretro core, you will see the name and version of the core in lower part of screen.
You can then browse for a ROM with `Load Game`. To control where RGUI starts to browse for roms, set `rgui_browser_directory` in config. If not set, it'll start in root.

The browser will filter out extensions for the last core set in `Core`, and use that core when a ROM is loaded. If `libretro_path` in config is set with a full path to a core, this core is automatically selected once RGUI boots up (but you can still change the core afterwards).

### Loading game from history
As ROMs are loaded, ROM and libretro core combinations are saved to history.
To load these recently loaded games, use `Load Game (History)`.

The history is saved to a file in same directory as RetroArch config file. If no config file was loaded in startup, history will not be saved or loaded, and will not exist in the main menu.

The format of this history file is a simple plaintext file with format:

    rom-path1;libretro-core-path1;core-name1
    rom-path2;libretro-core-path2;core-name2
    ...

![ROM History](rgui/history.png)

## Configuring shaders
RGUI allows you to mix and match various shaders with arbitrary (up to 8) shader passes,
with custom hardware filters and scale factors.

### Downloading shaders
Shaders are user-supplied, and therefore not shipped with RetroArch on PC.
We maintain a fairly large repository of various shaders in [common-shaders](https://github.com/libretro/common-shaders). You can download a .zip of the repo on Github.

### Important Notice on XML shaders
While RetroArch supports XML shaders in .shader format, they are deprecated as of 0.9.9-wip1. They will still be supported as before (in `video_shader`), but they are considered second class citizen now.

RGUI does not support mixing and matching with XML shaders as they don't fit well into a mixing and matching scenario. Cg shaders (.cg), and straight GLSL formats (.glsl) are supported. Their multi-pass preset variants (.cgp for Cg, .glslp for GLSL) are also supported.

### Applying shaders
Shader settings can be found in `Video Options`. The fundamental options are:

- **Apply Shader Changes**: After changing shader settings, use this to apply changes. Changing shader settings is a somewhat expensive operation so it has to be done explicitly.
- **Default Filter**: Choose hardware filter to use if a shader pass is not explicitly defined.
- **Load Shader Preset**: Load a Cg/GLSL preset directly. Currently, the settings inside the preset isn't reflected in RGUI as shader presets support far more features than the settings described below. This behavior could potentially change in the future ...
- **Shader Passes**: Number of shader passes to use. If you set this to 0, and use Apply Shader Changes, you use a "blank" shader. The Default Filter option will affect the stretching filter.

For every shader pass you can configure:
- **Shader #N**: Path to shader. All shaders must be of the same type (i.e. .cg or .glsl). Set `video_shader_dir` in config to set where browser starts to look for shaders.
- **Shader #N Filter**: Hardware filter. If "don't care" is set, Default Filter will be used.
- **Shader #N Scale**: Scale for this pass. The scale factor accumulates, i.e. 2x for first pass and 2x for second pass will give you a 4x total scale. If there is a scale factor for last pass, the result is stretched to screen with filter specificed in Default Filter. If "don't care" is set, either 1x scale or stretch to fullscreen will be used depending if it's not the last pass or not.

When you apply shaders, the RGUI shader settings are saved to a temporary file (either rgui.cgp or rgui.glslp) and loaded. The file persists after RetroArch exits. The file is saved to `video_shader_dir` directory in config. If you always want to load the RGUI preset on bootup, you can set `video_shader` option to this file.

### Converting Cg shaders to GLSL
In some cases, Cg shaders cannot be supported. This goes for OpenGL ES drivers, and when EGL OpenGL contexts are used (KMS mode for instance). Using nVidia's `cgc` compiler, you can convert Cg shaders to GLSL shaders with the `cg2glsl` tool developed by us [here](https://github.com/Themaister/RetroArch/blob/master/tools/cg2glsl.py). It can convert single shaders as well as whole folder structures in batch.
100% compatibility is not guaranteed, but almost all shaders should work fine. Cg presets (.cgp) are not converted at the moment, but converting them is as simple as copying over the .cgp, rename it to .glslp and replace references to .cg files to .glsl.

## Configuring input
Currently you can configure two settings per player:

- **Device**: Picks which gamepad to use for player N. A description of the pad is currently only available on Linux.
- **Device Type**: Picks which device type to use. This is relevant for the libretro core itself, and mostly useful for PlayStation, which needs to know if you're using a DualAnalog device or not.

### Expanding
This part of RGUI is still very immature. We would ideally like a more direct way to configure input binds on PC here.

### Configuring input outside of RGUI
There are a couple of options available to configure input outside RGUI.

- **RetroArch-Phoenix**: This is probably the most convenient option at the moment if you like point-and-click GUIs.
- **retroarch-joyconfig**: A command-line script (part of RetroArch package) which lets you get input from a joypad and update or create a config file. To update a config with new binds for player 1 using joypad #0, you would for example do `retroarch-joyconfig --player 1 --joypad 0 --input ~/.config/retroarch/retroarch.cfg --output ~/.config/retroarch/retroarch.cfg` (see `--help` or man page for more help). By default, only RetroPad binds are bound, you can use `--misc` to bind other hotkeys as well.

## Setting up joypad autoconfiguration (Linux)
TODO

## PlayStation disk swapping
TODO
