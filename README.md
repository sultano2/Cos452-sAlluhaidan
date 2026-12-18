# Computer Graphics Labs

**COS 470/452 · Sultan Alluhaidan**

Computer graphics labs using HTML, JavaScript, and WebGL, from drawing a point to rendering a transparent 3D scene.

## Weekly demos

- **[Week 01 · GitHub Pages setup](https://sultano2.github.io/Cos452-sAlluhaidan/week01/index.html)**\
  Published a first HTML page and verified that it was accessible online.
- **[Week 02 · Draw a point](https://sultano2.github.io/Cos452-sAlluhaidan/week02/index.html)**\
  Used vertex and fragment shaders to draw a colored point and set its size.
- **[Week 03 · Hello triangle](https://sultano2.github.io/Cos452-sAlluhaidan/Week03/index.html)**\
  Drew a triangle from a vertex buffer and moved one vertex past the viewport to see clipping in action.
- **[Week 04 · Attributes and uniforms](https://sultano2.github.io/Cos452-sAlluhaidan/Week04/index.html)**\
  Interpolated per-vertex colors across a triangle and controlled its brightness with a uniform.
- **[Week 05 · Multiple triangles and vertex buffers](https://sultano2.github.io/Cos452-sAlluhaidan/Week05/index.html)**\
  Drew three triangles from one interleaved position and color buffer, with contrasting colors showing the diagonal seam.
- **[Week 06 · Transformation matrices](https://sultano2.github.io/Cos452-sAlluhaidan/Week06/Index.html)**\
  Translated, rotated, and scaled a colored square to see how matrix order changes its position.
- **[Week 07 · Camera basics](https://sultano2.github.io/Cos452-sAlluhaidan/Week07/index.html)**\
  Used model, view, and projection matrices to draw two squares with arrow-key panning and plus/minus zoom.
- **[Week 08 · Perspective and depth testing](https://sultano2.github.io/Cos452-sAlluhaidan/Week08/index.html)**\
  Rendered a spinning 3D cube and explored how field of view and depth testing affect what you see.
- **[Week 09 · Textures](https://sultano2.github.io/Cos452-sAlluhaidan/Week09/index.html)**\
  Mapped a cat photo onto a quad and explored UV orientation, wrapping, and texture filtering.
- **[Week 10 · Lighting basics](https://sultano2.github.io/Cos452-sAlluhaidan/Week10/Index.html)**\
  Lit a rotating cube with ambient and directional diffuse light using transformed face normals.
- **[Week 11 · Advanced lighting](https://sultano2.github.io/Cos452-sAlluhaidan/Week11/Index.html)**\
  Added Blinn–Phong highlights and distance falloff with a point light.
- **[Week 12 · Animation and interaction](https://sultano2.github.io/Cos452-sAlluhaidan/Week12/index.html)**\
  Animated a lit cube using elapsed time, with arrow keys or drag to rotate and Space to toggle auto-spin.
- **[Week 13 · Blending and transparency](https://sultano2.github.io/Cos452-sAlluhaidan/Week13/index.html)**\
  Explored alpha blending and draw order with overlapping quads and a transparent spinning cube around an opaque core.

## Capstone — Time Simulation

I wanted to build a small island scene in WebGL2 where you can move time forward and backward and see what changes. The scene starts on January 5, 2026 at 07:20. The calendar, sun, moon, and water all follow the same simulated clock, so you can rewind from moonlight back to daylight.

### Controls

- **Right Arrow** steps toward faster forward time.
- **Left Arrow** steps toward faster backward time.
- **Space** pauses or resumes the clock at its last speed.
- **Drag** to orbit the island.

The clock starts paused.
The arrow keys step through reverse, pause, and forward speeds.

### Course techniques

- The island, sand, and water are meshes made of triangles. A model matrix places the island, and the camera uses perspective projection and depth testing.
- The sun and moon light the scene using the angle between each light and the surface normal, following the lighting from Weeks 10 and 12.
- The clock uses the elapsed time between frames, as in Week 12. The ripples use that same clock, so they pause and reverse with it.
- The island draws first. The transparent water draws second with blending on and depth writes off, following Week 13.
  The water shader reflects the view direction around a rippled surface normal and checks how closely it lines up with the sun or moon.

### What I would improve

With more time, I would add a subtle sand texture for that realstic look and give the moon a changing phase throughout the year.
