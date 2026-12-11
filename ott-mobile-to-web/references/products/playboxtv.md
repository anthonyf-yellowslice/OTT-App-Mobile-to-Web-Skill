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
| Web-Designs – Claude Generated (finalised reference screens) | `aRXE3kMS0ZuwAoRqxpOE8C` | Read-only unless the user links a section to work in. Pages: Home & Templates `0:1`, Movie Details `1:41901`, Show Details `1:41902`, Onboarding `1:41903`, Video Playback `453:126189`, Sports `453:132432`, Search `453:132433`. Ignore "Module 1". |

The designer leaves comments marked "for Claude" on reference screens, flagging elements that will change. Run `get_comments` on the reference file before reusing a screen, and don't copy flagged elements as final.

**The library keeps growing from Claude's own builds.** On 8 Dec the designer published most of the components Claude had built locally (player controls, toast with icon, up-next card, search rows, exact-match cards, programme row, rail arrow). **Before building anything locally, search the Web Components page** (`search_design_system`, or a read-only key lookup on `3286:888`) for a published version. Re-check keys at the start of every run.

## 2. Foundations

**Fonts.** Titles use `Zalando Sans SemiExpanded`. Body uses `Zalando Sans`. Check the exact style names with `listAvailableFontsAsync()`.

**Type scale** (size / line-height).

| Size | Value |
|---|---|
| XS | 10/14 |
| S | 12/16 |
| M | 14/20 |
| L | 16/22 |
| XL | 18/26 |
| 2XL | 20/32 |
| 3XL | 24/36 |
| 4XL | 28/40 |
| 5XL | 32/52 |
| 6XL | 40/64 |
| 7XL | 48 |
| 8XL | 56 |

- Weights: Light 300, Regular 400, Medium 500, SemiBold 600, Bold 700.
- There are 59 published text styles, Light→Bold for each size: `Typography/Tittle/text-<size> <Weight>-<px>` (XL–8XL) and `Typography/Body/text-<size> <Weight>-<px>` (xs–L). Note the library's spelling "Tittle". There is no `text-7XL Semibold-48`.
- Observed usage:

  | Element | Style |
  |---|---|
  | Hero / details / page title | SemiBold 32 (onboarding titles Bold 32) |
  | Section title | SemiBold 24 |
  | Upsell title | SemiBold 40 |
  | Plan banner | SemiBold 28 |
  | Metadata | Medium 18 |
  | Synopsis | Regular 16 |
  | Rows | Medium 14–16 |
  | Captions | 12 |

**Colour variables.**
- `Brand/Crimson Red` #5e0405 · `Brand/Vivid Scarlet` #ea0004 · `Brand/Deep Burgundy` #2f1818 (CTA cards, pop-up gradient) · `Brand/Coral Red` #ff3f42 · `Brand/Midnight Black` #111111 · `Brand/Pure White`
- `Primary/Primary-50` #fde6e6 · `-100` #f8b0b1 · `-200` #f58a8c · `-300` #f15457 · `-400` #ff3e42 · `-500` #ea0004 · `-600` #d50004 · `-700` #a60003 · `-800` #5e0405 · `-850` #400001 · `-900` #2e1818
- `Neutral/Nutral-50` #ffffff · `-100` #f2f3f3 · `-200` #d6d6d7 · `-300` #bcbdbd · `-400` #a2a2a3 · `-500` #888888 · `-600` #6e6e6f · `-700` #393939 · `-800` #1f1f1e · `-900` #111111
- `Background/BG` #111111 · `Text/Primary` #fff · `Text/Secondary` #d6d6d7 · `Text/Tertiary` (= Neutral-300) · `Text/Disabled` #6e6e6f · `Text/On-Primary` · `Text/On-Dark`
- `Semantic/Success` #18b866 · `Semantic/Error` #ef4444 · `Semantic/Warning` #f5a900
- `Others/*`: Pink, Purple, Teal, Blue, Gold #a16207, Violet, Light Green. Use these for category accents only.
- `Transparency white/5–95%` and `black/5–95%`. White 10% is used for glass pills; white 15% for chips and strokes; white 20% for secondary buttons.
- Effects `Glass_1` and `Glass_2` for frosted surfaces over imagery.

