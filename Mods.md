##  Mods
![Mods Header](https://user-images.githubusercontent.com/114926302/211702620-02a2a551-f342-4a85-806b-15b335f057e3.png)

All mods will have something like this at the top of their entry.
1. This can be considered the "name" of the mod. If it's vanilla, like in the picture, it tells you the path and the name of the item. If it was imported raw, it'll show the path on your computer to the thing being imported. If it was a ttmp2, I tried to be as descriptive but also succinct in where it was coming from.  
Regardless, you can change it if it makes identifying the mod easier. Just note that this is not saved anywhere else and once you export it, it'll be gone.

2. This is the path the mod is being written to.

3. The "Assign From Search" button copies the item you have selected in the search section to the left (not shown). It will automatically fill in the path in 2) and set up some information to "fill out" the mod. This is specific to each type of mod, for example, models get "groups" assigned a material.

4. Completely remove the file.
Caution: There is currently no "Undo" button.
Caution 2: If you delete a mod that is part of an advanced modpack, it won't show up if you try to copy it in the advanced modpack section (guide on that coming soon™).

## Models
![Model Mods](https://user-images.githubusercontent.com/114926302/211703393-156051ea-0d58-4da9-a482-db9cb19259d3.png)

1. These are the same options that you would find when importing via TexTools and selecting the "Open Editor" button.

2. For models, this dropbox with the races is a helpful button if you want to change the race in the destination path. You are free to manually change the destination path and forego the drop-box if you so desire.

3. This is where you assign the materials to each "group" (1.x, 2.x, etc when exporting as an fbx from a modeling software).

4. This button opens up a new window where you can edit shapes and attributes. Explained further below.

5. The "a" in this picture is a textbox that hopefully makes it easier to change variants, for example from an a.mtrl to b.mtrl.
The "Is Skin?" is a way to quickly swap to the skin path of the race that is selected.

### Editing shapes and attributes
![Model Mods - Edit](https://user-images.githubusercontent.com/114926302/211703943-2ae7ebc9-9559-4686-b78a-cc1785f2a2d2.png)

1. This column will show the shape keys your model has. You can remove them from here, if you wish.

2. This column is where you can assign attributes to each of your "parts" (x.1, x.2, etc when exporting from a modeling software). You can type in the attribute and the press "Add" to assign that attribute to the part.

3. This last column is my way of trying to make assigning attributes a little bit easier.
There are "Presets" which will include the attributes of the original model and attributes of the SmallClothes for the equipment slot (if it applies).  



![Attributes - Standard](https://user-images.githubusercontent.com/114926302/211705403-a91d817c-c756-49a8-a6aa-7826cc0eb310.png)

4. The "Standard" tab (should) contain the attributes that are commonly associated with the equipment slot you have. So, as this is for the Abes Jacket, a piece of equipment for the body, it has wrist, neck, elbow, and "body variant parts." You can drag and drop these into the second column to assign them to specific parts.
Note that this (currently) does not include all of the attributes for each equipment slot. This should change in the future.

5. You can press "Copy" to copy into the second column. The "Part #" will be assigned to the identical one in the second column, if it exists. For example, pressing Copy on the very top entry would copy the elbow attribute into part 1 and wrist attribute into part 2, skipping part 0 (well, technically, it won't copy it because I prevented duplicate attributes, but regardless...)  
You can also drag individual attributes into the second column and drop them over the part you wish to assign it to. For example, mouse over and left-click the box with "atr_ude (Elbow)", drag it over the "Part 0" in the middle column, and drop it, so Part 0 will be assigned the "elbow" attribute. Note that the part in parenthesis is just to better identify what the attribute is. Only the "atr_ude" part gets copied.

## Materials
Coming soon™

## Textures
Coming soon™

## Metadata
Coming soon™