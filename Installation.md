### Table of Contents ###
1. [Requirements](#requirements)
1. [Installation Instructions](#installation-instructions)
1. [Next: Trimming the Video][trimming-video]

### Requirements

- [Aegisub 3.2.x][aegisub] or any future release that doesn't break
  everything.
- Motion tracking software, such as [Blender][blender] or [Mocha Pro][mochapro].
- Too much goddamn free time.

Additionally, the `Trim` and `Trim Each` macros require an encoder:

- By default, `x264` is used. Windows builds are available [here][tmod].
  If you are building x264 yourself, make sure it is at least compiled
  with FFMS2 support.
- Or, optionally:
  - `ffmpeg`.
  - `vapoursynth` or `avisynth` with FFMS2.

### Installation Instructions

To get started, [download the latest release][releases].

#### Windows (Installed Aegisub)

1. Open `%appdata%\Aegisub`. You can do this by opening an explorer
   window and typing it in the breadcrumb.
1. In the folder you just opened, verify that there is an `automation`
   directory. If there is not, create it.
1. If you just created an `automation` directory, copy the `autoload` and
   `include` folders from this zip to the directory you just created.
1. If the `autoload` and `include` folders already exist, copy their
   contents in the zip into the those folders.

#### Windows (Portable Aegisub)

1. Find your Aegisub folder. In it should be an `automation` folder.
1. In the `automation` folder, copy the contents of the zip's `autoload`
   and `include` folders into the respective folders in your
   `Aegisub/automation` folder.

#### OS X

1. In a Finder window, press `cmd+shift+g`, and enter
   `~/Library/Application Support/Aegisub/` into the dropdown window.
1. In the folder you just opened, verify that there is an `automation`
   directory. If there is not, create it.
1. If you just created an `automation` directory, copy the `autoload`
   and `include` folders from this zip to the directory you just created.
1. If the `autoload` and `include` folders already exist, copy their
   contents in the zip into the those folders.

#### Linux

1. Copy the files into `~/.aegisub/automation`. You may need to create
   this directory.

[blender]: http://www.blender.org/
[mochapro]: http://www.imagineersystems.com/products/mocha-pro/
[aegisub]: http://aegisub.org
[tmod]: http://tmod.nmm-hd.org/x264/
[releases]: ../releases
[trimming-video]: Trimming-Video
