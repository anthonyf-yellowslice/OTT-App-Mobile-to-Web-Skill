# Web layout & visual language

These are the rules seen across the finished PlayboxTV web screens. They hold for any OTT product that uses this skill, unless that product's profile says otherwise. Product-specific values (colours, fonts, component names) live in the product profile.

## Contents
1. Canvas and grid
2. Surfaces, colour and light
3. Buttons and controls
4. Page archetypes
5. Pop-ups (modals)
6. Motion and hover conventions

---

## 1. Canvas and grid

- **Desktop only.** Frames are 1440 wide. Viewport-height screens (pop-ups, onboarding steps) are 1440×1024. Scrolling pages are 1440 × content height (a home page runs ~9,000+). Never make other widths or breakpoints.
- **Browser bar** 1440×80 at (0,0) on every frame. Content effectively starts at y=80.
- **Side rail** 90 wide at (0,0), fixed and full height. It overlays the page: hero imagery runs under it at full 1440 width.
- **Content column**: left edge x=**120**, width 1200, right edge x=1320.
  - Keep the right edge at 1320 for: "View All" links, wrap grids, details-page content, trailer progress line, Upcoming grid, cast rows, key–value lists, page titles.
  - **Rails bleed**: horizontal card rails start at x=120 and run past the frame's right edge, so a partial card peeks in. That is the "there's more" signal.
- **Section stacking**: each section is a full-width (1440) frame, with **60px** between sections.
- **Section anatomy**: title (Title font, 24, SemiBold, ~36 line box) → **24px** gap → content.
- **Card gaps**: 24px in rails and grids.
- **Common grids** (all sum to 1200):
  - 6 × 180 posters + 5 × 24 gaps (details "More Like This", posters)
  - 3 × 384 cards + 2 × 24 (Upcoming, horizontal cards)
  - 4 × ~282 (episode-thumbnail grids or medium cards)
  - 9 × 100 circles (channel/OTT logos, with ~36 gaps)
- **Vertical rhythm inside the hero**: title art → 24 → metadata → 16 → chips → 24 → synopsis → 32 → CTA row.

## 2. Surfaces, colour and light

