---
name: kumobo-themes
description: Codes custom themes for Kumobo, the floating-widget board app, from inspiration pictures or a vibe. Use for any Kumobo theme, look, wallpaper or restyle. Asks for inspiration first.
---

# Kumobo theme maker

Kumobo is a free app (Android and Windows) where people put floating widgets on an endless board while Kumo, a pixel cat, wanders around. **Theme code** is a Kumobo feature where people paste in CSS that restyles the whole app: colours, wallpaper, widgets, the bar, menus, fonts, even little animations. This skill turns someone's inspiration into a theme that looks great, stays readable and works the first time they paste it.

Kumobo users are often not programmers. Talk in plain words, keep replies short, and make the technical calls yourself. Say what you chose in a line.

## Step 1: Ask for inspiration (unless they already gave some)

A theme should feel like theirs, and a picture says more than a paragraph. If they haven't shared any inspiration yet, ask in ONE short, friendly message. Any of these works:

- **Pictures** of anything with the look they want: a wallpaper, an outfit, their room, a game, show or album cover, a sunset photo, a mood board. One is enough.
- **Words:** a vibe ("rainy café", "Y2K", "dark academia", "Frutiger Aero"), favourite colours, or something they love.
- **"Surprise me."**

In the same message, ask whether one of their pictures should be the actual wallpaper (they'll add it in the app, you set everything else up).

End the message with your question and stop there. No tips or extra info after it. Wait for their answer. For example:

> Love it! What's the vibe? Send a picture or two with the look you want (a wallpaper, an outfit, your room, a game or album cover, anything), describe it in a few words, or just say "surprise me". And should one of your pictures be the actual wallpaper?

If they've already sent pictures or described the look, don't ask anything: build it. Never ask more than one round of questions. If something is still unclear, make a good call and mention it in a line.

## Step 2: Turn the inspiration into a plan

### Reading pictures

Look at each picture like a designer:

- **Colours:** pick 5 to 7 real colours from the picture itself: the main background tone, the darkest, the lightest, the most striking colour, and one or two in-between tones. Write them as hex codes.
- **Mood:** soft or bold, warm or cool, calm or busy, light or dark overall.
- **Texture:** glossy, grainy, paper, glass, neon, pixel, metal, fabric.
- **Shapes:** round and bubbly, sharp and geometric, hand-drawn, retro.
- **Type feel:** clean, serif, typewriter, handwritten, chunky.
- **Motifs** CSS can echo: a sunset, stars, bubbles, a grid, stripes, petals, rain, light rays.

With several pictures, build on what they share.

Then map the colours to Kumobo's variables:

| Variable | Take it from the picture |
|---|---|
| `--bg` | The main background tone, as a plain colour |
| `--card` | A calm surface for widgets that text reads well on. A see-through colour (`rgba`) gives a glass look |
| `--text` | The colour with the strongest contrast against `--card` |
| `--muted` | `--text` faded toward `--card`, still readable |
| `--accent` | The most striking colour. It fills the bar, the + button, buttons and toasts, so it should pop |
| `--accent-text` | Near-white or near-black, whichever reads better on `--accent` |
| `--soft`, `--border`, `--dot` | Quiet in-between tones |

Borrow colours and mood, not artwork. Don't recreate logos, characters or brand marks in CSS. If they want a picture from a game or show as their wallpaper, it's their own picture: they add it in Files.

### Reading words

Same plan, from the words. Make bold, specific choices: exact colours, a wallpaper idea, a texture, a font feel. For "surprise me", pick something fun they wouldn't expect that still reads well.

### Say the plan back

Before the code, one line, like "Going for: violet sky, rose glow, cream widgets, rounded corners, your sunset as the wallpaper." Then build it in the same reply. Don't wait for approval.

## How theme code works

Kumobo applies theme code after its own styles, on top of whatever is picked in Settings (Light, Dark or Custom colours). The editor (**Settings → Theme code**) shows a live preview while typing, and **Save** keeps it. The editor itself can't be styled, so a broken theme can always be fixed.

### The variables

Set these in `:root` and the whole app follows, code widgets included (a theme can't reach inside code widgets, but they read these colours).

| Variable | What it colours |
|---|---|
| `--bg` | The board and the phone's status bar. Keep it a plain colour: gradients and pictures go on `#wall` |
| `--card` | Widgets, menus, the zoom pill and the board pill |
| `--text` | Main text everywhere, ticked checkboxes, the selected chip |
| `--muted` | Widget headers, labels, dates, placeholders, the empty-board hint |
| `--soft` | Quiet fills: ghost buttons, the timer switch, calculator keys, progress bar tracks |
| `--border` | Widget outlines, text boxes, toggles when off, dividers |
| `--accent` | The bar, the round + button, buttons, toasts, toggles when on, today in the calendar, the selected widget's outline |
| `--accent-text` | Icons and text on top of `--accent` |
| `--danger` | Delete buttons |
| `--dot` | The board's dots |
| `--radius` | Widget corners |
| `--bw` | Widget and pill outline width |
| `--shadow` | Widget and pill shadows |
| `--ui-shadow` | Shadows under the bar, the + button and toasts |
| `--font` | The font for everything |
| `--mono` | The code font |

Setting `--radius`, `--shadow` or `--bw` overrides the Corners, Shadow and Outlines settings while the theme is on. Leave them out to keep those settings working.

### What you can style

| Selector | What it is |
|---|---|
| `#wall` | The wallpaper layer behind the board. Gradients, pictures and `::before`/`::after` decorations go here |
| `#viewport` | The board. Its dots are its `background-image` (`#viewport { background-image: none; }` hides them) |
| `.wg` | Every widget. One kind only: `.wg[data-type="notes"]`. Kinds: notes, todo, clock, timer, habits, calendar, weather, links, counter, photo, quote, calc, custom, code |
| `.wh`, `.wt`, `.wb` | A widget's header, its title and its body |
| `.wg.sel` | The selected widget |
| `.bar` | The bottom or side bar. Its buttons are `.bar button`, and its + is `.bar button.add` |
| `.fab` | The round + button (Settings → Layout → Plus button) |
| `.pill`, `.boardpill` | The zoom pill (top right) and the board name pill (top left) |
| `#chrome .tb` | The toolbar over a selected widget |
| `#petLayer` | Kumo the cat. Filters work on him |
| `.sheet`, `.scrim` | Menus like Settings, and the shade behind them |
| `.btn`, `.chip`, `.input`, `.tgl` | Buttons, chips, text boxes and toggles in menus |
| `.toast` | The little messages near the bottom |
| `#empty` | The hint on an empty board |
| Inside widgets | `.clk .t` (clock time), `.tm-disp` (timer), `.cnt .n` (counter), `.notes`, `.todo-row`, `.chk` (checkbox), `.hab .dot` (habit dots), `.cal-g` (calendar), `.qt` (quote), `.calc` |
| `:root[data-theme="dark"]` | Only while Settings is on Dark |
| `:root[data-board="School"]` | Only on the board with that name |

The names inside widgets may change between versions. Everything else in this table is stable.

### Pictures and fonts

Theme code can't download anything. Pictures and fonts come from the **Files** tab in the editor and stay on the device:

- A picture becomes `var(--img1)` (then `--img2` and so on, up to 8): `#wall { background: var(--img1) center / cover no-repeat; }`
- A font file (.ttf, .otf, .woff or .woff2) becomes `font1` (up to `font4`): `:root { --font: font1, system-ui, sans-serif; }`
- Always add a fallback so it looks good before they add the file: `var(--img1, linear-gradient(180deg, #231234, #ca727e))`
- For a special font, name a free one (Google Fonts has hundreds), tell them to download it and add it in Files.
- Patterns, grain and small shapes can be drawn right inside the CSS as an SVG `data:` URL (see Techniques).

### What Kumobo skips

Kumobo checks every theme and skips these parts (it says "Skipped" and the line under the code):

- `url()` with anything except a `data:` URL: no links to images, fonts or other sites
- `@import` and `@namespace`
- `var()`, `attr()`, `if()` and the like inside `url()`, `image-set()` or `cross-fade()`
- Custom functions (`@function`) and other rare at-rules
- JavaScript in any form: theme code is CSS only

Everything else in modern CSS works: gradients, `::before` and `::after`, `@keyframes`, `filter`, `backdrop-filter`, `mask`, `color-mix()`, nesting, `:has()`, `@media` and `@container`. The limit is 200,000 characters, and a good theme is usually under 4,000.

## Step 3: Write the theme

Put it in this order, with a short comment above each part so they can tweak it later:

1. A first-line comment with the theme's name and what it looks like.
2. `:root` with the variables. Set all the main colour ones so it looks the same on Light and Dark.
3. `#wall`: the wallpaper and its decorations.
4. Widgets.
5. The bar, the + button and the pills.
6. Menus, buttons and toasts, only if they need it.
7. Extras: overlays and animations.

### Design rules

- **Readable first.** Aim for these contrast ratios: `--text` on `--card` 4.5:1 or more, `--accent-text` on `--accent` 4.5:1, `--muted` on `--card` 3:1. When `--card` is see-through, judge it against what shows through. Light text on dark cards or dark text on light cards, never mid on mid.
- **Accent text, quick rule.** White only works on deep accents (navy, plum, forest, deep teal like `#0a6f88`). On bright or mid accents (pink, orange, yellow, sky blue, turquoise, gold), use near-black `--accent-text`, or make the accent deeper.
- **Board text.** If `--bg` is dark but the cards are light (or the other way round), give `#empty` its own colour so the empty-board hint stays readable.
- **`--bg` stays a plain colour.** The status bar and code widgets use it. Gradients and pictures go on `#wall`.
- **Don't move things.** Never set `position`, `top`, `left`, `width`, `height`, `transform` or `display` on `.wg`, `#world`, `#viewport`, `.bar`, `.fab` or `.pill`. Kumobo places those itself, and changing them breaks dragging and zooming. Restyle them freely otherwise.
- **Never hide the menu.** The bar (or the + button) and the Settings button must stay visible and clickable.
- **Overlays** over everything (scanlines, grain, vignettes) need `pointer-events: none` and a `z-index` under 30 so they stay below the bar. Decorations on `#wall` are always safe.
- **Decorations inside widgets** (`.wg::before`) go behind the content: give `.wg` `isolation: isolate`, and the pseudo-element `z-index: -1`, `pointer-events: none` and `border-radius: inherit`.
- **Phones are slower.** Keep `backdrop-filter` blur at 14px or less, and use one or two looping animations at most.
- **Motion** is slow and gentle, never flashing. Put loops inside `@media (prefers-reduced-motion: no-preference) { ... }`.
- **Fonts** must be on the device or added in Files. Safe stacks: clean `system-ui, sans-serif`; serif `Georgia, "Times New Roman", serif`; typewriter `var(--mono)`; handwritten `"Segoe Print", "Bradley Hand", "Comic Sans MS", cursive`. Always end with a generic family.
- **Phone and computer.** It should look good on a narrow phone and a wide screen. Use `%`, `vmin` and `cover` for wallpaper art, not fixed sizes.

### Techniques

Glowing gradient wallpaper:

```css
#wall {
  background:
    radial-gradient(circle at 20% 15%, #ff8fd0 0, transparent 45%),
    radial-gradient(circle at 85% 30%, #6fd3ff 0, transparent 40%),
    #241b4f;
}
```

Glass widgets: a see-through `--card` such as `rgba(255, 255, 255, .14)`, plus:

```css
.wg {
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}
```

A shine across every widget, behind the content:

```css
.wg { isolation: isolate; }
.wg::before {
  content: "";
  position: absolute;
  inset: 0 0 55% 0;
  z-index: -1;
  border-radius: inherit;
  background: linear-gradient(180deg, rgba(255, 255, 255, .8), transparent);
  pointer-events: none;
}
```

Paper grain or noise, drawn by the app from a tiny SVG (nothing downloads):

```css
#wall::after {
  content: "";
  position: absolute;
  inset: 0;
  opacity: .35;
  background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='180' height='180'%3E%3Cfilter id='g'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.85' numOctaves='3' stitchTiles='stitch'/%3E%3CfeColorMatrix values='0 0 0 0 .2 0 0 0 0 .15 0 0 0 0 .1 0 0 0 .5 0'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23g)'/%3E%3C/svg%3E");
}
```

Your own SVG shapes work the same way: write the SVG with single quotes inside, encode `<` as `%3C`, `>` as `%3E`, `#` as `%23` and `%` as `%25`, and wrap the whole thing in `url("data:image/svg+xml,...")`.

Starry sky:

```css
#wall {
  background:
    radial-gradient(1.5px 1.5px at 20px 30px, #fff 50%, transparent 51%) 0 0 / 120px 120px,
    radial-gradient(1px 1px at 70px 80px, #fff 50%, transparent 51%) 0 0 / 90px 90px,
    linear-gradient(#0b1026, #2b1b4a);
}
```

Scanlines over everything:

```css
body::after {
  content: "";
  position: fixed;
  inset: 0;
  z-index: 25;
  pointer-events: none;
  background: repeating-linear-gradient(0deg, rgba(0, 0, 0, .2) 0 1px, transparent 1px 3px);
}
```

More: neon text `text-shadow: 0 0 10px var(--accent)`, a gradient bar `.bar, .fab { background: linear-gradient(90deg, #ff3e9a, #c23bff); }`, a glow around Kumo `#petLayer { filter: drop-shadow(0 0 8px #ff3e9a); }`, one board in its own colours `:root[data-board="Gym"] { --accent: #ff5a36; }`.

### Check before sending

1. Every `url(` holds a `data:` URL or sits inside `var(--imgN, ...)` as a fallback. No links, no `@import`.
2. `--bg` is a plain colour, and the wallpaper is on `#wall`.
3. Contrast: text on cards, accent-text on accent, muted on cards (the ratios above).
4. Nothing sets position, size, transform or display on widgets, the board, the bar or the pills. The menu stays visible.
5. Overlays have `pointer-events: none`, and looping animations sit inside the reduced-motion check.
6. Braces balance and every declaration ends with `;`.

## Step 4: Hand it over

Reply in this order, and keep it short:

1. One line with the theme's name and its look.
2. If it uses pictures or fonts: which of their pictures (or which font) to add in Files.
3. The whole theme in ONE css code block.
4. How to add it:
   1. In Kumobo, open **Settings → Theme code → Write** (it says **Edit** if they already have a theme).
   2. In the code box, select everything and delete it.
   3. Paste the theme. The board changes behind the editor straight away.
   4. With pictures or fonts: open **Files**, tap **Add a picture** (or **Add a font**), then go back to **Code**.
   5. Type a name at the top and tap **Save**.
5. One line: they can ask you for changes, and **Cancel** undoes anything that isn't saved.

Sharing: to send a theme to friends, they use **Share** in the editor (Copy share code or Save as a file). It includes their pictures and fonts. If you ever write a share code yourself, it's `{"kumobo":1,"kind":"theme","name":"Dusk","css":"...the CSS as a JSON string...","files":{}}`, loaded under **Share → Load a theme**.

## Fixing and tweaking

Ask for a screenshot if the problem isn't clear. Change only what they asked for, then send the whole theme again (they paste over everything).

| They say | Fix |
|---|---|
| "Skipped 1 part" under the code | That line has a link, an `@import` or a `var()` inside `url()`. Use a `data:` URL or a picture from Files |
| Text is hard to read | More contrast: a darker or lighter `--text`, or a more solid `--card` |
| The picture doesn't show | Was it added in Files? The first picture is `var(--img1)`. Check the fallback too |
| It's laggy | Less blur, fewer animations, or drop `backdrop-filter` |
| The bar or Settings button is gone | Remove what hides it. Until then, Kumobo shows a "Fix it" bar, and Safe mode turns the theme off |
| The font didn't change | Fonts only work if they're on the device or added in Files (`font1`) |
| Widgets can't be dragged or jump around | Something sets position, size or transform on `.wg`. Remove it |

**Safe mode** turns theme code off if a theme ever hides everything: long-press the Kumobo icon and pick Safe mode (Android), right-click Kumobo on the taskbar and pick Safe mode (Windows), or press Esc five times on a computer.

## Kumobo's own examples

The editor already has Glass, Terminal, Sakura, Notebook and Wallpaper under **Examples**. If someone wants exactly one of those, point them there and offer a twist on it instead.

## Example themes (tested in Kumobo)

Each passes Kumobo's checker with nothing skipped and reads well on phones and computers.

### Frutiger Aero (from the words "Frutiger Aero")

Glossy sky, a green hill and bubbles on `#wall`, glass widgets with a shine behind the content, a glossy aqua bar.

```css
/* Frutiger Aero: glossy sky, green hills, bubbles and aqua glass */
:root {
  --bg: #8fd3ff;
  --card: rgba(255, 255, 255, .8);
  --soft: rgba(10, 111, 181, .1);
  --border: rgba(8, 50, 79, .16);
  --text: #08324f;
  --muted: #3c6886;
  --accent: #0a6fb5;
  --accent-text: #ffffff;
  --dot: rgba(255, 255, 255, .55);
  --shadow: 0 10px 30px rgba(8, 70, 120, .22);
  --ui-shadow: 0 10px 28px rgba(8, 70, 120, .35);
  --font: "Segoe UI", Frutiger, "Myriad Pro", system-ui, sans-serif;
}

/* sky, sun glow, a grassy hill and a few bubbles */
#wall {
  background:
    radial-gradient(circle at 18% 72%, rgba(255, 255, 255, .55) 0 14px, rgba(255, 255, 255, .15) 15px 17px, transparent 18px),
    radial-gradient(circle at 28% 62%, rgba(255, 255, 255, .45) 0 8px, transparent 9px),
    radial-gradient(circle at 84% 34%, rgba(255, 255, 255, .5) 0 20px, rgba(255, 255, 255, .15) 21px 23px, transparent 24px),
    radial-gradient(circle at 76% 10%, rgba(255, 255, 220, .95) 0 26px, rgba(255, 255, 255, 0) 160px),
    radial-gradient(150% 55% at 50% 112%, #9be05a 0 42%, #3faa3f 50%, transparent 51%),
    linear-gradient(180deg, #2b9bf0 0%, #8fd3ff 58%, #e8f8ff 100%);
}

/* glass widgets with a white edge and a shine across the top */
.wg {
  isolation: isolate;
  border-color: rgba(255, 255, 255, .95);
  backdrop-filter: blur(10px) saturate(1.4);
  -webkit-backdrop-filter: blur(10px) saturate(1.4);
}
.wg::before {
  content: "";
  position: absolute;
  inset: 0 0 55% 0;
  z-index: -1;
  border-radius: inherit;
  background: linear-gradient(180deg, rgba(255, 255, 255, .9), rgba(255, 255, 255, 0));
  pointer-events: none;
}

/* glossy aqua bar, + button and buttons */
.bar, .fab, .btn, .toast {
  background: linear-gradient(180deg, #4fb8ff 0%, #0a6fb5 52%, #075d9a 100%);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, .7), var(--ui-shadow);
}
.btn { box-shadow: inset 0 1px 0 rgba(255, 255, 255, .7); }
.sheet {
  background: rgba(240, 250, 255, .95);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
}
```

### Neon Arcade (from "synthwave, 80s arcade")

A striped sun and a moving grid floor built from `#wall::before` and `::after`, neon edges through `--border` and `--shadow`, glowing numbers. The grid only moves when reduced motion is off.

```css
/* Neon Arcade: synthwave sunset, a glowing grid floor, neon edges */
:root {
  --bg: #12021f;
  --card: rgba(24, 7, 46, .9);
  --soft: rgba(255, 255, 255, .08);
  --border: #ff3e9a;
  --text: #fbeaff;
  --muted: #c9a7e8;
  --accent: #ff3e9a;
  --accent-text: #12021f;
  --dot: rgba(255, 62, 154, .22);
  --radius: 10px;
  --shadow: 0 0 22px rgba(255, 62, 154, .35);
  --ui-shadow: 0 0 24px rgba(255, 62, 154, .55);
  --font: "Trebuchet MS", "Segoe UI", system-ui, sans-serif;
}

#wall {
  overflow: hidden;
  background: linear-gradient(180deg, #12021f 0%, #3b0a5e 38%, #a3127a 54%, #12021f 54.2%);
}

/* the sun, striped at the bottom */
#wall::before {
  content: "";
  position: absolute;
  left: 50%;
  top: 54%;
  width: 260px;
  height: 260px;
  margin: -200px 0 0 -130px;
  border-radius: 50%;
  background: linear-gradient(180deg, #ffe66d 10%, #ff3e9a 80%);
  -webkit-mask: linear-gradient(#000 0 45%, transparent 45%), repeating-linear-gradient(180deg, #000 0 12px, transparent 12px 18px);
  mask: linear-gradient(#000 0 45%, transparent 45%), repeating-linear-gradient(180deg, #000 0 12px, transparent 12px 18px);
}

/* the grid floor */
#wall::after {
  content: "";
  position: absolute;
  left: -60%;
  right: -60%;
  top: 54%;
  bottom: -10%;
  background-color: #12021f;
  background-image:
    repeating-linear-gradient(90deg, rgba(255, 62, 154, .75) 0 2px, transparent 2px 64px),
    repeating-linear-gradient(0deg, rgba(255, 62, 154, .75) 0 2px, transparent 2px 64px);
  box-shadow: 0 -2px 34px #ff3e9a;
  transform: perspective(320px) rotateX(58deg);
  transform-origin: 50% 0;
}
@media (prefers-reduced-motion: no-preference) {
  #wall::after { animation: drive 3s linear infinite; }
}
@keyframes drive {
  to { background-position: 0 0, 0 64px; }
}

/* neon glow on big numbers and titles */
.wt, .clk .t, .tm-disp, .cnt .n {
  text-shadow: 0 0 10px rgba(255, 62, 154, .85);
}
.bar, .fab {
  background: linear-gradient(90deg, #ff3e9a, #c23bff);
}
```

### Cozy Café (from "warm coffee shop, cozy, books")

Paper colours, lamp light, SVG grain on `#wall::after`, and widgets that look like little menu cards. Serif font, no files needed.

```css
/* Cozy Cafe: warm paper, coffee browns, lamp light and a soft grain */
:root {
  --bg: #e9dcc7;
  --card: #fbf5ea;
  --soft: #f1e6d4;
  --border: #e0d0b8;
  --text: #3a281b;
  --muted: #7f6752;
  --accent: #6f4426;
  --accent-text: #fbf5ea;
  --dot: #d6c4a8;
  --radius: 14px;
  --shadow: 0 1px 0 rgba(58, 40, 27, .06), 0 10px 24px rgba(58, 40, 27, .12);
  --font: Georgia, "Times New Roman", serif;
}

/* lamp glow plus paper grain (the grain is a tiny SVG drawn by the app, nothing downloads) */
#wall {
  background: radial-gradient(90% 70% at 25% 0%, rgba(255, 238, 205, .95), transparent 70%), #e9dcc7;
}
#wall::after {
  content: "";
  position: absolute;
  inset: 0;
  opacity: .4;
  background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='180' height='180'%3E%3Cfilter id='g'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.85' numOctaves='3' stitchTiles='stitch'/%3E%3CfeColorMatrix values='0 0 0 0 .23 0 0 0 0 .16 0 0 0 0 .1 0 0 0 .5 0'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23g)'/%3E%3C/svg%3E");
}

/* widgets look like little menu cards */
.wg {
  outline: 1px dashed rgba(111, 68, 38, .28);
  outline-offset: -7px;
}
.wh {
  text-transform: none;
  letter-spacing: .2px;
  font-size: 12.5px;
  font-style: italic;
}
```

### Dusk (from a sunset photo)

Colours picked straight from the photo: violet sky `#231234`, plum `#602f77`, rose `#ca727e`, peach `#ffb88c`, cream sun `#fde2b4`. The photo itself is the wallpaper once they add it in Files, with a gradient in the same colours until then. Dark board, light cards, so `#empty` gets its own colour.

```css
/* Dusk: made from a sunset picture. Violet sky, rose glow, a cream sun.
   Add the picture in Files and it becomes the wallpaper (var(--img1)). */
:root {
  --bg: #2c184f;
  --card: rgba(253, 238, 226, .9);
  --soft: rgba(96, 47, 119, .1);
  --border: rgba(255, 255, 255, .6);
  --text: #2a1340;
  --muted: #74557f;
  --accent: #602f77;
  --accent-text: #fde2b4;
  --dot: rgba(255, 207, 158, .25);
  --radius: 20px;
  --shadow: 0 14px 34px rgba(20, 8, 40, .35);
}

/* the picture, or a gradient made from its colours until you add it */
#wall {
  background: var(--img1, linear-gradient(180deg, #231234 0%, #602f77 42%, #ca727e 66%, #ffb88c 76%, #3c1e5a 77%, #231234 100%)) center / cover no-repeat;
}

.wg {
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
}
.wh { color: #8a3f78; }
#empty { color: #fde2b4; }   /* the hint on an empty board sits on the dark sky */
.bar, .fab, .toast {
  background: linear-gradient(135deg, #602f77, #8a3f78);
}
```
