# Ship Import and Preparation Guide

## 1. Initial Blender Project Setup

1. **Delete Default Scene Objects**: Remove all existing objects from the default Blender scene.
2. **Create Collections**: 
   - Right-click to create three new collections:
     - `SHIP SP EXPORT`
     - `SHIP UE EXPORT`
     - `SHIP ENGINES`
3. **Import Ship FBX**: 
   - Go to **File > Import > FBX** and select the ship FBX file.
   - Place the imported model in the `SHIP SP EXPORT` collection.
4. **Save Blender Project**: 
   - Save the project as `<Ship>.blend` in the root directory of the ship.

## 2. Mesh Preparation for Substance Painter

1. **Separate Mesh Components**: 
   - Switch to **Modeling** mode and press `A` to select the entire mesh.
   - Press `P` and select **By Material** to split by material.
   - Select extra assets (green) and press `P` again to split by loose parts.
   - Return to the **Layout** tab, hide the base mesh.
2. **Remove Unnecessary Weapons**:
   - Delete all weapons not intended for gameplay.
   - **Important**: Only retain the weapons that will appear in the game.
3. **Reassemble Mesh**:
   - Unhide the base mesh, press `A` to select everything, then press `CTRL+J` to join all parts back together.
4. **Export Prepared Mesh**: 
   - Export as `SP_STRIPPED_<Ship>.fbx` in the ship root folder.
   - Only select the `SHIP SP EXPORT` collection for export.

## 3. UE Export Collection Configuration

1. **Rename and Copy**: 
   - Rename `SHIP SP EXPORT` as `SP EXPORT`.
   - Duplicate it as `Root_node` in `SHIP UE EXPORT`.
2. **Set Origin**: 
   - Set the origin of the mesh to its center of mass (surface).
3. **Transform Adjustments**:
   - Set transform to `(0, 0, 0)`.
   - Scale up by a factor of 5:
     - Select the UE Export Mesh, press `S`, type `5`, and press **Enter**.
   - Rotate along Z-axis by 90°:
     - Select the UE Export Mesh, press `R`, then `Z`, type `90`, and press **Enter**.
4. **Apply Transforms**:
   - Select the mesh, press `CTRL+A`, and choose **Apply All Transforms**.

## 4. Engine and Weapon Removal

1. **Remove Weapons**:
   - In **Modeling**, press `A` to select the full mesh.
   - Press `P` and split by material. Identify and remove all weapons, including missiles, using a textured reference for asset identification.
   - Select the engines (circular assets at the back) and press `CTRL+C` to copy.
2. **Paste Engines in New Collection**:
   - Create a new collection called `ENGINES`.
   - Paste the copied engine assets by selecting the collection and pressing `CTRL+V`.
3. **Export Engine Point Cloud**:
   - Go to **File > Export > HF Engine Point Cache**.
   - Save as `FX_HJ_UNSC_<Ship>_Engine.hbjson` in the `BAKED` folder.

> **Note**: Requires the HomeFleet in-house Blender add-on from the EnginePointCacheToolset repository.

4. **Uncheck the "ENGINES" Collection**.

## 5. Isolate RCS Components

1. **Create "VJets" Collection**: Isolate RCS thrusters in a new `VJets` collection.
2. **Export VJets**: Export as a Houdini Point Cloud if applicable.
3. **Uncheck "VJets" Collection**.

## 6. Texture Preparation in Substance Painter

1. **Configure Hardware Settings**:
   - Go to **Edit > Settings** and ensure **IRAY Hardware** and **Hardware Acceleration** are unchecked.
2. **Import Prepared Mesh**:
   - Open the Substance Painter file.
   - Go to **Edit > Project Configuration**, select `SP_STRIPPED_<Ship>.fbx` in the ship root folder, and confirm.
3. **Bake Mesh Maps**:
   - Press `F8`, then **Bake Selected Textures**.
   - Press `F9` to return to the painter view once baking is complete.
4. **Set Texture Resolution**:
   - Adjust resolution in the **Texture Set List** on the top-right for the specific class/size of the ship.

## 7. Mask and Texture Export

1. **Backup White Paint Texture Mask**:
   - Right-click the "PAINT MARKINGS-WHITE" layer mask and select **Export Mask as File**.
   - Save as `StripeMask_Backup.tga` in the ship root folder.
2. **Modify Paint Texture Dirt Mask and Logos**:
   - Hide the dirt mask and remove the UNSC logos as required.
3. **Save Texture Mask**:
   - Save the white paint texture mask as `BACKED/<Ship>_StripeMask.tga` and then hide the layer.
4. **Create and Configure Dirt Layer**:
   - Duplicate the paint markings-white layer, rename it as "DIRT", and configure as needed.
   - Export as `BACKED/<Ship>_Dirt.tga`.
5. **Export Textures**:
   - Use the **HF Template** for export.
   - Confirm `.tga` as the file type and start the export.

## 8. Texture Packing Tool

1. **Convert Textures**:
   - Open the Texture Packing Tool.
   - Select the parent folder (e.g., `ASSETS/<Ship>`) and start the conversion process.

## 9. UV Mapping and Final Mesh Export

1. **Create Additional UV Layers**:
   - Select the mesh, open **Properties**, type "UV", and add two additional UV layers.
   - Rename channels as `UVChannel_1`, `UVChannel_2`, and `UVChannel_3`.
2. **Edit UV Maps**:
   - Modify the second UV map for decals.
   - Regenerate the third map with **Unwrap Smart UV Project**.
3. **Final Export**:
   - Export as `SM_UNSC_<Ship>.fbx` in the `BAKED` folder with **Apply Transforms** checked.
   - Ensure only the `SHIP UE EXPORT` collection is selected.
   - In the Geometry tab, change smoothing to **Face** to export smoothing groups correctly.
4. **Save Blender Project**: Save the `.blend` file with the completed setup.