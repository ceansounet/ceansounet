# Prompts for the v2 pixel art

Make 5 images: the street map plus 4 clue icons. Upload them to the `art/` folder of the `cadeau-v2` branch with these exact names (`.png`, `.jpg` or `.webp` all work):

`street` · `icon-wand` · `icon-school` · `icon-farm` · `icon-calendar`

Tips:
- Generate each image in a **new chat**, so one image's style doesn't bleed into the next.
- For the street, the layout matters more than the details. The page expects:
  - the starting square centred **about 14% up from the bottom**
  - the street running straight up the middle
  - the round plaza centred **about 80% up from the bottom**

  If yours comes out a bit different, upload it anyway and tell me; I can re-fit the positions.
- If an icon comes back with a coloured background instead of a transparent one, that's fine: the page removes flat backgrounds itself.

---

## 1. Street map: `street`

### ChatGPT

```
Create a single tall portrait image, 1024 × 1536 pixels (2:3), of a game map in high-quality modern pixel art.

STYLE
Cozy, witchy life-sim pixel art in the spirit of games like Witchbrook: crisp, clean pixels on a consistent grid (each art pixel about 4 × 4 image pixels), hand-placed pixel shading with a limited but rich palette, no blur, no painterly gradients, no anti-aliased smudges, no photo textures. The pixel art should feel "pseudo-3D": buildings have clear volume, with lit and shaded faces, soft pixel-art lighting and coloured light falling on the ground.

CAMERA
Fixed top-down three-quarter view, like a classic overhead RPG town: the camera looks down at about 45–50 degrees from the south, with an orthographic projection. That means no perspective: vertical lines stay vertical, the two sides of the street stay perfectly parallel, nothing converges to a vanishing point, and things far up the image are the same size as things near the bottom. We see the tops of things (roofs, the ground) and the front walls that face the bottom of the image.

TIME & MOOD
Christmas Eve, late evening, in a small old European-style witch village. Deep blue moonlit night, fresh snow everywhere, very warm golden light pouring out of windows and lanterns, making cozy pools of light on the snow. Magical and festive, but calm. No falling snowflakes in the air (snowfall is added later in the game), only snow lying on the ground and roofs.

LAYOUT (very important, measured from the bottom edge of the image)
- One straight cobbled street runs vertically up the exact centre of the image, from about 22% to about 70% of the height. The street is about 28% of the image width wide, perfectly centred, straight and empty. Its cobbles are partly covered with trampled snow, with a few footprints up the middle.
- Bottom area (0% to 22%): a small open snowy town square. Its centre is at about 14% from the bottom and horizontally centred, roughly 45% of the image width across, open and EMPTY (an object will be placed there later). A few houses frame the bottom-left and bottom-right corners.
- Top area (70% to 92%): a round open plaza paved with cobbles and snow, centred horizontally at about 80% from the bottom, about 50% of the image width across. The centre of the plaza must be completely EMPTY and flat (a stone pedestal will be placed there later). Behind the plaza, at the top centre around 88–95% from the bottom, stands a big decorated Christmas tree with warm string lights and a gold star, seen from above at three-quarters. Cozy houses curve around the left and right of the plaza.
- Both sides of the street (left 0–36% and right 64–100% of the width): a continuous row of charming half-timbered and stone cottages and little shops. Their front walls, with glowing windows and wooden doors, face the bottom of the image. Their steep roofs are thick with snow and have icicles, chimneys and small lanterns. Add witchy details: potted herbs on windowsills, a little potion-shop window with coloured bottles, a crescent-moon shop sign WITHOUT letters, broomsticks leaning by doors, wreaths with red bows on the doors, garlands on the eaves.
- Iron street lamps stand along both kerbs of the street, about every 12% of the height, alternating left and right, each with a warm glowing lantern.
- Three or four strings of multicoloured Christmas fairy lights hang across the street from roof to roof, evenly spaced up the street.
- Small snowy pine trees and barrels sit in front of some houses. Keep everything OUTSIDE the street and the two open areas.

KEEP EMPTY / DO NOT INCLUDE
No people, no characters, no animals, no vehicles or carts in the image. No text, letters, numbers or logos anywhere. No UI, no frame, no border, no watermark, no signature. Nothing standing in the middle of the street, the bottom square or the plaza. The image must fill the whole canvas, edge to edge.
```

### Gemini

