### Table of Contents ###
1. [Giant Table o' Knowledge](#bigtable)
2. Next: Trimming a Scene

#### <span id="bigtable">Giant Table o' Knowledge</span>

TODO: prettify this.

| Title | Description | Default |
|:-:|:--|:-:|
| Data | This is the tex box that the data is put in. It will accept either the path to a file or the raw data itself. By default, if the text on the clipboard contains the expected header, it will be copied in automatically when the interface runs. This feature can be disabled. |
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