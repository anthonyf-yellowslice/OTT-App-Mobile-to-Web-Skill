# Product profile: PlayboxTV

PlayboxTV is an Indian OTT aggregator. One subscription bundles JioHotstar, SonyLIV, ZEE5, Sun NXT, Chaupal, ShortsTV and others, plus live TV channels. Content plays either inside PlayboxTV or by redirecting to the partner OTT app.

## Contents
1. Files and access
2. Foundations (tokens)
3. Web component library (node IDs)
4. Reference web screens worth studying
5. Business rules to keep

---

## 1. Files and access

| File | Key | Access |
|---|---|---|
| PlayBox TV – Design System | `gGdnHiDBzOE1UHKPI8UVoC` | **Read-only, Web Components page `3286:888` only.** Other pages are mobile, tablet and TV, so never open them. Never edit or publish. |
| Claude Design – PlayboxTV Web UI (reference screens) | `aRXE3kMS0ZuwAoRqxpOE8C` | Read-only. Pages: Home & Template `0:1`, Movie Details `1:41901`, Show Details `1:41902`, Onboarding `1:41903`. Ignore "Module 1". |

The designer leaves comments marked "for Claude" on reference screens, flagging elements that will change. Run `get_comments` on the reference file before reusing a screen, and don't copy flagged elements as final.

## 2. Foundations

**Fonts.** Titles use `Zalando Sans SemiExpanded`. Body uses `Zalando Sans`. Check the exact style names with `listAvailableFontsAsync()`.

**Type scale** (size / line-height). S 12/16, M 14/20, L 16/22, XL 18/26, 2XL 20/100%, 3XL 24/100%. Weights: Light 300, Regular 400, Medium 500, SemiBold 600, Bold 700.
Published text styles include `Typography/Body/text-s Medium-12`, `text-m Regular-14`, `text-m Medium-14`, `text-m Semibold-14`, `text-L Semibold-16`, `Typography/Tittle/text-XL Bold-18`, `text-XL Semibold-18`, `text-2XL Semibold-20` and `text-3XL Medium-24`. Note the library's spelling "Tittle".
Observed usage: page title ~36, section title 24 SemiBold Title font, hero content title 32 Bold, metadata 16–18, synopsis 14–16, captions 12.

**Colour variables.**
- `Brand/Crimson Red` #5e0405 · `Brand/Vivid Scarlet` #ea0004 (progress fill)
- `Primary/Primary-100` #f8b0b1 · `-200` #f58a8c · `-700` #a60003 · `-800` #5e0405 · `-900` #2e1818
- `Neutral/Nutral-50` #ffffff · `-200` #d6d6d7 · `-300` #bcbdbd · `-600` #6e6e6f · `-700` #393939 · `-800` #1f1f1e · `-900` #111111
- `Background/BG` #111111 · `Text/Primary` #fff · `Text/Secondary` #d6d6d7 · `Text/Disabled` #6e6e6f
- `Semantic/Success` #18b866 · `Transparency white/15%` #ffffff26 · `/20%` #ffffff33
- Effect `Glass_2` (glass, radius 4) for frosted surfaces over imagery.

**Spacing variables.** 0, 2, 4, 6, 8, 10, 12, 16, 20, 24, 48, 999 (named like `Spacing xs-8`, `Spacing xl-16`, `Spacing xs 3xl-24`, `Spacing Circle-999`).

Bind these variables instead of hardcoding values. Find them with `search_design_system` (entity `variable`), scoped to the design-system library.

## 3. Web component library (Web Components page `3286:888`)

Get keys with a read-only `use_figma` on the design-system file, then import them by key into the target file. The names below are the component (set) names. For full-screen chrome, prefer instances already used in the reference screens.

**Chrome and navigation**
- `Browser & URL Controls` `3531:763`: 1440×80 mac Chrome bar. Goes on every screen at (0,0).
- `Web Navigation` set `3455:1735`: side rail, 1024 tall. Variants: `Navigation web - default` (90w, collapsed), `Navigation web - Hover` (198w, expanded with labels), `Default - not in focus` / `open - not in focus` (dimmed, used on details pages and behind pop-ups). Items: Profile, Home, Search, All OTTs, Movies, Shows, Live TV, Sports, with "Download the app" at the bottom.
- `Navigation Tabs` `3455:1246`: rail items, icon-only 58 or icon+label 166, Default/Selected.
- `Navigation icons` `3544:605`: 20px icons (Live TV, Sports, Movies, Categories, Library, Search, Home, Profile).
- `Download - animation` `3544:1439` / `- icon` `3544:1390`.