```
Generate one tall vertical image with a 9:16 aspect ratio: a top-down pixel-art game map of a snowy Christmas village street at night.

ART STYLE: modern, high-quality pixel art for a cozy witchy life-simulation game (think of the look of Witchbrook): crisp, sharp pixels on a strict grid (big, clearly visible pixels, roughly 4 × 4 image pixels each), limited but rich colour palette, clean dithering and pixel shading, NO smooth gradients, NO blur, NO painterly brush strokes, NO photorealism. "Pseudo-3D" pixel art: volumes with lit and shaded sides, warm light pools on the ground.

VIEWPOINT: fixed three-quarter overhead view from the south, about 45–50 degrees down, orthographic (absolutely no perspective: vertical lines stay vertical, the street's edges stay parallel, nothing shrinks with distance). We see roofs and ground from above, and the front walls of buildings that face the bottom of the picture.

SCENE: Christmas Eve night in a small old witch village. Deep blue moonlight, thick fresh snow on roofs and ground, golden glowing windows and lanterns casting warm light on the snow. No snowflakes falling in the air.

COMPOSITION (measured from the bottom of the image, follow exactly):
1. A single straight cobbled street goes straight up the centre of the image, from 22% to 70% of the height. It is 28% of the image width wide, centred, with trampled snow and footprints, and completely empty.
2. At the bottom, from 0% to 22% of the height: a small open snowy town square, centred at 14% height, about 45% of the image width across, empty in the middle.
3. Near the top, from 70% to 92% of the height: a round open plaza of cobbles and snow, centred at 80% height, about 50% of the image width across, with a completely empty flat centre. Behind it, at the top centre, a big Christmas tree with warm lights and a gold star.
4. Along both sides of the street: rows of cozy snow-covered half-timbered cottages and little shops. Their front walls, glowing windows and doors face the bottom of the picture. Snowy steep roofs with icicles and chimneys. Witchy touches: herb pots on windowsills, a potion shop window with coloured glowing bottles, broomsticks by doors, wreaths with red bows, garlands.
5. Iron street lamps with warm glowing lanterns along both kerbs, alternating sides. Three or four strings of colourful fairy lights crossing the street between the roofs. A few small snowy pine trees and barrels next to the houses.

STRICTLY AVOID: people, characters, animals, vehicles, any text or letters or numbers, logos, signs with writing, UI elements, frames, borders, watermarks. Do not put anything in the middle of the street, the square or the plaza. Fill the whole image edge to edge.
```

---

## 2. Clue icons: `icon-wand`, `icon-school`, `icon-farm`, `icon-calendar`

Use the same base prompt four times, replacing the `SUBJECT:` line with one of the four subjects below.

### ChatGPT (transparent background)

```
Create a square 1024 × 1024 game icon in high-quality pixel art, on a TRANSPARENT background (PNG with alpha).

SUBJECT: [paste one subject from the list below]

STYLE: cozy, witchy life-sim pixel art in the spirit of Witchbrook: big crisp pixels on a strict grid (the icon should read like a 48 × 48 pixel sprite scaled up, each art pixel about 20 × 20 image pixels), a 1-pixel dark outline in deep purple-brown around the whole object, warm and rich limited palette, pixel shading with a clear light source from the top-left, a small bright highlight, no blur, no gradients, no anti-aliasing fuzz. Slight three-quarter view so the object has volume.

FRAMING: one single object, centred, filling about 80% of the canvas, with nothing else. No background, no ground, no shadow plate, no frame, no border, no text, no letters, no watermark.
```

### Gemini (flat background, removed by the page)

```
Generate a square 1:1 image: a single game icon in high-quality pixel art, on a perfectly flat, uniform, solid magenta background (#FF00FF) with no gradient, no texture, no vignette and no shadow.

SUBJECT: [paste one subject from the list below]

STYLE: cozy witchy life-simulation pixel art (like the look of Witchbrook): big crisp pixels on a strict grid, as if a 48 × 48 pixel sprite were scaled up; a 1-pixel dark purple-brown outline around the whole object; rich but limited palette; pixel shading lit from the top-left with a small bright highlight; no blur, no smooth gradients, no anti-aliasing. Slight three-quarter view so it has volume.

FRAMING: one object only, centred, filling about 80% of the image. Nothing else: no ground, no extra objects, no frame or border, no text, no letters, no watermark. Do not use magenta or pink anywhere on the object itself.
```

### Subjects

- **icon-wand**: `A witch's magic wand made of dark polished wood with two thin gold bands near the handle, held diagonally from bottom-left to top-right, with a bright glowing golden five-pointed star sparkle at its tip and three tiny sparkles around it.`
- **icon-school**: `A small enchanted school of magic: a cosy stone castle with three pointed towers with purple slate roofs, warm glowing arched windows, a big arched wooden door, a little pennant flag on the tallest tower, a crescent moon and two stars above it. Original design, not any real or famous castle.`
- **icon-farm**: `Cozy farming life: a fresh green seedling with two round leaves sprouting from a small mound of dark tilled soil, with a tiny wooden watering can tilted next to it pouring three blue water drops, and a small red-and-white mushroom on the side.`
- **icon-calendar**: `A tear-off desk calendar page with two gold rings at the top, a red header band with no writing, and the big bold number "28" in dark purple on cream paper, with a small sprig of holly with two red berries in the bottom-right corner. The only text in the image is the number 28.`