**Spacing variables.** 0, 2, 4, 6, 8, 10, 12, 16, 20, 24, 28, 32, 36, 40, 48, 56, 60, 999. They are named like `Spacing xs-8`, `Spacing xl-16`, `Spacing xs 3xl-24`, `Spacing 4xl-28`, `Spacing 5xl-32`, `Spacing xs 7xl-40`, `Spacing Circle-999`.

Bind these variables instead of hardcoding values. Find them with `search_design_system` (entity `variable`), scoped to the design-system library.

## 3. Web component library (Web Components page `3286:888`)

Import by key (`importComponentByKeyAsync` / `importComponentSetByKeyAsync`). The names below are the component (set) names. Several components have no TEXT property (CTAs, Player Controls), so override their label text layers directly.

**Chrome and navigation**

| Component | Node | Kind | Key | Notes |
|---|---|---|---|---|
| Browser & URL Controls | `3531:763` | component | `2f27dcdf06318c1d536f68e3df3b4eeea6928c5b` | 1440×80, at (0,0) on every screen. Set the URL text to the page's real path. |
| Web Navigation | `3455:1735` | set | `4eb874ff0f3d35bebc07a7c9cbd3037073656d6b` | `Navigation web - default` (90w), `- Hover` (198w), `Default - not in focus` / `open - not in focus` (details pages) |
| Navigation Tabs | `3455:1246` | set | `ccf031e92f9e61fd0ec92d6fccf2e4e2bc2c0c75` | rail items |
| Navigation icons | `3544:605` | set | `c89decdbc65b472c8355394fa9b92d6fde6c51fc` | 20px |
| Web Account Menu | `5255:18918` | component | `54d44292473ebf1846490626fa582adaf6466419` | 300×473 left menu |
| Web Account Menu Item | `5255:18462` | set | `ed510055d9353c2dca670edc9a0c531a4797a6c6` | State Default/Hover/Selected, `Label` TEXT, `Icon` swap |

**Buttons and controls**

