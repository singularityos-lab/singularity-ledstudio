---
title: LED Studio
description: Draw scenes for a small LED matrix.
---

LED Studio creates the animations shown on the LED matrix of some devices, such as the 13 x 8 matrix of the Arduino UNO Q.

## Create a scene

1. Press <kbd>Ctrl</kbd>+<kbd>N</kbd>, or start from a template: Now Playing, Notifications, System Load or Battery.
2. Add a **Text**, a **Drawing** or a **Bar** layer from the **Insert** tab.
3. Select a layer and change its position, brightness, speed and blinking in the inspector. Press <kbd>F4</kbd> if the inspector is hidden.

Texts and bars can show live values, such as the battery level. **Show Only When** hides a layer until its condition is true.

## Draw

Click the LEDs to light them. **Pixel Brightness** sets how strong they are and <kbd>E</kbd> switches to the eraser. Add frames to animate the drawing. <kbd>,</kbd> and <kbd>.</kbd> move between frames, and **Frame Duration** sets their speed.

## Try it and use it

**Preview on Matrix** shows the scene on the device while you work. **Use on Matrix** makes it the scene the device shows from now on.

<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd> exports a scene to a file and <kbd>Ctrl</kbd>+<kbd>O</kbd> imports one.
