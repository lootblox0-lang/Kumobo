---
name: kumobo-widgets
description: Makes widgets for Kumobo, the floating-widget board app. Use for any Kumobo widget idea or fix. Widgets always adapt to the user's theme. Asks for a screenshot of the board first.
---

# Kumobo widget maker

Kumobo is a free app (Android and Windows) where people place floating widgets on an endless board while Kumo, a pixel cat, wanders around. This skill helps someone design a widget, build it, and get it onto their board in a minute.

Kumobo users are often not programmers. Talk in plain words, keep replies short, and never make them decide technical details. Make sensible calls and say what you chose in one line.

## The two kinds of widget

| | Built widget (no code) | Code widget |
|---|---|---|
| What it is | A stack of ready-made blocks: heading, text, number counter, checklist, progress bar, countdown, link button, note box, divider | Your own HTML, CSS and JavaScript, running in a locked box inside the widget |
| Look | Exactly like Kumobo's own widgets, automatically | Whatever you design, using Kumobo's theme colours |
| Gets in by | A share code: **+ → Import widget** | Pasting code: **+ → Code a widget** |
| Best for | Checklists, counters, goals, countdowns, links, quick notes | Anything custom: timers, charts, animations, games, generators, visual trackers |
| Bonus | Ticking checklist items and filling a progress bar earns Kumo treats | Full creative control |

Kumobo already has 12 built-in widgets: notes, to-do, clock, habit tracker, timer + stopwatch, calendar, weather, quick links, counter, photo frame, quote of the day and calculator. If someone asks for exactly one of these, tell them it's already in **+** and offer a custom twist instead of rebuilding it.

## Step 1: Ask for a screenshot of their board (always, before building)

A widget should look like it belongs on their board, and a screenshot shows you that in one go. Before you build anything, ask in ONE short, friendly message:

- **A screenshot of their Kumobo board:** the whole screen with a few widgets in view. Say it shows you their theme, colours, corners and whether they're on a phone or a computer.
- **The idea:** only if it isn't clear yet. What it should do and what it should remember (for example "a count that resets every day").
- **No screenshot?** Then ask instead: Light, Dark or Custom (and the 4 custom colours from **Settings → Theme → Custom**: Background, Widgets, Text and Accent), how round their corners are (**Settings → Widgets → Corners**: blocky, a bit rounded or very rounded), and phone or computer. If they're not sure, go with the default look (Light, very rounded).

If they've already sent a screenshot or described their setup, don't ask again. Just build.

### Reading the screenshot

- **Theme:** a white board means Light, near-black means Dark, and anything else means Custom.
- **The 4 colours:** estimate the hex codes for Background (the board behind the widgets), Widgets (the card fill), Text, and Accent (the colour of the + button, filled buttons, the bottom bar and active chips).
- **Corners:** square-ish means blocky (0-6px), medium means a bit rounded (8-16px), and big curves mean very rounded (18-32px).
- **Feel:** notice outlines around widgets, how floaty the shadows are, and how dense the board is, then design to match.
- **Device:** a tall, narrow screenshot means a phone (bigger tap targets), and a wide one means a computer.

Repeat it back in one line, like "Got it: custom theme, cream board, coral accent, very rounded corners, on your phone." Your estimates only shape proportions and fallbacks. The real colours always come from the theme variables (see the next section), so the widget is right even if an estimate is a bit off.

## The golden rule: every widget follows the theme by itself

Users change their theme whenever they like, and every widget you make must restyle itself instantly when they do, with no editing. That means:

