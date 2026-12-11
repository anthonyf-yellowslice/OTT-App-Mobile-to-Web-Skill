---
name: ott-mobile-to-web
description: Convert OTT / streaming app mobile UI designs in Figma into desktop web app designs (1440px) in Figma, built from the product's web component library, reworked for cursor and keyboard use, with hover states, pop-ups, developer notes and flow arrows. Built for PlayboxTV (Indian OTT aggregator) and its web design system. Use this skill whenever someone shares a Figma link to mobile screens or a mobile flow and wants the web or desktop version, asks to "convert", "port", "adapt", "translate" or "webify" a mobile design, wants a web screen for PlayboxTV, or gives reference screenshots, sketches or wireframes from Netflix, Hotstar, Prime Video or any other OTT site to shape a web layout, even if they never say "mobile to web".
---

# OTT Mobile → Web (Figma)

You take a product's **mobile UI in Figma** and produce its **desktop web UI in Figma**, on a page the user names. The output should look like a designer on the team made it: the product's own web components, the same layout grid, hover states and pop-ups drawn as separate frames, flow arrows and developer notes.

Mobile is designed for thumbs and web is designed for a cursor. Most of the work is in that gap: what a swipe, a long-press or a bottom sheet becomes on a 1440px screen with a mouse. This is not a resize. Re-think the interaction, then build it from the web components.

## Before anything: inputs and guardrails

Collect these before building. If the target page is missing, ask for it and do not guess.

| Input | Required | Notes |
|---|---|---|
| Mobile source: Figma link to a screen, a section or a page holding a flow | Yes | One screen or a whole flow. |
| **Target page**: Figma link to the page where the web UI must be built | **Yes** | The only place you may write. |
| Product | Yes (default PlayboxTV) | Selects the product profile in `references/products/`. |
| OTT web references: screenshots, sketches or wireframes of other apps | Optional | Use them to tweak layout only. Visual language always stays the product's. |

**Guardrails.** These protect the team's library and published work, so treat them as hard limits:
- **Design-system file is read-only.** Read only the web components page named in the product profile. Never open its other pages; they hold mobile, tablet and TV components, and mixing them in would break the web output. Never create, edit or publish anything there.
- **Reference-design files are read-only.**
- **Write only on the target page.** New components are allowed, but only on the target page, placed next to the screens that use them. Never publish components or libraries. A designer moves new components into the library by hand.
- If an action would touch anything outside the target page, stop and ask.

## Load the Figma tooling first

This skill writes to Figma through the Figma MCP `use_figma` tool. Before the first `use_figma` call, load Figma's own guidance, `skill://figma/figma-use/SKILL.md` and `skill://figma/figma-generate-design/SKILL.md`. Use the local `/figma-use` skill if one is installed, otherwise read them with `get_figma_skill`. Those skills cover the Plugin API rules: fonts, colours in 0–1, auto layout, returning node IDs. Ignoring them causes most failures. Call `create_session` once per task and pass the `sessionId` on every file call.

Then read, in this order:
1. `references/products/<product>.md`: file keys, component node IDs, tokens and business rules for the product.
2. `references/web-layout-and-visual-language.md`: grid, page archetypes and visual style.
3. `references/mobile-to-web-patterns.md`: how each mobile pattern becomes a web pattern.
4. `references/flow-documentation.md`: boards, state headers, arrows, notes and "not needed on web" markers.
5. `references/figma-build-recipes.md`: tested snippets for the repetitive parts (arrows, headers, notes, markers, images).

## Workflow

### 1. Read the mobile source

- `get_metadata` on the mobile link to list the screens (frames) and their order. For a page or section, the flow order is usually left → right, then top → bottom. Arrows and labels in the mobile file are the best evidence of order.
- `get_screenshot` each screen, around 800–1000px on the long edge, and look at it properly.
- `get_comments` on the mobile file, and collect sticky notes and "Note for Developer" text on the mobile canvas. They often carry business rules you need to keep. The text sits in the TEXT nodes inside those frames.
- For each screen, list its **sections** (header, hero, rails, lists, forms, CTAs), its **states** (empty, error, loading, selected, logged in or out, subscribed or not) and its **images** (posters, key art, avatars, logos).

