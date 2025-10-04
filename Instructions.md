NOTE
========================
**The current version doesn't require you to extract your gamestate anymore, it can now directly save and load your file** 
However, if you want the old way or the main method is not working, follow these gamestate-method.

* App Directory: If the game document can be located, the application directory will be there, if not, the directory will be the same as the application.

gamestate-method
========================
**This is an old and first method of saving, if the direct saving doesn't work, follow these instructions**

Before starting your ~~shenanigans~~ divine intervention:
* You must use [7-zip](https://www.7-zip.org/) for opening the save-files.
* You must use [Notepad++](https://notepad-plus-plus.org/downloads/) if you want to manually edit `gamestate`
* For further instructions on save files and where to locate them, check the wiki: [Save-game editing](https://stellaris.paradoxwikis.com/Save-game_editing).

Loading gamestate
------------------------
1. Open your `.sav` file and drag and drop the `gamestate` to a folder then drag that file to the screen or open it using the file explorer. **(You must put it to a folder, the application won't read the temp folder)**
   
3. Either way, the application will freeze as it tries to read the contents.

Saving gamestate
------------------------
After you've made changes to your gamestate, follow these steps

* The results of the changes are located: `.../export/`

1. Make a copy of the .sav file you used to extract your `gamestate` **DON'T ARCHIVE, MAKE A COPY** 
2. Open the copied zip and **DRAG** `gamestate` to the zip so it can overwrite the contents.

Bam! you're done! Congratulations, now the denizens of your galaxy are confused why their constellations have changed in just a day. Was there a large clusters of wormhole that transported everyone there? Did some shmuck invented teleportation and suddenly pressed the big red button? or is everything just a simulation? Who knows? **Maybe it has always been there. What was, will be; What will be, was.**

Miscellaneous Instructions
========================

Changing to another save-file
------------------------
If you want to change to another save-file, simply drag your new `.sav` or `gamestate` to the screen
* If there is an error or bug, exit the application and open it again.

A manual way to edit
------------------------
If you want to edit other variables outside the editor's control, simply load the file to the editor, don't close it then open the directory `.../gamestate/galactic_object/` and edit the star of your choosing then use the save function of the editor.

