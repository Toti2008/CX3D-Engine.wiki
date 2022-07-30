Welcome to the CX3D-Engine wiki!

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