# Medical Store Website Demo

Static, exportable demo website for a local medical store / pharmacy, with catalogue, WhatsApp ordering and a self-manage pitch model.

**Status: sales demo with sample data** (sample store name, sample medicines/rates, sample phone numbers). Not a live client store. `index.html` in this repo is the exported, self-contained demo page — open it in a browser to view it.

## What this is, and why

Local medical stores lose repeat customers to delivery apps that own the customer and take commission. This demo shows an owner what his own website + Google listing gives him: direct WhatsApp orders, his number, his offers, his reviews — without listing every medicine or paying forced monthly maintenance.

## Screenshots / annotated views

Each view below is an annotated diagram of the actual screen layout (what / why / how), so this README explains itself without opening the site. Real screenshots are prepared alongside this documentation; diagrams are used in-repo because they render reliably on GitHub.

### Storefront header/hero

![Storefront header/hero — annotated diagram](docs/images/medical-store-website-demo-1.svg)

- **What you see:** Search, open-closed status, call/WhatsApp, offer banner
- **Why it matters:** Looks like a real retail store, not a template

### Medicine catalogue

![Medicine catalogue — annotated diagram](docs/images/medical-store-website-demo-2.svg)

- **What you see:** Search, MRP/discount cards, ADD TO LIST
- **Why it matters:** Top sellers listed, rest via WhatsApp enquiry

### Prescription order

![Prescription order — annotated diagram](docs/images/medical-store-website-demo-3.svg)

- **What you see:** Photo preview + WhatsApp steps
- **Why it matters:** How regular customers actually order

### Offer self-update

![Offer self-update — annotated diagram](docs/images/medical-store-website-demo-4.svg)

- **What you see:** Owner edits one row, live banner preview, auto-expire
- **Why it matters:** Owner never has to call for an offer change

### Google listing mock

![Google listing mock — annotated diagram](docs/images/medical-store-website-demo-5.svg)

- **What you see:** Call/Directions/Website, reviews
- **Why it matters:** Where 'medical store near me' customers land

## Features

- Retail-style storefront: solid sticky header with green-cross logo lockup, utility bar with address/live open-closed status/phone/language (English/Hindi/Marathi), prominent medicine search with popular terms, call / enquiry-list-with-count / WhatsApp actions, category navigation, offer banner, prescription-order and timings cards, product cards with MRP/discount pricing and ADD TO LIST, category tiles. No emojis, no gradient/AI-sloppy styling.
- Catalogue model that scales: start with top 50 fast-moving medicines (Basic) or 100 (Standard), categories/brands for the rest, 'Medicine not listed here?' WhatsApp enquiry with medicine name or prescription/old-strip photo, bulk import later from billing-software Excel/CSV. Extra listing tiers and up to 20 monthly updates in maintenance are documented in the pitch model.
- WhatsApp flows: enquiry cart composes a WhatsApp order; prescription-photo preview with WhatsApp steps; home-delivery enquiry form.
- Self-manage model (demo explains it, real client site keeps it private): owner updates medicines, prices, stock, offers and timings from a private Google Sheet/admin form; offers can be scheduled and auto-expire; 30-minute training call, training video and one-page counter guide; domain/hosting/Google listing handed over in the owner's name.
- Maintenance is optional, three choices: self-manage at no monthly cost, pay-per-update batch, or optional monthly maintenance start/stop anytime.
- Google Business Profile add-on: correct name/category/address/phone/timings/services/photos, Call/Directions/Website buttons, review link/QR for the counter, genuine reviews only — never fake reviews.
- Refill reminders for monthly BP/sugar customers: staff enter name/mobile/medicine/date; one-tap WhatsApp reminder in the basic setup; fully automatic sending is a WhatsApp Business API add-on with per-message cost.

## How it flows

- Customer: search medicine -> add to list or send prescription photo -> WhatsApp order to the store's own number.
- Owner: edit one offer row (title, discount, dates, photo) in about two minutes -> banner updates, auto-hides after end date.
- Pitch: show demo on phone -> founding offer -> advance -> build real site + private admin. Do not build the full real site before the owner says yes.

## Implementation notes

- Static page (no server actions), exported as one self-contained `index.html` with inlined assets. That export is included in this repository, so this demo can be opened/hosted anywhere as-is.
- For a real client, the same front end is personalised (store name, area, real catalogue starter list, real WhatsApp number) and connected to a private sheet/admin the customers never see.

See [docs/IMPLEMENTATION.md](docs/IMPLEMENTATION.md) for the detailed build/data/action notes and [docs/FEATURES.md](docs/FEATURES.md) for the full feature checklist.

## Honest limits

- Demo/sample data only where labelled; no fake clients, ratings, reviews, revenue or production claims.
- No secrets, personal contact details or patient/customer data in this repository.
- Running costs (domain, hosting, WhatsApp/SMS per-message) are paid directly by the client in the client's name; setup/support is charged separately.
- Fully automatic WhatsApp sending is a paid add-on with per-message cost, never unlimited free automation.

## Roadmap

- Personalise first screen for the first target store; approach with demo + proposal PDF + pitch video.
- Confirm final packages/pricing before quoting; domain/hosting/WhatsApp costs paid directly by the client in the client's name.
- Honest compliance framing: Maharashtra clinical-establishments rules were not in force when this was built — sell 'be ready early', never fear.
