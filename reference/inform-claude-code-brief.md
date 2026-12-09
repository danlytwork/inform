# Inform website updates: brief for Claude Code

Site: informapp.com.au (static HTML, Git-connected, deployed on Vercel, forms via Formspree).
Owner: Daniel (Lyt Work). Clinical co-founder: Teneka Araya. Spell her name Teneka Araya everywhere.

This brief combines Daniel's updates and Teneka's booking-section request. Where the two overlap, **this brief wins**. In particular, ignore any earlier instruction to "not change any other content": every change listed below is in scope. Anything not listed here stays untouched, including pricing, prices, plan details and existing links.

---

## 0. How to work

1. **Read the repo first.** Report how the site is built: file structure, how sections are marked up, where CSS tokens and fonts live, how the nav works (sticky or not), how the sign-up form and Formspree are wired, and any Vercel config (`vercel.json`, headers, CSP).
2. **Show a short plan and wait for my OK** before editing anything.
3. **Work on a new branch, not `main`.** Push the branch so Vercel creates a preview URL. **Do not merge to `main` or deploy to production** until Daniel and Teneka have previewed it and said yes.
4. **Use the fonts and tokens already on the site.** Do not add Geist, Doto or any new typeface, and do not follow the font stack in any design doc. If this brief says "heaviest weight", use the heaviest weight of the site's existing sans-serif.
5. **No new libraries or build steps.** Plain HTML, CSS and vanilla JavaScript.
6. **Brand rules (apply to everything you add):**
   - Dark surfaces, sharp corners (`border-radius: 0`), no gradients, no shadows beyond what the site already uses.
   - One accent colour at a time. Use the site's existing turquoise/green progress accent. Do not introduce new colours.
   - Sentence case for headings and body. Uppercase only where the site already uses it for button and label text.
   - Voice: direct, clinical but not cold. No exclamation marks, no emoji, no motivational language, no passive voice, no wellness language.
   - Respect `prefers-reduced-motion` on every animation.
7. **Healthcare advertising:** do not add outcome promises, guarantees, testimonials or comparative claims. If you are unsure whether a line is a claim, flag it.
8. **Open inputs.** Anything marked `[NEED: ...]` below has not been supplied yet. Do not invent it. Leave a visible `TODO` comment in the code and list it in your summary.

### Naming (one switch)
The booking offer is called a **free chat** (10 minutes with Teneka), matching Teneka's wording. Button label: **BOOK A FREE CHAT**. If Daniel changes this to "consult", change it in one place per instance and list every occurrence.

### Open inputs
| Input | Status |
|---|---|
| `[NEED: hero supporting statement, current text]` | Daniel to paste. If it is in the repo, read it there and show before/after in the plan. |
| `[NEED: replacement image for the progressive execution section]` | Daniel to supply. |
| `[NEED: the real five stage names, order, copy and KPIs]` | The repo's existing five boxes hold the live copy. Use that. The prototype's stage names are placeholders. |
| `[NEED: Teneka's FAQ answers]` | Drafts are below. Teneka's wording replaces mine where she supplies it. |
| `[NEED: injury list]` | For FAQ 4. |
| `[NEED: price and cancellation terms]` | For FAQ 5. Take them from the live pricing section. Do not add terms that are not already on the site. |

---

## 1. Changes, in page order

### 1.1 Hero

**Secondary button.** Add a second button next to "Sign up now": label **BOOK A FREE CHAT**, linking to `#free-chat`. Use the site's outlined secondary button style (transparent fill, 1px mid-grey border, same mono/uppercase label style as the primary). Keep one primary button only. "Sign up now" stays primary. "FREE" must read in capitals, which the uppercase label style already does.

**Supporting statement.** Keep the opening of the current supporting statement exactly as it is. Append this to it (adjust punctuation to flow):

> Every program is led by a sports physiotherapist. Technology handles the tracking, the progressions and the reminders, so Teneka's judgement reaches you every day, not just at appointments.

Show the full before/after in your plan.

### 1.2 "Progressive execution" section: replace the app mockup with an image

