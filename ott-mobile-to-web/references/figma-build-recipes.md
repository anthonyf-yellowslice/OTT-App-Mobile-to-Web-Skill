# Figma build recipes

Snippets for the repetitive parts of a board. They follow the `figma-use` rules: plain JS with top-level `await`, `return` all created node IDs, colours in 0–1. Adapt the IDs and positions.

**Status (first run, 20 Nov, player board):** these all worked as written: section inside a section, frame + chrome, state header, elbow arrows via `setVectorNetworkAsync` with per-vertex caps, notes, sticky, markers, and same-file image hashes. Fix anything that fails here, so the next run benefits.

## Lessons from runs
- **Build new components first, then use instances.** On the first run, frames were built from plain layers and cloned for each state. Components were made afterwards, so the screens hold copies, not instances. Next time: build each new element as a local component in the "New Components" section before composing frames, then place instances.
- **Cloning rotated mobile nodes.** Landscape mobile screens are often 402×874 frames rotated −90°, and their children are rotated too. After `clone()`, set `node.rotation = 0` on children you reuse. When cloning the whole rotated frame into a wrapper, align it by comparing `absoluteBoundingBox` of wrapper and clone and shifting by the difference. Then `wrapper.rescale(1440 / 874)`.
- **`swapComponent` keeps nested overrides.** Swapping a mobile pause button for the web play button kept the pause icon. Create a fresh instance instead, and put it at the right index with `parent.insertChild(i, node)`. In auto-layout parents, `appendChild` puts it last.
- **Fit an instance to a size with `rescale(target / width)`**, not `resize`, so icons scale too.
- **Never touch a node after `remove()`.** In a loop that removes some children, `continue` straight after `c.remove()`; reading `c.name` afterwards throws "node does not exist". A failed `use_figma` script was rolled back entirely, so it's safe to fix and rerun, but read the canvas first to confirm.
- **Proxy property access throws on missing properties.** `c.findOne` on a RECTANGLE throws, rather than returning undefined. Guard with `"children" in c`.
- **Changes must reach every state frame.** State frames are clones of the main frame, so a change to shared chrome (bar, controller) has to be applied to every clone, inside sub-boards too. Shared chrome built as a component would avoid this, which is another reason to build components first.
- **Reuse a reference pop-up shell by cloning it.** `getNodeByIdAsync` on a node from another page of the same file worked while the current page was the target page, and `clone()` + `appendChild` into the target frame kept the red corner graphic, gradient and floating × close button. PlayboxTV shells (finalised boards): Redirect `453:102291`, Choose language & OTT `453:102476` (divider list rows), Login to save watchlist `453:107189`, Notification permission `453:75444` (title, body, two buttons). The old `1:*` shell IDs no longer exist. Then replace the rows and copy.
- **Editing a list inside an absolutely positioned card.** Children of non-auto-layout frames often have CENTER constraints, so a growing list expands upward and gets clipped. Set `constraints = {horizontal:'MIN', vertical:'MIN'}`, set `y`, then `resize` the card to the list height + padding, and move bottom-anchored decorations.
- **Turning a one-row popover into a stacked one.** To add a full-width row under a horizontal (two-column) popover, move its children into a new horizontal "Columns" frame, switch the popover to VERTICAL, then append a divider and the row (both FILL).
- **Adding a variant to an existing local component.** `clone()` the component, edit the clone (change text, or hide labels with `visible = false` so the structure stays the same), name both `Prop=Value`, then `figma.combineAsVariants([orig, clone], parentSection)`. Existing instances stay linked to the original variant. Switch one instance with `setProperties({ "Prop": "Value" })`, then re-align it, because its width changes.
- **Small parts cloned from rotated mobile frames keep their rotation.** A badge cloned out of a −90° landscape screen comes in rotated. Set `rotation = 0` on it, and on any rotated descendants, before positioning.
- **Watch for hidden stray layers in reference shells.** The PlayboxTV pop-up shells contain a hidden "Buttons - Desktop" instance with no visible label. Use the visible CTA instances instead, and swap them to `Web Primary CTA` / `Web Secondary CTA` if the shell still holds the older mobile `Primary CTA` set (`e7e4c972…`).
- **Wide pop-ups from the shell.** Clone the shell, resize the card, set child constraints to MIN, move the corner graphic to `x = width − 115`, then set the outer dialog's `counterAxisSizingMode = 'AUTO'` so it hugs the wider card and stays centred.
- **Time label vs. controls.** Long time strings ("1:02:10 / 2:40:30") collide with the volume button. Right-align the time to `volume.x − 16`, then end the scrubber 16px before the time.
- **Recolouring a library icon instance.** Set fills only on its `VECTOR` / `BOOLEAN_OPERATION` descendants. Filling every node also paints the icon's frame background, and you get a solid square.
- **Use the component's own slots and booleans.** The library toast now has `Show Icon` / `Show glow` booleans, so set those rather than adding an icon layer. In general, look for a hidden slot or boolean before adding layers.
- **Hover states that sit behind an icon** belong inside the component (a `State` variant with the highlight below the icon). An overlay drawn on the frame would cover the icon.
- **Re-stack notes after editing their text.** Developer notes are separate auto-layout frames positioned absolutely, so a longer note overlaps the next. Sort by `y` and re-place them with a 40px gap.
- **Library icons carry keyline/guide layers** (a "Keylines" instance, a bg rectangle, ellipses). After swapping or recolouring a `Final Icons` instance, hide the Keylines instance and ellipses and clear the bg fill. Otherwise guides show up in the render.
- **`findOne(TEXT)` returns the first text in depth order,** which may sit inside a nested component. To edit a section's own label, filter direct `children` instead.
- **Browser bar URL.** The instance has three editable TEXT layers (domain, path, tab name). Load their fonts via `getStyledTextSegments(['fontName'])`, then set the path, e.g. `/watch/special-ops/s1-e3`.
- **Web CTAs and Player Controls have no TEXT property.** Override the label by finding the instance's own TEXT child (direct children first) and setting `characters` after loading its font. Use the `Show left Icon` / `Show right icon` booleans for icons.
- **Web Icon Button ships with a play icon.** Pick the size variant (S 30 / M 38 / L 46 / XL 64), then `swapComponent` the nested `Final Icons` instance to the glyph you need (back, close, share, heart, volume, fullscreen, pause).
- **Hover cards inside auto-layout rails.** Swapping a card to its `State=Hover` variant inside an auto-layout rail pushes its neighbours. Hover must float: set the hover instance's `layoutPositioning = 'ABSOLUTE'`, position it centred on the default card's slot (extending up, down and right), and leave the default card (or a same-size spacer) in the flow so neighbours stay put.
- **Set the browser bar URL per frame.** Find the URL TEXT node inside the `Browser & URL Controls` instance and set it to the page's real path (`playboxtv.com/movies/<slug>`, `/search?q=…`, `/sports`, `/login`). Cloned frames carry the old URL, so update it on every clone.
- **Screen frames as auto-layout.** Create the 1440 frame with `layoutMode='VERTICAL'`, `itemSpacing=60`, `paddingBottom=60`, `primaryAxisSizingMode='AUTO'`. Append sections as FILL-width children. Add the browser bar and nav last with `layoutPositioning='ABSOLUTE'` at (0,0) so they sit on top.

