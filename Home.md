# Introduction

**camera_keyboard_shortcuts** is a Blender add-on that provides various labor-saving keyboard shortcuts mostly related to working with a stereoscopic Blender camera. If you model your objects in stereoscopic 3D (like, with a 3D monitor or using anaglyph glasses on a regular monitor), this add-on will most likely be useful.

To toggle between 2D, anaglyph, and two line interlaced 3D modes, use this keyboard shortcut command:
* `wm.camera_keyboard_shortcuts_toggle_3d_mode`

To toggle between 2D, anaglyph, and two line interlaced 3D modes from Python, use this command:
* `bpy.ops.wm.camera_keyboard_shortcuts_toggle_3d_mode()`

To adjust the interocular or convergence distance for the current camera in the scene, use these keyboard shortcut commands:
* `wm.camera_keyboard_shortcuts_interocular_distance_add`
* `wm.camera_keyboard_shortcuts_interocular_distance_subtract`
* `wm.camera_keyboard_shortcuts_interocular_distance_reset`
* `wm.camera_keyboard_shortcuts_convergence_distance_add`
* `wm.camera_keyboard_shortcuts_convergence_distance_subtract`
* `wm.camera_keyboard_shortcuts_convergence_distance_reset`

If you want to call these shortcuts manually from Python, use one of the following commands:  
* `bpy.ops.wm.camera_keyboard_shortcuts_interocular_distance_add()`
* `bpy.ops.wm.camera_keyboard_shortcuts_interocular_distance_subtract()`
* `bpy.ops.wm.camera_keyboard_shortcuts_interocular_distance_reset()`
* `bpy.ops.wm.camera_keyboard_shortcuts_convergence_distance_add()`
* `bpy.ops.wm.camera_keyboard_shortcuts_convergence_distance_subtract()`
* `bpy.ops.wm.camera_keyboard_shortcuts_convergence_distance_reset()`

To toggle the background images checkbox for the current camera in a scene, use this keyboard shortcut command:
* `wm.camera_keyboard_shortcuts_toggle_background_images`

To toggle the background images checkbox from Python, use this command:
* `bpy.ops.wm.camera_keyboard_shortcuts_toggle_background_images()`

To switch the background image alpha value between 1 and 0.6, use this keyboard shortcut command: 
* `wm.camera_keyboard_shortcuts_toggle_alpha`

To switch the background image alpha value from Python, use this command:
* `bpy.ops.wm.camera_keyboard_shortcuts_toggle_alpha()`

# Installation

1. Move the `camera_keyboard_shortcuts` directory inside Blender's `\scripts\addons\` directory, e.g. `C:\Programs\blender\2.93\scripts\addons\`.
2. Open Blender, then go to `Edit -> Preferences`. The Blender Preferences window will appear.
3. Click the `Add-ons` tab.
4. Search for the words `camera keyboard` and check the checkbox for `System: Camera Keyboard Shortcuts`.

![image](https://user-images.githubusercontent.com/11555816/183301910-ee3e5f6f-2ed6-46b6-a923-c47757da2ec4.png)