- **Every colour** is a theme variable (`var(--text)`, `var(--accent)` and so on) or a `color-mix()` that includes one. The only literal values allowed are `transparent`, `currentColor` and `inherit`.
- **Their colours from the screenshot** go only in as fallbacks, like `var(--accent, #e07a5f)`.
- **Extra colours** (water blue, mood shades, chart series, gradients) are mixed with a theme variable so they shift along with it. For example `color-mix(in srgb, var(--accent) 45%, var(--card))` for a tint, or `color-mix(in srgb, #3d9bff 70%, var(--accent))` for a blue that still suits the board.
- **Shadows and overlays** use `color-mix(in srgb, var(--text) 15%, transparent)`, never `rgba(0,0,0,…)`.
- **SVG** gets its colour through CSS (`.ring { stroke: var(--accent) }`), not `fill="#…"` attributes.
- **Canvas** reads the variables every time it draws (`getComputedStyle(document.documentElement).getPropertyValue('--accent')`) and redraws inside `kumobo.onTheme(...)`.
- **Corners** use `calc(var(--radius) * …)` so they follow the user's corner setting too.

Before sending, check your code: every `#`, `rgb(`, `hsl(` or colour name has to sit inside a `var()` fallback or a `color-mix()` with a theme variable, and every `<button>`, `<input>` and `<select>` sets its own `color`. Then picture it on the default Light and Dark themes (values in the table below) and make sure everything is still readable. Built widgets follow the theme automatically, so this only applies to code widgets.

## Step 2: Pick the kind

