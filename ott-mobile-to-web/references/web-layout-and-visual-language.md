# Web layout & visual language

These rules come from the finished PlayboxTV web screens. The designer finalised them on 24 Nov and 8 Dec 2026. They hold for any OTT product that uses this skill, unless that product's profile says otherwise. Product-specific values (colours, fonts, component names and keys) live in the product profile.

## Contents
1. Canvas and grid
2. Surfaces, colour and light
3. Buttons and controls
4. Page archetypes (A Home · B Grid / View All · C Details · D Onboarding · E Pop-up · F Player · G Search · H Sports)
5. Pop-ups (modals) and anchored menus
6. Motion and hover conventions

---

## 1. Canvas and grid

- **Desktop only.** Frames are 1440 wide.
  - Viewport-height screens (pop-ups, onboarding steps, player) are 1440×1024.
  - Scrolling pages are 1440 × content height; a home page runs to ~9,400.
  - Never make other widths or breakpoints.
- **Build screen frames as vertical auto-layout:** gap 60, fill #111, bottom padding 60.
  - The browser bar and side rail are absolutely positioned on top.
  - Each section is a full-width child.
- **Browser bar** 1440×80 at (0,0) on every frame.
  - The URL shows the **real path** of the page (e.g. `playboxtv.com/movies/<title>`, `/search`, `/sports`, `/login`).
  - Don't leave the default or a copied path.
- **Side rail** is 90 wide at (0,0), fixed and full height. It overlays the page: hero imagery runs under it at the full 1440 width.
- **Content column:** **x=120 is the rule.** The column is 1200 wide, with its right edge at 1320.
  - Heroes, info stacks, promo banners, upsell blocks, rails, grids and player controls all start at 120.
  - Finished files sometimes show 96 or 122. Treat those as slips, not as rules.
  - Keep the right edge at 1320 for these: "View All" links, wrap grids, details content, the progress line, the player controls and badges, and filter buttons.
  - **Rails bleed:** horizontal card rails start at x=120 and run past the frame's right edge, so a partial card peeks in. That partial card is the "there's more" signal.
- **Section stacking:** sections are 1440 wide, with **60px** between them and 120 L/R padding inside.
  - **Search is the one exception:** its sections sit 40 apart.
- **Top offset on pages without a hero:** the first content starts at **y=140**, which is 60 below the browser bar.
  - This applies to Search, View All, listing pages and account pages.
- **Section anatomy:** title (Title font, 24, SemiBold, 29 line box) → **24px** gap → content.
  - Pills and channel rails take a 16px gap instead.
  - "View All" is Medium 18 (or `Web Tertiary CTA`), right-aligned to 1320.
- **Card gaps:** 24px in rails and grids. Logo-circle rails use 16.
- **Common grids** (all sum to 1200):
  - 6 × 180 posters + 5 × 24 gaps: More Like This, Recommended.
  - 3 × 384 cards + 2 × 24: Upcoming, Live sports, View All. Rows are 40 apart.
  - Logo circles of 100 with 16 gaps, bleeding right.

## 2. Surfaces, colour and light

