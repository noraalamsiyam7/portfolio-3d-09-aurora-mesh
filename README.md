# Portfolio Demo 09 — Imran Studio (Luxury Fashion E-Commerce Redesign)

Serial **09**. This is a complete redesign that **replaces the previous same-template version** of this serial.

## NEW concept
Digital marketer **Imran Hossain, Dhaka**, reframed as a luxury fashion e-commerce shop: **"Imran Studio"**. Campaign packages are sold like couture pieces — you filter the collection, add pieces to a bag, and check out over WhatsApp. All names, packages, prices (demo ৳), results and testimonials are fictional and labelled **DEMO**.

## Platform / vibe
Single self-contained `index.html`. Ivory / black / gold, elegant serif display (system Georgia — no external fonts), top announcement bar, editorial spacing, hairline gold rules. No external assets, fonts or images: CSS + inline SVG-free swatches + canvas only.

## 3D scene
Genuine animated 3D hero, custom canvas 3D projection (no library needed, so nothing to fail loading): a **faceted, lit gold gem** (table / crown / pavilion faces, painter-sorted, per-face lighting from a fixed light source) rotating and bobbing on a **product pedestal**, with a caustic glow, specular glint, twinkling sparkles, soft shadow, a reflective floor ellipse and a mirrored gem reflection. Pointer move adds parallax tilt. The hero visual fills its panel on desktop and phone (clamp height, no clipping/gap).

- **DPR capped at 2** for crisp high-resolution rendering without GPU/battery waste.
- Fewer sparkle particles on small screens (<600px).
- `prefers-reduced-motion`: one static lit frame, no animation.
- Pauses when off-screen (IntersectionObserver); resizes via ResizeObserver.
- Graceful fallback: if canvas is unavailable the caption and layout still read cleanly.

## Modules
- Announcement bar + sticky header with live bag count
- 3D gem hero + demo stat strip
- **Collection shop**: filter buttons (All / Ads / Funnel / Content) filter 6 package cards in JS; each card has category, features, demo ৳ price + struck-through price
- **Cart**: Add button → count updates → cart drawer/summary panel lists items, remove per item, demo total, WhatsApp checkout link pre-filled with the bag summary
- Editorial lookbook horizontal scroll-snap strip (4 campaign "looks")
- Atelier process (Fitting / Tailoring / Finishing), demo testimonials, studio notes
- Newsletter form (validated, demo — nothing sent/stored) + WhatsApp CTA
- Footer with DEMO labelling; sticky mobile CTA bar (View bag + WhatsApp)

## Interaction
Filter, add/remove cart items, drawer open/close (scrim, ✕, Escape), live total, newsletter validation, lookbook swipe, 3D pointer parallax.

## Phone rules
Viewport meta; no horizontal overflow/clipping at 360–390px (`overflow-x:hidden`, fluid wrap, 1-column grid → 2 → 3); 16px+ body; 48px+ tap targets (filters, Add, close, sticky CTA 56px); sticky mobile CTA; `prefers-reduced-motion` respected; canvas DPR capped at 2 with fewer particles on small screens.

## Signature wow moment (masterpiece pass)
**Drag the gem, fly to the bag.** The hero gem can be grabbed and spun (mouse/touch, horizontal drag so page scroll still works) with flick inertia, vertical tilt and a fading **sparkle trail** under the finger. Tapping *Add to bag* launches a gold ◆ in an arc from the card's swatch into the visible bag button (sticky bar on phone, header on desktop), shedding sparkle crumbs; the bag pops on landing and only then the drawer opens. Reduced-motion: no spin/trail/flight, drawer opens instantly as before; canvas pauses off-screen/tab-hidden.

## Replace-demo checklist
- [ ] Real name, photo/branding and studio details
- [ ] Real packages, features and prices (remove DEMO price labels)
- [ ] Real results/testimonials (remove demo stats)
- [ ] WhatsApp placeholder `8801000000000` → real number (all links + checkout)
- [ ] Newsletter form → real provider endpoint
- [ ] Remove DEMO badges/copy; add real checkout/payment if selling for real
- [ ] Meta title/description + social preview image
