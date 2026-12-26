## PortMaster's handhelds

- **muOS, and the firmwares not tried before**: DXLauncher now takes its window and its
  controller from the firmware's own SDL2, as the game does, so it opens wherever the game can
  draw. On a muOS handheld, an RG40XX-H, it stopped at its start with "No available video
  device"; a tester's plays the game now.
- **OpenGL ES from the first start on a handheld with no Vulkan**, such as muOS's H700 ones.
- **A `gamedata` folder in the package**, with a note in it of what to copy there.
