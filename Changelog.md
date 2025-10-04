**2.0: A Complete Remake**
------------------------

This is a complete remake from the ground-up from code to art, the previous changelogs only reflects the previous version.
Check the controls for the features

**Saving and Loading**: You can now save and load your save-file without extracting `gamestate`
* * Added a save-as function 
* * Fixed most lag and freezing issues

**Editor**
* * Undo and Redo function
* * Configuration for various options
* * Loading/Progress bar for saving and loading
* * Grid Mode `G`
* * Shortcuts to search, new, save, grid mode
* * Scalable and Minimizable editors

**Star Editing**
* * Can click at the X and Y bars to type
* * Can now click on the individual buttons of each digit to increase or decrease them
* * Can modify drag threshold using config panel
* * Can modify pickable range using config panel (might overlap)
* * Can be scaleable both name and star
* * Toggable simplified version (Grid Mode)

**Hyperlane Editing**
* * Can now change the behaviour after pairing stars
* * Can toggle attaching and detaching
* * Can change color and width of the lanes appearance in the editor

**Nebula Editing**
* * Can click stars to add/remove them
* * Can edit properties of a nebula
* * Toggable simplified nebula (Grid Mode)

**Search**
* * Can ping the star
* * Can teleport to the selected star
* * Can click the star through the search

<img width="1278" alt="image" src="https://github.com/user-attachments/assets/ccebd605-a3d1-47ad-80aa-5c04ab3f457f" />

**1.8: Optimized and Bridge**
------------------------
Notice: Not tested in-game since I've stopped playing for months, make an issue if there's another bug, the editor can read the modified save file so at the very least it should work.

* PROPER VERSIONING
* Added an option to make hyperlanes bridged or not
* Fix another empty galaxy issue due to double bracketing bug
* Reduce memory consumption when saving -> less chances of empty gamestate. Who would have thought changing one method by chance would reduce the lag greatly.
* Added notice of the freezing when saving starts.

**Anyway, I still have no plans of working with this editor again, I don't have an incentive rn.**

**1.6: Nebula + Reworked UI**
------------------------
Woah, quite a jump in the version number there!

* Added nebulas to the map so now you can see which are included and how large it is
* Nebula Editor, including/excluding stars, change size and position of nebula
* Reworked the UI to pretty much look similar to baseline Stellaris
* Reworkd the appearance of star classes, now includes binary and trinary classes!
* File explorer added in the starting menu as an alternate to dragging the file.
* Search has now categories of star classes
* Improved searching algorithm, now includes stars with similarity
* Fixed numbers completely being rounded.
* Added [Controls] tab
* Added a guide to which star you are hovering
* Added sliders to some editors
* `Drag` - Right mouse button
* `Scale UI` - Ctrl [+ -] 
* Disabled Sandbox for now due to UI changes, you can use the previous version for it.
  
<img src="https://github.com/Nro001/Nro-Galaxy-Editor/assets/107048186/68924dc6-6a30-4370-9754-44c96df50ee2" width="575.21" height="337.8"> <img src="https://github.com/Nro001/Nro-Galaxy-Editor/assets/107048186/fb32ca6a-3049-44cf-95f6-4c0d644f5793" width="500" height="337.8">


  


**1.4.0: Fixed for 3.10x**
------------------------
It now works with 3.10x games, I might add new features like wormhole editing but I'm still too busy right now.

* Now works for 3.10+ Stellaris, they changed the format a bit, my code was specific on how it edits the variables so I had to change it.
* Added mouse wheel to zoom
* Tweaked Search feature
* Changed JSON to a format that isn't one-lined (didn't know it was possible)
  
**1.2.0: Sandbox**
------------------------
This might be my last big update for this editor, I'm too busy irl.

* Added Square Spiral and Ring maker
* Added Demo button on start screen
* Rewrote most of the code so it runs more faster now.
* Reworked some of the UI
* Switched to JSON format
* Removed Lua dependency and converted to purely GDScript
* Removed gdunzip

**1.1.0: UI + Video Tutorial**
------------------------
I have been to busy with uni these days so I can't do any big changes with the editor

* Made the UI less crappy and added some small features
* Added much need information in the editor
* Made a video tutorial
* Updated README.md 

**1.0.0: Search and Isolate Star functions added**
------------------------
My Uni officially starts this week so I won't be touching this project unless it's bug fixes.

