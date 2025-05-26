# Static Mesh Animation

## Blender Setup

![Blender Frame settings](https://github.com/user-attachments/assets/d02c591d-45a8-42da-a91e-3d27409d7932)

- Make sure the scene is set up with the correct settings: Starting at frame 0 and 30fps
- We animate the meshes directly in Object Mode in Blender
- All objects that will be exported need the prefix “S_” → “S_Logic_BufferGate_Platform”
- You can set up a hierarchy of different meshes in Blender, make sure to
    - Parent: Object (Keep Transform Without Inverse)
      <br><img src="https://github.com/user-attachments/assets/3acf8adf-41aa-4a69-a3b2-230b5aafc604" width="500">

    - Important: If the pivot is not at the origin you need to create Empty objects at the origin of the child object and put these between the animated object and its parent, so that the location and rotation are zeroed out.
        - Make sure to parent as above with “Object (Keep Transform Without Inverse)”
        - Also make sure to give the empties proper names, so it’s easier to manage the file
      <br><img src="https://github.com/user-attachments/assets/18804a35-9a7c-4a63-98ed-65366d2c8085" width="500">
        
## Creating Animations

- The animation for each object needs to be the same length
    - So even if a part only moves at the end of the animation, you should add a keyframe on the first frame
- Give the Action that is created a meaningful name
    - Best practice is to use the object name and a suffix that describes the animation
      <br><img src="https://github.com/user-attachments/assets/371c7d16-34fe-48d3-a5ba-81a267136e62" width="300">
        
- Once you’re done, press “Push Down” to add the Action to the NLA Editor
    - You can reassign the animation to the object afterwards to edit it. No need to “Push Down” again
      <br><img src="https://github.com/user-attachments/assets/9b6b9a90-3eb0-475f-b28c-a9515d69c334" width="300">

## Export using scripts

1. [mmt_staticMesh_Export](https://github.com/MassiveMiniteam/OddModKit/blob/main/Tools/mmt_staticMesh_export.py)
    - Make sure an Export folder is set up either in the same directory or above
      <br><img src="https://github.com/user-attachments/assets/68895421-353b-4aa6-889d-eb652b764595" width="300">  <img src="https://github.com/user-attachments/assets/0e0f890c-49bd-4e86-af62-f00cfb8237ed" width="300">
    - Select all parts of the mesh, load the script into Blenders “Scripting” view and run the script
      <br><img src="https://github.com/user-attachments/assets/56b982d4-34d9-4b71-9c30-565e8334268e" width="500">
    - If the script is already loaded and shows a red question mark, unlink and reload the script again
      <br><img src="https://github.com/user-attachments/assets/b7656f97-920f-44fc-80e0-6ce02d4cf438" width="500">
    - The parts will be moved to the origin and exported individually with their names as filenames into the Export folder
    - Make sure to give the parts proper names, starting with “S_”
2. [mmt_animation_export](https://github.com/MassiveMiniteam/OddModKit/blob/main/Tools/mmt_animation_export.py)
    - Double check that the animations are visible in the NLA Editor
      <br><img src="https://github.com/user-attachments/assets/ab05f57f-8751-42a6-bc62-2b859f08b106" width="300">        
    - Select all parts that you have animated
    - Load the script into the “Scripting” view and run it
    - The parts will be exported into the Export folder with the same name as the part, replacing the “S_”-prefix with “A_”

## Export without scripts

The following is covered by the [mmt_staticMesh_Export](https://github.com/MassiveMiniteam/OddModKit/blob/main/Tools/mmt_staticMesh_export.py) and [mmt_animation_export](https://github.com/MassiveMiniteam/OddModKit/blob/main/Tools/mmt_animation_export.py) scripts, if you decide not to use them make sure to follow these steps

- Before exporting move the mesh to the origin to preserve the pivot
    - Otherwise the pivot will be offset after importing it to Unreal
    - On a technical level it won’t make any difference for the animation curve, but for preview purposes it’s better to move the object
- If you set up a hierarchy in Blender, unparent the objects before export or you will get multiple clips per object
    - For example you have a Saw parented under Building
    - The Building jumps up and down, the Saw has its own rotation animation
    - If these stay parented during export and import both animation tracks will be applied to both object and you’ll have to delete the unnecessary clips in Unreal
- Blender Export settings
      <br><img src="https://github.com/user-attachments/assets/72ff1737-6be8-4c3d-8622-1e368eba07e8" width="200">  
- Make sure to export every object separately
- If the static mesh is not in Unreal yet, please also export the individual meshes without animations
- Make sure to give every file an appropriate name
    - “S_”-prefix for all static meshes
    - “A_”-prefix for all animations

## Import to Unreal

- Create a new folder called “Meshes”
    - Import the static meshes (files starting with “S_”)
- Add all meshes to the blueprint
    - Set the hierarchy up the same way you set it up as in Blender
        - If “S_Lid” was a child of “S_Platform” in Blender it needs to be a child in Unreal as well
      <br><img src="https://github.com/user-attachments/assets/cd6d6bf6-a583-4692-a480-b0ecd5d97d6c" width="400">  
      <br><img src="https://github.com/user-attachments/assets/526580e2-b3ba-48b8-989f-8d4517b20730" width="400">        
    - After setting up the hierarchy, position the items using the values from Blender
        - Location: X = X*100, Y = Y*-100, Z = Z*100
        - Rotation: X = X, Y = -Y, Z = Z
        - If you used Empties as a buffer, use those values, as the location on the object itself should be 0 in this case
- Create a new folder called “Animations”
    - Import the animations (files starting with “A_”)
    - Make sure to switch on Preserve Local Transform in the import settings
      <br><img src="https://github.com/user-attachments/assets/88fcb36c-45c6-4282-9138-7e9d11e3b488" width="400">          
- Unreal will create animation clips and skeletal meshes
- To keep things clean you can move the skeletal meshes, skeletons and physics assets into a folder “Skeletal Meshes” within the animation folder
    - These objects are only necessary to preview the animation, but not for anything else

### Animation Curves

- Right-Click in the content browser, Miscellaneous —> Data Asset, create a “StaticMeshAnimationContainer”
    - Give it an appropriate name, e.g. “AC_Loom_Active”
- From the Lord of Construction menu select “Open Animation Importer”
      <br><img src="https://github.com/user-attachments/assets/4fde8f46-5723-4abf-9880-e0e574994c24" width="800">     
- Click on the StaticMesh Importer tab
      <br><img src="https://github.com/user-attachments/assets/8cb3937f-145e-4efa-975e-4aac792f7bc6" width="500">     
- Select your Animation Sequence
- If no animation Montage has been created yet you’ll be prompted to create one
      <br><img src="https://github.com/user-attachments/assets/2ac9e8ca-86dc-45d7-85c6-d895600a961e" width="500">     
- Add the previously created Animation container to the “Static Mesh Anim Container” Slot
- Make sure the track name is correct: This is the mesh’s name from your blender file
    - It also needs to be the same name of the mesh inside the Blueprint (see below)
- Click “Update Static Mesh Animation”

### Blueprint Setup

- Check that the meshes in the Blueprint are all correctly named and positioned, as described before
    - As mentioned before, make sure the name of the mesh is the same name as the animation track
- In the Components tab select “AnimationPresentation” and continue on the Details Tab
    - Under “Animation Presentation Component”, “Animation Container Mappings” add a new element
    - Choose “isCrafting” under tag and add the previously created animation container
      <br><img src="https://github.com/user-attachments/assets/902763ab-f7e5-492e-ae06-a507ccb3ae9f" width="800">
    - "isCrafting" is the only animation that Workstations will play by default. Any other animation tag will have to be triggered by hand with the Animation Presentation component's "Play Animation with Tag" function and stopped with the "Stop Animation with Tag" function.
![image](https://github.com/user-attachments/assets/3f909b19-bf67-4d27-971c-66dccb172065)