## Contents
1. Read-only key lookup in the design-system file
2. Board and sub-board sections
3. Screen frame with browser bar + side rail
4. State header
5. Flow arrow (elbow, circle → arrowhead)
6. Arrow label, developer note, sticky note
7. "Not needed on web" marker
8. Carrying images over from the mobile file
9. New local components

---

## 1. Read-only key lookup in the design-system file

Run against the **design-system file key**. Only `getNodeByIdAsync` on Web Components node IDs; never switch to other pages, never mutate.

```js
const ids = ["3531:763", "3455:1735", "3455:2724"]; // from the product profile
const out = {};
for (const id of ids) {
  const n = await figma.getNodeByIdAsync(id);
  if (!n) { out[id] = null; continue; }
  if (n.type === "COMPONENT_SET") out[id] = { name: n.name, setKey: n.key, variants: n.children.map(c => c.name) };
  else if (n.type === "COMPONENT") out[id] = { name: n.name, key: n.key, parentSetKey: n.parent?.type === "COMPONENT_SET" ? n.parent.key : null };
  else out[id] = { name: n.name, type: n.type, childComponents: n.findAllWithCriteria({ types: ["COMPONENT", "COMPONENT_SET"] }).slice(0, 20).map(c => ({ name: c.name, id: c.id, key: c.key, type: c.type })) };
}
return out;
```

Some library groups (for example "Navigation", "Posters") are frames that *contain* sets. The third branch lists what's inside.

## 2. Board and sub-board sections

```js
const page = await figma.getNodeByIdAsync("TARGET_PAGE_ID");
await figma.setCurrentPageAsync(page);
let maxX = 0;
for (const c of page.children) maxX = Math.max(maxX, c.x + c.width);

const board = figma.createSection();
board.name = "FLOW NAME – 20 Nov";
board.x = maxX + 400; board.y = 0;
board.resizeWithoutConstraints(8000, 4000); // grow later as frames are added
board.fills = [{ type: "SOLID", color: { r: 0.267, g: 0.267, b: 0.267 } }];
board.strokes = [{ type: "SOLID", color: { r: 1, g: 1, b: 1 }, opacity: 0.1 }];
board.strokeWeight = 1;
return { boardId: board.id };
```

