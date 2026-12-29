# OrderChat PK — WhatsApp Order Book for Small Sellers

**Paste the customer's WhatsApp message. Get a clean order.**

▶ **Try it live:** https://khan11803.github.io/whatsapp-order-book-pk/

Small sellers in Pakistan take orders inside WhatsApp chats — then orders get
lost in threads, customers never confirm, and cash-on-delivery parcels come
back. Existing tools are heavy e-commerce suites priced in dollars.
OrderChat PK is the opposite: one simple page, in PKR, made for home-based
sellers, boutiques and food sellers.

## What it does

- **Paste-to-order** — paste a WhatsApp order message; name, phone, address,
  items and amount are picked out automatically (Roman-Urdu friendly:
  "mujhe 2 black shirts chahiye", "Total: Rs 2,500 COD")
- **One-tap confirmation** — generates a ready confirmation message and opens
  it in the customer's WhatsApp chat (`wa.me` link). Customer replies YES,
  you mark Confirmed. Fewer returned parcels.
- **COD tracking** — see how much cash-on-delivery money is "on the road"
- **Return-rate stat** — know your real return percentage
- **Order book** — search, filter by status
  (New → Confirmed → Shipped → Delivered / Returned), export CSV
- **Private by design** — orders live in your own browser (`localStorage`).
  Nothing is uploaded, no sign-up, works offline after first load.

## Run it

Open `index.html` in any browser. That's it — no install, no server.

Or host it free on GitHub Pages / Netlify / Vercel as a static site.

## Why this exists

Research (Perplexity, Dec 2026) found this gap: WhatsApp Business removed
its built-in order tools in Nov 2026, most small Pakistani shops still take
orders in chat, and the replacement tools target larger COD e-commerce
operations at USD prices. A paste-a-message, PKR-priced, Urdu-friendly order
book for tiny sellers was missing.

## Roadmap

- Urdu interface toggle
- Daily dispatch list (printable)
- Repeat-customer flag (same phone ordered before)
- Optional cloud sync + multi-device (paid tier)

## Tech

Single-file HTML/CSS/vanilla JavaScript. No dependencies, no build step.

Built by [Aamir Muhammad](https://github.com/khan11803).

## More projects by Aamir Muhammad

- [Mardan Blood Donor Finder](https://github.com/khan11803/mardan-blood-donor-finder) — PHP/MySQL donor search
- [AI Job-Match Automator](https://github.com/khan11803/ai-job-match-automator) — offline Flask resume matching
- [TranscriptLab](https://github.com/khan11803/transcript-tool) — YouTube transcript tool
- [System-Design Projects](https://github.com/khan11803/system-design-projects) — 10 working Python projects
- [PlanProof](https://github.com/khan11803/planproof-floorplan-planner) — floor-plan concept planner
- [Developer Portfolio](https://github.com/khan11803/mywebsite) — PHP/MySQL/Bootstrap