- **Near-black base** (#111). Cards and rows are one step lighter (#1f1f1e), raised panels and inputs a step more (~#2a2a2a).
- **One accent: crimson.** It is always a gradient (darker at the bottom/right) plus a soft red outer glow, and it marks "this is active / this is the action": primary CTA, selected nav item, selected tile/chip/OTT circle, open dropdown trigger, pop-up header corner. Don't use crimson as decoration elsewhere.
- **Red light as focus.** A blurred red glow sits under the hovered card, the selected OTT circle and the bottom of splash screens. Hover = "lit from below".
- **Maroon header wash.** Pages without a hero image fade from dark maroon (~#2e1818) at the top to #111 over ~200px.
- **Imagery** fades into the page with long dark gradients (bottom and left) so text over it stays readable. Never put text on raw imagery without a scrim.
- **Semantic.** Success green glow/border, error red glow/border, used on inputs and toasts only.

## 3. Buttons and controls

| Control | Look |
|---|---|
| Primary | Crimson gradient, ~46h, radius ~10, lighter bottom-edge highlight, red drop glow. White text, Medium/SemiBold 14–16. Hero CTAs ~280w; pop-up CTAs full width. |
| Primary – disabled | Flat dark maroon (~#2e1818), muted text. Used until a form is valid ("Next", "Get OTP", "Continue (select at least 1)"). |
| Secondary | #1f1f1e fill, 1px light border (white ~20%). |
| Glass | Translucent grey + background blur, used over imagery ("Play Movie"). |
| Icon button | 40–46px circle, dark translucent fill, thin light ring. White 20px icon. Shows a tooltip on hover. |
| Text link | White, underlined ("View All", "Skip", "Resend OTP", "Edit Number"). |
| Underline tabs | Text tabs. Selected = white SemiBold + short red underline. Others = grey. |
| Chips | Small rounded rectangles with a thin border for genres. Crimson when selected for filters. |
| Dropdown trigger | Crimson pill with chevron ("Season 1 ⌄"). Opens an anchored list. |

## 4. Page archetypes

Pick one per screen. Then follow its skeleton.

**A. Home / collection (scrolling).** Hero (≈1190h, full-bleed key art, left info stack, hero thumbnail carousel bottom-right) → optional OTT tabs row whose selected circle connects to a maroon panel holding that OTT's rail → stacked rails → full-bleed promo banner(s) between rails → (logged-out) upsell block → more rails. Movies/Shows pages are the same with filtered content. Content Collection pages are assembled from these section types as needed.

**B. Grid / listing page.** Maroon header wash → page title (36) or underline filter tabs → wrap grid inside the 1200 column (Upcoming 3-col, channel logos 9-col).

**C. Details (movie or show).**
- **Hero:** the trailer plays full-bleed as the hero. There's a back button (circle ←) at top-left of the content column, a mute toggle at the right edge, and a progress line across 1200 at the bottom of the hero.
- **Nav:** the side rail uses the "not in focus" variant.
- **Info stack:** title + rating badge → metadata (pipes) → genre chips → synopsis (~440w, max 3 lines) → CTA row (state-driven primary + ⊕ watchlist, share, heart/rate icon buttons).
- **Below the hero:** underline tabs (Episodes | More Like This | Cast & More). Episodes = season dropdown + sort toggle + episode rows. More Like This = 6-col wrap grid. Cast & More = cast cards row + two-column key–value list.

**D. Full-page step (onboarding, auth, preferences).**
- **Layout:** centred column on #111 with a maroon wash. Header row has back (left), step "01 / 02" + segmented progress (centre) and Skip (right).
- **Content:** centred title (Title font 28–32) → content panel (bordered, radius ~20, scrolls inside if long) → centred CTA (~280w), disabled until valid.
- **Errors:** toasts at the top centre.

**E. Pop-up over a page** (see section 5).

**F. Player** (first built 20 Nov, board "Video Playback – Paused (Series) – Web"). Layout:
- **Frame:** 1440×1024 with the browser bar. **No side rail** (immersive; pending designer confirmation). Video still full-bleed under the bar, with a dim (35% black when paused) plus top and bottom scrims.
- **Insets** are 48px, not 120, because there's no rail.
- **Revised layout (24 Nov, designer's "Design Changes" frames; this supersedes the bar described below):**
  - **Title block:** show or film name (Title font, SemiBold 24) at y≈863, then a second line at y≈904 (Regular 18, #BBBFC7). For series the second line is "S1 E3 - Episode name"; for movies, "year · genres".
  - **Controls:** local component `Web Player Controls`, right-aligned to 1392 at y≈879. It has three glass pills (white 10%, glass blur): **Episodes** (icon + label) · **icon group** (Speed, Quality, Audio & Subtitles, Rate as `Web Player Icon Item`s) · **Next Episode** (icon + label). `Type = Series / Movie / Live / Stream` controls which pills appear.
  - **Quality icon** shows the selected quality: Auto / FHD (1080p) / HD (720p) / 480.
  - **Hover / menu open:** a round highlight sits behind that icon (`State = Hover`), and its menu opens above it.
  - **Live / Streaming badges** sit at the **top right** (x = 1392 − width, y ≈ 117). There's no "LIVE" time text, since the badge already says it.
  - **Toast:** success toasts carry the library `check_circle_fill` icon on the left.
  - **Next-episode autoplay:** same as mobile — a dimmed thumbnail with a white border, a grey translucent circle behind the Timer, and the show and episode right-aligned below. No dark card behind it.
- **Top-left:** back button (46 circle). **Top-right is empty**, except for the Live / Streaming badges. The designer removed the mobile top controller: no cast, no settings icon, no lock, no zoom.
- **Centre:** rewind 10 · play (Web Icon Button L) · forward 10, scaled ~1.6× from mobile.
- **Bottom row 1:** title (Title font 28) at left. At right, the local component **Web Player Options Bar**: Speed 1x · Quality Auto · Audio & Subtitles · Rate · Next Episode.
- **Report an issue** is *not* in the bar. It's the last row (flag icon) of the Quality and Audio & Subtitles popovers, below a divider. It opens a centred **report pop-up**, the standard modal shell cloned from the Continue Watching options pop-up: header "Report an issue" plus four issue rows, each with icon, title and description. Choosing an issue closes the pop-up and shows the success toast at top-centre.
- **Bottom row 2:** scrubber (Progress Bar) from 48 to ~1176, then "elapsed / total" time, volume and fullscreen buttons (40 circles).
- **Popovers:** each setting opens its own popover directly above its item, kept within 48–1392. There is no tabbed settings panel on web. Options rows use the library `Settings` component (Size=Small). Audio & Subtitles is a two-column popover.
- **On the board,** group the settings popovers in a "Settings – open directly from the bottom bar" sub-board, with one arrow into it.
- **Streams and live:** no seek controls, Speed or thumbnail preview, and a LIVE badge instead of the time.

## 5. Pop-ups (modals)

This is the default web replacement for mobile bottom sheets, action sheets and full-screen pickers.
- **Background:** the page behind is blurred and darkened (Overlay - web scrim), and the side rail switches to "not in focus".
- **Dialog:** centred, ~384–420w, radius ~20. Fill is dark (#1a1a1a) with a maroon gradient at the top, and a red 3D logo-corner flourish at top-right.
- **Close:** a 46px × circle floating **above** the dialog, centred horizontally, ~16px gap.
- **Content order:** optional icon or logo → title (Title font 20–24, SemiBold) → body (14, secondary) → inputs → stacked full-width buttons (primary first, then secondary) → optional footnote (12).
- **Lists inside pop-ups** (options, language/OTT choice): full-width dark rows, ~56h, radius 12, leading icon/logo, label, trailing chevron or status ("🔒 Upgrade required to watch").
- **Multi-step pop-ups** (login → OTP) keep the same shell and add a back ← circle at the top-left inside the dialog.

## 6. Motion and hover conventions

These can't move in Figma, so draw them as separate state frames and add a note.
- **Poster hover:** the card scales up in place to the `Vertical Hover` card, **floating above** its neighbours (doesn't push them), with a red glow beneath.
- **Continue Watching hover:** enlarges to the hover size, with a play button and a ⋮ kebab top-right.
- **Stream / live cards:** a video preview autoplays on hover.
- **Rail hover:** round arrow buttons appear at the left and right ends of the rail, vertically centred on the cards. Left only after scrolling.
- **Side rail hover:** expands from 90 to 198 with labels, overlaying the content (doesn't push it).
- **Icon-button hover:** tooltip below the button (`Web Tooltip`), and the cursor shown with the `Hover` component in state frames.
- **Hero carousels** auto-advance. "Trailer 03" countdown circles show autoplay timing.