**Content cards** (`web - Movie Poster` set `3455:2724`, property `card=`)
- `Vertical small` 180×224 · `Vertical Large` 180×274 · `Remind me` 180×224
- `Horizontal Large` 384×282 (play icon, title below) · `Horizontal small` 360×224 · `Horizontal Small - Streamed` 322×203 ("Currently Playing", mute, progress)
- `Upcoming cards` 384×442 (title, U/A, meta, synopsis, Remind Me + OTT badge). **Every upcoming card carries a timer chip (< 24h) or a date chip.**
- `Vertical Hover` 295×377: hover-expanded poster (Watch Now, ⊕, genre chips, synopsis).
- `Banner Cards` `3455:2727`: hero/promo carousel cards, default 140×168 and hover/selected 320×200, with "New Movie" ribbon.
- `Trending Movie Posters` `3455:2730`: Top-10 cards with rank numerals 1–6, vertical 216×224 and horizontal 383×224.
- `Continue watching` `3580:2984`: Default 263×166, Hover overlay, Hover 364×230 (enlarged, play button, progress). The hover state also needs a **kebab ⋮** that opens the CW options pop-up.
- `Web Recent search` `3777:1899` 384×136.

**Inputs and headers**
- `Web Input Field` `3680:1882` 354×52: Type Search | Phone; State Default, Focused, Typing, Filled, Error, Success, Disabled.
- `Web OTP` `3680:2194`: cells Default, Typing, Typed, Typing with digit, Incorrect.
- `Header web` `3730:7996` 1200w: Search, Search & No Back, Search · Suggestions, Search · Results, Search · Filters, Title header Tabs, Title · Tabs, Title · Tabs · Filters.

**Small parts**
- `Web tab` `3531:766`: underline tabs, Large/Small × Selected/Default.
- `pills` `3623:1462`: category pill, U/A rating neutral/warning, recent search, Tab Bar Rectangle.
- `Season` `3630:1748`: crimson "Season 1 ⌄" dropdown trigger.
- `Speed` `3808:1873`: properties `Selected` (Yes/No), `Speed#…` (TEXT, e.g. "1.25x"), `Show Text#…` (BOOLEAN, shows "Normal").
- `Settings` `3816:1885`: rows L/M/S × selected.
- `Web Action Controller` `3902:1897`: player top-right controls. It imports as a set named "Action Controller" whose **default variant is Portrait**, so always set `Property 1 = Landscape`, `State = Expanded|Collapsed`, `Size = Large`. It has BOOLEAN toggles `Show Lock`, `Show Pinch in`, `Show Cast`, `Show Settings`, `Show Episodes`, `Show Volume`, `Show 1x`, `Show Share`, `Show Watchlist`, `Show Arrow`. **Don't use it on the web player.** The designer removed the top controller (no cast, no settings icon). Settings live in the local `Web Player Options Bar` instead (built 20 Nov on the "Web Design Test" board, not yet in the library).
- **Local components awaiting library review** (page `1:41900`, section "New Components – for review"): Web Player Options Bar (properties `Labels = With text | Icon only` and `Type = Series | Movie | Live | Stream`). Series = Episodes · Speed · Quality · Audio & Subtitles · Rate · Next Episode. Movie drops Episodes and Next Episode. Live = Quality only. Stream = Quality · Audio & Subtitles. **Superseded on 24 Nov by `Web Player Controls`** (three pills, `Type = Series | Movie | Live | Stream`) and `Web Player Icon Item` (`Icon = Speed | Quality Auto | Quality FHD | Quality HD | Quality 480 | Audio & Subtitles | Rate`, `State = Default | Hover`). Use those for new player screens. Also `Web Message Toast / Success with icon`, `Web Up Next Autoplay Card`. Also: Web Player Icon Button / Pause (L), Web Player / Buffering Spinner, Web Player Icon Button / Back · Volume · Fullscreen, Web Up Next Preview Card, Web Speed Menu. Reuse them for player work until they are published.

