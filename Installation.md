### Table of Contents ###
1. [Requirements](#req)
2. [Windows](#win)
3. [OS X](#osx)
4. [Linux](#linux)
5. [Next: Configuration][conf]

#### <span id="#req">Requirements</span>
1. [Aegisub Trunk][aegi] (binary snapshots available [here][aegbin]).
2. Some piece of software that can do motion tracking. The recommended one is [Mocha Pro][mocha], but the important thing is just one that can output the [correct data format][tdata].
3. [The script itself][duh]. Note that there are multiple ways to download the script:
  1. You can simply use your browser to save [the raw version][raw] (note: some browsers like to inject html tags at the top of text documents when you save them. If the script fails to load, you should check to make sure it doesn't have any).
  2. Download the entire repository as [a zipball][zip].
  3. `git clone https://github.com/torque/Aegisub-Motion.git` (if you are doing this then I trust you know what you're doing).

###### <span id="#win">Windows</span>
Save/move the script to `C:\Users\<username>\AppData\Roaming\Aegisub\automation\autoload\`. `AppData` is a hidden folder, and you may need to create the `automation\autoload` folders yourself. If you don't know how to access hidden folders, it's not my job to teach you. [Google is your friend][lmgtfy-winh].

###### <span id="#osx">OS X</span>
Save/move the script to `~/Library/Application Support/Aegisub/automation/autoload/`. `Library` is a hidden folder, and you may need to create the `automation/autoload` folders yourself. If you don't know how to access hidden folders, it's not my job to teach you. [Google is your friend][lmgtfy-osxh].

###### <span id="#linux">Linux</span>
Save/move the script to `~/.aegisub/automation/autoload/`.

### Next: [Configuring Aegisub-Motion][conf] ###

[conf]: wiki/Configuration
[aegi]: http://www.aegisub.org/
[aegbin]: http://plorkyeran.com/aegisub/
[mocha]: http://www.imagineersystems.com/products/mochapro
[tdata]: todo://hyperlink
[duh]: https://github.com/torque/Aegisub-Motion
[raw]: https://raw.github.com/torque/Aegisub-Motion/master/Aegisub-Motion.lua
[zip]: https://github.com/torque/Aegisub-Motion/zipball/master
[lmgtfy-winh]: http://lmgtfy.com/?q=show+hidden+files+in+windows
[lmgtfy-osxh]: http://lmgtfy.com/?q=os+x+show+hidden+folders+in+finder