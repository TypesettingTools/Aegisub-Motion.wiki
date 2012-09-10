### Table of Contents ###
1. [Requirements](#req)
2. [Installation](#inst)
5. [Next: Configuration][conf]

#### <span id="req">Requirements</span>
- [Aegisub Trunk][aegi] (binary snapshots available [here][aegbin]).
- Some piece of software that can do motion tracking. The recommended one is [Mocha Pro][mocha], but the important thing is just one that can output the correct data format (_todo: add link to list of accepted data formats_).
    - Mocha Pro depends on QuickTime (QuickTime Lite works as well) to decode many of its supported video formats. It can handle image sequences on its own, though, so quicktime is optional.
- [The script itself][duh]. Note that there are multiple ways to download the script:
    - You can simply use your browser to save [the raw version][raw] (note: some browsers like to inject html tags at the top of text documents when you save them. If the script fails to load, you should check to make sure it doesn't have any).
    - Download the entire repository as [a zipball][zip].
    - `git clone https://github.com/torque/Aegisub-Motion.git`

#### <span id="inst">Installation</span>
You should place Aegisub-Motion.lua in the appropriate folder for your operating system.

| OS | Install Path | Notes |
|:--:|:-------------|:------|
| Windows | `C:\Users\<username>\AppData\Roaming\Aegisub\automation\autoload\` | `AppData` is a [hidden folder][lmgtfy-winh]. |
| OS X | `/Users/<username>/Library/Application Support/Aegisub/automation/autoload/` | `Library` is a [hidden folder][lmgtfy-osxh] |
| Linux | `/home/<username>/.aegisub/automation/autoload/` | `.aegisub` is a hidden folder |

Additionally, you may have to create the `automation/autoload` folders manually.

Once installed, Aegisub-Motion provides 3 macros for usage:
- [`Motion Data - Apply`][apply]
- [`Motion Data - Config`][conf]
- [`Motion Data - Trim`][trim]

### Next: [Configuring Aegisub-Motion][conf] ###

[conf]: Configuration
[aegi]: http://www.aegisub.org/
[aegbin]: http://plorkyeran.com/aegisub/
[mocha]: http://www.imagineersystems.com/products/mochapro
[tdata]: todo://hyperlink
[duh]: https://github.com/torque/Aegisub-Motion
[raw]: https://raw.github.com/torque/Aegisub-Motion/master/Aegisub-Motion.lua
[zip]: https://github.com/torque/Aegisub-Motion/zipball/master
[lmgtfy-winh]: http://lmgtfy.com/?q=show+hidden+files+in+windows
[lmgtfy-osxh]: http://lmgtfy.com/?q=os+x+show+hidden+folders+in+finder
[apply]: Applying-Data
[trim]: Trimming-Video