# Content Manager error messages
What follows is a list of common crash error messages that will appear once Assetto Corsa crashes. Some of these crashes and their fixes will be specific to the SRP track mod but most are true regardless of the mods used.


## Race Cancelled
![](https://i.imgur.com/nUmLPkn.png)

Probable cause:
1. Outdated Custom Shaders Patch. Fix: You need to update your CSP to the latest version.
2. Lost connection to Steam. Fix: Restart Steam and make sure you are signed in the correct profile.
3. Using a mod that needs DLC/other dependencies which are missing. Fix: You need to get the DLC/dependencies the mod needs. Once you do, restart Content Manager. See ["Reading the log.txt file" to find the exact mod that causes the crash.](https://github.com/John5i4/Shutoko-Revival-Project/wiki/Assetto-Corsa-Troubleshooting/_edit#reading-the-logtxt-file)

## Content Manager couldn't find out what's wrong
![](https://i.imgur.com/jgIizsz.png)

Probable cause:
1. Incorrect installation of a mod. Fix: Most good mods will have installation instructions. If they don't, the safest way is to use 7zip to extract the files to the correct AC folders. If you don't know what mod causes the crash, see ["Reading the log.txt file" to find the exact mod that causes the crash.](https://github.com/John5i4/Shutoko-Revival-Project/wiki/Assetto-Corsa-Troubleshooting/_edit#reading-the-logtxt-file) 
2. Hardware limitation. Some tracks, like SRP for example, are hard to run, especially on multiplayer. Fix: Make sure your PC meets the minimum specs of the mod.

## crtexe.c (618): __tmailCRTStartup
![](https://i.imgur.com/OCmLaur.png)

Probable cause:
1. Outdated Custom Shaders Patch version. Fix: Update your CSP to the latest version.


***


# Reading the log.txt file

Assetto Corsa outputs a very detailed log that will help you determine the cause of most errors described above as well as diagnose other crashes that don't give any errors through CM.

The file can be found in `C:\Users\USERNAME\Documents\Assetto Corsa\logs`