Find the section whose heading is along the lines of "Progressive execution, not a feeling, a threshold". Replace the current app mockup with the image Daniel supplies (`[NEED: image]`). Serve it as WebP with a 2x variant, explicit width and height (no layout shift), `loading="lazy"` unless it is above the fold, and meaningful alt text (ask Daniel if unclear). Do not change the text in that section.

**Check:** if this section and the "Progression isn't a calendar, it's a checkpoint" section (1.3) turn out to be the **same section**, stop and ask Daniel before editing either.

### 1.3 "Progression isn't a calendar. It's a checkpoint." section: scroll-driven graphic

Replace the five boxes with the packaged component, **`inform-checkpoint.html`**. It comes with `inform-checkpoint-README.md` (how to drop it in and what each setting does) and a working `demo.html`. It is self-contained: one `<style>`, one `<section>`, one `<script>`, no libraries. **Integrate it. Do not rewrite it.**
1. Paste it where the five boxes are.
2. Point its `--ck-*` CSS variables (top of the style block) at the site's own tokens and fonts. Do not add fonts.
3. Replace the placeholder stage copy in the `<ol class="ck-stages">` list with the live copy from the five existing boxes, in their current order.
4. Set `--ck-top` if the site has a fixed header, and check no ancestor has `overflow: hidden`, which would break the sticky behaviour.

Stage widths are deliberately **unequal**. Each stage has a `data-weight`. The prototype uses 14 / 18 / 30 / 22 / 16, with the longest stage third. Ask Daniel if the real proportions should differ.

The sections below describe what the component already does. Use them to check your result.

**Behaviour (desktop):**
- A tall scroll track (about 540vh) with one sticky viewport. Scroll position drives progress from 0 to 100%, with a small dead zone at each end.
- Everything starts dark and muted. As you scroll, a jagged progress line **draws across the band** (the line overlays the band, as in the prototype) and a square head marker leads it.
- Each stage segment lights up as the line reaches it: a one-accent fill grows across the segment, the top border goes to the accent, and the label goes bright. A passed stage stays lit.
- Five checkpoint markers sit on the line at the stage boundaries and fill with the accent when passed. Beneath the band, each checkpoint has a label ("Checkpoint 01" and so on) in the **heaviest weight of the site's sans-serif**, **centred directly under its marker**. Unreached labels are dim grey, reached ones use the accent.
- **Layout:** headline top left, with the stage and progress ticker directly under it. The active stage panel (number, title, one-line subhead, body, checkpoint KPI) sits top right and swaps as you scroll. The graphic runs full width below.
- Scrolling back up reverses everything.

**Behaviour (mobile, 760px and under):**
- The graphic is wider than the screen (about 1100px). A "camera" follows the head marker, so the graphic scrolls sideways as you scroll down and the stage names and numbers stay readable.
- Stage labels stay pinned to the left edge of their segment while that segment is on screen, so you can always read the name.
- The large stage number in the stage panel is hidden on mobile, because the stage and progress ticker above already shows it.
- At the end of the scroll (the last 10%), the graphic **zooms out** by shrinking its width to fit the screen, while the stage names and checkpoint labels fade out. The finished line is shown whole.

**Technical notes (already handled in the component; do not change without testing on mobile):**
- The line keeps its peaks and troughs, but each corner is **rounded** with a small radius (about 8 units in the 1000 x 300 coordinate space). The component builds the rounded path by sampling a small curve at each corner, and uses those same sampled points to place the head marker and the checkpoint markers. Do not switch to sharp miter joins.
- The line is an SVG path with `vector-effect: non-scaling-stroke` and `preserveAspectRatio="none"`. Dash lengths under non-scaling strokes are measured in **screen pixels**, so do not use `getPointAtLength` for the head position. The component computes the head position and dash length in screen space (see the `locate()` function). Keep that logic, or the line and marker drift apart on mobile.
- The line, markers and labels are positioned in percentages inside one wrapper element so the zoom-out is a single width change.
- Use `requestAnimationFrame` throttling on scroll, `passive` listeners, and no libraries.
- **Reduced motion:** no scroll track. Show all stages lit and static, stacked normally.
- **Accessibility:** the five stages and their KPIs must exist as real text in the DOM, readable by screen readers, whatever the visual state. Give the section an `aria-label`. Decorative layers (texture, line) are `aria-hidden`.
- The scanline and grid texture is switched on by the `data-texture` attribute on the `<section>`. Keep it only if the live site already uses that texture on dark sections. Otherwise remove the attribute.