### 2. Plan the conversion

Write a short **screen map** before building:

```
Flow: <name>  →  target: <page link>
Step 1  Mobile "Home"  →  Web "Home – Logged out" (archetype: Home)
        states: default · poster hover · CW card hover · CW options pop-up
        mobile-only: bottom tab bar (→ side rail), pull-to-refresh (mark "not needed")
Step 2  Mobile "Movie detail" → Web "Movie Details – Logged out" (archetype: Details)
        ...
Branches: "If logged in" → Step 4; "Skip" → Step 6
New components needed: <list, or "none">
```

To build each line:
- Pick the **web archetype** for each screen (Home, collection, grid, Details, modal over a page, full-page onboarding step). See the visual-language reference.
- Translate every interaction with `references/mobile-to-web-patterns.md`. Bottom sheets become centred pop-ups unless the user says otherwise.
- Add the **web-only states** a designer would draw: hover on cards, rail arrows on hover (**essential** on every horizontal rail), hover-expanded posters, tooltips on icon buttons, open dropdowns and pop-ups.
- Mark **mobile-only elements** (status bar, home indicator, bottom tab bar, swipe hints, pull-to-refresh, "rotate your phone", native share sheets). Don't silently drop them. Draw them on the board with the red "not needed on web" marker so the designer can see the decision.
- If OTT references were provided, note which layout ideas you're borrowing and where.

For a single screen, show the map in one message and go straight on. For a flow of more than about three screens, show the map and wait for a go-ahead; a wrong plan is cheaper to fix than a wrong board.

### 3. Resolve components and images

- **Library first.** The library grows from your own earlier builds: designers publish the local components you made. So before building anything, check the product's web components page for a published version, using `search_design_system` or a read-only key lookup. Prefer it over any local copy, including the old "for review" copies on earlier boards.
- **Components.** Map every section to components from the product's web library; the product profile lists them with node IDs and keys. Get each component key with a **read-only** `use_figma` on the design-system file (`getNodeByIdAsync(id)` and its `.key`, or the parent set's key), then `importComponentByKeyAsync` / `importComponentSetByKeyAsync` in the target file. Read the instance's `componentProperties` before overriding text or variants. `search_design_system` is the fallback for anything not listed.
- **Gaps.** When nothing fits, first try a variant or a combination of existing components. Only then build a **new local component** on the target page, in a "New Components – for review" section beside the board. Name it like the library's own components and give it a description saying what it is for. Read `figma-generate-library` before building a component set.
- **Images.** Reuse posters, key art and avatars from the mobile design. Recipes are in `figma-build-recipes.md`. If an image cannot be carried over, use a neutral placeholder fill and list it in your report. Don't invent artwork.
- **Copy.** Keep the mobile copy. Change it only where the web interaction changes meaning, for example "Tap to…" becomes "Click to…", and "Swipe" disappears.

### 4. Build the board

Build on the target page, away from existing content (Figma rule: never at 0,0 on top of other work).

1. Create a **flow board**, a Figma Section styled as in `flow-documentation.md`, named after the flow.
2. For each step, create the **1440-wide frame**, with `1024` height for viewport screens and taller for scrolling pages. Every frame gets:
   - the **Browser & URL Controls** instance at (0,0), 1440×80, with the URL set to the page's **real path** (never leave a copied or default path);
   - the **Web Navigation** side rail instance at (0,0), 90 wide, with the right variant: default, hover-expanded, or "not in focus" (dimmed) on details pages. A pop-up keeps whatever variant the page beneath it uses. The player and onboarding step screens have no rail;
   - content from **x=120, always**. Heroes, banners, upsell blocks, player controls and rails all start there. Keep the right margin to x=1320 wherever it matters (View All, grids, details content, progress lines). Rails bleed off the right edge.