Sub-board: the same, nested (`board.appendChild(sub)`), fill `{r:0.467,g:0.467,b:0.467}`, plus an 80pt white Inter Regular title text placed just above it inside the board.

Children of a Section use coordinates **relative to the section**. Resize the section at the end to wrap its content + 200 padding.

## 3. Screen frame with browser bar + side rail

```js
const [board, browserComp, navSet] = await Promise.all([
  figma.getNodeByIdAsync("BOARD_ID"),
  figma.importComponentByKeyAsync("BROWSER_BAR_KEY"),
  figma.importComponentSetByKeyAsync("WEB_NAV_SET_KEY"),
]);
const frame = figma.createFrame();
frame.name = "1 · Home – Logged out";
frame.resize(1440, 1024);          // taller for scrolling pages
frame.fills = [{ type: "SOLID", color: { r: 0.067, g: 0.067, b: 0.067 } }]; // bind Background/BG if available
frame.clipsContent = true;
board.appendChild(frame);
frame.x = 200; frame.y = 400;

// content goes in first, chrome is appended last so it sits on top
const nav = (navSet.children.find(c => c.name.includes("Navigation web - default")) || navSet.defaultVariant).createInstance();
const bar = browserComp.createInstance();
frame.appendChild(nav); nav.x = 0; nav.y = 0;
frame.appendChild(bar); bar.x = 0; bar.y = 0;
return { frameId: frame.id, navId: nav.id, barId: bar.id };
```

Use the "not in focus" nav variant on details pages and behind pop-ups, and the hover variant for the "nav hover" state. If the browser bar exposes a URL text property, set it to a sensible path (`/home`, `/movie/vikram-vedha`, `/search`).

## 4. State header

```js
await figma.loadFontAsync({ family: "Kumbh Sans", style: "SemiBold" }); // fall back to Inter "Semi Bold" if unavailable
const board = await figma.getNodeByIdAsync("BOARD_ID");
const target = await figma.getNodeByIdAsync("FRAME_ID");
const header = figma.createFrame();
header.name = "State header";
header.resize(1440, 91);
header.fills = [{ type: "SOLID", color: { r: 0.125, g: 0.145, b: 0.196 } }]; // #202532
const t = figma.createText();
t.fontName = { family: "Kumbh Sans", style: "SemiBold" };
t.fontSize = 20; t.characters = "1 · Home – Logged out";
t.fills = [{ type: "SOLID", color: { r: 1, g: 1, b: 1 } }];
header.appendChild(t); t.x = 40; t.y = (91 - t.height) / 2;
board.appendChild(header);
header.x = target.x; header.y = target.y - 91 - 110;
return { headerId: header.id };
```

## 5. Flow arrow (elbow, circle → arrowhead)

Give points in board coordinates, in order, with horizontal and vertical runs only. The vector is positioned at the bounding box's top-left, so convert the points to local coordinates.

```js
const board = await figma.getNodeByIdAsync("BOARD_ID");
const pts = [ {x: 1640, y: 900}, {x: 1840, y: 900}, {x: 1840, y: 1400}, {x: 2040, y: 1400} ]; // example elbow
const minX = Math.min(...pts.map(p => p.x)), minY = Math.min(...pts.map(p => p.y));
const vertices = pts.map((p, i) => ({
  x: p.x - minX, y: p.y - minY,
  strokeCap: i === 0 ? "CIRCLE_FILLED" : (i === pts.length - 1 ? "ARROW_LINES" : "NONE"),
}));
const segments = pts.slice(1).map((_, i) => ({ start: i, end: i + 1 }));
const arrow = figma.createVector();
board.appendChild(arrow);
await arrow.setVectorNetworkAsync({ vertices, segments, regions: [] });
arrow.x = minX; arrow.y = minY;
arrow.strokes = [{ type: "SOLID", color: { r: 0, g: 0, b: 0 } }];
arrow.strokeWeight = 4;
arrow.strokeJoin = "MITER";
arrow.name = "Arrow: Home → Movie details";
return { arrowId: arrow.id };
```

To start an arrow on a button inside a frame, compute the button's absolute position (`node.absoluteBoundingBox`) and subtract the board's `absoluteBoundingBox` x/y.

## 6. Arrow label, developer note, sticky note

