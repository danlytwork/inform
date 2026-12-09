# Inform checkpoint component

A scroll-driven progression graphic. One file, `inform-checkpoint.html`, holds one `<style>`, one `<section class="ck">` and one `<script>`. No libraries, no build step. `demo.html` is the same component on a plain dark page, for reference.

## Drop it in

1. Paste the contents of `inform-checkpoint.html` into the page where the "Progression isn't a calendar" section lives, replacing the five boxes.
2. At the top of the `<style>` block, point the `--ck-*` variables at the site's own tokens:

| Variable | What it does | Default |
|---|---|---|
| `--ck-accent` | The one accent: line, lit stages, active numbers, reached labels | `#1CD1CE` |
| `--ck-bg`, `--ck-surface` | Section background, band and KPI card | `#000`, `#080808` |
| `--ck-text`, `--ck-body`, `--ck-muted` | Headings, body copy, unreached labels | `#F8F9F5`, `#9C9C9C`, `#444` |
| `--ck-rule`, `--ck-rule-mid` | Dividers | `#181818`, `#252525` |
| `--ck-font` | Sans-serif (defaults to inheriting the site's) | `inherit` |
| `--ck-font-mono` | Band labels, eyebrow, ticker captions | system mono |
| `--ck-font-num` | Big numerals (ticker, stage number) | same as mono |
| `--ck-weight-heavy` | Checkpoint labels. Set to the heaviest weight of the site's sans-serif | `700` |
| `--ck-top` | Height of any fixed or sticky site header, so the section sticks below it | `0px` |
| `--ck-scroll` | Total scroll distance for the section | `540vh` |
| `--ck-max`, `--ck-gutter` | Content width and side padding | `1060px`, `24px` / `64px` |

3. Replace the placeholder stage copy with the live copy.

Do not add fonts. The component uses whatever the site already loads.

## Stage content (the only thing to edit)

Stages are an ordered list. One `<li class="ck-stage">` per stage, in order:

```html
<li class="ck-stage" data-name="Load" data-weight="30" data-line="0.2:152,0.333:120,0.5:132,0.667:102,0.833:112,1:88">
  <div class="ck-top"><span class="ck-pn" aria-hidden="true">03</span><div><h3 class="ck-title">Load.</h3><p class="ck-sub">Subhead.</p></div></div>
  <p class="ck-body">Body copy.</p>
  <p class="ck-kpi"><b>Checkpoint KPI</b><span>The measurable threshold.</span></p>
</li>
```

- `data-name`: the label inside the band.
- `data-weight`: the stage's relative width. Any numbers work, they are normalised. A longer stage gets a bigger number. Changing weights re-spaces the graphic and the line follows.
- `data-line`: the progress line through the stage, as `x:y` pairs. `x` runs 0 to 1 across the stage. The **last pair must have `x` = 1**, because that point is the checkpoint marker. `y` runs 0 (top) to 300 (bottom). Lower `y` means higher on screen. Keep the peaks and troughs, and the component rounds the corners itself.
- The first stage starts at `y` = 236. Change it with `data-start-y` on the `<section>`.
- The number of stages is not fixed. The ticker shows "/ 05" from the count of `<li>` items.

Other text on the `<section>` can be changed in the markup: the eyebrow, headline, ticker labels, and the `data-checkpoint-label` attribute ("Checkpoint" by default).

## What it does

**Desktop**
- A tall scroll track with one sticky viewport. Scroll position drives progress from 0 to 100%, with a small dead zone at each end.
- Everything starts dark. A jagged line with rounded corners draws across the band, and a square head marker leads it. Each stage lights up in the accent as the line reaches it and stays lit. Checkpoint markers fill as they are passed.
- Checkpoint labels sit centred under their markers in the heaviest weight. The ticker (stage number in the accent, progress in white) sits under the headline. The active stage panel sits top right.
- Scrolling back up reverses it.

**Mobile (760px and under)**
- The graphic is about 1100px wide and a camera follows the head, so the graphic scrolls sideways as you scroll down. Stage names stay pinned inside their segment while it is on screen.
- In the last 10% of the scroll the graphic zooms out (its width shrinks to fit) while stage names and checkpoint labels fade, leaving the whole finished line.
- The large stage number in the panel is hidden, because the ticker already shows it.

**Reduced motion**
- No scroll track. Every stage is shown lit and static, stacked as a plain list, with the finished graphic below.

**No JavaScript**
- The stage list renders as a plain readable list.

## Technical notes (already handled; test before changing)

- The line is an SVG path with `vector-effect: non-scaling-stroke` and `preserveAspectRatio="none"`. Dash lengths under non-scaling strokes are measured in **screen pixels**, so the head position is calculated in screen space (`locate()` in the script). Do not swap it for `getPointAtLength`, or the line and the head marker drift apart on mobile.
- The rounded path is built by sampling a small curve at every corner (`RADIUS`, 8 units). The head, the line and the checkpoint markers all use the same sampled points.
- The band, line, markers and labels sit in one wrapper (`.ck-world`) so the mobile zoom-out is a single width change.
- Scroll handling is throttled with `requestAnimationFrame` and uses passive listeners.
- **Sticky needs a clean ancestor chain.** No ancestor of `.ck` may have `overflow: hidden`, `overflow: auto` or a transform, or `position: sticky` will not stick. If the site wraps sections in a container like that, fix the container.
- If the site has a fixed header, set `--ck-top` to its height.
- The graphic and band labels are `aria-hidden`. The stage list is the accessible content, and it stays in the DOM whatever the visual state.

## Checks

- Desktop (1280px): line and head marker stay together, stages light in order, labels centred under markers, scrolling up reverses it.
- Mobile (390px): the camera follows the head, stage names stay readable, the last 10% zooms out and fades the labels, and nothing overlaps.
- Reduced motion on: everything lit and static.
- Resize across 760px while scrolling: no broken state.