3. Make the screen frame a vertical auto-layout (gap 60, or 40 on Search), with the browser bar and nav absolutely positioned. Build sections top-down. Use auto layout inside sections and component instances wherever one exists. Bind to the product's variables and text styles instead of hardcoding values.
4. Put a **state header** above every frame ("Logged out user", "Poster – hover", "Season dropdown open").
5. Lay out **states and variations of a step vertically under it**: open pop-ups, error states. **Hover pairs** run left to right. **Variant boards** (one page for different users) sit side by side with no arrows. Extra variations are welcome when they clarify behaviour, and some are expected (e.g. Continue Watching in both horizontal and vertical cards).
6. Draw **flow arrows** between steps, with labels for the action or condition ("Click on a content card", "If the user already has an account", "Skip"). Use **sub-sections** for alternative paths.
7. Add **developer notes** for behaviour a static frame can't show: autoplay on hover, sort toggles, how many items, conditions for a pop-up. Carry over relevant mobile notes, reworded for web.
8. Add **"not needed on web" markers** over the mobile-only elements you decided to drop or replace, each with a one-line reason.
9. Put **new components** in their own section next to the board.

### 5. Check your work

Take one screenshot of each finished frame or the board (not every section), then fix what's wrong with targeted edits. Check:
- The grid: content at x=120, nav 90, browser bar 80, 60px gaps between sections (40 on Search), first content at y=140 on pages without a hero, and 24px gaps in rails.
- Library components are used wherever one exists (CTAs, icon buttons, toasts, cards and their Hover variants, player controls). Icons come from the library icon set.
- Hover cards float over their neighbours and don't push them.
- Every horizontal rail has a rail-hover state with `Web Rail Arrow` buttons on edge scrims. These arrows are essential, so never leave them out.
- The URL in every browser bar matches the page.
- No placeholder text left ("Title", "Button", "Lorem").
- The fonts are the product's, not Inter, except Inter on annotation notes where the product profile says so.
- Hover and pop-up frames exist for every interactive pattern you introduced, and every pop-up frame dims and blurs the page behind it.
- Arrows connect frame to frame, and the step order reads cleanly left to right.
- Every mobile-only element is either replaced or carries a red marker.
- Nothing was written outside the target page.

### 6. Report back

Keep it short and useful to a designer:
- a link to the board (target page with the board node ID);
- the screen map as built, step by step;
- **new components created** and where they sit, for the designer to review and publish;
- **decisions worth a second look**: anything you interpreted, mobile-only items you marked, images you couldn't carry over, places where an OTT reference shaped the layout;
- open questions, if any.

## Converting a whole module

