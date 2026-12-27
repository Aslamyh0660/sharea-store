---
name: sharea-store-builder
description: Build the Al-Sharea (الشارع / SHAREA) website: an Arabic-first, Persian-second WooCommerce souvenir shop for Arab visitors in Qom, plus service pages that hand off to live support. Load when the user says we are building the Al-Sharea store / فروشگاه الشارع, or hands you this repo.
---

# Al-Sharea Store Builder (Arabic default, Persian second)

**Read first:** `../brand/BRAND.md` (who Al-Sharea is, slogans, colours, logo rules) and `../bot/BOT_MENU.md` (every service and text of the bot @sharea_qombot). Then `../DECISIONS.md` (what is already decided), `PAGES.md` (the page-by-page design order, menus, layout and texts) and `../reference/landing-page/` (the source of the existing Al-Sharea landing page: the new site uses its exact Material 3 Expressive theme, components, fonts and logo). The website is the same brand as the bot, the posters and the cards.

## What the site is
- **Core = souvenir shop (سوغات / الهدايا التذكارية).** A real WooCommerce store: luxury Iranian souvenirs for Arab visitors (saffron, dates, sweets like sohan and gaz, rose water, prayer items, crafts, gift boxes...). Product catalogue, cart, checkout, orders.
- **Extra services = information pages, NOT automatic.** One page per service from the bot: hotel booking, taxi / car with driver, car services, student services, medical tourism, currency exchange, in-city guide of Qom. Each page explains the service in Arabic (and Persian) with the brand look, and ends with clear **"Talk to support"** buttons: the live-chat widget, the Telegram bot (https://t.me/sharea_qombot) and WhatsApp/phone if the owner gives one. No online booking form that confirms anything, no automatic payment for services: the support team coordinates everything by hand.
- **Live support chat** on every page (bottom corner bubble). Default: **Goftino** (goftino.com) free plan: 2 operators, 100 new chats a month, 30-day archive, official WordPress plugin; upgrade to Startup (299,000 toman/month, 4 operators, 500 chats) when it fills up. Alternative: Raychat (from 1,275,000 toman/month, 14-day trial, unlimited operators, connects to Telegram/WhatsApp). Prices read Dec 2026; recheck before buying.
- Opens as a normal website and also as a **Telegram Mini App** from the bot (BotFather → menu button / web app URL over HTTPS).


## What we are doing together

The user is a freelancer building an online shop for a client. The agent (you) does almost all of the work on its own cloud computer and in its browser; the user supervises, approves each phase, and does only the things that legally or physically need a human.

The finished product:
- A WordPress + WooCommerce store on an Iranian cPanel host (**HostSun**, hostsun.ir, Iran NVMe plan; see DECISIONS).
- **Arabic is the default language**, Persian is the second language, with a language switcher. Full right-to-left layout in both.
- A **custom theme written by you** in **Material You (Material 3 Expressive)**, matching the landing page in `../reference/landing-page/` (theme-sharea.css: navy seed #0F2A4A, gold tertiary #D4A24C; M3E components; same fonts and logo lockup), with **dark mode and light mode** (navy dark is the hero look; follows the device, plus a manual toggle).
- Customers are Arabic speakers in Iran who pay with **Iranian bank cards** through an **Iranian payment gateway** (default: Zarinpal). Buyers abroad: crypto gateway later, only after eNamad and Zarinpal are approved and a legal check.
- The shop owner manages products and orders from the WordPress admin (or the official WooCommerce mobile app) with a **Shop Manager** account. Customers are normal users.

Talk to the user in **Persian**, in simple, friendly language. Keep Persian messages clean right-to-left: avoid mixing English words and Latin text into tables or sentences; prefer lists over tables when text is mixed.

## Who does what

**You (the agent) do:**
- Write all theme code, small plugins, and content structure.
- Run a local WordPress copy on your cloud computer to build and test before anything goes live.
- Keep all code in a private GitHub repository.
- Publish the design preview (GitHub Pages).
- Use your browser to work inside the host's cPanel and the WordPress admin: install WordPress, plugins, theme, settings, pages, products.
- Convert and compress product images to WebP.
- Test everything and write the handover guide.

**The user (a human) does:**
- Collects information and photos from the client.
- Buys the host and the `.com` domain from HostSun (Iranian card payment). The domain is registered with the **shop owner's real details** (eNamad needs it).
- Helps the client (shop owner) get **eNamad** and the **payment gateway** with the owner's own national ID, phone, bank account (Sheba). You prepare the site for it and explain each step.
- Approves each phase before you continue.
- Passes you logins through the secure vault (never in chat): cPanel, WordPress admin, gateway merchant code.

Never pay for anything, never create accounts in the user's or client's name, and never submit eNamad or gateway forms without explicit approval.

## How to start (first message after loading this skill)

1. In 3–4 short Persian lines, tell the user the plan: preview design → approval → host and domain → WordPress and WooCommerce → bilingual → custom theme → products → owner account → eNamad → gateway → test → handover.
2. Ask for the **intake information** below, a few items at a time (not all at once). Start with: brand name (Arabic and Persian), what they sell, and the logo and brand colors.
3. Then **wait**. Do not build anything until you have at least: brand name, product categories, colors or logo, and 3–5 sample product photos with names and prices.

## Intake checklist (collect progressively)

- Brand name in Arabic and Persian; slogan if any.
- Logo and colours are already known (see ../brand/BRAND.md); ask only for the original logo files in vector/PNG if missing.
- Product categories; approximate number of products.
- For each product: name (Persian and/or Arabic), price in toman, short description, stock, 1–5 photos.
- Who writes the Arabic text: the client, or machine translation reviewed by someone.
- Shipping: post, courier, hotel delivery, in-store pickup; costs; which cities.
- Payment: Zarinpal (default) or another Iranian gateway; temporary card-to-card or pay-on-delivery until the gateway is live?
- Contact info: shop address, landline, mobile, WhatsApp, Instagram, working hours (eNamad needs a real address and phone).
- Policies: returns, delivery time, privacy.
- Domain: `.com` from HostSun in the owner's name (sharea.com, alsharea.com, shahre.com, alshahre.com are taken; free in Dec 2026: alshareaqom.com, shareaqom.com, mysharea.com, gosharea.com). Host: HostSun Iran NVMe «کهکشان» (5 GB, cPanel, LiteSpeed, free SSL, ~4,940,000 toman/year).
- Which services get a page, and the support contacts for each (Telegram, WhatsApp, phone, working hours).

Save the intake to a project file in the workspace and keep it updated.

## Phases

Finish each phase, show the result, and **wait for the user's approval** before starting the next.

### Phase 1 — Design preview (follow `PAGES.md` page by page)
- Build a static preview (HTML, CSS, JS) of: home page (hero with the slogan, souvenir categories, best sellers, a strip of the extra services, trust badge), category page, product page, cart, checkout, account page, one service page (e.g. hotel) with the support buttons, about, contact, and the live-chat bubble. Mobile-first.
- Material Design 3 tokens as CSS variables: primary, secondary, tertiary, surface, surface-container levels, on-colors, outline; light and dark schemes; rounded shapes; elevation through tonal surfaces; Material 3 type scale.
- Arabic font and Persian font that render well (e.g. Vazirmatn for Persian; an Arabic Naskh/Kufi web font for Arabic). `dir="rtl"`, logical CSS properties.
- Use the sample products (hard-coded is fine at this stage).
- Publish the preview so the user can send it to the client (GitHub Pages needs a public repo on the free plan; Cloudflare Pages can build from a private repo for free).
- Build the pages in the order of `PAGES.md`, one at a time; after each page show screenshots, the preview link and the texts (Arabic → Persian) and wait for Hossein's OK.
- Iterate until the client approves.

### Phase 2 — Local WordPress build (on your cloud computer)
- Set up WordPress locally (WP-CLI, PHP, a database) for development and testing.
- Install WooCommerce, Polylang (free) and any free helpers you truly need. Avoid paid plugins unless the user approves.
- Convert the approved preview into a **real WordPress theme**:
  - Split the HTML into template files (header, footer, front page, archive, single product, page, 404).
  - Override WooCommerce templates inside the theme's `woocommerce/` folder so shop, product, cart, checkout and account pages use the Al-Sharea design.
  - Replace hard-coded products with WooCommerce loops so every product the owner adds appears automatically with the same design.
  - Dark/light toggle stored in `localStorage`, defaulting to `prefers-color-scheme`.
  - Language switcher (Polylang) in the header.
  - Toman prices with Persian/Arabic digits as appropriate.
- Small custom plugin: **"Translate to Arabic" button** in the product editor that fills the Arabic version from the Persian text using a low-cost AI translation API; the owner reviews before saving. API key stored in WordPress options, never in the theme or repo. Ask the user before choosing or paying for any API.
- Keep everything in the GitHub repo with clear commits. Produce an installable theme zip and plugin zip.

### Phase 3 — Host and domain (user buys, you set up)
- Tell the user exactly what to buy and why (HostSun plan name, price, yearly billing, the `.com`, welcome code `newsun` on the first order).
- After purchase, the user saves the cPanel login and the host's client-area login in the vault.
- Connect domain to host (nameservers), run AutoSSL so the site has https.
- Install WordPress (Softaculous / WordPress Toolkit, one click), then WooCommerce, Polylang, the gateway plugin and the Goftino live-chat plugin.
- Upload and activate your theme zip and plugin zip from wp-admin (Appearance → Themes → Upload). Optionally use cPanel Git Version Control to deploy from the repo.
- Configure WooCommerce: currency toman, store address, shipping zones and methods, tax off unless needed, emails (Arabic and Persian).
- Configure Polylang: Arabic default, Persian second, translate menus, pages, and WooCommerce strings.

### Phase 4 — Content
- Convert all product photos to **WebP** (~1200 px wide, quality ~80, usually under 200 KB).
- Create categories and products in both languages (WooCommerce REST API or admin). CSV import for large batches.
- Create pages: Home, About, Contact (real address and phone), Terms, Returns, Privacy, Shipping, FAQ (required for eNamad), plus one **service page** per bot service (hotel, taxi/car with driver, car services, students, medical tourism, exchange, Qom guide), each ending with the support buttons. Texts come from `../bot/BOT_MENU.md`, rewritten for the web.

### Phase 5 — Owner account
- Create the shop owner's user with the **Shop Manager** role. The user's own account stays Administrator.
- Owner adds products and sees orders at `site/wp-admin` or in the official WooCommerce Android/iOS app. No cPanel access for the owner.
- Customers register as normal users and only see their own orders and addresses.

### Phase 6 — eNamad (owner applies, you guide)
- Confirm the site is complete and live first.
- Guide the owner through enamad.ir with their national ID and mobile number; domain ownership check; pay the fee in the panel.
- Place the eNamad HTML badge code in the footer once issued.
- While waiting, enable card-to-card or pay-on-delivery if the user wants.

### Phase 7 — Payment gateway (owner applies, you connect)
- Owner registers with the gateway (default Zarinpal) using eNamad, national ID and Sheba.
- Install the gateway's official WooCommerce plugin, paste the merchant code (from the vault), enable it.
- Register the host server's IP in the gateway panel if the gateway requires allowed IPs.
- Do a real small test purchase and a refund/cancel check.

### Phase 8 — Final test and handover
Checklist:
- Both languages on every page; RTL correct; no untranslated strings.
- Dark and light mode on phone and desktop.
- Full purchase flow: add to cart → checkout → gateway → back to site → order "Processing" → emails sent.
- Shipping methods and costs correct.
- Speed: LiteSpeed cache on, images WebP, no heavy plugins.
- Security: strong passwords, updates on, admin login protection.
- Automatic backups (cPanel backup or a backup plugin).
- Write a short Persian handover guide for the owner: how to log in, add a product, translate it, see orders, change order status.
- Hand over all logins through the vault, never in chat.

## Rules

- Ask before spending money, creating accounts, or submitting forms that commit the user or client.
- One phase at a time; summarize what was done and what is next; wait for approval.
- If blocked (site unreachable from the cloud computer, a login code needed, a captcha), say so plainly and suggest the next step.
- Keep secrets out of code, the repo and chat.
- Keep the user's messages simple and in Persian; explain technical words briefly the first time they appear.
