# MEGA-PROMPT — Optimise nicecrate-experiment FOR ABDUL & CO (Antigravity build)

You are Antigravity editing ONE existing file: `index.html` in this project folder
(~/workspace/nicecrate-experiment/). It is a single-file site (~980KB, inline CSS/JS,
GSAP scroll story + rotating service dial + gravity "ABDUL & CO" mark + parallax
floating-card section). Live: https://ashfanansari.github.io/nicecrate-experiment/

## IDENTITY
Abdul & Co — Bengaluru. Public face: Abdul (@abdulelectrician83), electrician +
interior-decor creator. Locked subcopy: "We power homes, grow brands & build websites."
Hero (already live, keep): "Your one stop [solution] / for [wiring/marketing/websites/supplies]"
rotating shimmer word. Service dial (already live, keep exactly 4):
01 House wiring & interior decor · 02 Website development · 03 Marketing · 04 Store/supplies.

## HARD CONSTRAINTS
1. Edit ONLY index.html (+ add llms.txt). Never touch ../nicecrate-clone (preserved original).
2. Do NOT break existing animations: hero rotating word, 360vh scroll dial/story chapters,
   gravity ABDUL & CO mark, parallax floating cards, nav behaviour. Change content/structure
   inside them, keep their mechanics, classes and JS hooks working.
3. NO raw photos. Use ONLY these already-edited images (relative paths, they exist on disk):
   - assets-edited/abdul-portrait.webp  (Abdul portrait — profile cards)
   - assets-edited/abdul-wiring.webp    (installing LED profile light)
   - assets-edited/abdul-decor.webp     (finished living room, pendant light)
   - assets-edited/abdul-store.webp     (electrical supplies counter)
   Every <img> gets real alt text + loading="lazy" (except none above the fold needs eager).
4. NO invented facts: no prices, no reviews/ratings/testimonials, no years-of-experience,
   no Instagram follower count (sources conflict). Only the facts in CONTENT below.
5. Phone-first: perfect at 390px width, no horizontal overflow, tap targets ≥44px.
6. Keep code simple and readable; no new frameworks/CDNs beyond what is already loaded.

## THE KEY CHANGE — "Fresh drops / Join the drop list" section
That whole parallax floating-card section (heading "Fresh drops in your inbox", glass
"Join the drop list" email card, "Aa Geist Sans" type card, "No spam, only drops" card,
background template image) is REPLACED with Abdul's social profile cards, keeping the
same floating/parallax motion and glass-card material:
- Heading: "Follow the work" / accent word "as it happens" (same h2 style/position feel).
- Card 1 — INSTAGRAM profile card: abdul-portrait.webp photo, name "Abdul Electrician",
  handle "@abdulelectrician83", line "House wiring · interior decor · Bengaluru",
  stat "476+ posts", button "Follow on Instagram" →
  https://www.instagram.com/abdulelectrician83/ (target _blank, rel noopener).
  Instagram gradient ring around a circular crop of the portrait.
- Card 2 — FACEBOOK profile card: abdul-wiring.webp or portrait crop, name
  "Abdul Electrician", handle "facebook.com/Abdulelectrician83",
  stat "5.1 lakh+ followers", button "Follow on Facebook" →
  https://www.facebook.com/Abdulelectrician83 (target _blank, rel noopener).
  Facebook-blue accent.
- A third small floating chip/card is allowed: "DM for paid promotion" +
  abdulelectrician78@gmail.com (mailto link). No email signup form anywhere.
- Both cards must be fully readable/tappable at 390px (stack or scale — your call,
  but no clipped text, no overlap covering the buttons).

## WHOLE-SITE OPTIMISE (remove every leftover NiceCrate/template thing)
- <title>: "Abdul & Co — House Wiring, Websites & Marketing in Bengaluru"
  + meta description, OG/Twitter tags using assets-edited/abdul-portrait.webp,
  canonical https://ashfanansari.github.io/nicecrate-experiment/
  + JSON-LD LocalBusiness (name Abdul & Co, Bengaluru, phone +91 83181 59372,
  openingHours Mo-Su 09:00-21:00, sameAs Instagram + Facebook URLs above).