### 1.4 "Human in the loop" section: rewrite the copy

Retitle and rewrite as below. Do **not** mention AI anywhere in this section. Keep the section's existing structure, layout and the number of cards (three). Replace the copy only.

**Eyebrow:** Human expertise
**Headline (bold line):** Clinical judgement. Scaled.
**Headline (ghost line):** One physio's standard, every day of your recovery.
**Lead:** Every phase, every KPI and every progression rule comes from a sports physiotherapist with professional football experience. Inform puts that judgement in your pocket, so the standard of care doesn't stop when the appointment does.

| Card | Title | Body |
|---|---|---|
| 01 | Written by a physio. | The phases and criteria come from Teneka Araya's clinical practice in professional sport. Not a content library. Not a template. |
| 02 | Applied to your injury. | Your program follows the logic a physio would use in the room: where you are, what you've hit, what comes next. |
| 03 | There between sessions. | Your physio sees you every couple of weeks. Inform covers the days in between. |

### 1.5 Pricing: no change, plus one link

Do not change pricing, plans, prices or copy. Add one small text link directly under the pricing cards:

> Not sure which plan? Book a free 10 min chat

Link target: `#free-chat`. Use the site's ghost/text-link style with the arrow treatment if it has one.

### 1.6 New section: free chat booking (`id="free-chat"`)

Place it **immediately after the Pricing section** (`#pricing`). The clinic website (inform-physio.com.au) links straight to `https://www.informapp.com.au/#free-chat`, so the section element must have `id="free-chat"`.

**Heading:** Not sure if Inform is right for you?
**Text:** Book a free 10 minute chat with Teneka and we'll work out together whether online rehab suits your injury and goals.

Below the text, add this Splose booking embed **exactly as given. Do not alter the iframe or the script.**

```html
<iframe id="splose-booking-2137ad34-3486-4ed5-9624-ab4302ccfc19" src='https://physio-teneka.splose.com/online-booking/2137ad34-3486-4ed5-9624-ab4302ccfc19?embedVersion=v2' title="Online booking" name="onlineBookingEmbeded" scrolling="auto" width="100%" height="700" loading="lazy" frameBorder="0" style="display:block;transition:height 0.3s ease;"></iframe>
<script>
window.addEventListener('message',function(e){if(e.origin!=='https://physio-teneka.splose.com')return;if(!e.data||!e.data.type)return;var f=document.getElementById('splose-booking-2137ad34-3486-4ed5-9624-ab4302ccfc19');if(!f||e.source!==f.contentWindow)return;if(e.data.type==='sploseIframeResize'){var h=e.data.height;if(typeof h==='number'&&isFinite(h)&&h>=0){f.style.height=h+'px';}}if(e.data.type==='sploseIframeScrollToTop'){f.scrollIntoView({behavior:'smooth',block:'start'});}if(e.data.type==='sploseBookingConfirmed'){var p=e.data.payload||{};window.dataLayer=window.dataLayer||[];window.dataLayer.push({event:'splose_booking_confirmed',booking_page_uuid:String(p.booking_page_uuid),booking_page_name:String(p.booking_page_name),service_name:String(p.service_name),location_name:String(p.location_name),service_price:Number(p.service_price)});}});
</script>
```