* Search function: Uses Engine's String:Find function
* Isolate Star function
* Link Button to GitHub
* Fixed Camera boundaries due to [Flip]
* Changed [Info] to act like a tooltip
* Fixed starbase_mgr getting cut or missing from [gamestate] method
* Removed "galactic_object" from galactic_object-modified for convenience
* [Escape] key added to cancel Editor
* Fixed Hyperlane being on top of Star
* Updated README.md 

**0.9.0: .sav file now draggable, output directory opens**
------------------------
Minor additions for convenience.

* [.sav] files or the save-file itself can now be dragged to the screen!
* The output directory will now open after saving is finished.
* Fixed [Resume], now works properly
* Fixed clearing previous maps, made a better alternative.

**0.8.0: It can now save!** Repository now public.
------------------------
Now I take a break.

* Added save feature
* Map is now inverted at x-plane by default as to imitate the galaxy map. *toggleable*
* Added a resume previous session feature, off by default
* Updated README.md

The coding is a bit of a mess, Function>>Optimize, but it works as intended.

_Fear the Blorg Aeternum!_

<img src="https://user-images.githubusercontent.com/107048186/183735974-93249845-a2a7-458e-95a5-b47e26544c30.png" width="631" height="384">


**0.7.0: Drag-drop savefile, read, parse, generate visual.**
------------------------
* Added [https://github.com/gilzoide/godot-lua-pluginscript](https://github.com/gilzoide/godot-lua-pluginscript), rewrote my lua scripts from scratch
* Parses the contents of the star section of the save game using Lua since their string functions are crucial for pattern-matching.
* It can get most from elements to sub-elements either if it's used right now or not but I'm still confused why it can't get some things sometimes,  added contingencies as solution for necessary variables especially the `bridge` variable in the `hyperlane`.
* Can drag and drop `gamestate` file to the executable to start the visual generation, so far it's the only way to initiate it.
* Added temporary icon for the application
* No way to save the changes automatically yet, that's another headache I can't afford right now. Use this as a guide what to edit on your savefile for now.
* It's a mess of a code but no errors so far.

_Merged too many savefiles in one, the parallel universes are merging!_

<img src="https://user-images.githubusercontent.com/107048186/183307433-4008290b-4071-4eee-98f9-dba6cb04abb9.png" width="420" height="355">

**0.6.0: Edit Stars by dragging and clicking and optimized all code**
------------------------
For a month now, I have coded all the basic features needed to edit star position and the hyperlanes from scratch. The only thing I'm lacking of is translating the Lua code I made for parsing and packing, which might be another headache. Therefore, I will take a break from this after I complete my summer classes cause this is turning into my addiction.
* Optimized all code, by optimized, I compressed lines into a "for (key) in (array)" hell.
* Added ability to edit stars by dragging and clicking arrows

**0.5.0: Star Editor**
------------------------
It can now edit Star Position through input, It's already 4AM in my country and I'm still doing this thing while I still have freaking projects for the summer, I need help in addiction. I have basically finished all things I need to do for coding except for translating the Lua I coded  into this language. They complete the puzzle but they don't fit yet.
* Added ability to edit stars through coordinate input
* Added better UI button texture, from scratch

**0.4.0: Hyperlane Editor**
 ------------------------
* Added buttons to toggle visiblity for names, stars and hyperlane
* Added the ability to add and remove hyperlanes
 
**0.3.0: GODOT:**
 ------------------------
 After trying countless studios, I find it more comfortable to use Godot-Engine since I don't have to deal with problems that will take my focus out of the things I need to do especially with my measly coding skill.
* Created a basic star and hyperlane generator
* Created textures for the map,buttons and stars 
* Moved to a different Github repository

**0.2.0: Replit, Encoding and Decoding**
 ------------------------
`##Old README##`
I HAVE SUMMER CLASS AND I SPENT A WHOLE WEEK PROCRASTINATING BY CODING THIS THING WHOLE WEEK

_Results of mass editing: changing the coordinates work but changing the hyperlane crashes_

<img src="https://user-images.githubusercontent.com/107048186/177850451-0274c56a-cdd4-4357-a741-e380f98c53d8.png" width="480" height="330">


* Cleaned the test files except for the saves, optimized parsing and packing.
* Added else if statement because the string pattern matching goes bananas and decides to switch to another pattern type.
* Can read then write and replace.
* Positions can be changed, doesn't seem to crash but hyperlanes are an issue, they cause the crash on mass edit
* Now detects bridge=yes variable from hyperlane, (what are they use for??)

* I'll stop this for now, spent a week doing this, still have summer classes so, will take a break in a month

**0.1.0: Roblox Studio**
------------------------
My only intention was to visualize my map so I can edit them, now look what happend, I made this for a whole month and more and ~~more!~~...