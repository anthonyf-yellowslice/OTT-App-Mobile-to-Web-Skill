# OTT App Mobile → Web Skill

A Claude skill that converts OTT / streaming app **mobile UI designs in Figma** into **desktop web UI designs in Figma** (1440px). It builds from the product's own web component library and reworks every touch interaction for cursor and keyboard use. Each screen comes on a documented flow board: hover states, pop-ups, developer notes, flow arrows, and red "not needed on web" markers on mobile-only elements.

It is set up for **PlayboxTV**, an Indian OTT aggregator (JioHotstar, SonyLIV, ZEE5 and more in one app). Everything specific to the product lives in one profile file, so other OTT products can be added.

## What it does

Give it a Figma link to a mobile screen or flow, plus a link to the page where the web design should go. Claude then:

1. **Reads the mobile design:** screens, states, images, sticky notes and comments.
2. **Plans the conversion:** maps each screen to a web page type (Home, grid, details, player, onboarding, pop-up), translates each mobile pattern to its web equivalent, and lists the web-only states to draw.
3. **Builds the board:** 1440 frames with the browser bar and side rail, library component instances, separate frames for hover and pop-up states, and posters reused from the mobile file.
4. **Documents it:** state headers, elbow flow arrows with labels, developer notes, sticky notes, and markers on dropped mobile elements.
5. **Revises from Figma comments:** reads your comments on the board, applies each fix to every affected frame, and records lasting preferences back into the skill.

Optionally, share screenshots, sketches or wireframes of other OTT websites. The skill borrows their **layout** but keeps your product's visual language.

## Guardrails

- The design-system file is **read-only**. Only its web components page is ever read.
- Claude writes **only on the page you link**.
- New components may be created on that page, next to the screens, but are **never published**. A designer reviews them and moves them into the library.

## Requirements

- Claude Code or Claude desktop with skills enabled.
- The **Figma MCP server** connected, with access to the mobile file, the design-system file and the target file.
- Figma's own `figma-use` / `figma-generate-design` guidance. The skill loads it through the Figma MCP before writing to Figma.

## Install

**Claude Code (personal):**
```bash
git clone https://github.com/anthonyf-yellowslice/OTT-App-Mobile-to-Web-Skill.git
cp -R OTT-App-Mobile-to-Web-Skill/ott-mobile-to-web ~/.claude/skills/
```

**Claude Code (one project only):** copy `ott-mobile-to-web/` into `<project>/.claude/skills/`.

**Claude.ai / desktop:** zip the `ott-mobile-to-web` folder and upload it under Settings → Capabilities → Skills.

## Usage

> Convert this mobile screen to web: `<figma link to mobile frame>`. Build it here: `<figma link to target page or section>`.

> Here's the whole onboarding flow on mobile: `<link>`. Create the web flow on `<link>` and document it with arrows like the existing boards.

> I've left comments on the board at `<link>`. Can you fix them?

## Repository layout

```
ott-mobile-to-web/
├── SKILL.md                                   # workflow, guardrails, revision loop
└── references/
    ├── products/playboxtv.md                  # file keys, component IDs/keys, tokens, business rules
    ├── web-layout-and-visual-language.md      # grid, surfaces, buttons, page types, pop-ups, player
    ├── mobile-to-web-patterns.md              # mobile → web pattern table + designer preferences
    ├── flow-documentation.md                  # boards, headers, arrows, notes, markers
    └── figma-build-recipes.md                 # tested Plugin API snippets + lessons from runs
```

## Adding another OTT product

Copy `references/products/playboxtv.md` to `references/products/<product>.md`. Fill it in from that product's web component page and a few finished web screens: file keys, component node IDs and keys, tokens, and business rules. Then mention the product when you use the skill.

## Keeping it sharp

The skill gets better with each run. When a designer's review shows a lasting preference ("no cast on web", "settings open directly from the bar"), it's recorded in `mobile-to-web-patterns.md` or the product profile. When a Figma API quirk comes up, it goes into `figma-build-recipes.md`. Commit those changes so the whole team benefits.