- Nav: brand "Abdul & Co"; links Services / Follow / FAQ; CTA "Book on WhatsApp" →
  https://wa.me/918318159372?text=Hi%20Abdul%2C%20I%20need%20help%20with%20wiring%20%2F%20a%20website
  Remove Templates / Creator Program / Wishlist / Orders / cart / sign-in / wishlist UI.
- Eyebrows/marquee text ("NEXT.JS · WEBFLOW", "NiceCrate · Website templates…"):
  replace with Abdul & Co lines, e.g. "WIRING · WEBSITES · MARKETING · SUPPLIES ·"
  and "Abdul & Co · Bengaluru".
- Story intro ("Every story starts somewhere. Find the template…"): rewrite for the
  4 services, e.g. heading "One name. Four crafts." + short paragraph naming wiring &
  decor, websites, marketing, supplies in Bengaluru. Keep the dial chapters as-is
  (their copy is already Abdul's) — you may add the edited images into chapter visuals
  if the structure allows without breaking the scroll mechanics:
  01 wiring → abdul-wiring.webp, 01/02 decor → abdul-decor.webp, 04 store → abdul-store.webp.
- FAQ: rewrite all Q&A for Abdul & Co (areas served = Bengaluru; how to book = WhatsApp
  083181 59372, 9 AM–9 PM all 7 days; services list; paid promotion/collabs via DM/email;
  supplies ordering via WhatsApp). Keep accordion mechanics.
- Closing CTA ("Got an idea? Give it a home."): rewrite, e.g. "Got a home to power?
  Or a brand to grow?" + buttons WhatsApp + Instagram. Use abdul-decor.webp or
  abdul-store.webp as its visual if a visual slot exists.
- Footer: Abdul & Co, Bengaluru; phone 083181 59372 (tel:+918318159372), email
  abdulelectrician78@gmail.com, Instagram + Facebook links, hours 9 AM–9 PM daily,
  "© 2026 Abdul & Co". Remove hello@nicecrate.com, Terms/Privacy/License/Refunds
  template links, LinkedIn/X template links.
- Cookie banner: remove it entirely (no cookies are set) or reduce to nothing.
  No cart drawer, no template gallery data (TEMPLATES array) left rendering.
- Add llms.txt summarising Abdul & Co, services, contacts, socials.
- Accessibility/perf: semantic headings order, aria-labels on icon buttons,
  focus-visible states kept, images sized with width/height or aspect-ratio.

## CONTENT (verbatim facts — use only these)
- Name: Abdul & Co · Face: Abdul, @abdulelectrician83 · Bengaluru
- Subcopy: We power homes, grow brands & build websites.
- Services: 01 House wiring & interior decor · 02 Website development ·
  03 Marketing · 04 Store/supplies
- Instagram: https://www.instagram.com/abdulelectrician83/ · 476+ posts
- Facebook: https://www.facebook.com/Abdulelectrician83 · 5.1 lakh+ followers
- WhatsApp/phone: 083181 59372 · Hours: 9 AM–9 PM, all 7 days
- Email: abdulelectrician78@gmail.com · "DM for paid promotion"

## ACCEPTANCE (verify yourself before finishing, report each)
1. grep -ci nicecrate index.html → 0. grep -ci "fresh drops" → 0. No "template" sales copy.
2. Both social URLs + wa.me/918318159372 present; all 4 assets-edited images referenced.
3. Page loads with no JS console errors; hero rotation + dial scroll + gravity mark +
   parallax cards still work.
4. 390px: no horizontal scroll, profile cards readable, buttons tappable.
5. Title/meta/JSON-LD present. llms.txt exists.
Report: what you changed section by section + the acceptance results. Do not deploy;
deployment is handled after review.
