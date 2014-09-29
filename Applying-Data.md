### Table of Contents
1. [Introduction](#introduction)
1. [Preparing to Run `Apply`](#preparing-to-run-apply)
  1. [An Example](#an-example)
1. [The Main Window](#the-main-window)
  1. [The Data Box](#the-data-box)
  1. [Positioning](#positioning)
    1. [`x` and `y`](#x-and-y)
    1. [`Origin`](#origin)
    1. [`Absolute`](#absolute)
    1. [Rounding](#rounding)
1. [The Clip Window](#the-clip-window)
1. [See Also](#see-also)

### Introduction

The `Apply` macro is the magic that makes the lines move. However, each
track requires slightly different settings, and there are a lot of
different options that can be set. This documentation discusses what the
options are supposed to do, what the options actually do, and when you
may want to use them.

### Preparing to Run `Apply`

Before the `Apply` macro is run, all of the lines that need to move with
the tracking data should be selected. The length of the selection is the
start frame of the earliest line to the end frame of the last line.

Commented lines are not counted as part of the selection and do not
affect its start or end times.

#### An Example

Say you have a script with lines that have the following start and end
frames:
```
1. Start: 13 End: 21
2. Start: 15 End: 33
3. Start: 99 End: 134
```

If all three lines or lines one and three are selected, the resulting
collection will range from frame 13 to 134, 121 frames in length.

Alternately, if lines one and two are selected, the resulting collection
will range from frame 13 to 33, 20 frames in length.

### The Main Window

The first time you run the `Apply` macro, the main window will look like
this:

![The Main Window](images/main-defaults.png)

Since there's a lot going on in this window, the options will be
described in detail, row-by-row.

### The Data Box
![Data Box](images/row-0.png)

The data box is where the tracking data needs to go. As the label
helpfully indicates, either the tracking data can be directly pasted
into the box, or the full path to a file containing the tracking data
can be provided.

For the sake of convenience, if the clipboard contains text that looks
like tracking data, it will automatically parse it to see if it matches
the selected line collection. If the data matches, it will be
automatically placed into the data box.

If data is found on the clipboard, the label at the top of the window
will change to give the user a status message. The default shown is
displayed if the clipboard does not contain tracking data. If the
tracking data matches the line selection, the label will display `Data
is the correct length.`

If the data does not match the line selection, the label will display an
error message. For example, if the tracking data on the clipboard
contains 22 frames of data but the selected lines only amount to 15
frames, the message would be:

`Data was the wrong length. Exp: 15 Act: 22`

`Exp` is the __expected__ number of frames (that is, the number of frames in
the selected lines), and `Act` is the __actual__ number of frames in the
motion data.

### Positioning
![Positioning](images/row-1.png)

#### `x` and `y`

The `x` checkbox specifies if the horizontal movement of the provided
tracking data should be applied to the selected lines.

The `y` checkbox specifies whether or not the vertical movement of the
provided tracking data should be applied to the selected lines.

If any of the selected lines do not have the `\pos` tag, Aegisub-Motion
will calculate the default position of the line and insert that value.

__Note:__ the `\move` tag is completely ignored by Aegisub-Motion. Even
if a line has the `\move` tag present but not `\pos`, Aegisub-Motion
will calculate its default position and use that. No effort is made to
remove the `\move` tag, so the resulting lines may not display properly

#### `Origin`

Specifies if the movement of the provided tracking data should be
applied to the line's `\org`, the perspective and rotation origin.

The default value of the line's `\org` tag is the same as the line's
position, so the `\org` tag is not inserted into the line if it is
missing. Instead, the origin option is ignored.

If only one of `x` or `y` position movement are selected, the origin
will only be moved in whichever direction is the selected one. In the
case that neither are selected, the `Origin` option does nothing.

__Note:__ origin movement does _not_ work properly with tracking
rotation. This is theoretically purely a problem with the math and may
be fixed eventually.

#### `Absolute`

Specifies if the position values that will be applied to the lines
should be taken directly from the tracking data.

This option most likely should _not_ be used with signs that take
multiple lines, as it will cause the resulting lines to all be placed on
top of each other. This is an advanced usage feature and most likely you
do not want to use it if you aren't sure.

Without `Absolute` enabled, Aegisub-Motion calculates the difference
between the line's position and the position given by the tracking data.
This difference is used to maintain the relative position of the line as
it moves.

#### Rounding

The big box containing the number at the left of the row controls how
many decimal places the output values are rounded to. Due to the low
precision of the subtitle renderers, this should never need to go higher
than 2. However, the range is variable from 0–5.