| Component | Node | Kind | Key | Notes |
|---|---|---|---|---|
| Web Primary CTA | `4040:2228` | set | `b89155caee5a7f6ee770279430bd728d53956190` | `States` Default/Hover/Pressed/Focus/Disabled × `Size` Small 132×32 / Medium 200×40 / Large 282×48. Booleans `Show left Icon#902:27`, `Show right icon#4068:0`. Override the label text directly. |
| Web Secondary CTA | `4040:2253` | set | `47c0ceb1699edbfa72927a26c553fb313634325a` | Same matrix, grey 20%. `Show Left Icon#902:31`, `Show Right Icon#4068:11` |
| Web Tertiary CTA | `4040:2281` | set | `854457e9a42a58c439321a34b1a2b29c117c40c5` | Underlined link, `States` only |
| Web Icon Button | `3746:1813` | set | `ae4de9abfd382475b79713386ba5b7212625e0a4` | S 30 `3746:1820` · M 38 `3746:1817` · L 46 `3746:1814` · XL 64 `4437:18149`. It ships with a play icon; swap the icon to a `Final Icons` glyph. |
| Web Rail Arrow | not on page `3286:888`; used on the Home board `453:79865` and the Search board | set | `9c1845336d1a698af440aede3f11fe97a301113c` | Direction Left/Right, 46, white 10% + glass. **Essential: every horizontal rail gets these arrows on hover** (owner, 11 Dec). Import by key. If the import fails, copy an instance from the Home "Horizontal Rail Hover Interaction" section `453:79865`. Build it locally only as a last resort, to the same spec. |
| Web tab | `3531:766` | set | `c8d930a869dd1efb2f7672a2ea335931fbe9c54b` | Large / Medium / Small × Selected/Default |
| Tab Bar Rectangle - web | `3819:2056` | set | `f4348412867054aa518b199fd867a88530371233` | filter / quick-search pill, chip counters |
| pills | `3623:1462` | set | `a446a5b8269f67caf0adb1e1aa7ae4c36fdddea8` | category pill, U/A rating, recent search |
| Season | `3630:1748` | component | `49dd2926b23343bd728690a6f6dd73bb6b24b4d4` | dropdown trigger |
| Web live pill | `4726:1805` | set | `c8a979ba41aa012c390bdac8db1689af22c85528` | Size Large/small × Type Live/upcoming. Replaces `web Live tag`. |
| Settings | `3816:1885` | set | `8dc6595d24991b960b6447febfc6b27436ab7afc` | menu rows L/M/S × selected (popovers, filter panel) |
| Speed | `3808:1873` | set | `502b305675c8aab02da073bd7e271ea489dfd79e` | `Selected`, `Speed#…` TEXT, `Show Text#…` |
| Rate | `3818:1932` | set | `90230e1e15b3b5098e22e52f10939c5c6d26ee1d` | **The standard rating popover everywhere.** The older `rate - web` `3455:2949` (`564b179a…`) is superseded; don't use it, even though some finished details boards still do. |
| Timer - web | `3819:1996` | set | `f0beaa893147c18b27d16ef375210ea053b4a86b` | autoplay countdown |
| Progress Bar | `3623:2500` | set | `b31cf6f1a7ac8755e0888a981bda600ae573591a` | 1200w; `Size=Medium` 177×4 for thumbnails |
| Vertical scroller web | `3675:1723` | component | `0c93fb30552b43f17f0e83b9ce5429b6124bd440` | |
| Web Tooltip | `3717:2255` | component | `eeca06c39577781225cd6f21f85abd2a0e364e60` | |
| Hover (cursor + tooltip) | `3918:1985` | component | `ad51636d2aeb336b15ac3d76e724bff558c935b5` | The name has a trailing space. Hide or re-text its "Like" tooltip. |
| Overlay - web | `3809:1903` | component | `14e27dac432e4e06d471886bc987b0b98cf22c7a` | Player dim and voice search only. Pop-ups over pages use a plain 60% black + blur 10 frame. |
| Web Message toast | `3683:2210` | set | `a20d22f26fb03e031284b452fc36c569424573b1` | Default/Error/Success. Booleans `Show glow`, `Show Icon`, `CTA`; TEXTs `Text`, `Text 2`, `Text 3` |
| web Hover Menu | `4306:1189` | component | `e9fc22de4e5c35f4938f631fda979329f8588c5b` | anchored ⋮ menu (Continue Watching options) |

**Player**

| Component | Node | Kind | Key | Notes |
|---|---|---|---|---|
| Web Player Controls | `4466:23280` | set | `ec526876c0851fcb40b2dc355be32fa3e20a3670` | `Type` = Series / Movie / Live / Stream / Live with menu / Stream with menu. No TEXT properties; layers are named "Episodes", "Auto", "Next Episode". |
| Web Player Icon Item | `4466:23207` | set | `d705688b1d1abf0446645638e783fb0f5dddc8c2` | `Icon` = Speed / Quality Auto / FHD / HD / 480 / Audio & Subtitles / Rate; `State` Default/Hover |
| Web Up Next Autoplay Card | `4492:19774` | component | `99d41d9dd195c6b85a71e692a7dbe33e3d580184` | 320×256 |
| web Tab (channel row) | `4897:1398` | set | `0f210c406a27626432665f1d4dd712d0d64844b5` | Live TV channel-list row, Default/Selected, 342×62 |

Don't use `Web Action Controller` (`3902:1897`) on the web player. The designer removed the top controller.

**Content cards** (each set has `State=Default/Hover`; use the Hover variant for hover frames)