**Keys resolved so far** (import with `importComponentByKeyAsync` / `importComponentSetByKeyAsync`):
| Component | Kind | Key |
|---|---|---|
| Browser & URL Controls | component | `2f27dcdf06318c1d536f68e3df3b4eeea6928c5b` |
| Web Navigation | set | `4eb874ff0f3d35bebc07a7c9cbd3037073656d6b` |
| Web Action Controller | set | `c2ba8692500ea3dab5c9d79117318c10ace2e186` |
| Web Icon Button (L/M/S, play icon) | set | `ae4de9abfd382475b79713386ba5b7212625e0a4` |
| Progress Bar (10/50/80) | set | `b31cf6f1a7ac8755e0888a981bda600ae573591a` |
| rate - web | set | `564b179a0bc5636e2248de9473862934ca8240d3` |
| Speed | set | `502b305675c8aab02da073bd7e271ea489dfd79e` |
| Web Tooltip | component | `eeca06c39577781225cd6f21f85abd2a0e364e60` |
| Hover (cursor + tooltip) | component | `ad51636d2aeb336b15ac3d76e724bff558c935b5`. It includes a "Like" tooltip; hide the `Web Tooltip` child, or change its text. |
| Overlay - web | component | `14e27dac432e4e06d471886bc987b0b98cf22c7a` |
| Web Message toast | set | `a20d22f26fb03e031284b452fc36c569424573b1` |
| pills | set | `a446a5b8269f67caf0adb1e1aa7ae4c36fdddea8` |
- `Web Icon Button` `3746:1813`: circular play, L46 / M38 / S30.
- `Tab Bar Rectangle - web` `3819:2056`: filter chip Default/Selected.
- `Progress Bar` `3623:2500`: 1200w, red on grey.
- `Vertical scroller web` `3675:1723`: custom scrollbar.
- `Web Message toast` `3683:2210`: Default / Error (red glow) / Success (green glow).
- `Web Tooltip` `3717:2255` · `Hover ` `3918:1985` (cursor + tooltip; the name has a trailing space).
- `Rate` popover: **use the newer `Rate` set `3818:1932`** (key `90230e1e15b3b5098e22e52f10939c5c6d26ee1d`, 46h), as the designer confirmed on 24 Nov. The older `rate - web` `3455:2949` is superseded.
- Icons: the library icon set is **`Final Icons`** (reached through any instance, e.g. heart_line). The success tick is `system / check_circle_fill` (key `c2a581881968aa7455b775b9d05df15fd47ed3c1`). Use library icons before drawing SVGs.
- `Timer - web` `3819:1996`: autoplay countdown 05 → 01.
- `Overlay - web` `3809:1903`: 1440×1024 scrim for pop-ups.

**Category and onboarding**
- `Category - language` `3536:438` and `Category - sports` `3668:2476`: 180×64 tiles, Default/Selected (crimson + check).
- `language` glyphs `3668:2385` (14 languages) · genre/sport `icons` `3669:2787` (32px, Selected/Unselected).

**Logos**
- `OTT Logo` `3558:2618`: OTT apps (Medium 54 / small 44) and live channels (54).
- `OTT Icon` `3558:2627`: 100px circle, Default / Selected (crimson glow).

**Not in the library yet** (build locally on the target page when needed, styled like the reference screens): primary/secondary/glass buttons, icon buttons (⊕, share, heart, mute, back, close), modal shell, dropdown list, episode row, cast card, key–value detail list, rail arrow buttons, footer, account menu. Before building one, check whether a reference screen already has it and copy that structure.

## 4. Reference web screens worth studying

Before building a screen of the same type, screenshot the matching reference:

