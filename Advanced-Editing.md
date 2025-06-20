## Introduction<br/>
This set of tabs is mostly used for mod authoring, you should find everything you'd need to make or edit most mods.
Most items have tooltips for more details about what they do.

The tabs `File Redirections`, `Meta Manipulations`, `File Swaps` and `Import from Screen` have a header allowing one to switch between the different options of the mod.<br/>
![](image/advanced-editing-header.png)<br/>
From left to right:
- Select the Default Option.
- Refresh the options if the .json have been manually edited.
- Dropdown to select the option currently edited.

## File Redirections<br/>
Used to tell what game file the mod will replace.<br/>
**⚠ All files need to be put in a subfolder into the mod folder to show here.**

See that [section](Modpacking#little-explanation-about-game-paths) for a game path explanation.

![](image/advanced-editing-redirects.png)<br/>
- The two first items are if the mod folder structure is respecting the game path logic, the number is the amount of folder the `Add paths` will ignore, then it will use the rest of the path for the selected files.
- Remove paths will remove path for the selected files.
- Delete selected files is self explanatory, remove the file from the disk.<br/>
**⚠ If a file is deleted than have a redirection set, the redirection will not be removed and the tab [Missing files](#Missing-Files) will show up.**
- Apply changes for the current option and save them to the json.
- Reload files if there is new manually added files into the mod folder.
- The text input box is for filtering the files shown, and the last buttons are for quick selection shortcut.

![](image/advanced-editing-redirects2.png)<br/>

A file can have with multiple redirection **but multiple files can not have the same redirection.** See the [Missing files](#Missing-Files) tab if Penumbra doesn't allow to set a path even though you can't see another file with the game path you're trying to use.<br/>
You can hover the `used x time(s)` on the right to know in which option(s) that file is used.

## Meta Manipulations<br/>
![Advanced_Editing_Meta](https://github.com/user-attachments/assets/19984312-381b-48d9-b832-acbeae8bb68e)
<br/>
- Apply changes for the current option and save them to the json.
- Revert the current changes.
- Add from Clipboard to add any manipulations you have copied before (if any).
- Same as before, except than remove all manipulations not present in the clipboard (if the clipboard have at least one valid manipulation).
- Store all manipulations for that option to the clipboard.
- Write as a Textools file (.meta).
- Remove all values in Meta Manipulations that are equal to their Default Values.
- Import .atch files, this requires the race code in the file path for successful import.

All sections work on the same idea: select what will be affected, then stage the edit with the `+` icon. That will add a new line than can now be edited.

### Equipment Parameter Edits (EQP)<br/>
![](image/advanced-editing-meta-eqp.png)<br/>
Used for various visibility interaction between piece of gear.<br/>
Set the ID of the item and slot to stage the edit, hover each boxes to know what they do.<br/>

Note: If an item hides another slot, it will use the metadata of the same ID for that slot. Example: a body ID 6132 hides the legs and whatever item is currently equipped in the leg slot the metadata of legs ID 6132 will be used.
<details>
  <summary><strong>Detailed list</strong></summary>
  <table>
    <tbody>
      <tr>
        <td><b>Head</b></td><td>Enabled</td><td>Hide Scalp</td><td>Hide Hair</td><td>Show Hair Override</td><td>Hide Neck</td><td>Show Necklace</td><td>Unknown 46</td><td>Show Earrings</td><td>Show Earrings (Human)</td><td>Show Earrings(Au Ra)</td><td>Show Ears (Human)</td><td>Show Ears (Miqo'te)</td><td>Show Ears(Au Ra)</td><td>Show Ears(Viera)</td><td>Unknown 54</td><td>Unknown 55</td><td>Show on Hrothgar</td><td>Show on Viera</td><td>Use EVP Table</td>
      </tr>
      <tr>
        <td><b>Body</b></td><td>Enabled</td><td>Hide Waist</td><td>Hide Thigh Pads</td><td>Hide Small Gloves</td><td>Unknown 4</td><td>Hide Medium Gloves</td><td>Hide Large Gloves</td><td>Hide Gorget</td><td>Show Legs</td><td>Show Hands</td><td>Show Head</td><td>Show Necklace</td><td>Show Bracelet</td><td>Show Tail</td><td>Disable Breast Physics</td><td>Use EVP Table</td>
      </tr>
      <tr>
        <td><b>Hands</b></td><td>Enabled</td><td>Hide Elbow</td><td>Hide Forearm</td><td>Unknown 27</td><td>Show Bracelet</td><td>Show Left Ring</td><td>Show Ring Ring</td><td>Unknown 31</td>
      </tr>
      <tr>
        <td><b>Legs</b></td><td>Enabled</td><td>Hide Thigh Pads</td><td>Hide Small Boots</td><td>Hide Medium Boots</td><td>Unknown 20</td><td>Show Foot</td><td>Show Tail</td><td>Unknown 23</td>
      </tr>
      <tr>
        <td><b>Feet</b></td><td>Enabled</td><td>Hide Knees</td><td>Hide Calves</td><td>Hide Ankles</td><td>Unknown 36</td><td>Unknown 37</td><td>Unknown 38</td><td>Unknown 39</td>
      </tr>
    </tbody>
  </table>
</details>

### Racial Model Edits (EQDP)<br/>
![](image/advanced-editing-meta-eqdp.png)<br/>
Used to tell the game if it needs to use a dedicated model and/or material for a given race/gender.<br/>
Set the ID of the item, race, gender and slot to stage the edit.<br/>
Male Midlander should be always ticked.<br/>
If the box is unticked:<br/>
- For male races other than Midlander, the game will use the midlander model/material.
- For female races, the game will use the female midlander model/material, unless female midlander is disabled then will use the male midlander model/material.

### Variant Edits (IMC)<br/>
![](image/advanced-editing-meta-imc.png)<br/>
Used to manage variant item, variants are different items sharing the same model.
Set the Object type, ID of the item, slot and variant ID to stage the edit.<br/>
The numbers are as follow:
- Material ID
- Material animation ID (material.pap)
- Decal ID
- VFX ID
- Sound ID<br/>

The boxes are used to show or hide submeshes depending of their attributes than can be set in the [Model tab](Model-IO).<br/>

**⚠ Accessories have limited usage of that section as follow:**
- No material animation ID
- Decal ID
- VFX ID
- Sound ID
- Only the attribute `A` works on them<br/>

### Extra Skeleton Parematers (EST)<br/>
![](image/advanced-editing-meta-est.png)<br/>
Used to manage extra skeleton.
Set the ID of the item, race, gender and slot to stage the edit.<br/>
Select the skeleton ID.<br/>

Only face, head gear, chest gear and hair can have an extra skeleton.

### Visor/Gimmick Edits (GMP)<br/>
![](image/advanced-editing-meta-gmp.png)<br/>
Used to manage head gear visor effect.<br/>
Set the ID of the item to stage the edit.<br/>
WIP

### Racial Scaling Edits (RSP)<br/>
![](image/advanced-editing-meta-rsp.png)<br/>
Used to change how size, tail length and burst sliders are affecting a character for a given race.<br/>
Select the race and what you want to modify to stage the edit, then set the value to whatever you want.

### Attachment Points (ATCH)<br/>
![Attachment_Points](https://github.com/user-attachments/assets/24c121a0-50ff-489f-9125-58dcd5770f03)<br/>
Used to define where an item is located when sheathed or unsheathed relative to a given bone and weapon type.<br/>
- Select the race, gender, weapon type, and state you want to modify.<br/>
- Stage the edit to modify coordinates and rotation values.<br/>
- Offset Coordinates are effectively the X, Y, Z coordinates to offset the given object by from it's original origin.<br/>
- Offset Rotation are Float Values that change the X, Y, and Z rotation of the given object from it's origin. **Not in Degrees.**<br/>
- Scale is how large the object should be as listed as a Float value. 1.00 is the default size.<br/>

### Shape Keys (SHP)<br/>
![Shapekeys](https://github.com/user-attachments/assets/b4b4393b-8481-4c56-ba2a-2a4c9f1cd27a)<br/>
Used to define new Shapekeys beyond those found in the Vanilla Game.<br/>
- Select the race, gender, ID (optional), and enter a name to create a new Shape Key<br/>
- Stage the edit to edit if the Shapekey is enabled or disabled.<br/>
- For these Shapekeys to have any effect, they must be present on the Model itself to be toggled.<br/>
- New Shapekeys must follow the format of shpx_ and are limited to a max of 30 characters in length.<br/>
- There can be a maximum of 32 distinct Shapekeys max active, including vanilla Shapekeys due to the game limit of 32.<br/>

### Attributes (ATR)<br/>
![Attributes](https://github.com/user-attachments/assets/33901e8a-2494-42f0-be01-8ad5addc66cd)<br/>
Used to define new Attributes beyond those found in the Vanilla Game.<br/>
- Select the Slot, Gender/Race, ID (optional), and enter a name to create a new Attribute.
- Stage the edit to edit if the given Attribute is enabled or disabled.<br/>
- For these Attributes to have any effect, they must be present on the Model itself to be toggled.<br/>
- These may be added in the Models tab via the Attributes section.
- New Attributes must follow the format of atrx_ and are limited to a max of 30 characters in length.<br/>
- There can be a maximum of 32 distinct Attributes max active, including vanilla Attributes due to the game limit of 32.<br/>

### Global Equipment Parameters (Global EQP)<br/>
![Global_EQP](https://github.com/user-attachments/assets/7a638501-1b2b-466b-a665-aeaadcfc174e)<br/>
Used for forcing a given item, ears, or horn visibility regardless of gear.<br/>
- Set the ID of the item you want to never be hidden and slot to stage the edit.<br/>
- If using Always Show Hats or Always Hide Ears or Always Hide Horns no ID is required.<br/>

## File Swaps<br/>
![](image/advanced-editing-file-swaps.png)<br/>
Used to swap a file to another path, using only game path. Result is the same than extracting the said file and redirecting it to the aimed path, but without the need to store the file.<br/>
- Left text input is for the source path, right is for the targeted path. Don't forget to stage the edit with the `+` icon.
- Apply changes for the current option and save them to the json.
- Revert the current changes.<br/>

## Merge Mods<br/>
![](image/advanced-editing-merge.png)<br/>
Used to either merge or split the current mod.<br/>
### Merge<br/>
The first three lines are for merging, set the target mod in the dropdown, then:
- If the current mod doesn't have any option, set the group and option name. Penumbra will try to either create a new option if needed or add it to an existing option and merge.
- If the current mod have options, Penumbra will try to merge all of them.<br/>
**⚠ If an option in the target mod already have the same redirection in the same option, the merging will fail and revert.**<br/>
### Split<br/>
Used to create a new mod with all or only some options of the current mod. Set the new mod name and select which option(s) you want to split, then hit `Split Off X Option(s)`.<br/>

## Duplicates<br/>
![](image/advanced-editing-duplicate.png)<br/>
Useful for reducing the current mod size on the disk. By default, Penumbra already scan for duplicates and redirect them when importing new mods.<br/>
- `Scan for Duplicates` will generate a hash for each files to compare them. If it find any duplicate, a new button will appear to delete and redirect them, and a list of duplicate found. Hitting that button will remove the duplicate and redirect the files as needed.
- `Re-Duplicate and Normalize Mod` will do as it says, creating folders so all files are arranged as [Groupname]/[Optionname]/[GamePath], duplicating files if needed. **This is especially useful when one wants to edit a mod from Heliosphere.**<br/>

## Material Reassignment<br/>
![](image/advanced-editing-material-reassignment.png)<br/>
**Only shows up if at least one mdl exists in the mod.**<br/>
Used mainly for old clothing mods, this tab is to edit which material the models in the mod will use for the skin.<br/>
Select which race/gender you want to edit, then the material suffix (usually `a`, `b` or `bibo`) and hit the `Change Material Suffix`.<br/>
Alternatively, you can manually edit the material name in the table under and `Save All Changes`.<br/>

## Import from Screen<br/>
![Import From Screen](https://github.com/user-attachments/assets/0c7cbe15-beb8-419c-af18-8f72b21e6e01)<br/>
Used to check game paths and import any model, material, texture and skeleton actually displayed on any actor.<br/>
Displays the current collection the given Actor is using at the time of entering Import from Screen or last Refresh<br/>
You can hide all actor names with Control + Clicking the Eye Icon in the corner to toggle Incognito Mode<br/>
The header is for refreshing the list - this screen doesn't have any auto refresh feature - and to filter it. Hover the various checkboxes and icons for more info.<br/>
You can expand with the `►` arrow to see what is associated to a given asset (model will shows all used materials, material will show all associated textures and shader) and either export a file or add a copy of that file in the current option of the mod.<br/>
Mods currently active on the selected player in their relevant collection are highlighted in Green in Actual Paths.<br/>
Control + Right Click on a Green Highlighted Mod will jump to that mod in your Penumbra Mod List and change to it for Advanced Editing.<br/>
## [Models](Model-IO)<br/>

## [Materials](Material-Editing)<br/>
*Soon(tm)*<br/>

## [Textures](Texture-Import-Export)<br/>
*Soon(tm)*<br/>

## [Shaders]()<br/>
*Unavailable due to DT Shader research ongoing.*<br/>

## Item Swap<br/>
![Item Swap](https://github.com/user-attachments/assets/5cabb9fc-7c1b-42bb-bb25-d0e6110f14e5)<br/>
Used to swap what item a mod replaced, as a new mod or as a new option in the current mod.<br/>
To item swap modded items, the mod granting the modded item must be **enabled** prior to swapping.<br/>
Set the new mod name or the group and option name you want you swap to go, select the slot you want, the item to move and the new targeted item.<br/>
In case the target item have variants, a warning will show saying the amount of variant that swap will affect and hovering that warning shows the names of them.<br/>
Penumbra will show all changes that swap will do.<br/>
**⚠ In case of a mod having dependencies, make sure these are enable in the current collection and tick the box `Use Entire Collection`.**<br/>

The `Between Slots` tab can swap from Hat or any accessory to any accessory or Facewear since these slots are the only one to not include any part of the body. In case you want to swap an item on the hat slot to an accessory, keep in mind than metadata are a lot more limited on these and the new item could loss some of its original features.

## Missing Files<br/>
![](image/advanced-editing-missing-files.png)<br/>
This tab shows up if you delete a file which still have a redirection set to it. If you deleted it on purpose, hit the `Remove Missing Files from Mod` to free the redirection so you could use it again.

## Deformers<br/>
![Deformers](https://github.com/user-attachments/assets/d8ee8399-48df-4a24-ab0e-7647b17c9a9d)<br/>
Allows for the tweaking of PBD files, which are used for Physics based Bone Deformations.<br/>
- This is generally how the game handles racial scaling between races such as Female Midlander, Roegadyn, Elezen without having them look distorted at their relatively different proportions and heights.<br/>
- Additionally this file is used to handle the scaling when it comes to new bones being added from custom skeletons.<br/>
- The editing allowed by Deformers is rudimentary, requiring an existing pbd but allows for changing scale, translation, rotation along with copying values to new bones provided you can supply the name.