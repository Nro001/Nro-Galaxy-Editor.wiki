**If there are any other issues, please go to the Issues tab and post your problem including your modified gamestate file if you can.**

All the stars are gone! Why? Did the Prethoryn or Unbidden came?
========================
If you directly save-load
------------------------
* It might be an issue during the saving process especially with bigger files or lack of memory. If problems persist, follow the saving method on [gamestate-method](https://github.com/Nro001/Nro-Galaxy-Editor/wiki/Instructions#gamestate-method) 

If you followed the gamestate-method
------------------------
* You created/archive a new .sav file, it is not recommended as it would require following these [compression configurations](https://stellaris.paradoxwikis.com/Save-game_editing#Compression_on_Windows). You should only copy your .sav file, open it in 7zip and drag your modified gamestate there so it is overwritten.
  
* There's an error on how the *gamestate* was formatted, there was an issue with the double brackets `}}` instead of `} new line }`, as of the current version of this editor, it is now fixed but there might be mishaps similar to this, please create an issue.

I can't click anything on the editor
========================
* Sometimes the entities are not deleted or replaced properly, just save and close the application.