Requirements:
- The script must run **once**. Because the site is static HTML, an inline script is fine. If the setup does not allow inline scripts (for example a CSP in `vercel.json`), add it the setup's proper way and explain how.
- Check any CSP or headers in the repo allow framing `https://physio-teneka.splose.com` (`frame-src`). Report if not.
- Add `scroll-margin-top` to `#free-chat` equal to the sticky nav height (if the nav is sticky), so the heading is not hidden under it.
- The iframe is third-party and cannot be styled from outside. Frame it in a bordered panel that matches the site (sharp corners, dark surround). Report how it looks against the dark theme. Do not try to restyle inside it.
- The `dataLayer` push is harmless if no tag manager is installed. Leave it.
- **Deep link check:** arriving from another site at `/#free-chat` on a cold load must land on the section heading, even though the lazy-loaded iframe changes the page height afterwards. If layout shift moves the section after the browser has scrolled, correct it (for example, reserve the iframe's 700px height in CSS so the page height is stable before it loads).

### 1.7 Sign-up call-to-action section ("Stop guessing what comes next. Recover like professionals.")

Keep the heading. Add a short supporting line **below the heading and above the buttons**:

> Not ready to sign up? Book a free 10 minute chat with Teneka to talk through Inform and where it fits in your recovery.

Add the same secondary button next to "Sign up now": **BOOK A FREE CHAT**, linking to `#free-chat`. One primary button only.

### 1.8 FAQ: six questions below the sign-up form

Add an accordion directly below the form. Use the site's existing accordion if it has one. If not: a bordered list with sharp corners, question in medium weight, a plus icon that rotates 45° when open, a 300ms height transition, and a `prefers-reduced-motion` fallback. Use real `<button>` elements with `aria-expanded` and `aria-controls`, keyboard operable, visible focus state.

Teneka is supplying her own FAQ wording. **If her text is provided, use it instead of the drafts below.** Drafts:

1. **Does Inform replace my physio?**
   No. Inform covers the gap between sessions, so each appointment starts from real progress instead of a blank slate. It doesn't replace assessment or diagnosis. `[verify with Teneka]`
2. **Who's behind Inform, and where does technology fit?**
   Inform is led by Teneka Araya, a sports physiotherapist with professional football experience. Technology handles the tracking, adaptation and reminders so her judgement reaches more people across the whole recovery. The clinical thinking stays human. `[confirm with Teneka that clinical decisions are made by a physio]`
3. **How do I know when to move to the next phase?**
   You move on when you hit the criteria, not when enough time has passed. Each phase has objective KPIs, and you always see where you are and what's next.
4. **Which injuries does Inform cover?**
   `[NEED: injury list]`
5. **What does it cost, and can I cancel?**
   `[NEED: price and cancellation terms from the live pricing section]` Link to `#pricing`.
6. **What happens in the free chat?**
   A free 10 minute chat with Teneka. You talk through Inform and whether online rehab suits your injury and goals. It isn't a clinical assessment or a diagnosis. Book it [here](#free-chat).

---

## 2. Copy audit (do this before editing copy)

Search the whole site (HTML, any content files) for language that does not fit the new positioning, which is **human expertise, scaled by technology**. Look for: "AI", "A.I.", "artificial intelligence", "powered by", "algorithm", "automated", "automatic", "intelligent", "smart", "engine", "machine", "LLM", and phrasing that implies one physiotherapist works entirely alone or that software replaces her.

List every hit with its location, the current wording and a proposed rewrite. **Wait for Daniel's approval before changing any of it.** The new sections in this brief are already written to the new positioning.

---

## 3. When you are done

1. Check that `https://www.informapp.com.au/#free-chat` (use the Vercel preview URL on the branch) scrolls straight to the section, including on a cold load arriving from another site.
2. Check the booking form loads and resizes on desktop and mobile widths (for example 1280px and 390px).
3. Check the checkpoint graphic at desktop and 390px width: line and head marker stay together, labels centred under markers, mobile camera and zoom-out work, reduced motion shows everything lit.
4. Check the hero and sign-up secondary buttons both scroll to `#free-chat`.
5. Check the FAQ accordion by keyboard.
6. Summarise every file changed, anything marked `[NEED: ...]` that is still open, and anything you chose not to do.
7. **Do not merge or deploy.** Give me the preview URL.
