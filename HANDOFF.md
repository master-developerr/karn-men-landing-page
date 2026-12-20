# KARN Men ad landing page: handoff (19 Dec 2026)

Paste this whole file into a new chat to continue.

## 1. What this is
Front-end-only landing page for Meta ads to karnmen.com (men's skincare, India). It is a PROTOTYPE to show a developer, who will build the real backend later. Product: "The Routine", a 3-step set (Alpha Clear Facewash 100 ml, Derma Bright Serum 30 ml, SunDefy SPF 50 Sunscreen 50 ml), sold as an identity ("a man who has his life handled").

- Live page (public artifact): https://claude.ai/artifact/BCXt64yBwLizUynJPBXdb4
- Artifact slug: 5297995b-4fcf-4598-a1d7-cfe562a98497, title "KARN Men routine"
- Version at export: 1797677341-3f1c
- This folder is an exact copy of that version (index.html sha256 starts bb14492117ae8795). Unused customer videos were left out of the zip (the video section was removed from the page).
- Files: index.html (whole page: HTML, CSS, JS), tracker.html (free 42-day tracker), bigday.html (free 7-day plan), img/ (22 images).
- Do not use the older karn-landing-page.zip in Downloads: it is an earlier build (old amounts, no hero redesign).

## 2. Offer maths and owner rules
- MRP of the three: Rs 1,647. Routine bundle price Rs 1,299 (21% off). Final Rs 999 with every reward unlocked (39% off MRP).
- Savings stack, each as a share of MRP: bundle 21% (Rs 348), card game 5% (Rs 84), register 10% (Rs 167), pay online 3% (Rs 49 taken off at Razorpay).
- Shopify discount codes (fixed amounts, minimum order Rs 1,299): KARNXMAS5 = Rs 84, KARNXMAS10 = Rs 167, KARNXMAS15 = Rs 251. Razorpay prepaid discount Rs 49.
- Order bump: spare SunDefy for Rs 599. COD: pay Rs 99 online to confirm, rest at the door.
- Freebies must cost nothing (digital only): ebook "The Looksmaxxing Blueprint" (6 chapters, chapter 1 previewed), 42-day tracker, Big Day plan. No towel. Do not advertise a handwritten note.
- Prices never end in 3; prefer 7/9 or round numbers.
- Purchase happens from the landing page: the bag hands off to karnmen.com checkout with a cart link plus the discount code. Not via the product page.
- Countdown is to a real deadline: 5 Jan 2027 23:59 IST (constant END in the script settings).
- The original owner rule "no fake timers or fake purchase alerts" was relaxed by the owner for this prototype only (see section 4).

## 3. Page structure now (top to bottom)
1. Top bar: offer + countdown. Sticky header (See the offer / logo / bag).
2. HERO (redesigned today): rating chip (4.92 from 26 reviews on karnmen.com), H1 "Look sharper in six weeks. Pay 39% less today.", subline about the free playbook, hero photo with a gold "39% OFF MRP" badge, New Year offer card (Rs 1,647 struck, big Rs 999, live countdown, "See how to unlock it" -> #offer), one main button "Claim my New Year price" -> #buy, trust ticks (free shipping, cash on delivery, dermatologist-tested). Two columns on desktop (>= 960px), stacked on mobile. The ad-angle paragraph (#sub) is hidden but kept because ?angle= URLs write into it.
3. #deal: "Three free extras come with your New Year offer" (see section 18),  ebook block with chapter-1 preview and register button.
4. #how: the three products as cards (one short line each), morning/night split.
5. Mirror test (4 one-line problems) + mid-page button.
6. Who you become (today vs six weeks table + quote).
7. What to expect timeline + mid-page button.
8. Proof: founders' before/after sliders (Surjith, Navdeep), buyer quotes, lab table with report links and citation line.
9. #offer: "Your price" ledger with a progress bar ("1 of 3 savings unlocked, plus 3% more when you pay online"). Locked rows are highlighted.
10. "In your order" list.
11. #buy: product trio, UNLOCK PANEL (glowing gold, one button per locked reward: card game +5%, register +10%), order summary, price, demo stock line, rebuilt reviews block (4.92 big, initials avatars), GUARANTEE box (damaged in transit: free replacement, email photo within 2 days of delivery, ships in 2 business days), add-to-bag button, singles in a details toggle.
12. "Cost of leaving" (3 lines), FAQ (accordion), final countdown + button, footer.
13. Sticky bottom bar "Claim it", bag drawer, two modals (card game, register).

## 4. Prototype-only items (must be replaced by the developer)
- DEMO_MODE constant (top of the first script, in the SETTINGS block, default ON; add ?demo=0 to the URL to turn it off). With it ON the page shows:
  - a stock line ("Only 23 Routines left" with a bar), and
  - bottom-left "Rahul from Pune ordered The Routine, 20 minutes ago" toasts (three sample orders).
  Both carry a small "demo data" tag. They are sample data, not real. Developer: feed STOCK_LEFT/STOCK_TOTAL from live Shopify inventory and RECENT_ORDERS from the Shopify orders API ({n: first name, c: city, at: ISO time}); only orders from the last 72 hours show. Then set DEMO_MODE=false.
- DO NOT run paid ad traffic to this version while DEMO_MODE is on (made-up stock/orders shown to real customers; India's 2023 dark-pattern guidelines treat false urgency and fake scarcity as prohibited). The countdown is to a real deadline and is fine.
- LEAD_ENDPOINT is an empty string. Registrations are only saved in the visitor's own browser (localStorage "karn_leads") and are not sent anywhere. Developer: point LEAD_ENDPOINT at a webhook (Klaviyo / Zapier / Sheets). sendLead() already POSTs JSON {source, name, email, won_game, utm, page, at}.
- Meta Pixel and GA4: the page pushes events through track() (ViewContent, AddToCart, InitiateCheckout, Lead, CTAClick, PopupShown, GameShown, GameWon, RegisterDone). The Pixel/GA4 base code is NOT installed on this artifact; add it on the real domain.

## 5. Popups and behaviour
- Card game pop-up: opens 30 s after load (GAME_DELAY), once per session unless won/closed; win = +5% and code KARNXMAS5.
- Register pop-up (name + email, ticked consent, 10% + ebook + tracker + Big Day plan, code KARNXMAS10, both = KARNXMAS15): 20 s after the game closes, then every 3 minutes, max 3 timed shows, plus one last offer on desktop exit intent or at 60% scroll (once per session).
- Hash links, sticky bar and the unlock panel buttons open the same modals.
- Ad angles: ?angle=shine | discipline | gift | sunscreen | value rewrites the H1 (and the hidden sub). utm_* params are forwarded to checkout.
- Reset test state: add ?reset=1.

## 6. Decisions made in the conversation
- Start from the live artifact, not the zip or the brief (the brief describes a quiz, a snowflake game and a 60% pop-up that are NOT in this build).
- Reduce text everywhere: about 20 paragraphs removed or cut to one line; the closing P.S. removed. Legal lines kept (lab citation, results-vary).
- Hero: no paragraph under the headline; the price card and its "See how to unlock it" button stay. The label and four pills under the price were removed at the owner's request.
- Guarantee: only the replacement-for-damage promise (2 days). A money-back guarantee was offered but needs the owner's decision (window, conditions, return shipping) and would contradict the FAQ line "launch-batch sales are otherwise final".
- Skills applied: copywriting, offers, popups, marketing psychology principles. Onboarding and co-marketing were not applicable.

## 7. Open items / next steps
1. Look at the new hero on a real phone and on desktop. I verified the old hero and the new hero card pieces on screen earlier, but the final hero redesign (this export) was NOT yet viewed after publishing, and the buy box (unlock panel, reviews, guarantee, demo toasts) has not been seen on screen either. Scrolling in the preview pane was unreliable.
2. Decide on a money-back guarantee (optional).
3. Consider moving the routine section (#how) above #deal so products come before the offer explainer.
4. Lead webhook, UPI first in Razorpay settings, hosting on karnmen.com's own domain (needed for Pixel) are developer/owner tasks.
5. Confirm the claims shown (4.92 from 26 reviews, "dermatologist-tested", before/afters) match karnmen.com, and that "first batch, limited stock" is true.

## 8. Technical notes for editing
- Single index.html, no build step. Settings block near the top of the first <script>: SHOP, LEAD_ENDPOINT, END, FULL/ROUTINE, OFF, CODES, GIFTS, DEMO_MODE, STOCK_*, RECENT_ORDERS, GAME_DELAY, REG_FIRST/REG_REPEAT, products P (Shopify variant ids), ANGLES.
- The CSS added in this session sits at the end of the <style> block under comments ("design pass", "locked rewards", "buyer reviews", "New Year offer card", "hero redesign").
- Editing the live artifact: tool edit_version with base_version = current version, shared_live "public", artifact_title "KARN Men routine". The artifact is public, so every edit is immediately live.
- Hero JS caveat: splitH1() splits the H1 text into animated word spans, so keep the H1 plain text (no inner tags).

## 9. Local edits after export (20 Dec 2026)
These two changes are in this folder only. They are NOT in the live artifact, which could not be edited from the session that made them.
* Register popup: the marketing-consent checkbox (`#rc`) is no longer pre-ticked. The existing "Tick the box" error still blocks submit.
* Sticky bottom bar: now hidden while the buy box (`#buy`) is on screen, so it no longer covers the real add-to-bag button. Text shortened to "Free ebook. Ends in ..." so the countdown stays on one line on a phone. The observer reads the latest entry, not the first.
Still open: hero button sits just below the fold at 1280x800 (optional spacing tweak); confirm the guarantee contact email on the page.

## 10. Premium pass (local only, 20 Dec 2026)
Refinement, not a redesign. Fonts (Libre Baskerville and Outfit), the near-black, ivory, wine and gold palette, the layout, all copy, prices and claims are unchanged. Everything is in one CSS block at the end of the first `<style>`, headed "premium pass".
* Depth: zero-offset gold halos replaced with offset, soft shadows; hairline highlights on cards and product images; blurred translucent header and sticky bar.
* Motion: one easing curve (`--ease`), press feedback on buttons, modals and drawer ease in, hover effects off on touch devices. Scroll reveals now rise and sharpen, then hand the element back to its own hover states.
* New statement section: the existing "Discipline is what you do when nobody is watching..." line moved out of the "Who you become" section into its own full-width moment. Words light up one at a time as they cross a trigger line (IntersectionObserver, no scroll listener). Reduced motion shows it fully lit.
* Hero on desktop: price and countdown sit side by side so the main button is in the first screen at 1280x800.
* Details: themed text selection, caret, scrollbar, input focus ring; wine focus ring on ivory surfaces.

## 11. Persona sections, blended order section, GSAP, rotating bar (local copy)

- **Removed:** the "mirror test" section, the buyer-review block inside the buy box, the separate "In your order" section and the separate "Your price" section.
- **Added after the offer and product sections, before "Who you become":** three persona sections ("The man in the room", "What he carries", and three scroll-lit lines with a CTA, `data-ev="mid1"`). The copy is attitude copy only and makes no outcome claims. It does not name any actor or film. **Owner must approve this copy.**
- **Blended section `#buy`:** one section with the savings progress bar (3 segments, fills in sequence, re-animates on each unlock, `window.karnProg`) and one ivory card holding products, "In your order", "How your price builds" (the JS ledger), total, add-to-bag button, guarantee and single-product list. `#offer` is now an anchor on the left column of this section. The old `.osum` order summary and `.unlock` gold panel were dropped because the ledger rows already carry the same buttons and numbers.
- **GSAP 3.12.5 + ScrollTrigger** load from jsDelivr just before the main script. If they fail to load, or the visitor prefers reduced motion, the old CSS/IntersectionObserver reveals run instead and nothing stays hidden (tested with the files blocked). Developer: self-host the two files if you want no third-party request.
- **Top bar:** now rotates 7 short messages every 3.8 s (39% off MRP, countdown, free ebook, free shipping, cash on delivery, free tracker and Big Day plan, free replacement), with arrows at both corners. Pauses on hover/focus and when the tab is hidden. With reduced motion it stays on the first message and the arrows still work. Edit the messages in the `#bar` markup.
- Not tested: reduced-motion emulation, real phone, the 3-minute register-popup repeat, game win animation end to end.

## 12. Slimmer order card and mobile trims

- "Your order" card now shows: the three products with their prices (₹499, ₹549, ₹599), the bundle price ₹1,299 (21% off MRP ₹1,647), a large "Free shipping across India" banner, three large free-gift tiles (ebook, 42-day tracker, Big Day plan), then "Unlock more savings" (card game, register, pay online, your price), the add-to-bag button, and cash on delivery and free replacement at the bottom.
- Card game and register rows lost their dashed outline; they are soft tinted rows with a small button.
- On screens up to 600 px wide: smaller section padding, the ebook chapter preview and the small captions under the four free items are hidden, only two buyer quotes show, and the portrait is square.

## 13. Popup order, persona photos, looksmaxxing (19 Dec 2026)

- **Pop-up order.** Card game opens 5 s after load (`GAME_DELAY`). The register pop-up (10% off + free ebook, name and email) opens at 30 s after load (`REG_AT`), or 3 s after the game closes if that is later. It then repeats every 3 min, three times at most. Verified in the browser: game at 5.4 s, register at 30.0 s.
- **Photos (need owner sign-off).** Four free-to-use Pexels stock portraits (Pexels licence, no attribution required): `img/the-man.jpg` (Pexels 12585396, replaced presence-jacket.jpg in section 14), `img/shadow-profile.jpg` (5335129), `img/half-light.jpg` (7587142), `img/low-key-face.jpg` (7189839). They are stock photos of models, not KARN customers, so do not caption them as customers. Swap for a KARN shoot when one exists.
- **Persona block is shorter.** Two sections now: "The man in the room" (one photo plus two lines) and "What he carries" (three photo cards: Unbothered, An edge, Magnetic), one bridge line, one CTA. The old five traits and three big beats are gone.
- **Who you become** gained a "How KARN builds him: looksmaxxing" row (Skin, Habits, Proof).
- **Ebook is now a looksmaxxing playbook**: 7 chapters (new chapter 6, "Beyond skin: habits and presence"). The sleep, hydration, training, grooming and posture advice in it is general lifestyle guidance. Have the owner approve it, and add a "not medical advice" line if they want one.

## 14. Story-flow pass (19 Dec 2026)

Scroll story: hero (become the man she notices first, 39% off, six weeks) -> offer and free looksmaxxing ebook -> the man in the room and what he carries -> "This is how the change happens" (the three products) -> who you become -> proof -> claim.

- **Hero:** H1 is now "Become the man she notices first. Pay 39% less today." The old claim "Look sharper in six weeks" moved to the sub line. The three product photos from karnmen.com (`img/b-fw.webp`, `b-se.webp`, `b-ss.webp`, 520 px copies of the product images on https://karnmen.com/pages/the-routine) sit as a bundle over the lower part of the hero photo.
- **Products block** moved after the persona sections. It stays three across on phones (descriptions hidden below 600 px).
- **Man in the room:** now a black and white portrait (`img/the-man.jpg`, Pexels stock) with a wine duotone overlay. The three "What he carries" cards get the same overlay so all four photos match the palette.
- **Ebook cover** redesigned (portrait, gold "Looksmaxxing guide" tag, title, tagline). Chapter 6 is now "How to be noticed" and is also the free preview. Check the wording with the owner before launch: it covers grooming, posture, eye contact and starting a conversation.
- **Claim section:** headline "Start becoming him." plus a value stack (MRP 1,647, you pay 999, you save 648, what is included).
- **Images:** removed `loading="lazy"` everywhere (it left the order-card thumbnails blank in some browsers when GSAP hid the card). Replaced with `decoding="async"`.

## 15. Centred layout pass
- The three-tile product bundle on the hero is back (the single combined image was dropped at the owner's request).
- Text is centred in the hero, ebook, "man in the room", routine, build row and claim sections. "Man in the room" is now a single centred column with the portrait below the copy. The rules live in one block at the end of the stylesheet, commented "centred layout pass".
- Left on purpose: the savings bar row, FAQ answers, the ebook sample preview, the wins checklist and the Today / Six weeks table, because they read as lists or UI.

## 16. New Year redesign (19 Dec 2026)
- **Theme:** the offer is a New Year offer, not Christmas. It ends 5 Jan 2027, 11:59 pm IST (constant `END`; the FAQ and copy say "5 January 2027"). All "Christmas" wording is gone from the page. Ornaments changed to match: gold string lights with stars, sparkle dividers, a gold "2027 / New Year" seal on the order card, a gold star on the game card backs, fireworks only (no snow).
- **Offer strip (#deal):** no repeated 39%. Heading is "Four free extras come with your New Year offer." with four cards, each tagged "Free": ebook (highlighted), shipping across India, 42-day tracker, Big Day plan. The ebook block keeps the contents list and the register button; the sample preview was removed.
- **Merged section (#man):** "man in the room" and "what he carries" are now one section (copy, three cards, bridge line). The large portrait is no longer shown there; `img/the-man.jpg` is still used by the ebook cover, so keep it.
- **Kept as before:** "Who you become" and "What to expect".
- **Proof:** keeps the founders' before/after and "Clinically tested and lab-checked". The "What buyers say" quotes moved out.
- **Reviews:** new section after the claim ("Start becoming him.") and before the regret section, same four quotes and the 4.92 from 26 reviews line.
- **Regret section ("Before you close this page"):** rewritten around the resolution that gets dropped by 10 January. Three cost rows: Rs 648 saving lost at 11:59 pm on 5 January, six weeks (date filled by `[data-six]`), the same year with one more dropped resolution.
- **Tracking tags renamed:** `newyear_lp`, `newyear_register`. JS state key `karn_xmas2` and CSS class `.xmas` keep their old names on purpose (internal only).
- **Owner to-do:** the Shopify discount codes `KARNXMAS5`, `KARNXMAS10`, `KARNXMAS15` still carry the Christmas name. The page sends those exact codes, so either create them as they are or rename them in Shopify and in the `CODES` constant together. Confirm the 5 January end date. The regret copy is new and needs owner approval.

## 17. Celebration pass (19 Dec 2026)
- **Hero:** the portrait is now the full-bleed hero background (`.hbg`), with a dark scrim on the text side. The three product images stay as their own tiles on top. A giant outlined "2027" sits behind the headline and drifts on scroll.
- **Fireworks and glitter:** rockets launch and burst in the hero and the final section; gold glitter drifts in the hero, the quote and the final section. Canvases only run while visible.
- **Confetti:** `karnConfetti()` fires two party poppers (once per visit shortly after load, again when the 2027 finale rolls in, and on game win and register). A single burst comes from the pointer on the hero and regret buttons. All of it is off with reduced motion.
- **Gold ticker band** under the hero, a **2027 odometer** that rolls up in the final section, double-bezel cards with a pointer spotlight, arrow-island buttons with a slight magnetic pull.
- **Portraits ("What he carries"):** `img/tc-unbothered.jpg`, `tc-edge.jpg` and `tc-magnetic.jpg` are tone-matched copies (lifted grey backdrop) of the three originals so Magnetic no longer looks darker. The originals stay in `img/`.
- **Phone only (max-width 760px):** hidden are the big quote section, the ebook chapter list, the AM/PM split, the "How KARN builds him" steps, the divider ornaments, reviews 3 and 4, the third regret row, FAQ items 6 and up, and the free-extras subline. The three portraits become a swipe row. Page height at 390 px went from about 17,200 to about 14,000.
- **Where to look:** all new CSS is in the last blocks of the stylesheet ("Celebration layer", "Hero: the portrait is the full background", "Phone only"); behaviour is in the script block commented "celebration layer: behaviour".

## 18. Refinement pass (19 Dec 2026)
- **Stars and sparkles are gone everywhere** (owner: they read as AI slop). Removed: hero and review star ratings (the text "4.92 from 26 reviews on karnmen.com" stays), hanging stars on the string lights (bulbs and swag line stay), the sparkle section dividers, the Big Day star icon (now a clock). Do not add star glyphs back.
- **2027 watermark and the "39% OFF MRP" hero badge removed.** The "2027 / New Year" seal on the order card stays.
- **First screen fits without scrolling:** hero plus the gold ticker are visible at 1440x900, 1366x768 and 1366x650, and on a 390x844 phone (phone browser toolbars can still push the ticker just below the fold). Sizes use vh-aware clamps; on laptops under 760 px tall the small "See how to unlock it" link is hidden.
- **Hero product row:** the three product images are an even, non-overlapping row on every size.
- **Free extras (#deal) redesigned as THREE extras** (ebook, 42-day tracker, Big Day plan). Shipping is no longer listed there (it is still stated in the trust row, claim card and mid CTA). Layout: heading on the left, hairline rows on the right, each with a small drawn miniature (book cover, 42-cell grid, seven-day bars), no icons, pills or glows. Markup `.free3`, CSS "free extras: three typographic rows".
- **Savings tape section was built and then removed** at the owner's request. Nothing of it remains.
- **Claim section (#buy):** the price block and dotted wins list are gone. It now reads: kicker, "Start becoming him.", "Up to 39% off MRP. Ends in ...", the "1 of 3 savings unlocked" progress, then the order card below, in one centered column.
- **Portraits:** `img/tc-magnetic.jpg` re-rendered from `low-key-face.jpg` with heavy denoise, softening and film grain in the same warm mono as the other two (the source photo is low resolution, so do not enlarge it).
- **Form hardening:** register name and email have length limits, mobile keyboard hints, inline errors with `aria-invalid` and focus on the first bad field; email is lower-cased before it is sent.
- **Ebook unlock moment:** after registering, the ebook cover shows UNLOCKED with a small burst (also shown on later visits without the burst).
- **Left on purpose:** section kickers above headings (owner asked to keep them), so the design hook still reports "kicker-above-heading".

## 19. First-screen fit and free-extras cards (19 Dec 2026, later)
- **Ebook renamed** from "The 60-Second Routine Playbook" to **"The Looksmaxxing Blueprint"** everywhere (cover, popups, order card, consent line, playbook reader). The skin chapter line "The 60-second routine, morning and night" describes the routine itself and was left. Owner to confirm the new title.
- **Arrival screen:** headline, offer card, button, the three trust ticks and the gold ticker band show without scrolling. Phones scale by screen height (`svh`): under 780 px tall the sub line is dropped, under 620 px the product row is dropped. Desktop under 690 px tall drops the sub line; under 570 px also the rating chip. Checked at 390x700, 390x660, 360x600, 430x932, 1280x560, 1366x600, 1440x900.
- **Free extras (#deal)** is now three centred square cards (type only: Ebook, 42 days, 7 days), no pictures or miniatures. The ebook block below keeps its cover.

## 20. Card photos and one colour grade (19 Dec 2026, later)
- **Free extras cards now have photo backgrounds** under a dark gradient: `img/ex-ebook.jpg` (the ebook cover photo, from `the-man.jpg`), `img/ex-mirror.jpg` (man shaving at a mirror, Pexels 19535224, Markofit Production) and `img/ex-bigday.jpg` (groom fixing his cuffs, Pexels 11213033). Pexels licence: free to use, no attribution required. They are stock models, not KARN customers, so do not caption them as customers. Owner to sign off.
- **One grade for every photo:** all six images (the three "What he carries" portraits and the three card photos) were rebuilt from their originals with the same chain: grayscale, brightness matched to a common target, same black lift, vignette, film grain, warm sepia tone. The portraits now share one look; before, Magnetic was graded differently.
- **Known limit:** the Magnetic source photo (`low-key-face.jpg`) is low resolution and blocky, so jagged hair edges remain at card size. A better source photo is the only real fix.

## 21. Card and portrait photo swap (19 Dec 2026, latest)
- **Magnetic portrait replaced** with a sharper free photo (Pexels 17043220, Ben Khatry), graded with the same chain and brightness as Unbothered and An edge. `low-key-face.jpg` is no longer used by the page (kept in `img/`).
- **Free extras cards:** the ebook card shows a small 3D mockup of the ebook itself (same `.cover` markup as the ebook section, on a wine-tinted dark background; no photo file); the tracker card is now **"Daily routine checklist"** with a checklist photo (Pexels 33266833, `img/ex-checklist.jpg`); the Big Day plan card uses a man adjusting his tie at a mirror (Pexels 9210390, `img/ex-tie.jpg`). Text sits at the bottom of each card on a dark fade so the photo shows. The earlier mirror and cufflink photos were removed.
- Pexels licence: free to use, no attribution needed. Stock models, not customers; owner to sign off.

## 22. Sample data wording, phone chapters, Magnetic, ebook book
- The "demo data" tags are gone from the stock line and the order toast. The sample data itself stays on (DEMO_MODE, `?demo=0` still turns it off): stock is a constant "Only 27 Routines left." (no "in the first batch" in that line) and the toast shows Rahul from Pune 10 minutes ago, Arjun from Bengaluru 15 and Imran from Hyderabad 40 (fixed ages, never over an hour). Developer: feed real stock and orders before paid traffic; the dark-pattern warning in section 8 still applies. Two other lines still say "First batch, limited stock" (order card note and the small line under the price); not changed.
- The ebook chapters list now shows on phones too (the phone rule that hid it was removed).
- Magnetic photo replaced again with a soft dark portrait (Pexels 18535939) that matches Unbothered and An edge: same lifted dark-brown background, no hard black.
- The ebook card in the free extras uses a rendered 3D book mockup as its full background image (`img/ex-ebook.jpg`, the real cover design with spine and shadow), with the "Ebook" text on top, like the other two cards.


## 23. Calmer first screen, black-and-white ebook card, big type band

- **Ebook card** (`img/ex-ebook.jpg`): the 3D book is re-rendered on a neutral dark background and graded with the same chain as `ex-checklist.jpg` and `ex-tie.jpg` (warm black-and-white, grain, vignette, mean luma 58). No wine or pink is left in it. The `#ebook` section cover is neutral too.
- **Removed**: the hero string lights (`.garland` markup, JS and CSS), hero glitter dots, the load-time confetti, the "See how to unlock it" button inside the hero offer card, the gold ticker band, and the 2027 seal on the order card. Confetti still fires on game win and register success.
- **Added**: a big type band (`.bigband`: Unbothered, An edge, Magnetic) that slides sideways with scroll (static and wrapped under reduced motion); a soft light that follows the pointer on the hero portrait (fine pointers only); a thin gold reading-progress line at the top; on desktop, hovering one portrait card dims the other two.
- No factual claims, prices, codes or the H1 were changed.

## 24. First screen rebuilt, flat navigation, 4.90 rating

- **Type band removed** (`.bigband` markup, CSS and script).
- **Hero rebuilt** as `<section class="hx">` (old `.hero` markup replaced; the old `.hero`, `.hb`, `.xmas` CSS is now unused and can be deleted). One path: rating pill, H1 (plain text, unchanged), italic sub, then one offer panel (price, countdown, button, trust ticks). On laptop the product trio sits under the portrait; on phones it sits under the face.
- **Fit rule**: on laptops (1280x600 and up) and phones (360x640 and up) everything down to "Free shipping / Cash on delivery / Dermatologist-tested" is visible without scrolling. The italic sub line hides on phones shorter than 760px and on laptops shorter than 640px; the rating pill and product thumbs also hide on phones shorter than 700px.
- **Rating** now reads "4.90 from 26 reviews" (site name dropped) in the hero and in the reviews block. The pill uses a plain translucent dark fill with a light blur, no glass highlights.
- **Navigation**: solid ink header (no blur), logo left, "See the offer" outline pill and bag right (`#saved` text still changes as rewards unlock). The offer bar is 36px, text centred; the prev/next arrows are hidden on phones (it still rotates by itself).
- **Fonts**: only two families are used and loaded: Libre Baskerville (headings, prices) and Outfit (everything else). Checked on the rendered page. No other font is loaded.
- **Owner check**: 4.90 replaces 4.92 on the owner's say-so; confirm it matches karnmen.com.

## 25. Worth of each free extra, and the value section

- Each free-extra card now shows a struck-through worth and a gold ₹0: ebook ₹499, 42-day tracker ₹299, Big Day plan ₹399.
- New section `#worth` ("What you get") right after the extras: a ledger of The Routine (worth ₹1,647, pay ₹999) and the three extras (worth above, pay ₹0), total worth ₹2,844 against ₹999, "You keep ₹1,845", plus a claim button (`data-ev="worth"`).
- The ₹999 is the price with all three rewards; the footnote says so and gives ₹1,299 without them.
- **Owner must confirm the three worth amounts.** They are the owner's call, not measured prices; change them in the three `.fw` blocks and the `.wrow` rows, and recompute the headline total (₹1,647 + the three) and the "You keep" line. Values are static text, not tied to the `CODES`/price constants.

## 26. Recent-order note moved bottom right

- The "Rahul from Pune ordered The Routine, 10 minutes ago" note (`.toast`) now sits bottom right, smaller (max 300px, 250px on phones), sliding in from the right.
- It only appears once the sticky bottom bar is showing (the first screen stays clear), and it sits 12px above that bar (height read into `--sbh`). It still pauses behind pop-ups and the cart drawer, has a close button, and shows six times at most.
- Still sample data while `DEMO_MODE` is on; same developer note as section 23 applies.
