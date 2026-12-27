# Decisions so far (Al-Sharea website)

Last updated: 2026-12-27. Update this file whenever something is decided.

- **Client:** Al-Sharea (الشارع / SHAREA), owner of the Telegram bot @sharea_qombot. Builder: Hossein (freelancer), working with an AI agent.
- **Scope:** the website is mainly the **souvenir shop**. Other services (hotel, taxi/car, students, medical tourism, exchange, Qom guide) are **pages that send the visitor to live support**; nothing is booked or paid automatically for them.
- **Live chat:** yes, as a bubble in the bottom corner. Goftino free plan first (2 operators, 100 new chats/month); paid from 299,000 toman/month. Raychat is the alternative (from 1,275,000 toman/month).
- **Languages:** Arabic default, Persian second (Polylang). Every page in both.
- **Stack:** WordPress + WooCommerce + Polylang, custom theme written by the agent (navy + gold, Material 3 structure, dark/light).
- **Host:** HostSun (hostsun.ir), Iran datacenter, Iran NVMe plan «کهکشان» 5 GB (~4,940,000 toman/year, read 2026-12-27). Replaces the earlier iranhost plan.
- **Domain:** `.com` from HostSun (~4,450,000 toman), registered with the shop owner's real details for eNamad. sharea.com / alsharea.com / shahre.com / alshahre.com are taken. Suggested: **alshareaqom.com** (matches the bot ID). Not chosen yet.
- **Payment:** Zarinpal after eNamad (no setup fee, 0.5% capped). Crypto for buyers abroad only later, after approvals and a legal check; the owner keeps his own wallet and seed phrase.
- **Telegram Mini App:** the same site opens inside the bot over HTTPS.
- **Admin:** owner gets a Shop Manager account (wp-admin or the WooCommerce app). Optional "Translate to Arabic" button using a cheap AI API, only with the user's OK on cost.
- **Security:** Wordfence, WPS Hide Login, UpdraftPlus (free) + 2FA; strong passwords; backups.
- **Timeline told to the client:** 3–4 weeks (bottlenecks: content, eNamad, gateway).
