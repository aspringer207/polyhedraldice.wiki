# FAQ <br>
**My meshes came out wonky and missing parts of the numbers.** <br>
You didn’t select all the vertices when extruding faces. When extruding the faces, you need to hit A or select the meshes using the layer panel, not by dragging a box around them. When you select objects by dragging the box, some vertices are skipped. 

**My font is too big for the faces of all of my dice.**<br>
You can do one of two things. 

Fix #1 is to scale the objects down individually by selecting them one by one, hitting N, changing the scale to .9 (or whatever number you may choose depending on how much you need to scale down) on the X and Y axis, and applying the scale change with CTRL-A-S.

Alternatively, prep a new file and use a smaller point size than the default 250. 

**My font is too big for the faces of some of my dice.**<br>
After pasting the meshes into the document you will use to make the die, scale the objects down individually by selecting them one by one, hitting N, changing the scale to .9 (or whatever number you may choose depending on how much you need to scale down) on the X and Y axis, and applying the scale change with CTRL-A-S.


**Some or all of my numbers didn’t appear on the dice.**<br>
Make sure you have renamed them to 1, 2, 3, etc. The script is written to call the layers based on their names.

**Some of the numbers aren't appearing, and they are named correctly.**<br>
Sometimes if a font or design is complicated, the conversion to mesh gets messy. You're going to need to enable an additional free add-on in Blender called 3D Print Toolbox. Open it from the tools panel and start by clicking "Check All". If you have edges that are not manifold, click "Make Manifold". You may also need to manually remove some of the intersections. After you've cleaned it up, click "Check All" again. When there are no issues, you should be good to run my add-on to make your dice. 

**The measurements are in meters, and my printing software is in millimeters.**<br>
No problem, just change the scale in Blender to MM.  

**I have another problem.** <br>
You can email me at killyourdarlingsdesigns@gmail.com.