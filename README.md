# KARN Men landing page

Single-file static landing page for the KARN Men New Year offer (ends 5 Jan 2027) ("The Routine"). No build step.

- `index.html`: the page (HTML, CSS and JS in one file). GSAP and ScrollTrigger load from the jsDelivr CDN and the page works without them.
- `tracker.html`, `bigday.html`: the free 42-day tracker and Big Day plan.
- `img/`: images.
- `HANDOFF.md`: offer rules, open items and change notes. Read this first.

Preview locally: `python -m http.server 8000`, then open http://localhost:8000/index.html

Demo data (stock count, sample orders) is on by default. Add `?demo=0` to turn it off. Do not send paid traffic to the demo-mode version.
