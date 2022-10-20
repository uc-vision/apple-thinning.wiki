To have a textured mesh visible in Godot with GLES 2.0, texture image format and export settings should be the following.  

- Texture should be in BMP format
- The model should be exported as GLTF 2.0 (Embedded) format

## Prerequisites

- Blender 3.2 or later.
- Godot v3.4.3 stable

## Steps

1. Create a Blender project and build a mesh.
2. Select a mesh you need to have a texture on.
3. Switch to UV Editing mode.
4. On the top tool bar of Edit mode workspace, click "UV".
5. In the dropdown, click on "Smart UV Project". 
6. Open a new UV editor workspace on the side. 
7. Click "New" on the top of the UV editor. 
8. Give a name to a texture, image size in pixels (use the power of two), base color to something similar to the final texture you want, and untick Alpha if you don't need to set transparency on the texture. Hit OK to create the texture. 
9. Creating a texture does not automatically save nor apply the texture. Click "Image" on the top left on the image editor, and Click "Save As". 
10. On the file save window, change the File Format to BMP and leave other settings as default. Save the image in your preferred location.
11. Assuming your are still have Texture Paint mode open on the side, open the Active Tools and Workspace settings on the right panel.
12. Under the Texture Slots section, select the Mode to be "Single Image". Click "Open" and load the BMP image you've just saved in the Image Editor.
13. Filling the Texture Slots is not enough to export the material. Go to the Material tab in the right pane. 
14. Change the default material name on the top of the Material menu.
15. Go to the Surface section. Although Node Editor can be used, for a simple material with one texture image, you can click on a yellow dot on the Base Color menu.
16. Select Image Texture on the pop up menu. Load the texture image you want to use.
17. Paint the texture how ever you want. 
18. To export, go to the top tool bar, click File. Select Export > glTF 2.0 (.glb/.gltf). 
19. In the export settings, change the Format to "glTF Embedded (.gltf)". 
20. Under "Include" section, check Limit to "Selected Objects". This will ensure you don't export camera and lights in the scene. 
21. Under Transform section, check "+Y Up" to have consistent y-axis when imported to Godot. 
22. Under Geometry section, check Apply Modifiers. Materials should be Export and Images to be Automatics. Do not check the Compression.
23. Select the location to save as an dedicated import folder. For this apple thinning project, inside Assets > MeshImports. Since GLTF file is not a native Godot scene format, making a MeshImports file to store original model files is important. 
24. Click Export glTF 2.0. You will be seeing a new GLTF file and a texture BPM file. You may see a red cross at the start of the file name. Don't worry about this. 
25. Double click on the GLTF file. Godot will prompt how you would like to open the file. Select "New Inherited" to open a new scene inherited from the GLTF file but in a native Godot file format, `.tscn`. 
26. Save the `.tscn` scene to a folder. In the apple thinning project, there is a Assets > Meshes folder.
27. Instantiated the native scene into your preferred scene. You don't need to touch the GLTF file anymore. If you need to edit the mesh, it can be done in the inherited `.tscn` file.