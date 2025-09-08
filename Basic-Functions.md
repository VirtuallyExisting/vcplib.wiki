## vcplib_Init()
Performs functions that are required before executing any code (Mostly only rendering, but you should still ALWAYS execute this)

## vcplib_FrameBegin() (Dummy function on Wii)
This may or may not be a 3DS exclusive, I genuinely have no idea, run this before running any drawing-related functions

## vcplib_BeginTopScreen() (Dummy function on Wii)
Do this before any drawing functions you want to use on the top screen

## vcplib_BeginBottomScreen() (Dummy function on Wii)
Do this before any drawing functions you want to use on the bottom screen.

## vcplib_FrameEnd()
Do this AFTER your drawing loop has completed (I don't know how to describe this one well)

## vcplib_Deinit()
Do this to properly exit the application (you still have to break the loop but AFTER you break from the loop this would be executed.)