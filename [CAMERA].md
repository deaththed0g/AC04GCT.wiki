# Gameplay

### Activation

While in a mission, click on the **Gameplay** script to activate the free camera mode. The game and CE might freeze for a few moments. If the activation was successful, the game will resume in a paused state and the HUD elements will be made invisible. If activating the script while the emulator is paused, the script will not activate until the emulation is resumed.

On activation, the script will create the following entries on CE's GUI under the **[CAMERA] GAMEPLAY FREECAM** header. The script controls and memory records created will depend of the camera view selected at the moment of activation.

```
+ [CAMERA] GAMEPLAY FREECAM
┃
┗ + - Current camera coordinates
  ┃
  ┣ X Coordinate
  ┣ Y Coordinate
  ┣ Z Coordinate
  ┣ X Coordinate (anchor) //(if using third-person view)
  ┣ Y Coordinate (anchor) //(if using third-person view)
  ┣ Z Coordinate (anchor) //(if using third-person view)
  ┣ Pitch
  ┣ Yaw
  ┗ Roll
```

### How to use

- **Controls**

|**KEY**|**ACTION [1]**
|-|---------------
|W| Move camera up
|S| Move camera down
|A| Move camera to the left
|D| Move camera to the right
|Q| Move camera backwards
|E| Move camera forwards

[1] The directional movement keys will not follow the orientation of the camera.

|**KEY**|**ACTION [2][3]**
|-|---------------
|I| Move camera (anchor) up
|K| Move camera (anchor) down
|J| Move camera (anchor) to the left
|L| Move camera (anchor) to the right
|U| Move camera (anchor) backwards
|O| Move camera (anchor) forwards

[2] The entries labeled with the **(anchor)** tag will move the point of origin of the camera.

[3] Only available when activating the script while using the third-person camera view.

|**KEY**|**ACTION**
|-|---------------
|NUMPAD 5| Camera pitch up
|NUMPAD 2| Camera pitch down
|NUMPAD 1| Camera yaw left
|NUMPAD 3| Camera yaw right
|NUMPAD 4| Camera roll left
|NUMPAD 6| Camera roll right

|**KEY**|**ACTION**
|-|---------------
|NUMPAD 7| Reset camera position
|NUMPAD 8| Reset camera axis
|NUMPAD 9| Reset object placement
|NUMPAD +| Increase camera movement speed
|NUMPAD -| Decrease camera movement speed
|NUMBER KEY 1| Switch focus on previous entity [4]
|NUMBER KEY 2| Switch focus on next entity [4]
|SPACEBAR| Reset camera position, axis and screen projection

[4] Only available when activating the script while using HUD camera view.

### Current camera coordinates

Displays the current position of the camera. The entries labeled **"(anchor)"** will only appear if the script was activated while using the third-person camera view only. These values will be updated when moving the camera around but you can also double-click on them to modify them.

### "Entity viewer" mode

Activating the script while using the HUD camera view will enable a "entity viewer". In this mode the camera will be placed at 3/4 top view of an entity by default and you will be able to move the camera around it.

#### Notes

- When using the third-person camera view, moving the camera way too close to your aircraft will cause it to deform. To fix this glitch just reset the camera's position or move it away from your aircraft.

- Moving the camera while holding the "Decrease camera movement speed" key down until the speed value is at its minimum will invert the movement direction. Just release that key to restore the original movement direction again.

- When using the "entity viewer" mode, cycling between entities will sometimes make the camera focus into "empty space" or be placed under the ground. If this is the case, keep holding the number keys 1/2 to skip them.

  The reason for this is that you are looking at entities that are not yet activated and waiting to spawn if some conditions are met or are entities used as either object spawners or as "sensors" and do not have a 3D model assigned.

- Due to the size of some entities the camera might clip inside them. Zoom the camera out to get a better view.

- The jet noises of your or NPC aircraft will still play after activating this script.

****

## Adjust third person camera distance

Lets you adjust the distance between the camera and your aircraft.

### Activation

While in a sortie/mission, click on the **Adjust third person camera distance** script to activate it.

### How to use

|**KEY**|**ACTION**
|-|---------------
|NUMPAD +| Increase camera distance
|NUMPAD -| Reduce camera distance
|NUMPAD 0| Reset camera position

### Notes

- The minimum distance possible that the camera can be set to is the default distance between the Player's aircraft and the camera.

- The script will keep working even if you switch to COCKPIT/HUD camera view.

****

## Camera distortion

Lets you adjust the screen projection of the camera creating a pincushion/barrel distortion effect.

### Activation

Can be used as long the **Hangar** or **Gameplay** scripts are active.

### How to use

|**KEY**|**ACTION**
|-|---------------
|UP ARROW KEY| Distort screen projection towards the "pincushion" effect
|DOWN ARROW KEY| Distort screen projection towards the "barrel" effect
|LEFT ARROW KEY| Reset screen projection

### Notes

- **This function is very unstable and can potentially lead to game and emulator crashes!.** When the screen projection is being distorted towards a "pincushion" effect, the performance will drop as more objects and particles are rendered in the scene to the point of making the game/emulator crash. The chances of game crashes is further increased by scripts like the **Extended modifications** is active, as well if LoD-increasing cheats in the PNACH file provided are also active.

****