| Need | Node (file `aRXE3kMS0ZuwAoRqxpOE8C`) |
|---|---|
| Home, logged out (hero, OTT tabs, rails, promo, upsell) | `1:9941` |
| Home, top tier (Continue Watching) | `1:11607` |
| Home with ads | `1:12157` |
| Side nav on hover | `1:10489` |
| Continue Watching options pop-up | `1:12752` |
| Upcoming grid + tabs | `1:5891` |
| Notification permission pop-up | `1:5923` |
| Template: banner + sections | `1:7428` |
| All OTTs | `1:7733` · All TV Channels `1:7784` |
| Movie details (logged out, trailer hero, tabs, grid) | `1:42532` |
| Movie details, Cast & More | `1:43342` |
| Rating hover / popover | `1:42934`, `1:42733` |
| Redirect pop-up / Choose language & OTT | `1:43487`, `1:43672` |
| Show details with episodes | `1:55499` · season dropdown open `1:56078` · partially watched `1:56383` |
| Login to save watchlist pop-up | `1:55305` |
| Onboarding board (flow arrows, labels, sub-flow) | section `1:64206` |
| **Web video playback module (all screens, built 23 Nov)**: VOD, settings, ads, errors, Live, Streams | board `50:24606` on page `1:41900` |
| Login with QR + phone | `1:67891` · OTP `1:67980` |
| Profile selection | `1:67209` · preferences `1:66972`, `1:67049` |
| Alternative login pop-up | `1:65158`, `1:65732` |

## 5. Business rules to keep

- **Tags.** New Movie, Recently Added, New Season, New Episode, New Show, New Series, Trending, Top 10, Free, Award Winning. They are a red ribbon at top-left with a folded corner.
- **Badges.** A lock bottom-left means the title isn't in the user's plan. The OTT badge bottom-right shows the source app.
- **Continue Watching** holds up to 10 items, and redirects to partner OTTs add to it. The user can remove items via the ⋮ pop-up (View Details / Don't Like / Like / Remove From Continue Watching). The Movies page shows only movie CW items.
- **Home personalisation.** About 80–90% of content comes from OTTs in the user's plan. At most 3 ads on Home, including the banner, and ad positions can move.
- **Upsell block** (logged out / unsubscribed): "Watch Content from your favourite OTTs, Starting at ₹99/month". The 3rd OTT logo is geo-dynamic (Chaupal for Punjab, Sun NXT for Chennai).
- **Upcoming.** Tabs filter the cards. Timer if dropping in < 24h, otherwise a date. Setting a reminder without notification permission shows the permission pop-up; the reminder is still set, in-app only.
- **Details CTA by state.**
  - Movie: Login to watch → Subscribe to watch → Upgrade card ("Upgrade to unlock <OTT>") → Watch Now.
  - Show: Watch latest Episode (new episode dropped) · Continue Watching S1:E3 (mid-episode) · Watch S1:E3 (next unstarted episode).
- **Episodes.** Daily soaps and weekly shows list newest first, with a Latest/Oldest sort toggle. Limited series list oldest first, with no sort. "New Episode" tag if dropped within 2 weeks and unwatched.
- **Redirect pop-up** shows once per OTT, and only if SSO fails. The **Choose language & OTT** pop-up appears only when languages live on different OTT apps; languages outside the plan show "Upgrade required to watch".
- "More Like This" mixes movies and shows.
- **Login.** QR code (scan with phone camera) beside a phone number field is the primary web login. The phone+OTP pop-up is the fallback. OTP resend goes via WhatsApp & SMS.
- **Live TV & Streams Menu (2 Dec).** Live TV and Streams playback have a **Menu** button (library `editor / align_left_line` icon + "Menu"; local `Web Player Menu Pill`) next to the controls. On Live TV it opens a **channel list** pop-up: category tabs (Entertainment, Music, Sports, Serials, News, …), then channels with logo, name and "Currently Playing" (EPG). The playing channel is highlighted with a tick. A **no-EPG fallback** shows a grid of logo + channel name only. The designer wants **both** on web.
- **Onboarding preferences.** Languages (max 4, toast on exceeding) then content types (min 1). Both are skippable.
- **Playback content types.** Movie, show episode, pre-recorded sports, live, and **Streams**. Streams are looped movies or episodes served like live TV: the user can't seek, rewind or fast-forward, and ads can be inserted between items. Mobile playback module: page `1:41900` "Video Playback Screens", section `19:54682`. It covers full-screen playback, settings, next-episode autoplay, ads, cast, errors, PiP, live and streams.
