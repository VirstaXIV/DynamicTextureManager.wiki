# Sources

## What a source is

A source is a whole piece of your character: one worn gear piece (listed by slot — head, body, hands, and so on), your **Body**, or a hair-family piece (hairstyle, tail, ears). Pieces are added and removed as a whole — everything belonging to a piece travels with it.

Adding a source turns it into a **canvas** of the group. The **Canvases** table lists them with three columns:

- **Canvas** — the piece. Click it to make it the active editing target.
- **Source** — the Penumbra mod the piece's files come from, or **Vanilla**. Click a mod name to open it in Penumbra.
- **Materials** — the files the piece uses. Hover for details.

Edits always rebuild from the captured source files, so updates to the base mod carry over on the next build.

## Adding pieces

Three buttons load pieces live from your character:

- **Add Worn Gear...** — the equipment you are wearing, one entry per slot.
- **Add Skin...** — your bare body. Decals on skin bake in like tattoos and conform to the body. The Body is one unit and includes your **face**: body and face are one continuous surface, so tattoos and generated coats ([[Fur, Scales and Skin Patterns|Fur-Scales-and-Skin-Patterns]]) continue across the neck. The listed mod is the one your body models actually render with — a hands or feet replacement can't claim the row.
- **Add Hair / Tail...** — your hairstyle, tail or ears. Furred tails (Miqo'te, Hrothgar) qualify; scale tails (Au Ra) cannot be edited here. Miqo'te ears are part of the hairstyle and come with it.

Click an entry in the picker to add it. Entries already in the source show **(added)**. If an entry is grayed with "A generated overlay currently owns files of this piece", disable that generated mod first, then reload the picker.

## Conflicts

A **[conflict]** marker means another of your canvas groups targets the same piece. Both generated mods would override the same files — the enabled group with the higher priority wins. Hover the marker to see the other groups and their priorities; set this group's own **Priority** on the Generated Mod line. Within one group, conflicting pieces can't be added in the first place.

## Removing pieces

Press **Remove** on a row to take the whole piece out. Its decals and color edits are removed too.

## Overlay parts (nails, accents)

Adding the **Body** also brings its overlay parts — nails, claws, accents. These cannot be edited directly: they are painted automatically when a body decal overlaps them, so a tattoo can continue onto a nail. To place one, edit the body itself.

## Gear skin

Some worn pieces expose skin that renders through the game's own body material rather than your body mod's — false-nail gloves are the common case. The Body brings this set along as a hidden **Gear Skin** companion: every body edit (decals, coats, relief) bakes onto it automatically through the vanilla body layout, so gear-exposed skin always matches. It is not a canvas of its own and never shows in the 3D preview — it *is* the body, under another material. If a group predates this, remove and re-add the Body once to pick it up.
