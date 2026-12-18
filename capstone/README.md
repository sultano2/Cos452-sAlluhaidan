# Time Simulation

I wanted to build a small island scene in WebGL2 where you can move time forward and backward and see what changes. The scene starts on January 5, 2026 at 07:20. The calendar, sun, moon, and water all follow the same simulated clock, so you can rewind from moonlight back to daylight.

## Controls

- **Right Arrow** steps toward faster forward time.
- **Left Arrow** steps toward faster backward time.
- **Space** pauses or resumes the clock at its last speed.
- **Drag** to orbit the island.

The clock starts paused. 
The arrow keys step through reverse, pause, and forward speeds.

## Course techniques

- The island, sand, and water are meshes made of triangles. A model matrix places the island, and the camera uses perspective projection and depth testing.
- The sun and moon light the scene using the angle between each light and the surface normal, following the lighting from Weeks 10 and 12.
- The clock uses the elapsed time between frames, as in Week 12. The ripples use that same clock, so they pause and reverse with it.
- The island draws first. The transparent water draws second with blending on and depth writes off, following Week 13.
  The water shader reflects the view direction around a rippled surface normal and checks how closely it lines up with the sun or moon.

## What I would improve

With more time, I would add a subtle sand texture for that realstic look and give the moon a changing phase throughout the year. 