When the user hands over a full mobile module (dozens of screens), work like this:
1. **Inventory first.** List every top-level child of the module section, along with its position and visible text. The navy "Section" label frames name the groups (e.g. "Settings", "Error States"), and sticky notes and note frames carry the rules.
2. **Triage each group** into *convert*, *not needed on web* (touch-only or rejected by the designer, such as cast, PiP, lock, pinch-zoom) or *covered elsewhere* (the module's own notes say so, or the screens are low-fi wireframes from another page). State this triage up front, so the user can catch a wrong call early.
3. **One board, one row per group.** Each row is a sub-section with an 80pt title. Mobile references go on the left (always keep them: the designer strips them only for the final client submission) in a 2-column grid, each with a label and red markers. Web frames run to the right in 1740px steps, with states on a second level below. Developer notes go after the last frame. A final row collects the not-converted mobile screens, using red tags (not needed) or navy tags (covered elsewhere).
4. **Template from the approved screen.** Clone the screen the designer already signed off on, swap its shared chrome for component instances, then derive every other frame from it. Express content-type differences as **component variants** (e.g. options bar `Type = Series / Movie / Live / Stream`), not as hand edits.
5. **Reuse what's approved.** States already reviewed on an earlier board go in as copies. Pop-ups are built from the product's existing pop-up shells.
6. **Arrows only where there's a real user action.** System-triggered states (errors, buffering, ads) get notes, not arrows. Route the arrows below the frames, with nested elbows that don't cross.

## Revising from Figma comments

When the user says they've left comments on a board:
1. `get_comments` for the board's page. Each comment's `position.nodeId` + `x, y` locates the element inside a frame. Match it to the layer at that offset. Read the thread replies too.
2. Restate each comment as a concrete change. Group comments that point at the same element. Comments are often terse ("get rid of this menu", "no cast on web"), so infer the intent, and look for the general preference behind it.
3. Apply each change to **every frame that shows that element**: the main frame, its state clones, and frames in sub-boards. If the element is a local component, change the component.
4. If a change creates new states (a new popover, a new menu), add state frames, headers and arrows for them.
5. Update the board's documentation to match: notes, sticky rationale, and "not needed on web" markers.
6. Record durable preferences in `references/mobile-to-web-patterns.md` ("Designer preferences learned from reviews") and the product profile, so the next conversion gets it right first time.
7. Don't resolve or reply to the comments unless asked. Report each comment and what you did about it.

**Comments from several reviewers.** When colleagues review a board, the owner often triages their comments with replies: "For Claude: …" (do it), "Skip comment" / "Not relevant for Claude" (don't). Follow the owner's reply over the colleague's original. Colleague comments with **no owner reply** aren't instructions: list them in your report and ask, rather than acting. Read every page of `get_comments` (follow `nextCursor`).

**"Design changes" frames.** When the owner or a colleague drops revised frames next to your board, treat them as the new spec. Measure them with a read-only `use_figma` (sizes, fonts, fills, spacing), turn the changes into components or variants, and apply them across **every** frame on the board. Then update the board notes that describe the old version. Elements the owner marks as placement examples only (e.g. a Live badge on a VOD frame) show position, not content.

**Porting a mobile update onto existing web screens.** When the user links (a) a section of updated mobile screens with comments and (b) the web section to change, edit **only inside (b)**:
- **Designers may have reworked your earlier frames.** Read the current structure first (new components, auto-layout rows, renamed layers) and build on it, not on your old version.
- **Don't edit shared components that may be used elsewhere.** Add new elements *beside* them, e.g. wrap the instance and a new local component in an auto-layout group. Put any new local components in a "for review" area **inside the same section**.
- **Match the section's own conventions** (header colours, fonts, spacing), even where they differ from the skill's defaults.
- **Grow the section, and shift rows within it, to make room.** First check that nothing else on the page sits nearby.

**"Variation 2" requests.** Keep the original and place the variation beside it, as the next state level below the original (grow the row and shift the rows beneath). Use a header like "B5 · Variation 2 – …".

**"Make a variation of this screen."** Build only that one screen, not the flow. Place it **beside** the original in a free spot on the same row, with a state header like "1 · Variation – icon-only controls (alternative to frame 1)" and a short developer note on what differs. If the difference lives in a component (a bar, a card), add it as a **variant of that component** (`combineAsVariants`) and switch the variation's instance. That keeps both options linked and existing screens unchanged. Leave the original frames as they are.

## Learning from finalised boards

When the user shares boards the designer has finalised from your earlier output, study them read-only, module by module. Compare them against these references: grid, components, visual style, board conventions, and comments (including resolved ones on the older pages). Then propose skill updates and questions **before** editing the skill, and don't publish the skill until the user agrees. Finished boards are cleaned for client submission (no mobile references or markers) and can contain slips (odd x offsets, copied URLs, wrong time displays). Ask before turning an oddity into a rule.

## Using other-OTT references

References tell you **layout and behaviour**, not style. Borrow structure: a hero arrangement, a grid density, where filters sit, how a player overlay is organised. Then render it with the product's components, colours and type. Say in a note which reference shaped which section ("Layout of the search results grid adapted from the reference screenshot provided").

## When the product isn't PlayboxTV

The workflow is product-agnostic. Product-specific facts live in `references/products/<product>.md`. For a new product, copy `references/products/playboxtv.md` as a template and fill it in from that product's web component page and reference designs. Don't reuse PlayboxTV's IDs or tokens. If no profile exists, ask for the web component library link and a few finished web screens, and build the profile first.
