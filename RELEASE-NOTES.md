## Every platform

- **OpenGL where Vulkan does not start**: the game now tries OpenGL, OpenGL ES on an ARM
  device, before it draws on the CPU. A GPU with no Vulkan driver, or none the game can use,
  draws the game without a renderer being chosen: on an R36H handheld a profile on Vulkan now
  plays at 20 frames a second, where the game drawn on the CPU measures 8. The Xbox 360 has
  Vulkan alone.

## PortMaster's handhelds

- **The right stick looks around half as fast in a new profile**, at half DXController's own
  speed: a tester found the stick too quick to aim with. The game's Settings, Controller, Right
  stick sensitivity changes it; a profile made before keeps its own.
- **`launcher.log` names the CPU's and the GPU's governors and clocks at each game's start**,
  for a report of a slow game.