| Component | Node | Key | Size (default → hover) |
|---|---|---|---|
| web - Vertical Movie Poster | `4224:1033` | `3a568303ced276a021df2c50375f593e875448c9` | 180×224 → 295×377 |
| web - Vertical Movie Poster Large | `4224:1440` | `73b683c80a6082507de0da9496d5900767da8bbd` | 180×274 → 295×410 |
| web - Live sports card | `4245:2559` | `531d7eda3fa417c4ce1bd13d37d08e4a487ae2df` | 384×282/306 → 430×316/340 (`Secondary content`, `Hide Lock`) |
| web - Stream card | `4258:2834` | `b24ff35d30b6b10790e6784ea398753988fe10f6` | 322/360×203 → 402×253 (`show Stream tag`) |
| web - Upcoming card | `4267:2835` | `b70476f724822303f9d53137414b110494839156` | 384×442; on hover the synopsis grows, with no scaling |
| Coming soon card | `4233:1809` | `9a74b5cc3d898c2918002bbca2034f3d9cc61756` | 384×248 → 430×398 (`Show Remind me button`, `Show OTT logo`, `Show Tag`); Home "Upcoming" rail |
| web - Movie Poster (remaining) | `3455:2724` | `37dd86b0289f947ec1120d2eb01a7fab4764a098` | `card = Remind me / Horizontal small` (360×224, used for Recent Search). Booleans `show lock icon`, `show ott logo`, `show tag`, `progress bar`, `Show Clock`, `Show play button` |
| Trending Movie Posters | `3455:2730` | `d250afd2236975ef60e9e5890d77061d43009f1e` | Top-10, vertical 216×224 → 295×377, horizontal 383×224 → 430×440 |
| Continue watching | `3580:2984` | `0e25a52cfe678f7c36906fce6d2d664335431113` | 263×166 → **402×253** (play + ⋮). The default horizontal CW. |
| Continue watching 2 | `4288:1178` | `9ff91a64f2986f7cad70e612134d8cafe5207c7d` | 180×224 vertical CW. The client wants both; build it as a variation. |
| Banner Cards | `3455:2727` | `0a1431a79d5d1030ff6e02a8a524e53316903110` | 229×168 → selected 320×200 |
| Web Movie Posters Tags | `4132:2385` | `0285eabcb420584b26e6b2f93b10456ac93a3dcc` | red ribbon |
| Genre Cards | `4680:6413` | `42a93088c7e837b0950a30893589cdfe2b8020e9` | 180×224 / Focused 252×300, `Show Overlay` |
| Web Explore tiles | `4777:1353` | `f6ea8465d2876634f6256ad50e61cf27739f19f1` | World cup / Formula 1 / IPL, 180×180 |
| Web Tournament Tile | `4777:2120` | `b64ec4a4c02b7a9bf2cf8ab8ddcf8ba0f40cdb9d` | 180×220 |
| Ad Banner Mobile | `4657:3111` | `e4ff832cfd911c9fd1cb3a090568b17973f8db44` | **The web ad**, despite its name: 1440×178 / 1440×371 |
| Web Plan Banner | `5232:4165` | `50120c07d4fd48b35148aff8c9015e8f26d471c2` | Status Logged out / Unsubscribed / Subscribed / Two plans / Expired, 1200w |

**Search**

| Component | Node | Key | Notes |
|---|---|---|---|
| Header web | `3730:7996` | `8e087d3f8e218b83a79c24938a3e4800992ccd3f` | Search, Search · Suggestions, Search · Results, Search · Filters, Title · Tabs… |
| Web Input Field | `3680:1882` | `ec2a51a9d7483c3c8eccf58946a4cdb0251bc95f` | Search / Phone × states; 588×52 in Search |
| Web Search Suggestion Row - Search module | `4591:1545` | `d05f703166609bc3da45831eda15081771ad3ba2` | Keyword/Title × Default/Hover |
| Web Search Exact Match Card / 2 / 3 | `4648:4906` · `4670:7049` · `4726:1773` | `241305d2943f5cb6356c2861a1d247405cea3bbe` · `612ecbf4e0784ecfea7b9c1a1dafa97eac76b07b` · `1d77620fdbe814faf4ef950b91da821446996946` | 485×144; title / channel / live sports |
| Web Programme Row | `4719:1325` | `44c6d99f581778262fd3486cecaadb9223faad9d` | Live TV programme result with Remind me |
| Web Recent search | `3777:1899` | `4d6ffadd2c2d8d1685745e9830b6b0cfbea970ae` | Superseded by `Horizontal small`; don't use it |

**Onboarding, profiles and logos**

