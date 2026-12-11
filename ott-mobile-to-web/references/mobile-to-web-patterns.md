# Mobile → web pattern translation

Use this when planning each screen. The left column is what you'll see in the mobile design. The right is what the web version should be. "Seen in" points at the PlayboxTV reference screen that already does it. Match those when they exist.

The guiding idea: on web the user has a **cursor that can hover**, a **big screen that can show more at once**, and a **keyboard**. So reveal on hover what mobile hides behind taps, show more items per row, and turn full-screen takeovers into overlays that keep the page visible.

## Navigation and structure

| Mobile | Web | Seen in |
|---|---|---|
| Bottom tab bar | Left side rail (90), expands to 198 with labels on hover. The active item is crimson. | every screen |
| Top app bar with back arrow | Back = circle ← button at top-left of the content column. No app bar. | details pages |
| Top app bar with title | Page title (SemiBold 32) inline with a back circle at (120,140), or `Header web` "Title · Tabs" | All OTTs, Upcoming, Sports View All |
| Hamburger / "More" menu | Items move into the side rail. Account items go into the Profile rail item. | – |
| Status bar, home indicator, notch | Drop. Mark "not needed on web". | – |
| Splash with logo | "Login to PlayboxTV" landing (side rail visible, centred logo, title, CTA, Help and Support top-right). Later steps drop the side rail. | Onboarding |
| Segmented control / scrollable top tabs | Underline text tabs | Upcoming, details tabs |
| Horizontal chip filters | Same chips, all visible in one row when they fit. Filter icon button at the right of the row. | Header web · Filters |
| Sticky top tabs that hide on scroll | Tabs in the hero. Scrolling down hides them; scrolling up shows a sticky tab bar under the browser bar. | Sports |

## Content browsing

| Mobile | Web | Seen in |
|---|---|---|
| Horizontal swipe rail (2.5 cards visible) | Rail with 6–7 cards visible, bleeding off the right edge. Arrow buttons on hover. | Home |
| Vertical list of cards | Wrap grid in the 1200 column (3–6 columns depending on card size) | Upcoming, More Like This |
| Tap card → details | Hover = enlarged card with quick actions (Watch Now, ⊕, genres, synopsis). Click = details. | Top Picks For You |
| Long-press card / ⋮ for options | ⋮ on the card. Click opens an **anchored `web Hover Menu`** beside it, not a centred pop-up. | Continue Watching |
| Hero carousel with dots | Full-bleed hero with a thumbnail strip (bottom-right). The active thumb is enlarged. | Home hero |
| Auto-play preview on focus/scroll | Auto-play on hover, with a note | Stream rails |
| "See all" arrow row | "View All" (`Web Tertiary CTA` or Medium 18) right-aligned at x=1320 | OTT panel |
| Recent searches list | Rail of `Horizontal small` cards with the title **below** (more cards visible). No play icon, no arrow. | Search |
| Pull to refresh | Drop. Mark "not needed on web". | – |
| Infinite scroll list | Grid + scroll. Rails scroll horizontally with arrows. | – |

## Overlays and pickers

| Mobile | Web | Seen in |
|---|---|---|
| Bottom sheet / action sheet | **Centred pop-up** with floating × above (default, unless the user asks otherwise). Per-item action sheets on a card become an anchored menu instead. | Redirect, CW options |
| Bottom sheet with a long list | Pop-up with list rows, or an anchored dropdown if it's a picker tied to a button | Choose language & OTT; Season dropdown |
| Native picker / wheel | Anchored dropdown list under its trigger, with scrollbar and selected highlight | Season dropdown |
| Filter bottom sheet | **Panel anchored under the filter button** (right edge 1320), with `Settings` rows, toggles, Cancel / Apply. Applied filters = **red dot** on the filter button. | Search |
| Full-screen Terms / Privacy page | Scrolling pop-up in the standard shell | Onboarding |
| Full-screen voice-search listening | Crimson listening card with × above, over `Overlay - web`. A blocked mic shows an error toast. | Search |
| Full-screen modal (login, permission) | Pop-up over the page that triggered it | Login to save watchlist, Allow notifications |
| Toast / snackbar at the bottom | `Web Message toast` at top-centre | Preferences |
| Native share sheet | Share icon button → small popover with copy link / social options (build locally) | – |
| Swipe-to-dismiss | × button and click-outside. Note "Esc closes". | – |
| Rating via long-press or sheet | Heart icon button: hover tooltip, click opens the Rate popover above it | Rating hover |

