# Overall Style
<img width="500" height="500" alt="moodboard" src="https://github.com/user-attachments/assets/06647bb8-c1b2-4a6b-a9c1-a406b6486e6d" />

## Aesthetics
* Imperatoris Automatum aims to replicate the graphical style of PS2 games, so our 3D assets will be following typical modeling and texturing practices from that era.

DISCLAIMER: Current prototype does not reflect the standards for the textures, polycount and general visual aesthetics

## Modelling Standards
Imperatoris Automatum aims to follow typical poly counts of games from the early 2000s era.
- Character Models - 1500 - 6000 polycount
- Props and Environmental Models - 500 - 2000 polycount
- Most topology in the characters face and eyes must be spheres
- make every detail manually

## Texturing Standards
Imperatoris Automatum aims to follow typical texturing standards of games from the early 2000s era.
- 256x256 resolution
- Pixelated/blurry textures to simulate the side effect of the televisions/consoles at the time
- Textures contains 90% of the details, this includes shadows
- Add a colour filter so there is a dominant colour
- Restricted to 256 colours
- Using real life photos, rescaling them and then baking in shadows
- Tileable textures
- Avoid modern post processing effects
- Bake lighting
***

## Shaders and Post Processing
Imperatoris Automatum aims to convey a consistent aesthetic to mimic the style of PS2 era games.
### Render Texture
* Size: 640x480
* No Anti-Aliasing
* Colour Format: R16G16B16A16_SFLOAT
* Depth Stencil Format: D24_UNORM_S8_UINT
* Filter Mode: Bilinear

### Post Processing
* **Depth of Field:** Focus Distance - 1; Aperture - 9.3; Focal Length - 33
* **Colour Grading:** Saturation - -15; Contrast - 15
* **Grain:** Coloured - Enabled; Intensity - 0.1; Size - 0.5