| Component | Node | Key | Notes |
|---|---|---|---|
| Web OTP | `3680:2194` | `5a5b0606be493831b237aff740b018d66067eb29` | Default, Typing, Typed, Incorrect |
| web Category - language / Category - sports | `3536:438` / `3668:2476` | `ffb8f8a1290b0f1ee44a9e45e27f50b1a22cda26` / `bd93bc1c0a8a222f170faa8abcaec2c35b5f17a2` | 180×64 tiles, Default/Selected |
| Web Avatars | `5234:3042` | `b22ccf22d73b304e9bb5133bb7675bc266e77469` | Women/Man/Boy × Default/Active/Hover, `Show Tag / Kids` |
| Web Profile Avatar | `5238:4811` | `76741aaad10924df44bb4e6760b1d5808cefbad4` | Default/Active/Hover/Add new |
| OTT Logo | `3558:2618` | `9c7f997201add0aa407fe0a0c0edec578b8e87d3` | apps 54/44/24, channels 54/44 |
| OTT Icon | `3558:2627` | `b2f9dbf9c018023f2a838f335049e673d29319aa` | 100 / 48 circles, Default/Selected |

- **Icons:** the library icon set is **`Final Icons`** (reach it through any instance). The success tick is `system / check_circle_fill` (`c2a581881968aa7455b775b9d05df15fd47ed3c1`); the menu icon is `editor / align_left_line` (`8e89545cc1c1913bf81104bcefac17026fa24328`). **Use library icons only**; never draw SVG icons.
- **Not in the library yet:** build these locally next to your designs, styled like the reference screens.
  - pop-up/modal shell;
  - Pause L and buffering spinner;
  - Up Next Preview Card;
  - Speed Menu;
  - dropdown list;
  - episode row;
  - cast card;
  - key–value list;
  - details Subscribe/Upgrade CTA card;
  - Explore by Sport tile (150×150);
  - footer.
- **Text style quirk:** `Web Player Controls` uses the TV text style `TV Body/text-M Medium-18`. The designer has been told; don't copy that style into other components.

## 4. Reference web screens worth studying

Before building a screen of the same type, screenshot the matching reference (file `aRXE3kMS0ZuwAoRqxpOE8C`). These are the designer-finalised boards (24 Nov – 8 Dec). **The older `1:*` reference IDs no longer exist.**

| Need | Node |
|---|---|
| Home variants (Pre-login → Unsubscribed → Lower tier → Highest tier → With Ads) | section `453:76886` (Pre-login frame `453:76934`) |
| Hover states, per card, with notes | section `453:79540` |
| Rail hover / arrows | section `453:79865` |
| Template pages | section `453:76323` |
| Other pages (Movies, Shows, Upcoming, permission pop-up `453:75444`) | section `453:75397` |
| Continue Watching ⋮ anchored menu | `453:78523` · vertical CW variation `453:79517` |
| Side nav hover + store-badge note | `453:79528` |
| Movie details board (states, pop-ups, rate, ads, subscribe/upgrade cards) | `453:101539` (hero `453:101542`, franchise "This Collection" `453:102912`, Subscribe `453:103027`, Upgrade `453:103135`, redirect `453:102291`, language & OTT `453:102476`) |
| Show details board (episodes, season dropdown, sort) | `453:107137` (episodes `453:108020`, season dropdown `453:107715`, login to save watchlist `453:107189`) |
| Onboarding flow (landing, QR+phone, OTP, preferences, profile, pop-up login) | section `453:113441` (landing `453:117465`, QR `453:117198`, OTP `453:117262`/`453:117302`, preferences `453:116355`/`453:116394`, profile `453:116516`, alt login pop-up `453:116599`) |
| Video playback module (VOD, settings, episodes modal, ads, errors, maturity, Live TV, Streams) | section `453:126471` → board `453:126472` (reference frame A5 `453:126474`, Episodes modal A5a `453:126912`, Ads C1 `453:127508`, Maturity `453:128560`) |
| Sports module (All, hover, View All, match details) | section `453:157242` (Sports – All `453:157244`) |
| Search module (landing, suggestions, results, filter, empty, voice) | board `453:136766` → `453:136767` |

Ignore hidden frames inside these boards, such as the hidden glass sidebar "Frame 2085654303" and the hidden superseded Live/Streams sections. They are leftovers.

## 5. Business rules to keep

