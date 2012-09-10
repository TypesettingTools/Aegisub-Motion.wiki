### Table of Contents ###
1. [Introduction](#introducing)
2. [Configuration](#config)
3. [Giant Table o' Knowledge](#bigtable)
4. [Next: Trimming a Scene][trim]

#### <span id="introducing">Configuration? Why?</span>
Aegisub-Motion supports a simple configuration system that allows user defined settings to be kept across sessions. 

_Note: using the configuration file is optional. Aegisub-Motion tries to have sane defaults, so if you don't feel like bothering with this, skip to the next section. Otherwise, read on._

The location of the config file is controlled by a global variable at the top of the script (on line `6`). I _strongly_ recommend not changing this, as it will be reverted every time the script is updated.

By default, Aegisub-Motion will check two places for the config file (named `aegisub-motion.conf`) each time one of its macros is run. The first check is for a script-local config file, `?script/aegisub-motion.conf`. `?script` corresponds to the directory of the currently open script.

If that file does not exist, it then checks for `?data/aegisub-motion.conf`. `?data` is the operating-system-dependent userdata folder where Aegisub stores its own configuration _(todo: add link to table)_. If this file is not found, then the script will fall back on its hardcoded defaults. Note that there may currently be some problems with the hardcoded defaults, as I have done a bad job of testing with them.

#### <span id="config">Configuration, or: This Might Just be a Giant Waste of Time</span>
Aegisub-Motion provides a helper macro, `Motion Data - Config` to help with modifying and creating config files. While the [`Apply`][apply] macro allows basic tracking options to be written each run, the `Config` macro allows for global options to be set as well.

#### <span id="bigtable">Infodump 9000</span>
_This is a big reference table for every config option. It's huge and poorly organized. Deal with it._

| Title | Description | Default |
|:-:|:--|:-:|
|| _Global Settings_ ||||
| Prefix | This is the text box that the data is put in. It will accept either the path to a file or the raw data itself. By default, if the text on the clipboard contains the expected header, it will be copied in automatically when the interface runs. This feature can be disabled. | `?video` |
| Trim GUI | This sets whether or not to show a simple dialogue before running the encoding command for the [`Trim`][trim] macro. Generally, this can be safely disabled to save some time when trimming scenes. | On |
| Delete Source Lines | Delete the original line that the tracking data is being applied to rather than simply commenting it out. | Off |
| Autocopy | Automatically copy the contents of the system clipboard into the motion tracking data box when the [`Apply`][apply] macro is run. Probably best used with the `Copy Filter` option. | On |
| Copy Filter | If `Autocopy` is enabled, checks the contents of the clipboard to see if it looks like tracking data. Does not verify or check data formatting in any way, merely checks that the clipboard contents start with `Adobe After Effects 6.0 Keyframe Data`. | On |
|| _`Motion Data - Apply` Specific Settings_ ||||
| x & y | These checkboxes specify which directions the position data should be applied. Their usage should be rather self explanatory: if only x is checked, then the resulting line will only move horizontally, and if only y is checked, the resulting line will only move vertically. This is useful in the case of perfectly horizontal or vertical motion that has acquired a bit of drift in the tracking process; however, under normal circumstances, both x and y should be checked. | On |
| Origin | The script does not handle perspective changes, but the goal of this is to preserve static `\frx` or `\fry` with a translating line by moving `\org` along with the position. Enabling it will automatically disable linear mode, as there is no way in ASS to translate the origin of a line. Note that it does not currently work properly if the line scales. This will hopefully be fixed in the future. | Off |
| Clip | If this is checked, any existing `\(i)clip` in the selected lines will be transformed along with the line. At least x or y must also be checked, and all transformations applied to the line (scaling and rotation) will also be applied to the clip. The script does support moving the clip independently from the movement of the line, but that will be covered later, in the clip interface section. | Off |
| Rounding | Specifies the number of decimal places to which all position data will be rounded. Two should be more than enough, but allowed values range from 0 to 5 decimal places. Note that this applies to the origin as well, but because clips must be defined by integer points, they will not be affected. | 2 |
| Scale | Defines whether or not the line should be scaled. By default, it will insert floating point scale values into the lines, which VSfilter does not work with. A VSfilter compatability mode exists, and you will probably want to use it, as many people still use VSfilter as their subtitle renderer. | On |
| Border | Defines whether or not border should be scaled with the line. Will not be applied if scale is not checked. | On |
| Shadow | Defines whether or not shadow should be scaled with the line. Will not be applied if scale is not checked. | On |
| Blur | Defines whether or not blur should be scaled with the line. Will not be applied if scale is not checked. Does not apply to the \be tag, as that does not support noninteger values. | On |
| Rounding | Specifies the number of decimal places to which scale, border, and shadow data should be rounded. Its valid range is 0 to 5. | 2 |
| Rotation | Defines whether or not rotation data should be applied to the selected lines. | Off |
| Rounding | Specifies the number of decimal places to which rotation data should be rounded. Its valid range is 0 to 5. | 2 |
| Write Config | If this is set, the current configuration will be written to the config file when the macro is run. This is useful for quickly changing options without having to run the config macro. | Off |
| Start Frame | Aegisub-Motion supports applying tracking data from an arbitrary start frame within the frame range of the tracked data. Negative values count from the end so a value of -1 corresponds to the last frame, -2 corresponds to the second to last frame, and so on. Its valid range is from `-length` to `length`, where `length` is the length of the selected set of lines in frames. 0 has the same result as 1--it corresponds to the first frame. | 1 |
| Relative | Aegisub-Motion supports tracking lines of different lengths simultaneously. This option defines whether each line's start frame should be relative to its own start (or end) time (on) or if it should be relative to the start time of all selected lines (off). Its default is on, as this replicates the old behavior (when the option was named ``reverse''). | On |
| VSfilter | VSfilter does not support floating point values to be set for `\fsc(xy)`. This option works around this issue by using staged transforms to represent intermediate scales, and is probably desired for normal usage. Be warned that it increases the amount of computation required by the subtitle renderer, though. | On |

### Next: [Trimming a Scene][trim] ###

[trim]: Trimming-Video
[apply]: Applying-Data