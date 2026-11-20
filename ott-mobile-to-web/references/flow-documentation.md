# Flow documentation on the canvas

The team documents flows on the canvas so that a developer or PM can follow them without a walkthrough: steps left to right, states stacked under each step, arrows with plain-English labels, and notes where a static frame can't explain behaviour. Copy this exactly. Consistency across boards is the point. Measurements come from the PlayboxTV Onboarding board (`aRXE3kMS0ZuwAoRqxpOE8C`, section `1:64206`). Code for each piece is in `figma-build-recipes.md`.

## Board

- **Flow board** = a Figma **Section**, fill `#444444`, 1px white stroke at 10% opacity. Name it after the flow plus the date, e.g. `Search Flow – 20 Nov`.
- Leave ~200px padding inside the board around the content.
- **Alternative path / sub-flow** = a nested Section, fill `#777777`, with a big title text just above it (Inter Regular 80, white), e.g. "Alternative Login Flow".
- A single-screen conversion still gets a board. It's just smaller: the screen plus its states.

## Layout of steps

- Steps go **left → right** in order, ~300–400px apart horizontally. Branches leave enough space (≥ 500px) for arrow labels.
- **States and variations** of a step stack **vertically** beneath it, ~200–300px apart, in this order: default → hover states → open dropdowns/popovers → pop-ups → error/edge states.
- Scrolling pages are tall. Put the next step's frame top-aligned with the previous one, not centred.
- Put each frame's **state header** directly above it.

## State header (above every frame)

- A 1440×91 frame, fill `#202532`, with a white label (Kumbh Sans SemiBold 20, or Inter SemiBold 20 if Kumbh Sans isn't available) left-aligned at x=40, vertically centred.
- It sits ~110px above its frame (header bottom to frame top).
- Label the user state or interaction: "Logged out user", "Poster – hover", "Season dropdown open", "Unsubscribed user", "Error – invalid OTP".

## Arrows

- A Vector with a black stroke, weight **4**, orthogonal (elbow) routing: horizontal and vertical runs only, right-angle corners.
- **Start cap: filled circle. End cap: arrow lines** (open arrowhead).
- Connect the edge of the source element or frame to the edge of the destination frame. When an action starts from a specific button or card, start the arrow **on that element** inside the frame. That's the most useful thing an arrow can show.
- Between stacked states of one step, use short vertical arrows (~180 long).
- Avoid crossings. Route around frames with extra elbows rather than through them.

## Arrow labels

- White Inter Regular text placed alongside the arrow's longest straight run.
- **Action labels** (what the user does) at 24: "Click on a content card", "Login / Login to watch", "Hover on poster".
- **Branch conditions** at 80: "If the user already has an account", "If the user is creating a new account", "Skip".
- Write in the user's words, not the system's.

## Developer notes

- A frame ~626 wide with no fill. First line white Inter Bold 24 "Note for Developer:", then white Inter Regular 24 body text (fixed width, auto height).
- Place it under or beside the frame it describes, ~100px away. Draw a short arrow to the element if it's ambiguous.
- Use it for behaviour a still frame can't show: hover autoplay, sort toggles, limits ("up to 10"), conditions ("only if SSO fails"), copy rules ("CTA reads Continue Watching S1:E3").
- For notes aimed at the business team rather than devs, title it "Note for <Product> Team:".
- **Carry over relevant mobile notes**: sticky notes, dev notes, comments. Reword them for web and drop touch-specific wording.

## Sticky notes (optional, for design rationale)

- A ~475 wide rectangle, peach fill `#FFE2C8`, radius 4, dark text (Inter Regular 24) with 24 padding. Connect it to its element with a short line.
- Use it for "why" notes aimed at designers. Use developer notes for "how it behaves".

## "Not needed on web" marker

Used when a mobile element is dropped or replaced on web. The designer wants to *see* the decision, not discover that something vanished.
- **Keep the mobile element visible on the board.** Either place the mobile screen (screenshot or copy of the mobile frame) at the start of the step, or recreate just the element beside the web frame.
- Draw a **red rectangle above it** (on a higher layer, covering it): fill `#FF0000` at 15% opacity, 4px solid `#FF0000` stroke, radius 8.
- Attach a red tag at its top-left: fill `#FF0000`, white Inter SemiBold 20 text, e.g. "Not needed on web: replaced by side navigation".
- One marker per element. Give the reason in a few words.

## Step numbering

When the flow has more than three steps, prefix each state header with the step number ("1 · Home – Logged out", "2 · Movie details – Logged out", "2a · Login pop-up"), so the arrows and the report can refer to steps unambiguously. Letters mark states or variants within a step.