- **Tags.** New Movie, Recently Added, New Season, New Episode, New Show, New Series, Trending, Top 10, Free, Award Winning. They are a red ribbon at top-left with a folded corner.
- **Badges.** A lock bottom-left means the title isn't in the user's plan. The OTT badge bottom-right shows the source app.
- **Continue Watching** holds up to 10 items, and redirects to partner OTTs add to it. The ⋮ kebab on every CW card opens an **anchored `web Hover Menu`** (View Details / Don't Like / Like / Remove From Continue Watching) beside the card, not a centred pop-up. The Movies page shows only movie CW items. The client wants CW drawn **both** as horizontal cards (default) and as vertical cards (`Continue watching 2`, a variation).
- **Home personalisation.** About 80–90% of content comes from OTTs in the user's plan. At most 3 ads on Home, including the banner, and ad positions can move. On details pages, avoid two ads on one page.
- **Upsell block** (logged out / unsubscribed): "Watch Content from your favourite OTTs, Starting at ₹99/month". The 3rd OTT logo is geo-dynamic (Chaupal for Punjab, Sun NXT for Chennai).
- **Upcoming.** Tabs filter the cards. Timer if dropping in < 24h, otherwise a date. Setting a reminder without notification permission shows the permission pop-up; the reminder is still set, in-app only.
- **Details CTA by state.**
  - Movie: Login to watch → Subscribe to watch → Upgrade card ("Upgrade to unlock <OTT>") → Watch Now.
  - Subscribe and Upgrade are **CTA cards**, not bare buttons: 370×114, crimson 20% + glass, radius 16.
    - Subscribe: 3 overlapping OTT logos + "Access to your favourite OTTs" + "Subscribe Now".
    - Upgrade: OTT logo + "Upgrade to unlock JioHotstar" + "Current plan … doesn't cover Hotstar" + "Upgrade & watch" with a lock.
    - They may change once the subscription module is approved, so check the subscription web board first.
  - Franchise films add a **This Collection** tab before More Like This.
  - Show: Watch latest Episode (new episode dropped) · Continue Watching S1:E3 (mid-episode) · Watch S1:E3 (next unstarted episode).
- **Episodes.** Daily soaps and weekly shows list newest first, with a Latest/Oldest sort toggle. Limited series list oldest first, with no sort. "New Episode" tag if dropped within 2 weeks and unwatched.
- **Redirect pop-up** shows once per OTT, and only if SSO fails. The **Choose language & OTT** pop-up appears only when languages live on different OTT apps; languages outside the plan show "Upgrade required to watch".
- "More Like This" mixes movies and shows.
- **Login.** QR code (scan with phone camera) beside a phone number field is the primary web login. The phone+OTP pop-up is the fallback. OTP resend goes via WhatsApp & SMS.
- **Live TV & Streams Menu (2 Dec).** Live TV and Streams playback have a **Menu** button (library `editor / align_left_line` icon + "Menu"; now built into `Web Player Controls` Type = "Live with menu" / "Stream with menu") next to the controls. On Streams it opens the same list pattern. On Live TV it opens a **channel list** pop-up: category tabs (Entertainment, Music, Sports, Serials, News, …), then channels with logo, name and "Currently Playing" (EPG). The playing channel is highlighted with a tick. A **no-EPG fallback** shows a grid of logo + channel name only. The designer wants **both** on web.
- **Live time display.** Live TV and live sports show no elapsed/total time; the Live pill says it all. Finished frames that show "55:15 / 1:50:30" on live content are an error.
- **Maturity rating.** At playback start, once the controls hide, show the U/A badge + content descriptors top-left for 2s.
- **Sports.** Sport tabs in the hero hold only the most-watched sports. "Explore by Sport" exists for the rest. In-app live matches preview muted in the details hero.
- **Not on web.** Playshots/Verticals, Games, swipe gestures and cast.
- **Onboarding preferences.** Languages (max 4, toast on exceeding) then content types (min 1). Both are skippable.
- **Playback content types.** Movie, show episode, pre-recorded sports, live, and **Streams**. Streams are looped movies or episodes served like live TV: the user can't seek, rewind or fast-forward, and ads can be inserted between items. Mobile playback module: page `1:41900` "Video Playback Screens", section `19:54682`. It covers full-screen playback, settings, next-episode autoplay, ads, cast, errors, PiP, live and streams.