## Forms and auth

| Mobile | Web | Seen in |
|---|---|---|
| Phone number + OTP full screens | QR code (scan with phone) **beside** the phone field in one panel. OTP replaces the phone field in place. | Login |
| Numeric keypad | Drop (physical keyboard). Mark "not needed on web" if it's drawn. | – |
| Auto-read OTP from SMS | Note: "OTP resend via WhatsApp & SMS". Cells auto-advance. | OTP |
| Grid of selectable tiles (languages, genres) | Same tiles in a 4-column bordered panel, centred. Panel scrolls if long. | Preferences |
| Sticky bottom CTA | Centred CTA under the content, disabled until valid | Preferences |
| Profile picker carousel | Centred row of round avatars over key art. Selected = larger + crimson ring. | Profile selection |

## Details and playback

| Mobile | Web | Seen in |
|---|---|---|
| Poster/trailer at top, info below | Trailer **is** the full-bleed hero. Info stack overlays it at left. Progress line + mute. | Movie details |
| Stacked CTA buttons | One state-driven primary + row of icon buttons (⊕, share, heart) | Movie details |
| Expandable "Read more" synopsis | Max 3 lines in the hero. Full details under "Cast & More". | Movie details |
| Season picker sheet + episode list | `Season` trigger + sort (icon + "Latest") + episode rows (thumbnail, title, duration, synopsis) | Show details |
| Episodes sheet inside the player | **Centred Episodes modal** (996×707): seasons left, episodes right, "Now playing" in red | Player |
| Maturity rating overlay | Top-left badge for 2s after the controls hide | Player |
| Cast carousel | Cast cards row (180w portraits) + "More Details" key–value columns | Cast & More |
| Player portrait/landscape toggle | Drop. Mark "not needed on web". | – |
| Player gestures (double-tap seek, swipe volume) | Visible controls + keyboard note (Space play/pause, ←/→ seek, F fullscreen, M mute) | – |
| Cast to TV | **Drop on web** (designer decision). Mark "not needed on web". | Player |
| Settings gear → drawer with tabs (Quality / Audio & Subtitles / Speed / Report) | **No gear.** Put each setting directly in the player's bottom bar, each opening its own popover. The designer prefers settings one click away over a nested panel. | Player |
| Top-right player controller (lock, cast, settings, zoom) | Remove it entirely. Lock and zoom are touch-only; cast isn't wanted; settings move to the bottom bar. | Player |
| "Download for offline" | Usually not on web. Mark "not needed on web" unless the product supports it. | – |

## Designer preferences learned from reviews

- **Surface options directly.** On web, show options as visible controls that open in one click, instead of hiding them behind a gear, kebab or tabbed panel. A kebab is still fine for per-item actions on cards (Continue Watching).
- **Rare actions don't get a top-level slot.** Frequent settings sit in the bar. Infrequent actions related to them (Report an issue) go at the bottom of the related menus, and open a centred pop-up when they need more than one click.
- **Library first.** Use library components and `Final Icons` only. Refer to the design-system components for styling instead of inventing new looks. If a local build turns out to duplicate a library part, swap it.
- **Keep cards lean.** Drop extra CTAs the card doesn't need (e.g. no View Details on the exact-match card; no play icon or arrow on recent-search cards).
- **Keep indicators simple.** An applied or active state is a small red dot, as on notifications. Don't recolour the whole button or add a count.
- **Cut what's not needed.** Don't carry a mobile control over "just in case". If the web doesn't need it (cast, lock, zoom, brightness), drop it and mark it on the mobile reference.

## When nothing here fits

Ask yourself what the mobile interaction is *for* (reveal more, confirm, pick one, filter, go deeper), then use the web pattern this product already uses for that purpose. If there isn't one, pick the plainest desktop convention, build it in the product's style, and flag it in your report as a decision for the designer.
