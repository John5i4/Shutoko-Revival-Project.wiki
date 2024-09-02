# Welcome to the complete guide for Shutoko Revival Project v0.9.3
## Installation guide
## Important info for users
## Important info for server owners/communities
## Changelog

### New Areas 
* Added Shibuya Crossing, Shibuya Station and surrounding area.
* Added Yaesu Route (Route Y).
## Visuals
* Further improvements to materials and textures throughout the track.
* New model for Tokyo tower.
* New illumination for Tokyo tower and rainbow bridge.
* Many minor graphical issue fixes.
* Many minor lighting and track config fixes.
* Mt. Fuji and distant terrain should now be visible on default settings.
* Fixed a bug that caused distant buildings to be blurry at night.
## Misc
* Support for Pure Gamma.
* New track VAO, taking advantage of the Pure weather engine's features. Lighting in tunnels during the day vastly improved.
* Fixed minimap alignment.


***
PTB3

Important: Minimum CSP Version 0.2.3 is needed

Changelog
Visuals
Fixed some trees clipping into meshes
Fixed some material settings
Fixed buildings glowing in the dark in the distance/light bleeding around windows. (This is a manual fix so we might have missed some materials)

Other
Collision fixes around the track
Added monke
Ad videos are now included in the track files so they stop breaking. Also edited out the sound from the video files to stop them from playing sound accidentaly.

Performance
Reverted tunnel lights to the old config (new config was spawning a few too many lights, the performance loss wasnt worth it over the visual improvement)
Thinned out some areas with a lot of 3D trees (Over 500 trees have been removed)

Known bugs
Some bugs from 0.9.3 PTB2
Some floating aircraft warning lights in Yaesu
Lack of collision on the blocked off Yaesu tunnel exits
