## Hello!
This is the **Wii Exclusive** page, where Wii specific things are talked about!

You might be asking: How do I use vcplib for Wii?

Well you're in the right place!

First of all, install devkitPro with Wii development tools selected! (If you already have devkitPro just open the devkitPro updater that comes in your installation folder and go through installation as normal but select Wii this time.)

Second of all, go install GRRLIB, vcplib for Wii requires it.

After doing all that, you are now ready to use vcplib!


## Wii-Specific changes to your code
Since images are NOT handled by vcplib, you have to change those to their GRRLIB counterparts:

C2D_Image (DO NOT use C2D_Sprite) -> GRRLIB_texImg

Another thing with sprites between both platforms is that on 3DS with citro2d they are converted into one .t3x file, while you still could make a spritesheet, it cannot be done in any of the same ways as on 3DS really, so you'll have to account for that too.

Other than that, most things are the same, however I would advise that you use the GRRLIB template for vcplib for Wii projects.

ALSO, since there are a few differences, I would recommend making two branches (if you are using a Git repo) and having one branch as the Wii version and another as the 3DS branch.