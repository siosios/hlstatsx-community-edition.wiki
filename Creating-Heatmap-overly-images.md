**### Prerequisites**

* The game you want to make overlay images for :)
* A gfx program, ie photoshop or gimp.

**### Creating**

* Create a script eg heatmap.cfg, and put it in your cfg folder of your client (differs from game to game)
* put in the following commands:

`sv_cheats 1`
`developer 1`
`cl_drawhud 0`
`hidepanel all //('4' for L4D)`
`hidehud all`
`r_skybox 0`
`fog_override 1`
`noclip 1`
`net_graph 0`
`cl_showfps 0`
`mat_hdr_level 0`

# Start up your game with startup parameter

`-console +map <map you are going to make heatmap for> +exec heatmap.cfg`
* Set ingame resolution to 1280x1024 (don't care about fps)
* Optional: set Anti-Aliasing and Anisotropic Filtering to 16x
* Move to what you think is the "center" of the map
* Look down as mutch as you can
* Open the console and type
`cl_leveloverview 5`
* if you don't see the whole map change 5 to a higher number, and lower if you see to much of the free space around the map.
* Move around to center the map as much as possible, use aswd (default) keys.
* Copy last line from console similar to this
* Overview: scale 10.00, pos_x -6196, pos_y 5624
* Take a screenshot (default F5)
* don't alter anything on the map. give us the url of where to download image and x,y cords from the "Console line"
* We will then make them "ready" for HLX:CE and add them to the package/svn.

### **Optional Steps**

* To create the nice greyscale image with black background to build your heatmap, i will make a short description based of using version 2.6 of Gimp ([http://www.gimp.org](http://www.gimp.org/)).

* Start Gimp.
* Load your screenshot (that should be in 1280x1024)
* Select the "Open the channels dialog" ([screenshot](https://web.archive.org/web/20110913221224/http://hlxce.com/tmp/channels.png))
* Create a new image 1280x1024 with white background.
* Select your screenshot and "drag and drop" the "red" channel to the new image.
* Save as -> map.jpg (eg de_dust.jpg)
* "Merge Visible Layers" marked.
* "Export"
`Quality = 90`
* "Save"
* What's already done will be displayed [in our svn repository](http://code.google.com/p/hlstatsxcommunity/source/browse/#svn/trunk/extras/heatmaps/src) (so you know what maps to create and not)

* i will try to compile as often as i can and will be for public display @ [http://beta.hlxce.com](http://beta.hlxce.com/)
* Hope we all can help to create heatmaps.
* if you have any questions don't hesitate to ask here on forum or on irc (i will be B|afk, BoNzO|something or similar)
* TY `Zuko for ALOT of maps...

**### Adding Heatmap configuration to the database**

* How to add a new map configuration into the database
* Database fields: (fields starting with * can be left out as defaults in DB work)

`map     = map filename.`

`game    = game code (from hlstats_Games).`

`xoffset = x value of map.`

`yoffset = y value of map.`

`flipx   = if xoffset is a negative, remove the negative and set to 1; defaults to 0.`

`flipy   = Apparently does not have an affect (according to bonzo); defaults to 1.`

`*days   = number of days to parse for heatmap.`

`*brush  = defaults to small.`

`scale   = `

`*font   = font size; defaults to 10.`

`*thumbw = defaults to 0.170312.`

`*thumbh = defaults to 0.170312.`

`*cropx1 = defaults to 0.`

`*cropy1 = defaults to 0.`

`*cropx2 = defaults to 0.`

`*cropy2 = defaults to 0.`

# Example map config:

`map     , game, xoffset, yoffset, flipx, flipy, days, brush, scale, font  , thumbw  , thumbh  , cropx1, cropy1, cropx2, cropy2`

`de_dust2, css , 5290   , 4259   , 0    , 1    , 30  , small, 6    , 10    , 0.170312, 0.170312, 0     , 0     , 0     , 0`