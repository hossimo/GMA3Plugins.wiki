GetPath
## GetPath(string:path | int:index, [object:undo]) : bool
### Brief:
⚠ Needs more information ⚠

Returns a path based on a string or index value

### Parameters:
 Name | Description | Optional
-- | -- | --
 string \| int : path \| index  | Path Type |

### Returns:

string : Path

the Numerical index will likely change from version to version of the console, so it's probably best to use the string representation, however, we dont have a complete list at this time.

This is a Dump of indexes 1 thru 100 from a grandMA3 Light from version 1.8.1
```
1 
2 
3 C:/ProgramData/MALightingTechnology
4 C:/ProgramData/MALightingTechnology/gma3_1.8.1
5 C:/ProgramData/MALightingTechnology/installation_packages
6 C:/ProgramData/MALightingTechnology/gma3_software_update
7 C:/Program Files/MALightingTechnology/gma3_1.8.1/bin/web_daemon
8 C:/ProgramData/MALightingTechnology/gma3_1.8.1/onpc
9 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared
10 C:/ProgramData/MALightingTechnology/gma3_1.8.1/onpc/config
11 C:/ProgramData/MALightingTechnology/gma3_1.8.1/onpc/config/usb
12 C:/ProgramData/MALightingTechnology/gma3_1.8.1/onpc/temp
13 C:/ProgramData/MALightingTechnology/gma3_1.8.1/onpc/temp/undo
14 C:/ProgramData/MALightingTechnology/gma3_1.8.1/onpc/temp/crashlogs
15 C:/ProgramData/MALightingTechnology/gma3_1.8.1/onpc/temp/crashlogs/processed
16 C:/ProgramData/MALightingTechnology/gma3_1.8.1/onpc/temp/crashlogs/invalid
17 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/shows
18 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/backups
19 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/demoshows
20 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource
21 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/web
22 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/language
23 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_color_themes
24 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/shaders
25 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/textures
26 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/fonts
27 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/lib_fixture_types/gobos
28 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/lib_fixture_types/gobos/.cache
29 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/lib_fixture_types/meshes
30 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_symbols
31 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_gels
32 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_agendas
33 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_addons
34 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_menus
35 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_plugins
36 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_macros
37 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_matricks
38 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_presets
39 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/lib_fixture_types
40 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/lib_fixture_types/grandma2
41 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/lib_fixture_types/grandma3
42 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/keyboards
43 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_keyboard_shortcuts
44 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/software
45 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_viz
46 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_mvr
47 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_dmxcurves
48 C:/ProgramData/MALightingTechnology/gma3_library
49 C:/ProgramData/MALightingTechnology/gma3_library/media
50 C:/ProgramData/MALightingTechnology/gma3_library/media/sounds
51 C:/ProgramData/MALightingTechnology/gma3_library/media/videos
52 C:/ProgramData/MALightingTechnology/gma3_library/media/images
53 C:/ProgramData/MALightingTechnology/gma3_library/media/symbols
54 C:/ProgramData/MALightingTechnology/gma3_library/scribbles
55 C:/ProgramData/MALightingTechnology/gma3_library/appearances
56 C:/ProgramData/MALightingTechnology/gma3_library/netkeys
57 C:/ProgramData/MALightingTechnology/gma3_library/inout
58 C:/ProgramData/MALightingTechnology/gma3_library/inout/osc
59 C:/ProgramData/MALightingTechnology/gma3_library/inout/sacn
60 C:/ProgramData/MALightingTechnology/gma3_library/inout/artnet
61 C:/ProgramData/MALightingTechnology/gma3_library/inout/dcremotes
62 C:/ProgramData/MALightingTechnology/gma3_library/inout/dmxremotes
63 C:/ProgramData/MALightingTechnology/gma3_library/inout/midiremotes
64 C:/ProgramData/MALightingTechnology/gma3_library/inout/outputconfigurations
65 C:/ProgramData/MALightingTechnology/gma3_library/inout/deviceconfigurations
66 C:/ProgramData/MALightingTechnology/gma3_library/fixturetypes
67 C:/ProgramData/MALightingTechnology/gma3_library/fixturetyperesources
68 C:/ProgramData/MALightingTechnology/gma3_library/fixturetyperesources/gobos
69 C:/ProgramData/MALightingTechnology/gma3_library/fixturetyperesources/meshes
70 C:/ProgramData/MALightingTechnology/gma3_library/fixturetyperesources/3dmeshpoolthumbnails
71 C:/ProgramData/MALightingTechnology/gma3_library/mvr
72 C:/ProgramData/MALightingTechnology/gma3_library/users
73 C:/ProgramData/MALightingTechnology/gma3_library/userprofiles
74 C:/ProgramData/MALightingTechnology/gma3_library/userprofiles/views
75 C:/ProgramData/MALightingTechnology/gma3_library/userprofiles/viewbuttons
76 C:/ProgramData/MALightingTechnology/gma3_library/userprofiles/cameras
77 C:/ProgramData/MALightingTechnology/gma3_library/userprofiles/screenconfigurations
78 C:/ProgramData/MALightingTechnology/gma3_library/userprofiles/renderqualities
79 C:/ProgramData/MALightingTechnology/gma3_library/userprofiles/meshes
80 C:/ProgramData/MALightingTechnology/gma3_library/agendas
81 C:/ProgramData/MALightingTechnology/gma3_library/certificates
82 C:/ProgramData/MALightingTechnology/gma3_library/colorthemes
83 C:/ProgramData/MALightingTechnology/gma3_library/datapools
84 C:/ProgramData/MALightingTechnology/gma3_library/datapools/plugins
85 C:/ProgramData/MALightingTechnology/gma3_library/datapools/layouts
86 C:/ProgramData/MALightingTechnology/gma3_library/datapools/executorconfigurations
87 C:/ProgramData/MALightingTechnology/gma3_library/datapools/macros
88 C:/ProgramData/MALightingTechnology/gma3_library/datapools/matricks
89 C:/ProgramData/MALightingTechnology/gma3_library/datapools/presets
90 C:/ProgramData/MALightingTechnology/gma3_library/datapools/groups
91 C:/ProgramData/MALightingTechnology/gma3_library/datapools/sequences
92 C:/ProgramData/MALightingTechnology/gma3_library/datapools/worlds
93 C:/ProgramData/MALightingTechnology/gma3_library/datapools/filters
94 C:/ProgramData/MALightingTechnology/gma3_library/datapools/executorpages
95 C:/ProgramData/MALightingTechnology/gma3_library/datapools/timecodes
96 C:/ProgramData/MALightingTechnology/gma3_library/patch
97 C:/ProgramData/MALightingTechnology/gma3_library/patch/stages
98 C:/ProgramData/MALightingTechnology/gma3_library/patch/dmxcurves
99 C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_render_qualities
100 
```

### Examples:
```lua
    Echo(GetPath(35))
    Echo(GetPath("plugins"))
    -- both return C:/ProgramData/MALightingTechnology/gma3_1.8.1/shared/resource/lib_plugins on a windows PC.
```

<!-- 
⚠ Warning
🛑 Error
❓ Question
✔ Optional
-->