```js
await Promise.all([
  figma.loadFontAsync({ family: "Inter", style: "Regular" }),
  figma.loadFontAsync({ family: "Inter", style: "Bold" }),
]);
const board = await figma.getNodeByIdAsync("BOARD_ID");
const white = [{ type: "SOLID", color: { r: 1, g: 1, b: 1 } }];

// Arrow label (24 for actions, 80 for branch conditions)
const label = figma.createText();
label.fontName = { family: "Inter", style: "Regular" }; label.fontSize = 24;
label.characters = "Click on a content card"; label.fills = white;
board.appendChild(label); label.x = 1660; label.y = 860;

// Developer note
const note = figma.createAutoLayout("VERTICAL", { name: "Note for Developer", itemSpacing: 8 });
note.fills = [];
const h = figma.createText(); h.fontName = { family: "Inter", style: "Bold" }; h.fontSize = 24; h.characters = "Note for Developer:"; h.fills = white;
const b = figma.createText(); b.fontName = { family: "Inter", style: "Regular" }; b.fontSize = 24; b.fills = white;
b.characters = "When the user hovers on a stream card the preview starts playing.";
note.appendChild(h); note.appendChild(b);
board.appendChild(note);
b.resize(626, b.height); b.textAutoResize = "HEIGHT";
note.x = 200; note.y = 1600;

// Sticky note (design rationale)
const sticky = figma.createAutoLayout("VERTICAL", { name: "Sticky Note", paddingTop: 24, paddingBottom: 24, paddingLeft: 24, paddingRight: 24 });
sticky.fills = [{ type: "SOLID", color: { r: 1, g: 0.886, b: 0.784 } }]; sticky.cornerRadius = 4;
const s = figma.createText(); s.fontName = { family: "Inter", style: "Regular" }; s.fontSize = 24;
s.fills = [{ type: "SOLID", color: { r: 0.1, g: 0.1, b: 0.1 } }];
s.characters = "Bottom sheet became a centred pop-up so the page stays visible.";
sticky.appendChild(s); board.appendChild(sticky);
s.resize(427, s.height); s.textAutoResize = "HEIGHT";
sticky.x = 200; sticky.y = 1900;
return { labelId: label.id, noteId: note.id, stickyId: sticky.id };
```

## 7. "Not needed on web" marker

Place it over the mobile element. That's either inside a copied mobile frame on the board, or a recreated element beside the web frame. `x, y, w, h` are board coordinates of the element.

```js
await figma.loadFontAsync({ family: "Inter", style: "Semi Bold" });
const board = await figma.getNodeByIdAsync("BOARD_ID");
const [x, y, w, h] = [300, 2200, 402, 84];
const red = { r: 1, g: 0, b: 0 };
const box = figma.createRectangle();
box.name = "Not needed on web";
box.resize(w, h);
box.fills = [{ type: "SOLID", color: red, opacity: 0.15 }];
box.strokes = [{ type: "SOLID", color: red }]; box.strokeWeight = 4; box.cornerRadius = 8;
board.appendChild(box); box.x = x; box.y = y;

const tag = figma.createAutoLayout("HORIZONTAL", { name: "Not needed tag", paddingTop: 6, paddingBottom: 6, paddingLeft: 12, paddingRight: 12 });
tag.fills = [{ type: "SOLID", color: red }]; tag.cornerRadius = 4;
const t = figma.createText(); t.fontName = { family: "Inter", style: "Semi Bold" }; t.fontSize = 20;
t.fills = [{ type: "SOLID", color: { r: 1, g: 1, b: 1 } }];
t.characters = "Not needed on web: replaced by side navigation";
tag.appendChild(t); board.appendChild(tag);
tag.x = x; tag.y = y - tag.height - 8;
return { boxId: box.id, tagId: tag.id };
```

## 8. Carrying images over from the mobile file

Posters and key art should come from the mobile design. `use_figma` can't fetch URLs, and `createImageAsync` is unsupported, so try these in order:

1. **Same file** (mobile and target in one file): read `imageHash` from the mobile node's IMAGE fill and reuse it: `target.fills = [{ type: "IMAGE", imageHash, scaleMode: "FILL" }]`. ✅ Worked on the first run. Video stills are usually the mobile frame's own background fill.
2. **Different files, by hash**: read the hashes from the mobile file with a read-only `use_figma`, then try applying them in the target file. Image hashes are content hashes and often resolve across files in the same organisation. Check with a screenshot; a failure shows as a blank or grey fill.
3. **Export and upload**: export the image nodes from the mobile file (the Figma MCP asset download tool), then upload them to the target file with `upload_assets` and apply the returned hash.
4. **Copy the mobile frame onto the board.** If the user wants the mobile screen shown next to the web one anyway (for "not needed" markers), images inside the copy can be reused by hash.
5. Still blank: leave a neutral placeholder fill (#2a2a2a) named `IMAGE – <title>` and list it in the report.

Record in this file which method worked, so later runs go straight to it.

## 9. New local components

Only on the target page, in a section named `New Components – for review` beside the board:
- Build with auto layout, bind product variables and text styles, and name it in the library's style (`Web <Thing>`, `Property 1=Default`).
- Set `component.description` to say what it is for and which screen first used it.
- Use `figma.createComponent()` for one-offs. For variants, build each, then `figma.combineAsVariants(...)`. See `figma-generate-library`.
- Use instances of the new component in the screens, not the master.
- **Never publish.** Never move it into the design-system file.