- **Near-black base** (#111).
  - Cards, rows, menus and popovers are one step lighter (#1f1f1e), with a 1px white 10–15% stroke.
  - Panels are #111 with a #393939 stroke.
- **One accent: crimson.** It is always a gradient (darker at the bottom/right) plus a soft red outer glow.
  - It marks "this is active / this is the action": primary CTA, selected nav item, selected tile/chip/OTT circle, selected menu row (#5e0405, radius 8, with a tick), and the pop-up header corner.
  - Don't use crimson as decoration elsewhere.
- **Red light as focus.** The red glow sits in several places:
  - under the hovered card (shadow #a60003 at 48%, blur 72);
  - under the selected OTT circle or hero thumbnail;
  - behind the hovered suggestion or episode row;
  - at the bottom of splash and error screens.
  - Hover = "lit from below".
- **Maroon header wash.** Pages without a hero image start with a 1440×204 rectangle at y=80. It fades from dark maroon (~#2e1818) to #111.
- **Imagery** fades into the page with long dark gradients (bottom and left).
  - Home hero: transparent → #111 at 96%, with background blur 20, over the bottom third.
  - Never put text on raw imagery without a scrim.
- **Semantic colours** (success green, error red #ef4444, warning amber #f5a900) are used on inputs, toasts and status pills only.
- **An applied or active state on an icon button** is a small red dot, as on notifications. Don't recolour the whole button.

## 3. Buttons and controls

Use the library components. Don't redraw them.

| Control | Component / look |
|---|---|
| Primary | `Web Primary CTA` (Small 132×32 / Medium 200×40 / Large 282×46–48). Crimson gradient, **radius 16**, red glow. The hero CTA is Large 282; pop-up and form CTAs are full width. Override the label text directly (the component has no text property). |
| Primary – disabled | Same component with `States=Disabled` (flat dark maroon). Use it until a form is valid ("Next", "Get OTP", "Continue (select at least 1)"). |
| Secondary | `Web Secondary CTA`: grey (#7d7d7d) at 20%, radius 16, **no border**. Used for Add Profile, Help and Support, Play Movie over imagery. |
| Tertiary / text link | `Web Tertiary CTA`: white underlined text (View All, View More, Skip, Clear All, Resend OTP). |
| Icon button | `Web Icon Button`: S 30 / M 38 / L 46 / XL 64 circles with a dark translucent fill. L is the default (back, ⊕, share, heart, mute). M is used for the player's volume and fullscreen. XL is the player's play/pause. Swap the icon to a `Final Icons` glyph. A tooltip shows on hover. |
| Rail arrow | `Web Rail Arrow` (Direction=Left/Right), 46, white 10% + glass. |
| Underline tabs | `Web tab` (Large / Medium / Small). Selected = white SemiBold + short red underline; others grey. Tabs sit 24 apart. |
| Chips / pills | `pills`: category chip (white 15%, radius 8, 24h), U/A rating, `Tab Bar Rectangle` filter/quick-search pill (36h). |
| Live / upcoming pill | `Web live pill` (Large 72×34 / small 60×28; Type Live = red dot, Upcoming = amber dot). |
| Dropdown trigger | `Season`: 134×38, radius 12, dark fill + maroon gradient, 1px #a60003 stroke, chevron. Its list opens 20 below in the pop-up shell. |
| Sort | `Final Icons` sort_descending_line (20) + "Latest" (Medium 14), with no button chrome. It sits right-aligned at 1320. |
| Toast | `Web Message toast` (337×44) at the top centre, y=140. Use its `Show Icon` / `Show glow` booleans for success and error. |

## 4. Page archetypes

Pick one per screen. Then follow its skeleton.

**A. Home / collection (scrolling).**
- **Hero:**
  - Key art 1475×861 from y=80.
  - `Featured Details` info stack at x=120, y≈569: title SemiBold 32, metadata Medium 18 with pipes, chips Regular 14, and CTA row, with a 32 internal gap.
  - `Banner Cards` thumbnail strip bottom-right at x≈771, y≈713: cards 229×168; the selected card is 320×200 with a red glow.
- **Explore by OTTs:** `OTT Icon` 100 circles. The selected circle drops into a 1440×410 maroon glass panel (radius 24, with a notch cut under the circle) that holds that OTT's rail, plus a red glow bar beneath it. The hero plus this panel is ≈1392 tall.
- **After the hero:**
  - stacked rails;
  - full-bleed promo banners (1440×572, `Web Secondary CTA` "Play Movie" + "Trailer" countdown + `Banner Cards` strip);
  - an upsell block for logged-out / unsubscribed users (544h, title SemiBold 40, OTT logos, `Web Primary CTA` "Subscribe Now", poster collage on the right);
  - ads (`Ad Banner Mobile` — the web ad despite its name — full-bleed 1440×371 or 1440×178);
  - more rails.
- **Home variants:** build them side by side as Pre-login → Unsubscribed → Lower tier → Highest tier → With ads.
  - Logged-in variants add a Watchlist rail.
  - Subscribed variants open with **Continue Watching**.
- **Continue Watching:** build it **both** ways.
  - Horizontal is the default: `Continue watching` 263×166.
  - Vertical is a client-requested variation: `Continue watching 2` 180×224.
- **Movies, Shows and Content Collection pages** reuse these section types.

**B. Grid / listing / View All.**
- Maroon wash.
- Then a back circle + page title inline at (120,140), or underline filter tabs.
- Then a wrap grid inside the 1200 column: 3 × 384 with gap 24 and 40 between rows, or 6 × 180.

**C. Details (movie or show).**
- **Hero:**
  - 1440×840 with a gradient #000 → #111 at the bottom.
  - The trailer plays full-bleed.
  - Back `Web Icon Button` L at (120,144).
  - `Progress Bar` (1200w) at y≈830.
  - The nav uses the "not in focus" variant, with a 92-wide glass backdrop behind it.
- **Info stack** (auto-layout):
  - title as **plain text**, Title font SemiBold 32, plus a U/A pill;
  - 8 gap → metadata (Medium 18, pipes Regular 16 #6e6e6f);
  - 16 gap → category chips;
  - 16 gap → synopsis (468w, Regular 16, #d6d6d7, max 3 lines);
  - 32 gap → CTA row.
- **CTA row:**
  - state-driven `Web Primary CTA` Large;
  - 24 gap → three `Web Icon Button` L (⊕ watchlist, share, heart/rate) with 12 gaps;
  - **mute in the same row**, right-aligned to 1320.
  - Subscribe / Upgrade states replace the primary with a **CTA card** (370×114, crimson 20% + glass, radius 16, logos + line + full-width CTA). The icon buttons stay vertically centred against it.
- **Below the hero:** the tabs start 60 below.
  - Movie: More Like This | Cast & More.
  - Franchise films: **This Collection** first.
  - Show: Episodes | More Like This | Cast & More.
  - Content starts 24 below the tabs.
  - **Episodes:**
    - `Season` trigger left, sort right.
    - The list starts 28 below.
    - Rows are 24 apart. Each row has:
      - thumbnail 180×111, radius 14, 20% scrim, `Icon Button` S play centred;
      - a `Progress Bar` Medium along the bottom if watched;
      - the "New Episode" ribbon on the thumbnail;
      - a 996w text column: "1. Title" Medium 16, duration Regular 14 #bcbdbd, synopsis Light 14 #d6d6d7, 8 gaps.
  - **More Like This:** a 6 × 180 `web - Vertical Movie Poster` grid.
  - **Cast & More:** a cast row + a key–value list.
- **Ads:** a full-bleed ad under the hero (60 before the tabs). Avoid two ads on one page.

**D. Onboarding / auth (full-page steps).**
- **Landing ("Login to PlayboxTV"):**
  - side rail visible;
  - `Web Secondary CTA` "Help and Support" top-right;
  - centred logo → title Bold 32 → body Regular 16 → `Web Primary CTA` 282;
  - bottom crimson glow.
- **Step screens (login, OTP, preferences, profile):**
  - **no side rail**;
  - 1440×1024 vertical auto-layout with the maroon wash;
  - centred title block at y=190 (Bold 32 title, Regular 16 subtitle).
- **QR + phone login:**
  - one 996-wide panel (radius 24, #111, stroke #393939, padding 80/24);
  - QR 188 + caption on the left, a vertical "OR" divider, and a 348-wide form on the right ending in a full-width Primary CTA.
- **OTP:**
  - replaces the form in place, with a back L button above "Verify your mobile number";
  - the number is underlined with an edit pencil;
  - "Resend OTP in 00:22";
  - a wrong code turns `Web OTP` to Incorrect, with red text.
- **Preferences:**
  - header row: back L at 120, "01 / 02" + a 600×4 segmented bar centred, `Web Tertiary CTA` Skip at 1320;
  - tile panel 793w, radius 16, 4 columns, scrolls with `Vertical scroller web`;
  - centred CTA 282, disabled until valid;
  - a toast replaces the counter when shown.
- **Profile selection:** key art 1440×562 → title SemiBold 32 → `Web Profile Avatar` row → `Web Secondary CTA` "Add Profile".
- **Terms of Use and Privacy Policy** open as scrolling pop-ups.

**E. Pop-up over a page** (see section 5).

**F. Player** (final 8 Dec board).
- **Frame and margins:**
  - 1440×1024 with the browser bar and **no side rail**. The video runs full-bleed under the bar.
  - **Insets are 120 / 1320**, the same as every other page, with a bottom margin of 32.
- **Dim when paused:** library `Overlay - web` (black 65%, blur) over 0,80 → 1440×944.
- **Top:**
  - back `Web Icon Button` L at (120,144);
  - `Web live pill` (Live TV / live sports) or the Streaming badge, right-aligned to 1320 at y≈144.
  - Nothing else goes there: no cast, settings, lock or zoom.
- **Centre:** one auto-layout of rewind L 46 · play/pause **XL 64** · forward L 46, gap 40, centred. Live and Streams hide the two seek buttons.
- **Bottom block:** a vertical auto-layout at (120, ~875), 1200 wide, gap 16.
  - **Row 1:**
    - title stack (gap 12): title SemiBold 24 white; second line Medium 16 #bcbdbd ("S1 E3 - Episode name", or "year · genres" for movies);
    - **`Web Player Controls`** right-aligned to 1320.
    - Its `Type` is Series / Movie / Live / Stream / **Live with menu** / **Stream with menu**. Live TV and Streams use the "with menu" types.
  - **Row 2** (38h):
    - scrubber (`Progress Bar`, fill);
    - time "elapsed / total" (SemiBold 14);
    - volume and fullscreen as `Web Icon Button` **M 38**.
    - **Live (Live TV, live sports) shows no elapsed/total time.** Frames that show it are an error.
- **Quality icon** shows the selected quality (Auto / FHD / HD / 480). The hovered or open item gets the round highlight (`Web Player Icon Item` State=Hover).
- **Popovers** (Speed, Quality, Audio & Subtitles):
  - fill #1f1f1e, radius 12, 1px white 15% stroke, padding 12;
  - rows are `Settings` instances;
  - header and selected row SemiBold 14, others Medium 14;
  - each popover opens directly above its icon, with its bottom edge ~12 above the pill row;
  - wide ones (Audio & Subtitles, two columns) right-align to 1320.
  - There is no tabbed settings panel on web.
- **Report an issue:** the last row (flag) of the Quality and Audio & Subtitles popovers.
  - It opens a centred report pop-up with four issue rows.
  - Choosing one shows the success toast (`Show Icon`).
- **Episodes:**
  - a 996×707 centred modal with × above it;
  - seasons list on the left, with a red underline on the selected one;
  - episode list on the right (thumbnail, title, duration, synopsis);
  - the hovered row gets a red glow; the playing episode shows "Now playing" in red plus progress.
- **Menu (Live / Streams):** opens the channel list pop-up.
  - With EPG: tabs + `web Tab` rows (logo, name, currently playing, tick on selected).
  - Without EPG: a logo + name grid.
- **Up next:** `Web Up Next Autoplay Card` (320×256) with × above it, bottom-right, ending at 1320 / 992.
- **Ads:**
  - top scrim 200 + bottom scrim 320, with no Overlay;
  - "1 out of 3" `Tab Bar Rectangle` chip top-right;
  - bottom block: glass "Ad: Learn more ↗" (white 20%, radius 16) left, `Web Primary CTA` "Skip Ad" right, "Ad : (20)" SemiBold 16, and the ad scrubber (yellow) + M buttons.
- **Maturity rating:**
  - after the controls hide, show the badge at (120,150) for 2s over a top scrim;
  - the badge is a 5px red glowing bar + "U/A 13+" (SemiExpanded SemiBold 18) + descriptors (Regular 14).
- **Errors:**
  - Playback-start errors are pop-ups (384–386w) over the details page.
  - Mid-playback weak internet is a full-page state (illustration, red glow, Try Again).
- **Streams and Live:** no seek, no Speed, no thumbnail preview.

**G. Search.**
- **Spacing:** content starts at y=140, sections are **40** apart, the title-to-content gap is 24 (16 for pills and channels), and there is no hero.
- **Search field:** `Header web` / `Web Input Field` at **588×52**, left-aligned at 120. It is not full width.
- **Suggestions dropdown:**
  - same 588 width, ~23 below the field, #1a1a1a, radius 12, white 10% stroke;
  - `Web Search Suggestion Row` keyword rows first, then title rows with thumbnails;
  - the hovered row gets a red glow + "Enter ↵";
  - footer "See all results for…".
- **Landing:**
  - Recent Search as a rail of `Horizontal small` 360×224 cards, title below, no play icon or arrow;
  - Quick Search pills;
  - Live TV channel circles (100, gap 16, bleed);
  - Recommended 6 × 180 grid.
- **Results header:**
  - field → related-term pills → `Web tab` Small text tabs (none selected by default) → filter icon button at 1320.
  - Applied filters = a red dot on the filter button.
- **Exact match:** a `Web Search Exact Match Card` (485×144) above the results. Use the variant for a title, a channel or live sports, with no View Details CTA.
- **Filter:**
  - a panel **anchored under the filter button** (386w, right edge 1320, #1f1f1e, radius 12, white 15% stroke);
  - `Settings` Medium rows (selected = #5e0405 + tick);
  - `Final Icons` toggles;
  - Cancel and Apply buttons (170 each).
- **No results:** one message line, then a Recommended grid. Hide the tabs and filter.
- **Voice search:** a crimson listening card with × above, over `Overlay - web`. A blocked mic shows an error toast.

**H. Sports.**
- **Hero (840):**
  - sport `Web tab` Large row (gap 32) at (120,128);
  - featured stack (`Web live pill`, title, metadata, chips, synopsis, `Web Primary CTA` "Watch Now");
  - thumbnail strip bottom-right (112×96, selected 215×117 with a red glow).
- **Sections:**
  - Watch Live (red live-dot icon + title; `web - Live sports card` 384×306);
  - Explore by Sport (150×150 tiles);
  - Explore by Tournament (`Web Tournament Tile` 180×220);
  - tournament rails;
  - Sports Streams (`web - Stream card`);
  - full-bleed promo banner;
  - more rails.
  - Explore by Sport exists because the tabs can't hold every sport. Keep the most-watched sports in the tabs.
- **Sticky tabs:** scrolling down hides the sport tabs; scrolling up brings back a sticky tab bar under the browser bar.
- **Match details:**
  - an in-app live match plays muted in the 840 hero: back L, `Web live pill` Large top-right, bottom row of title, scrubber, mute and fullscreen.
  - Hover shows a centre pause + "Watch in full screen".
  - Upcoming matches show the Upcoming pill ("Live in 12 Hours") + Remind Me + share.
  - An OTT that isn't in the plan shows the upgrade CTA card.
  - Rails below: More Live Matches, Key Moments, Recommended.

## 5. Pop-ups (modals) and anchored menus

A centred pop-up is the default web replacement for mobile bottom sheets, full-screen pickers and confirmations.
- **Background over pages:**
  - a plain frame of **#000 at 60% + background blur 10**, covering the whole frame including the browser bar;
  - the side rail keeps whatever variant the page already uses (default on Home, "not in focus" on details).
  - Over the player, use `Overlay - web` instead.
- **Dialog:**
  - centred, ~384–386w, **radius 24**, 24 padding, 16 gaps;
  - fill: gradient #2f1818 → #1f1f1e, with the red 3D logo-corner flourish at top-right and a soft red glow.
- **Close:** a 46px `Web Icon Button` × floating **above** the dialog, centred, 16px gap.
- **Content order:**
  - optional icon or logo;
  - title (Title font SemiBold 24);
  - body (Light 14, #d6d6d7);
  - inputs;
  - stacked full-width buttons (primary first);
  - optional centred footnote (Light 12).
- **Lists inside pop-ups** (language/OTT choice, season list):
  - transparent rows separated by white 10% dividers, ~62–70 pitch;
  - leading 32 logo, label SemiBold 14 / Medium 16, trailing chevron or status ("🔒 Upgrade required to watch");
  - a scrollbar if long.
- **Dropdown lists** (season) reuse this shell, anchored 20 below their trigger.
- **Multi-step pop-ups** (login → OTP) keep the shell and add a back ← circle at the top-left inside it.
- **Anchored menus, not pop-ups,** for overflow (⋮) options and filters:
  - `web Hover Menu` (245w, #1f1f1e, radius 24) opens beside the kebab, e.g. Continue Watching: View Details / Don't Like / Like / Remove From Continue Watching.
  - The filter panel opens under the filter button.

## 6. Motion and hover conventions

These can't move in Figma, so draw them as separate state frames and add a note.
- **Card hover always floats over its neighbours.** It never pushes them, even inside auto-layout rails.
  - Place the hover variant absolutely (or as a sibling outside the auto-layout) so the neighbours stay put.
  - Add a red glow beneath (#a60003 48%, blur 72). Transitions are ~200ms ease-out.
- **Use each card's own `State=Hover` variant:**

  | Card | Hover |
  |---|---|
  | Vertical | 295×377 / Large 295×410 |
  | Continue watching | 402×253 (play + ⋮) |
  | Live sports | 430×340, ×1.12, muted preview plays |
  | Stream | 402×253, ×1.25; the overlay text hides and a preview plays |
  | Coming soon | ×1.12, 300ms hover delay |
  | Trending | the rank numeral stays behind the card |
  | Upcoming | doesn't scale; the synopsis grows from 2 to 3 lines and the card grows 20 down |
  | OTT circle | 106% and lifts 6px |

- **Rail hover (essential, never skip):** every horizontal rail needs a rail-hover state frame showing its arrows.
  - `Web Rail Arrow` right at x=1354, left at x=40, vertically centred on the cards;
  - each arrow sits on an edge gradient scrim (right 192w before scrolling; 120 on each side after);
  - the left arrow appears only after scrolling;
  - View All shows on hover.
  - A scrolled rail is drawn bleeding off the left edge.
- **Side rail hover:** expands from 90 to 198 with labels, overlaying the content.
  - The "Download the app" store badge alternates Play Store / App Store every 2s.
- **Icon-button hover:** a tooltip below the button (`Web Tooltip`), with the cursor shown via the `Hover` component in state frames.
- **Hero carousels** auto-advance. "Trailer 03" countdown circles show autoplay timing.
