# Shutoko Revival Project 0.9.4 PTB 1 information
## Installation guide
### Manual installation

2. (When it releases, of course): [Download the Public Testing Build version of the track from our website](https://shutokorevivalproject.com/#download).
3. [Download 7zip](https://www.7-zip.org/a/7z2501-x64.exe) and install it.
4. Open `SRP 0.9.4 PTB1.7z` with 7zip FM.
5. Extract the ``content`` folder from SRP 0.9.4 PTB1.7z to your main AC directory.

If its not working, come to [the #help channel in our Discord.](https://discord.gg/shutokorevivalproject)

## Important info for all users
* Minimum CSP Version 0.2.11 is needed, Patreon CSP previews also work.
* This version of the track features a unique name. This means you can keep old copies of the track installed without conflict. This will be the case for all SRP versions from now on.
* In order to maximise performance out of this version of the track, you should change the following setting in Content Manger > Settings > Custom Shaders Patch > General Patch Options. In the "CPU Optimizations" area, select "Chunks Optimization - Advanced(Experimental).
* If you have used other SRP versions in the past, you no longer need to tweak the "Far Plane" setting in Content Manger > Settings > Custom Shaders Patch > Graphics Adjustments. You may right-click it and reset it. This has been the case since SRP 0.9.3.
## Important info for server owners/communities
* This counts as a different track compared to the main version of SRP. If you want your server to run this version, you need to set it up.

## Track Changelog

### New Areas
- Added Hakozaki PA (model donated by [90sGDSP](https://x.com/90SGDSP))
- Added basic version of Yoyogi between Shibuya and Shinjuku (WIP)
- Added basic version of Aqualine (WIP)
- Added Oi PA Northbound

### Visuals
- Added missing signs in Yokohane
- Repaired messed up overhead sign structure in Yokohane
- Straightened out a weirdly squiggly bit of road in Yokohane
- General touchup on a ton of very minor issues in Yokohane
- Fixed incorrect streetlight distant emissive settings for Mirai and Shinjuku
- Updated details in Oi PA Southbound
- Many material and UV mapping fixes on buildings in Bayshore & Yokohane
- Some Bayshore tunnels got upgraded wall materials. Some minor model changes were also made
- Belt line got some more red road sections
- Added lighting to some POIs and signage (Experimental - Only works with "ExtraFX" enabled and no VR. Please read below for more info.)
- Fake interior lights shader for most buildings
- New Belt Line got some more red road sections
- Added animated Shinkansen (model by [Takeyoh](https://x.com/takeyoh_k3x))

### Gameplay
- Heiwajima tollbooths corrected from 4 lanes to 6 lanes.
- Daishi tollbooths corrected from 4 lanes to 5 lanes. 
- Bayshore Southbound tollbooths corrected from 4 to 5 lanes. 
   - This means lanes are now tighter
- Daishi PA has additional barriers, forcing you to go trough the tollbooth, before reversing into the parking area, like IRL
- Smoothed unrealistic kink in Edobashi which could cause cars to get air. The road now matches IRL better.
- Physical mesh has been remade to be more consistent across the whole map

### Performance
- Merged common signs in Yokohane
- Redistributed models across Shinjuku, Shibuya and Yoyogi. Shinjuku and Shibuya now have seperate kn5s. Shinjuku Crossing area has been merged with Shibuya route. New LODs on these areas.
- Redid LODs for all areas. Might cause popping
- Split C1 into chunks, optimised for performance

## Extra info for content creators and curious users

* This is a Public Testing Build version, which means things are unfinished. We release this to get bug reports and let people play with things while we keep finish things up on our own time. If you have a bug to report, please check the [PTB Bug Reports thread](https://discord.com/channels/500246817833877505/1038520648256995348) on our Discord. You will be able to post there when the PTB is released.
* The ExtraFX lighting for POIs included in this version was an feature that was added hastily just because it ran better than normal CSP lights and looked cool. I didnt consult with the rest of the team about the drawbacks so I didnt know about them until the last minute: Enabling ExtraFX incurs a big hit to framerate, so unfortunately, people who struggle with performance will have to turn it off and miss out on the visuals. It also excludes VR users. I will come up with an alternative in subsequent PTB versions.

## Thanks (in no particular order). This is the same as last time. Your support makes this happen.
* Thank you to all our users for the support and love you show for the project. It keeps us going.
* Thank you to all the 3rd parties that have shown an abundance of generocity and patience with us. You know who you are.
* Thank you to all the members of the SRP team that make this possible. I feel like we've really stepped up our game with these new areas.
* Thank you to all the individuals that helped with finding bugs, correcting mistakes and providing feedback on things outside the SRP team's expertise.
* Thank you to all the content creators that cover SRP. We are so proud to see our creations in your hands.