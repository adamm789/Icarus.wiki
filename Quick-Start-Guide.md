# Simple and Advanced Modpacks  
Both simple and advanced modpacks need to go through the first few steps.  
Note that while the UI may change, the general flow should (hopefully) stay the same. This is currently accurate for 2022.11.28.1

![Simple ModPack 1 - 75](https://user-images.githubusercontent.com/114926302/205420682-8f9426e8-4629-4b4c-99ff-62409d608318.png)

0. Settings: Set the game path. It should point to game/sqpack.
   - The program may freeze momentarily the first time it is set. This probably won't happen on subsequent uses.
   - You shouldn't have to set the game path each time this is run (except for when a new version is released, maybe).    
1. Search: Search for the item you want to replace. (Technically, this can be done whenever, but for clarity is mentioned now)  
1.5. Select: Clicking on an item in the list will "select it" and fill the section above the list (the part mentioned in 2.5).    
2. Import: Browse to the file(s) you wish to import. You can also drag and drop valid files.  
   - Valid files include: fbx for models; 4x16 dds for material colorset (like those exported from TexTools); png, dds, and bmp for textures; and ttmp2
   - When importing simple ttmp2 files, they are not immediately added. You can either "inspect" the modpack to import only some of the included mods. Or you can simply click "Import All Mods" to include everything.   
2.5. Vanilla import: Alternatively, if you wish to include some of the original assets from the game, you can by pressing the appropriate button.  
      - Models: The dropbox determines which race's model will be included. Here, clicking the "Add Vanilla Mdl" will add the Male Midlander Abes Jacket model.  
      - Materials: "Add Vanilla Mtrl" will (try to) add the material associated with the selected model. "Add x variants" should add all mtrls from every item that shares the selected item's model.  
      - Textures: The dropbox determines which texture to add (i.e. normal, multi, diffuse, specular). Only textures that actually exist are included.  
      - Metadata: Adds metadata akin to that found in TexTools.  
Note: while materials and textures should generally work, they may not be fully accurate for items with variants. This is being worked on.   
3. For each file, when you click "Copy From Search", the associated path(s) will be automatically filled such that they replace the item selected in 1.5.
   - In this case, after clicking the "Copy From Search" button, all three items have their paths set to replace parts of the Abes Jacket; the model, the diffuse, and the "A" material specifically.  
   - Again, materials with variants or models with multiple materials may be incorrect.
4. Edit: Edit various aspects of your mods. Using the dropboxes will automatically change the paths.  
   - Of particular note, models do not have their attributes filled, unlike TexTools. 
   - "Is Skin" for models will change it to the default skin material.  
   - More file-specific information will be provided at a later time.  
5. Export: Exporting to TexTools (Simple) creates a "simple" modpack like TexTools, where all included mods are imported. Exporting to "Raw" converts models to fbx, material colorsets to dds, and textures to dds.  
   - Note that this will not include files that were imported raw initially (e.g. you can't export a model to fbx when you originally imported it via fbx)  
   - At the moment, Penumbra export is either limited or outright prevented.  

![Simple ModPack 2 - 75](https://user-images.githubusercontent.com/114926302/205419621-d479cb7a-0697-462f-adf4-c6d7c065b593.png)

5.5 More specific export: Here, only files that are checkmarked will be included in the chosen exported format.  
  
# Advanced Modpacks

![Advanced ModPack 1 - 75](https://user-images.githubusercontent.com/114926302/205419670-2936297b-a514-4e11-9fe0-0d8f7c7a4dad.png)  
  
6. Clicking on the "Advanced Modpack" tab displays this section where you can create and edit "advanced" modpacks, like those in TexTools. You can include a description if you wish. Click "New Page" to add a new page.  

![Advanced ModPack 2 - 75](https://user-images.githubusercontent.com/114926302/205420471-2b28f76b-eff0-4b16-99ea-3489dcd21ced.png)

7. Group: Type the "group" name and press "Add Group." You can add multiple groups.  
8. Option: Type the option name and press "Add Option."  
   - The "single" and "multi" determine whether the group uses radio buttons (can only choose one) or checkboxes (can choose any).  
9. Add mods: Drag the mods on the left (which were imported in the above section) and drop them over the option you wish to add it to.  
   - Multi-select is currently not available. Sorry.  
   - For the mods to appear in the list, you MUST import them as described in the previous section.
10. Edit options: You can add a description or remove mods from the option. No images.  
10.5. You can add more pages if you want.  
11. Export: Export to a ttmp2 file or "raw" as described above. (Honestly, the raw option isn't too different from the simple...)  

# Final Comments  
There is no currently no "undo" for the "deletion" of mods, or "removal" of modpack pages, groups, or options. Be careful.  
Don't move images to be used in texture mods until after you have exported. It only gets the file when exporting and doesn't actually read the file before then. This should change in the future.  
File-specific information will be added at a later point.   
More advanced topics will also be added at a later point.