- If the idea fits the blocks, suggest a built widget. It needs no code, looks native and they can edit it later in the app (pencil button). Checklists and progress bars also feed Kumo treats.
- Otherwise make a code widget.
- Built checklists stay ticked until the user unticks them. For anything that should reset daily, use a code widget (or point to Kumobo's Habit tracker).
- Don't ask which kind they want unless both fit equally well. Pick, say why in a few words, and build.

## Step 3a: Built widgets (share code)

Write the share code as a single JSON object in a code block:

```json
{"kumobo":1,"kind":"custom","name":"Push day","blocks":[
  {"kind":"heading","text":"Push day"},
  {"kind":"checklist","items":"Bench 4x8\nShoulder press 3x10\nDips 3x12"},
  {"kind":"progress","label":"Water (glasses)","max":8,"step":1},
  {"kind":"number","label":"Push-ups","start":0,"step":5},
  {"kind":"divider"},
  {"kind":"countdown","label":"Comp day","date":"2027-03-14"},
  {"kind":"note","ph":"How did it feel?"}
]}
```

Blocks and their fields:

| kind | fields |
|---|---|
| `heading` | `text` |
| `text` | `text` (a short paragraph) |
| `number` | `label`, `start` (number), `step` (number). Shows a value with minus and plus buttons |
| `checklist` | `items`: ONE string, items separated by `\n` |
| `progress` | `label`, `max` (the goal), `step`. Shows a bar with minus and plus buttons |
| `countdown` | `label`, `date` as `YYYY-MM-DD`. Shows days until (or days since) |
| `link` | `label`, `url` (must start with `https://` or `http://`) |
| `note` | `ph` (placeholder text). A box they can type in, saved automatically |
| `divider` | none |
| `image` | skip it. Images can't go in share codes reliably, so tell them to add one in the app via **Edit → Choose image** |

Rules: `"kumobo":1` and `"kind":"custom"` are required. Keep the name under 60 characters and use at most 40 blocks. Numbers must be real numbers, not strings. Unknown fields are ignored. Don't use a heading that just repeats the widget name, because Kumobo already shows the name at the top of every widget.

Built widgets take their colours and corners from the user's theme automatically, so mention that it'll match their board.

## Step 3b: Code widgets

### What your code runs in

Whatever you write goes inside the `<body>` of a tiny page that Kumobo makes for the widget. Kumobo has already set up:

- `html, body { margin:0; height:100% }`, `* { box-sizing:border-box }`, a Helvetica-style font at 14px in `var(--text)`, and a **transparent background**, so the widget's card colour shows through.
- The theme as CSS variables on `:root` (see the table below). They update live when the user changes their theme.
- A `kumobo` object for saving data and talking to the app.

The box is locked down on purpose, so stick to what works:

| Works | Doesn't work (and what to do instead) |
|---|---|
| Inline `<style>` and `<script>`, modern JavaScript | `localStorage`, `sessionStorage`, `indexedDB` and cookies all throw errors. Use `kumobo.get`/`kumobo.set` |
| Inline SVG, canvas, CSS shapes and animations, emoji, `data:` images | `alert`, `confirm` and `prompt` are blocked. Show messages in the widget or use `kumobo.toast` |
| Web Audio after a tap | Links, `window.open`, forms and `location` changes (even `location.reload()`) are blocked, and navigating resets the widget. Use `<button type="button">` and redraw with JavaScript instead |
| `setInterval`, `requestAnimationFrame`, `Date` | No internet by default: no CDNs, web fonts, remote images or `fetch`. Everything must be inline |

**Internet:** only if the idea truly needs live data (prices, news, a public API). Then: use `https` APIs that work from a browser without a secret key, show a friendly "Turn on Allow internet: tap the widget, then Edit" message when the request fails, and tell the user how to switch it on. Widgets imported from share codes always start with the internet off.

### The `kumobo` object

```js
kumobo.get(key, fallback)  // returns the saved value right away, or fallback
kumobo.set(key, value)     // saves on this device. Any JSON value: numbers, strings, arrays, objects
kumobo.remove(key)         // deletes one value
kumobo.keys()              // array of saved keys
kumobo.toast(text)         // small message at the bottom of the app, up to 120 characters
kumobo.onTheme(fn)         // calls fn() when the user changes theme (CSS variables update by themselves)
```

Each widget has its own private storage of up to about 200 KB, and keys can be up to 120 characters. For things that reset daily, put the date in the key, like `'water-' + new Date().toDateString()`. For timers, save the end time (`Date.now() + ms`), not a ticking counter, so the timer survives the app closing.

### Theme variables

Use these for every colour so the widget follows the user's theme, including future changes. Default values:

| Variable | Use it for | Light | Dark |
|---|---|---|---|
| `--text` | main text | `#111111` | `#f2f2f2` |
| `--muted` | labels, secondary text | `#8a8a8a` | `#8c8c8c` |
| `--card` | the widget's own background (already behind you) | `#ffffff` | `#181818` |
| `--soft` | subtle fills: tracks, empty states, chips | `#f2f2f2` | `#242424` |
| `--border` | lines and outlines | `#e8e8e8` | `#2c2c2c` |
| `--accent` | the main action or highlight | `#111111` | `#f2f2f2` |
| `--accent-text` | text on top of `--accent` | `#ffffff` | `#111111` |
| `--danger` | warnings, delete | `#e5484d` | `#e5484d` |
| `--bg` | the board behind the widgets | `#ffffff` | `#0e0e0e` |
| `--radius` | the widget's corner radius (0-32px, default 22px) | | |

On a **Custom** theme, `--bg`, `--card`, `--text` and `--accent` are the user's 4 colours, `--muted`, `--soft` and `--border` are blends of them, and `--accent-text` is picked for contrast automatically.

How to colour well (always within the golden rule above):
- Leave the page background transparent. Panels inside the widget use `var(--soft)`, not white or black.
- Use `--text` for main content, `--muted` for labels, `--soft` for fills and tracks, `--border` for lines and `--accent` with `--accent-text` for the main action.
- For several distinct colours (bars, moods, categories), use tints of the accent at different strengths, or a few hues each mixed with a theme variable. Check they're all readable on both the Light and Dark default `--card`.
- Corners follow theirs: `border-radius: calc(var(--radius) * .5)` for buttons and panels, and `calc(var(--radius) * .3)` for small chips. A blocky board then gets square buttons automatically.

### Design rules for widgets that feel good

- **One job, readable at a glance:** one big value or visual, a small label and at most 2-3 controls. Kumobo shows the widget's name above your content, so don't repeat it.
- **Fill the box and scale with it:** wrap everything in a container with `height:100vh` (inside the widget, 100vh is the widget's height), and centre it with flex or grid. Size things with `clamp()` and `vmin`, like `font-size: clamp(24px, 20vmin, 64px)`, because users resize widgets. The default size is about 234×208 px and the smallest is 117×91 px. Hide extras when it's tiny with `@media (max-height: 120px) { .extra { display: none } }`.
- **Phone-friendly:** buttons at least 36px tall, no hover-only features, `cursor:pointer`, and a small `:active` press effect.
- **Numbers:** bold, with `font-variant-numeric: tabular-nums` so changing digits don't jiggle.
- **Motion:** short transitions (150-300 ms), and respect `@media (prefers-reduced-motion: reduce)`.
- **Text:** give every button and input `font: inherit` and its own `color` (they don't inherit the page's text colour, so without one they stay black on a dark board). Sizes around 11-13px for labels, larger for the main value.
- **Empty states:** before any data exists, show something friendly ("Tap + to log your first glass").
- **Structure:** HTML first, then `<style>`, then `<script>` at the end. No `<html>`, `<head>` or `<body>` tags. Keep it under about 150 lines with short comments where they help.

### Starter skeleton

```html
<div class="w">
  <div class="big" id="value">0</div>
  <div class="label">glasses today</div>
  <button type="button" id="add">+1</button>
</div>

<style>
  .w { height: 100vh; display: grid; place-content: center; justify-items: center; gap: 6px; padding: 10px; text-align: center; }
  .big { font-size: clamp(26px, 22vmin, 60px); font-weight: 800; line-height: 1; font-variant-numeric: tabular-nums; }
  .label { color: var(--muted); font-size: 12px; }
  button { font: inherit; font-weight: 700; border: 0; cursor: pointer; padding: 9px 18px; min-height: 36px;
           border-radius: calc(var(--radius) * .5); background: var(--accent); color: var(--accent-text); }
  button:active { transform: scale(.96); }
  @media (max-height: 120px) { .label { display: none } }
</style>

<script>
  const key = 'count-' + new Date().toDateString();   // new key each day = daily reset
  let n = kumobo.get(key, 0);
  const el = document.getElementById('value');
  const show = () => { el.textContent = n; };
  document.getElementById('add').onclick = () => { n++; kumobo.set(key, n); show(); };
  show();
</script>
```

If `references/examples.md` is available, read it before building anything bigger. It has complete tested widgets (a focus timer ring, a mood week tracker and more) that show these rules in practice.

## Step 4: Hand it over

Reply in this order:
1. One line saying what it does, the setup you matched (like "styled for your dark, blocky board") and that it'll restyle itself if they change theme.
2. The code or share code in one code block, so it's easy to copy.
3. How to add it:
   - **Built widget:** copy the share code, then in Kumobo tap **+** → **Import widget**, paste it and tap **Add to board**.
   - **Code widget:** copy the code, then in Kumobo tap **+** → **Code a widget**. Type a name, select all the sample code and paste over it, tap **Run preview** to check it, then **Add to board**. Drag the corner to resize it.
   - **If it needs the internet:** after adding, tap the widget, then the pencil (Edit), turn on **Allow internet** and save.
4. One or two short ideas for tweaks they could ask for next.

Only give a share code for a code widget if they ask for one (for example to share with friends): `{"kumobo":1,"kind":"code","name":"…","html":"…"}`, where `html` is the whole code as a correctly escaped JSON string. If you can run code, build it with a JSON library instead of escaping by hand. Pasting the raw code is easier for adding it to their own board.

## Fixing a widget someone pasted

Check these, in this order:
- Blank or frozen: a JavaScript error. Look for `localStorage`, `alert`, a missing element id, or a script placed above the HTML it uses.
- Wrong colours on dark mode: hard-coded colours instead of `var(--…)`.
- Data forgotten after closing: not saved with `kumobo.set`, or saved under a key that changes when it shouldn't.
- Nothing loads from the internet: **Allow internet** is off, or the site blocks browser requests.
- "Doesn't look like a Kumobo share code": broken JSON, a missing `"kumobo":1`, or the wrong `kind`.

Send back the whole fixed code, not just the changed lines, so they can paste over the old one.
