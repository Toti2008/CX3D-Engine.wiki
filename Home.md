Welcome to the CX3D-Engine wiki!
# about the engine
This is a simple raycasting engine that im working on, im going to implement level editors and more complex levels with height and stuff like that
this is the first version and its open to modding, **just leave my name in the .c file**
**THIS IS A WIP**
# Modding

**All of the modding and mapping instructions are in the .c file**

# Adding new textures.

to add a new texture, you need to export a **32x32** **bmp** file to **ppm** using gimp

open the ppm file and using **notepad++** remove the first 4 lines and **add a comma to the end of every line using replace**

**at the top of the file add** 
int (texturename)[]=
{

**at the end add**
};

**and leave a new empty line**