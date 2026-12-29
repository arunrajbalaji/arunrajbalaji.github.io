The personal site of Raj Balaji-Wright, a computational scientist. The look is an engineering document: flat, ruled and precise, with one green accent. Restraint carries the tone. Nothing shouts.

## Voice

- Write in the first person, in plain words. Technical terms belong inside work cards, not in the header or the Now section.
- Use sentence case. Monospace labels are capitalised by CSS, not typed in capitals.
- No exclamation marks, no emoji, and no calls to action.
- At most one emphasised sentence per section. Set it as `callout`, not in bold.

## Colour

- The page sits on `ground`. Cards sit on `panel`. Figure areas, the mesh strip and proof cells sit on `inset`.
- Text is `ink` for headings and paragraphs, `ink-body` inside cards, `ink-soft` for the lede and figure labels, and `ink-muted` for monospace labels and metadata. The greys lean very slightly green so the page reads as one colour family with the accent.
- `accent` is a deep emerald green and the only brand colour. Use it for the accent bar, the monogram, the mesh interface line, the callout marker, and one highlighted series per figure. Use it once per region of the page. The resume uses the same value.
- Link text is `link`, which is `accent`, changing to `link-hover` on hover. Do not set any other text in `accent`: headings, paragraphs and labels stay in the ink colours.
- Text on an `accent` fill is `on-accent`. Do not place link text on `accent-tint`.
- Selected text sits on `selection` with `ink` on top.
- `accent` is dark enough to carry meaning on its own, so a highlighted series needs no second cue. Always use the token, never a fixed hex.

## Type

- Two families carry the page. `sans` (Barlow) is for everything read as prose. `mono` (IBM Plex Mono) is for labels, navigation, metadata and the monogram.
- `serif` (Source Serif 4, italic) appears only inside figures, as `figure-label`. Never use it for headings or body text.
- The headline is `display` at regular weight, never semibold or bold. Size it with `display-size` and cap its width at `measure-display`.
- Section paragraphs are `body-lg` within `measure`. Card paragraphs are `card-body`.
- `label`, `meta` and `figure-title` are uppercase. `nav` is lowercase. Apply both with `text-transform`.
- Self-host all three families as WOFF2 files. Load no font or script from a third party.

## Layout

- Content sits in a column of `container` width with `gutter` side padding.
- Each section starts `section-gap` below the last. A text section puts its `label` in a `rail` to the left of the body, `space-40` apart. On a narrow screen the label stacks above the body.
- Work cards leave the rail and span the full column: three across on desktop, one per row on a phone, never narrower than `card-min`.
- Every link and control is at least `tap` tall.
- `gutter`, `section-gap`, `hero-top`, `hero-bottom`, `display-size`, `lede-size`, `callout-size` and `nav-gap` are `clamp()` values. Use them as written.

## Lines, corners and depth

- Rules give the page its structure. Use `border-strong` in `rule-strong` under the header and above the proof row, and `border-hairline` in `rule-strong` on the edges of the mesh strip. Use `border-hairline` in `rule` around cards, cells and figures. Use `rule-soft` inside a card.
- Draw rules with the rule tokens, not `ink`, even where the values match, so a rule can change without touching text.
- Corners are square: `radius-none` everywhere.
- No shadows, no gradients and no motion. The one exception is the `grid` line pattern behind figures.
- Keyboard focus is a solid outline of `border-strong` width in `focus`, offset by the same width.

## Figures

- A figure drawn for the site, such as a schematic, sits on `inset` with `grid` lines at a `space-16` pitch and takes its colours from the tokens.
- A real published figure is an image made for white paper. Place it on `plate`, with no grid behind it. Do not recolour it.
- Draw axes and primary data in `ink`. Draw earlier or secondary series in `mesh` and `rule`. Draw the one highlighted series in `accent`.
- Set axis labels and legends in `figure-label`. Set box titles in schematics in `figure-title`.
- Give every figure alt text. On case-study pages, give it a caption too.
- On the Publications page and in case studies, cite a paper exactly: journal, volume, article number and year, linked to its DOI. On a work card, use the short form instead: "Published in Physical Review Fluids, 2024", with the journal and year linked to the DOI.

## The mark

- The monogram is the letters "rbw" in `monogram` type and `on-accent`, on an `accent` square of `mark` size. It sits to the left of the name in the header.
- There is no logo file. Export the monogram as SVG and PNG icons when the site is built.

## Theme

- The site has one theme, light. It does not follow the visitor's dark-mode setting, and there is no toggle.
- Declare it: `color-scheme: light` on `:root` and `<meta name="color-scheme" content="light">` on every page. Without the declaration, some mobile browsers auto-darken the page.
- Dark themes were explored and set aside in December 2026: every version changed the brand's feel more than it helped.
