# Content Manager error messages
What follows is a list of common crash error messages that will appear once Assetto Corsa crashes. Some of these crashes and their fixes will be specific to the SRP track mod but most are true regardless of the mods used.

Look at the name/screenshot of the error message and once you find yours, click "Probable causes" under the screenshot to get a list of potential causes and fixes.

If you cannot see the specific error you are having, you need to have a look at AC's logs directly in order to find what's wrong. [You can learn how to do that in this section](https://github.com/John5i4/Shutoko-Revival-Project/wiki/Assetto-Corsa-Troubleshooting/_edit#reading-the-logtxt-file).


## Race Cancelled
![](https://i.imgur.com/nUmLPkn.png)

<details>
<summary>Probable causes:</summary>

1. Outdated Custom Shaders Patch. Fix: You need to update your CSP to the latest version.

2. Lost connection to Steam. Fix: Restart Steam and make sure you are signed in the correct profile.

3. Using a mod that needs DLC/other dependencies which are missing. Fix: You need to get the DLC/dependencies the mod needs. Once you do, restart Content Manager. See ["Reading the log.txt file" to find the exact mod that causes the crash.](https://github.com/John5i4/Shutoko-Revival-Project/wiki/Assetto-Corsa-Troubleshooting/_edit#reading-the-logtxt-file)
</details>

## Content Manager couldn't find out what's wrong
![](https://i.imgur.com/jgIizsz.png)

<details>
<summary>Probable causes:</summary>

1. Incorrect installation of a mod. Fix: Most good mods will have installation instructions. If they don't, the safest way is to use 7zip to extract the files to the correct AC folders. If you don't know what mod causes the crash, see ["Reading the log.txt file" to find the exact mod that causes the crash.](https://github.com/John5i4/Shutoko-Revival-Project/wiki/Assetto-Corsa-Troubleshooting/_edit#reading-the-logtxt-file)
 
2. Hardware limitation. Some tracks, like SRP for example, are hard to run, especially on multiplayer. Fix: Make sure your PC meets the minimum specs of the mod.
</details>

## crtexe.c (618): __tmailCRTStartup
![](https://i.imgur.com/OCmLaur.png)

<details>
<summary>Probable causes:</summary>

1. Outdated Custom Shaders Patch version. Fix: Update your CSP to the latest version.
</details>
  
***

# Reading the log.txt file

Assetto Corsa outputs a very detailed log that will help you determine the cause of most errors described above as well as diagnose other crashes that don't give any errors through CM. 

The file can be found in `C:\Users\USERNAME\Documents\Assetto Corsa\logs`. You need to locate the file called "log" and open it with a text editor of your choice. Usually it will not have a .txt extension and will only report a filetype of "FILE" in windows. Just right click > Open with and select the text editor you use.

AC generates a new copy of the log file every time it crashes, overwriting the old one. For this reason **if you want to use the log file to troubleshoot a crash, the crash must have happened in the last time you tried to run the game.** If you had another session which didn't crash, the log file is useless.

<details>
<summary>Click here to see an example of a log file. You should use your own but this will do too.</summary>

```
Hello there! This is Custom Shaders Patch, 0.1.78. All hooks are set and ready to work.
Installing CrashGuard Fault Handler
Steam Name: "your steam name"
Steam ID: "your steam ID"
Steam Community ID: "your steam community ID"
LOADING AC VERSION : 1.16.4 (x64)
-----------PRINTING VIDEO INI-----------
[ASSETTOCORSA]
HIDE_ARMS=1
HIDE_STEER=0
LOCK_STEER=0
WORLD_DETAIL=3

[CAMERA]
MODE=DEFAULT

[CUBEMAP]
FACES_PER_FRAME=3
FARPLANE=1530
SIZE=2048

[EFFECTS]
MOTION_BLUR=6
RENDER_SMOKE_IN_MIRROR=0
SMOKE=2

[MIRROR]
HQ=0
SIZE=512

[POST_PROCESS]
DOF=3
ENABLED=1
FILTER=default
FXAA=1
GLARE=3
HEAT_SHIMMER=1
QUALITY=3
RAYS_OF_GOD=1

[REFRESH]
VALUE=0

[SATURATION]
LEVEL=100

[VIDEO]
AASAMPLES=1
ANISOTROPIC=8
FPS_CAP_MS=0
FULLSCREEN=1
HEIGHT=0
INDEX=0
REFRESH=0
SHADOW_MAP_SIZE=1024
VSYNC=0
WIDTH=0


-----------END VIDEO INI-----------
CURRENT LOCALE en
TagDocumentReader:: couldn't load system/locales/tutorial/en.tag
WM_SIZE 0 0
QueryPerformanceFrequency: 10000.000000
[DX11] MAXIMUM_FRAME_LATENCY: 0
[DX11] MIP_LOD_BIAS: 0.000000
Display mode 0: 640x480 @ 0.00 [1073850899/0] -998642816
Display mode 1: 640x480 @ 0.00 [1073850899/28] -998642816
Display mode 10: 640x480 @ 0.00 [1073850899/280] -998642816
ADAPTER DESCRIPTION
DESCRIPTION: NVIDIA GeForce GTX 1060 3GB
VIDEO MEM: 2988
REVISION: 161

SWAP CHAIN DESC
BufferCount: 1
BufferDesc.Format: 28
BufferDesc.Height: 1080
BufferDesc.RefreshRate: 143.981003
BufferDesc.ScanlineOrdering: 1
BufferDesc.Width: 1920
BufferUsage: 32
Flags: 2
OutputWindow: 263918
SampleDesc.Count: 1
SampleDesc.Quality: 0
SwapEffect: 0
Windowed: 1
IsFullscreen: 0
KGL CREATE FONT Segoe UI with locale 
KGL CREATE FONT Consolas with locale 
[SETTINGS] LIVE_UPDATE: 0
[SETTINGS] MAX_CHANNELS: 256
FMOD running @48000 speaker mode:0 speakers: 0
----- Listing FMOD audio drivers -----
Id: 1
Name: Realtek Digital Output (Realtek High Definition Audio)
System Rate: 48000
Speaker Mode: 7POINT1
Speaker Channels: 8

Currently selected driver: 0
Audio log (AudioEngine.cpp:939): AudioEngine.cpp
Checking FMOD version 67602 required: 67602
Audio log (AudioEngine.cpp:1198): AudioEngine.cpp
Audio log (AudioEngine.cpp:1198): AudioEngine.cpp
[ASSETTO_CORSA] SLEEP_TIME: -1
[ASSETTO_CORSA] WARNINGS_AS_ERRORS: 0
[TIMER] FORCE_TGT: 0
KGL CREATE FONT Segoe UI with locale 
[OPTIONS] AUTOFLIP_RECOVERY: 1.000000
[OPTIONS] DISABLE_SHOW_MODE: 0.000000
[OPTIONS] PROVIEW_MODE: 0.000000
[OPTIONS] RENDER_SPLINE: 0.000000
CREATING YEBIS CAMERA
Creating render target 1920 1080
Creating render target 1920 1080
LOADING PP SET:default
Loading PP set from: system/cfg/ppfilters/default.ini
Default PP filter:default
LOADING PP SET:default
Loading PP set from: system/cfg/ppfilters/default.ini
Creating render target 1920 1080
RE-INSTANTIATE g_pPfxContext 0000000000000000
Numbersofparticles: 20
******** Kunos Simulazioni Physics Engine ********
USING FF LOW SPEED VALUES: 3.000000 kmh MIN_VALUE:0.010000
LOGICAL CPU DETECTED: 4
INITIALISING PHYSICS THREAD POOL WITH 2 THREADS
Initialising threading with: 4 cores
[THREADING] SET_THREAD_AFFINITY_MASK: 0
[THREADING] USE_TIMER_PROCESS: -1
TimerProcess: OFF
Update Clouds Generation to 2_light_fog 
Creating render target 512 128
[MIRRORS] FOV: 10.000000
[MIRRORS] FAR_PLANE: 400.000000
KGL CREATE FONT Segoe UI with locale 
KGL CREATE FONT Orbitron with locale 
[BENCHMARK] ACTIVE: 0
[REPLAY] ACTIVE: 0
[REMOTE] ACTIVE: 0
[LIGHTING] SUN_ANGLE: -208.000000
[LIGHTING] TIME_MULT: 1.000000
[LIGHTING] CLOUD_SPEED: 0.200000
[RACE] AI_LEVEL: 100.000000
[HEADER] VERSION: 2
-----------PRINTING RACE INI-----------
[BENCHMARK]
ACTIVE=0

[CAR_0]
BALLAST=0
DRIVER_NAME=poop
MODEL=-
MODEL_CONFIG=
NATIONALITY=Planet Earth
NATION_CODE=PLA
RESTRICTOR=0
SETUP=
SKIN=white
__CM_DRIVEN_DISTANCE=36492.8561578245

[CAR_1]
AI_AGGRESSION=0
AI_LEVEL=100
BALLAST=0
DRIVER_NAME=Christophe Bonato
MODEL=cky_bmw_m3_touring
MODEL_CONFIG=
NATIONALITY=France
NATION_CODE=FRA
RESTRICTOR=0
SETUP=
SKIN=sapphire black

[DYNAMIC_TRACK]
LAP_GAIN=132
RANDOMNESS=2
SESSION_START=95
SESSION_TRANSFER=90

[GHOST_CAR]
ENABLED=0
FILE=
LOAD=0
PLAYING=0
RECORDING=0
SECONDS_ADVANTAGE=0

[GROOVE]
MAX_LAPS=30
STARTING_LAPS=0
VIRTUAL_LAPS=10

[HEADER]
VERSION=2

[LAP_INVALIDATOR]
ALLOWED_TYRES_OUT=-1

[LIGHTING]
CLOUD_SPEED=0.200
SUN_ANGLE=-208.00
TIME_MULT=1.0
__CM_WEATHER_TYPE=-1
__TRACK_GEOTAG_LONG=-3.99667
__TRACK_TIMEZONE_BASE_OFFSET=0
__TRACK_TIMEZONE_DTS=1

[OPTIONS]
USE_MPH=0

[RACE]
AI_LEVEL=100
CARS=2
CONFIG_TRACK=shibaura_pa_traffic
DRIFT_MODE=0
FIXED_SETUP=0
JUMP_START_PENALTY=0
MODEL=tgn_x_prvvy_bmw_x5m_2020
MODEL_CONFIG=
PENALTIES=1
RACE_LAPS=2
SKIN=white
TRACK=shuto_revival_project_beta

[REMOTE]
ACTIVE=0
GUID=
NAME=poop
PASSWORD=
REQUESTED_CAR=ks_porsche_panamera
SERVER_HTTP_PORT=
SERVER_IP=XX.XX.XXX.XX
SERVER_NAME=
SERVER_PORT=9800
TEAM=
__CM_EXTENDED=0
__FEATURES=WEATHERFX_V1,CLIENT_MESSAGES,CUSTOM_UPDATE,SPECTATING_AWARE,LOWER_CLIENTS_SENDING_RATE

[REPLAY]
ACTIVE=0
FILENAME=temp\AC_060822-171353_O_tgn_bmw_m5_cs_2022_ks_highlands_layout_int.acreplay

[RESTART]
ACTIVE=0

[SESSION_0]
DURATION_MINUTES=720
NAME=car
SPAWN_SET=PIT
TYPE=1
__SPEED_LIMIT=0

[TEMPERATURE]
AMBIENT=14
ROAD=12

[WEATHER]
NAME=2_light_fog

[WIND]
DIRECTION_DEG=321
SPEED_KMH_MAX=5.7
SPEED_KMH_MIN=5.7

-----------END RACE INI-----------
[SESSION_0] TYPE: 1
[SESSION_0] DURATION_MINUTES: 720
LOADING PP SET:default
Loading PP set from: system/cfg/ppfilters/default.ini
Creating physics track: shuto_revival_project_beta [shibaura_pa_traffic]
ADDED TRACK SKIN OVERRIDE: default
LOADING MODEL content/tracks/shuto_revival_project_beta/shuto_revival_project_beta.kn5
VERSION=1
Loading 0 textures
LOADING MODEL content/tracks/shuto_revival_project_beta/SRP_Bayshore_0_9_1.kn5
VERSION=1
Loading 0 textures
LOADING MODEL content/tracks/shuto_revival_project_beta/SRP_Yokohane_0_9_1.kn5
DEBUG TIMER: TrackAvatar::init3D():149.764300
LOOKING FOR: content/tracks/shuto_revival_project_beta/shibaura_pa_traffic/ai/fast_lane.ai
LOADING SPLINE: content/tracks/shuto_revival_project_beta/shibaura_pa_traffic/ai/fast_lane.ai
Loading AI Spline: content/tracks/shuto_revival_project_beta/shibaura_pa_traffic/ai/fast_lane.ai
AI SPLINE VERSION 7
LOADING VERSION 7
Points count: 0
LOADING GRID DATA
Straight 0, start: 0.589828, length: 31644.558594
Straight 1, start: 0.750987, length: 31607.205078
Straight 2, start: 0.090402, length: 31462.804688
Straight 3, start: 0.251092, length: 31099.703125
Straight 4, start: 0.390109, length: 4738.295410
Straight 5, start: 0.585730, length: 3.148576
Spline is at last version
DEBUG TIMER: AISpline::calculateNormals:28.835500
LOOKING FOR: content/tracks/shuto_revival_project_beta/shibaura_pa_traffic/ai/pit_lane.ai
LOADING SPLINE: content/tracks/shuto_revival_project_beta/shibaura_pa_traffic/ai/pit_lane.ai
Loading AI Spline: content/tracks/shuto_revival_project_beta/shibaura_pa_traffic/ai\pit_lane_with_grid.ai
AI SPLINE VERSION 7
LOADING VERSION 7
Points count: 0
LOADING GRID DATA

Scanning 3499 points
SPLINE POINTS COUNT : 226915  | PAYLOADS COUNT : 226915
Loading AI Hints from: content/tracks/shuto_revival_project_beta/shibaura_pa_traffic/data/ai_hints.ini
MAXSPEED_0 START:0.000001 END:0.090400 VALUE:0.000000
MAXSPEED_1 START:0.090400 END:0.174400 VALUE:0.000000
DEBUG TIMER: INIT TRACK SPLINES:12759.735800
DEBUG TIMER: TrackAvatar::initPhysics():12761.423400
IDEAL LINE FROM AI LINE
Kunos Simulazioni: CRITICAL ERROR
ERROR: Reverb node does not exist:AC_REVERB_0

CRASH in:
OS-Version: 6.2.9200 () 0x100-0x1
WARNING: MESH NONAME HAS 463896 vertices
ERROR: SymGetSymFromAddr64, GetLastError: 487 (Address: 00007FF8296A477C)
ERROR: SymGetLineFromAddr64, GetLastError: 487 (Address: 00007FF8296A477C)
00007FF8296A477C (KERNELBASE): (filename not available): (function-name not available)
ERROR: SymGetSymFromAddr64, GetLastError: 487 (Address: 00007FF82BB6485B)
00007FF82BB6485B (ntdll): (filename not available): (function-name not available)
```
</details>

Many parts of an actual log file are omitted here on purpose, since the file is very long.

## Finding the useful info

Starting from the top, we will now go through the useful parts of a log file:

### Custom Shaders Patch Version
On the very top of the file you will see the version of CSP that the game is trying to load.

```Hello there! This is Custom Shaders Patch, 0.1.78. All hooks are set and ready to work.```

Many errors are caused by outdated CSP installations so check <https://acstuff.ru/patch/> and get the **latest version** - not the "recommended" one.

### Steam information
```Steam Name: "your steam name"
Steam ID: "your steam ID"
Steam Community ID: "your steam community ID"
LOADING AC VERSION : 1.16.4 (x64)
```

This is information about the steam profile AC is associated with. Make sure that you are logged in this profile when trying to play the game, to avoid connection and license issues. Your AC version can also be found here. If your game is legal, then this should be 1.16.4. If it is not legal then you will face issues you cannot fix in the future.

### Video card information

Scrolling a bit further down you can find this section:

```ADAPTER DESCRIPTION
DESCRIPTION: NVIDIA GeForce GTX 1060 3GB
VIDEO MEM: 2988
REVISION: 161
```

This is info about the GPU that AC is trying to use. Useful for when you are helping someone else with their game or if you have multiple GPUs.

### Online server information

Scrolling quite a bit further down, you will find this section:

```[REMOTE]
ACTIVE=0
GUID=
NAME=poop
PASSWORD=
REQUESTED_CAR=ks_porsche_panamera
SERVER_HTTP_PORT=
SERVER_IP=XX.XX.XXX.XX
SERVER_NAME=
SERVER_PORT=9800
TEAM=
__CM_EXTENDED=0
__FEATURES=WEATHERFX_V1,CLIENT_MESSAGES,CUSTOM_UPDATE,SPECTATING_AWARE,LOWER_CLIENTS_SENDING_RATE
```
This shows info about the last server you tried to connect to. If you get crashes while joining a server, try singleplayer practice mode instead and then a different server.

### The Crash

This is what helps identify 90% of AC crashes. Scroll down until you find this section. Its near the end of the file.
```DEBUG TIMER: INIT TRACK SPLINES:12759.735800
DEBUG TIMER: TrackAvatar::initPhysics():12761.423400
IDEAL LINE FROM AI LINE
Kunos Simulazioni: CRITICAL ERROR
ERROR: Reverb node does not exist:AC_REVERB_0

CRASH in:
OS-Version: 6.2.9200 () 0x100-0x1
WARNING: MESH NONAME HAS 463896 vertices
ERROR: SymGetSymFromAddr64, GetLastError: 487 (Address: 00007FF8296A477C)
ERROR: SymGetLineFromAddr64, GetLastError: 487 (Address: 00007FF8296A477C)
00007FF8296A477C (KERNELBASE): (filename not available): (function-name not available)
ERROR: SymGetSymFromAddr64, GetLastError: 487 (Address: 00007FF82BB6485B)
00007FF82BB6485B (ntdll): (filename not available): (function-name not available)
```

**What you are looking for is this "CRASH in:" line**. When you find that, look directly above it, past the gap in the log. The last thing written on the log before the gap is what caused the crash.

In our example, it says:
```Kunos Simulazioni: CRITICAL ERROR
ERROR: Reverb node does not exist:AC_REVERB_0

CRASH in:
OS-Version: 6.2.9200 () 0x100-0x1
WARNING: MESH NONAME HAS 463896 vertices
```
This means that this is a Missing Reverb Node error. 