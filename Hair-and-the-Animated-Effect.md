# Hair, Tails and the Animated Effect

## Adding a piece

Press **Add Hair / Tail...** in the Sources section. It lists your current hairstyle, tail and (Viera) ears — the pieces colored by your hair and highlight colors. Furred tails qualify; Au Ra scale tails cannot be edited here.

The panel shows your current **Hair** and **Highlights** colors, read live from your character (Glamourer changes included). If your character has highlights disabled, highlight edits stay invisible until you enable highlights at the aesthetician.

## Shine

**Shine** controls how the hair surface responds to light. Quick presets: **Glossy** (sleek, reflective) and **Matte** (dry, diffuse). Fine sliders:

- **Specular** — dims or boosts reflections.
- **Roughness** and **Roughness Offset** — spread the shine out.
- **Subsurface** — how much light glows through the strands.
- **Ambient Occlusion** — the shading darkness between strands.

**Reset Shine** removes the adjustment; the original surface returns on the next build.

## The Animated Effect

Enable **Animated Effect** to turn the highlight areas into a glowing effect that moves through the hair. It works whether or not your Highlights toggle is on. Multi-material hairstyles convert as a whole — the material count next to the checkbox shows this.

The sliders, in user terms:

- **Effect Color** — the color of the glow itself. Always picked here.
- **Effect Intensity** — brightness of the glow. Above 1 overdrives the color.
- **Scroll Speed** — two sliders: **Across** drifts the pattern sideways, **Along** drifts it along the strands. Negative reverses, 0 freezes.
- **Pattern Tiling** — two sliders: repeats **Across** and **Along** the strands. Low = broad, high = fine.

## Hair colors: follow or override

The hair and highlight colors normally follow your character — including Glamourer — at every build. Enable **Override Hair Colors** to pick **Hair Color** and **Highlight Color** manually instead. Note the in-game hair color picker cannot reach converted hair, so use the override if you want a color your character doesn't wear.

## Effect patterns

**Effect Pattern** picks the moving pattern — bright areas show the effect color, previewed as a tile below the dropdown. Built-in patterns include **Glint** (occasional single sparkles); **Glitter** is read from the game's own files. **Library:** entries are your imported images — press **Manage Patterns...** to open the Resource Library's Effect Patterns tab and import, rename or delete them.

## Tails

Tails have no highlight areas, so the effect covers the whole tail instead.

## Good to know

- The preview animates a stand-in of the effect. Judge the exact look and speed in game after a Build.
- Of the Shine sliders, **Roughness** and **Ambient Occlusion** carry into converted hair; **Specular** and **Subsurface** do not apply to it.
- Decals cannot be placed on hair. Hair textures are shared and mirrored between strands, so a stamp would repeat on strands it was never placed on.
