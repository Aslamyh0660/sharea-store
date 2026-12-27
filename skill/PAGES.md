# Page-by-page design plan (Al-Sharea website)

This is the order we design the site in, what each page holds, where the menus go, and the exact texts. Work **one page at a time**: build it, show it to Hossein (a screenshot on phone width and desktop width + the live preview link), give him the page's texts in Persian so he can check them, and **wait for his OK** before the next page. He is not a programmer: explain in plain Persian what he is looking at and what he can change.

## ★ Creative direction (the owner's main wish, read before anything)
Hossein wants a shop that is **completely different from normal Iranian shops** (no Digikala-style wall of banners and products), but still instantly clear: a visitor must know in one second where to tap to shop or get help.
- **Special, premium, app-like.** Think of a beautiful Material You app (Telegram, Google apps on Android 16) more than a website. High creativity in layout, motion and details; never confusing.
- **Story first, not products first.** The top of the Home page does not open on a product grid. It opens on Al-Sharea itself: who we are, «كُلُّ احتياجاتِكَ في مكانٍ واحد», the night of Qom, the «معتمد» seal, why visitors trust us. Products come after the visitor has felt the brand. The idea will be refined later with AI, so build it so sections are easy to swap.
- **Navigation like Telegram:** a **floating bottom navigation bar** (an M3 Expressive floating toolbar / pill-shaped navigation bar that hovers above the content with margin from the edges, rounded, tonal navy with a gold active indicator that slides and morphs between items). This replaces the hamburger as the main menu. A hamburger/drawer is optional, only for secondary links (about, FAQ, legal). On desktop it can stay as a floating pill at the bottom centre or become a floating rail.
- **Motion everywhere, but purposeful:** M3 Expressive spring physics; shape morphing (buttons and the nav indicator change shape on press); scroll-driven reveals (sections rise and fade in, the hero parallax with the dome and stars); shared-element transitions (tap a product card → the photo grows into the product page; tap a service tile → it expands into the service page; use the View Transitions API); the cart badge bounces when an item is added and the product flies into the cart; skeleton shimmer while loading; a soft golden particle/star shimmer in the hero; haptic-style micro feedback on taps. Respect `prefers-reduced-motion`.
- **Distinct details:** big expressive type for the slogan, gold calligraphy SVG that draws itself on first load, the «معتمد» seal that slowly rotates, cards with M3 cookie/scalloped shapes for categories, a horizontal story-style row (like Telegram/Instagram stories) for collections and offers, gift box builder with a playful animation.
- **Limits:** fast on mid-range Android phones and inside the Telegram Mini App; no heavy video backgrounds; animations under ~400 ms for UI, longer only for the hero; everything readable RTL; buttons and prices always obvious.
- When unsure between "normal" and "special", pick special, then test that a first-time visitor still understands it.

## 0. The look (applies to every page)
- **Same brand as the landing page.** The full source of the current landing page is in `../reference/landing-page/` and a screenshot in `../reference/landing-page-screenshot.jpg`. The new site must look like its big sister: same **Material 3 Expressive** system (shadcn M3E components in `src/components/m3e/`), same theme file `src/lib/m3e/theme-sharea.css` (navy seed **#0F2A4A**, gold tertiary **#D4A24C**), same fonts (Noto Kufi Arabic / IBM Plex Sans Arabic for Arabic, Cormorant Garamond for the spaced "S H A R E A", Roboto Flex for Latin), same icons (Material Symbols), same logo lockup (`LogoLockup.tsx` with the gold circular profile `public/assets/profile-gold.png`), same "معتمد" badge, same rounded expressive shapes and spring motion.
- **Material You:** tonal surfaces instead of shadows, big rounded corners (16–28 px), expressive shape morphs on press, pill buttons, chips, cards, a navigation bar and a navigation drawer from M3. Dark navy mode is the hero look; light mode exists too (follows the phone, plus a toggle).
- **Right-to-left** everywhere (Arabic default, Persian second). Mirror icons that have a direction (arrows, back).
- **Mobile first.** Most visitors come from the phone and from inside the Telegram bot (Mini App), so the phone layout is designed first, then widened for desktop.
- Product photos on clean cream/ivory or soft navy backgrounds, square, WebP.

## 1. The shell (designed together with the Home page)
These parts are on every page, so they are designed once, on the Home page.

**Top app bar (phone):** light and minimal, it hides on scroll down and returns on scroll up.
- Start side (right in RTL): the small ⋮ / ☰ button for secondary links only (optional).
- Centre: the logo lockup (gold circle + الشارع).
- End side (left): search 🔍 and cart 🛒 with a small gold badge showing the item count.
- It shrinks on scroll and gets a tonal background.

**Secondary drawer (optional, from the small button):**
- Header: logo, slogan «كُلُّ احتياجاتِكَ في مكانٍ واحد».
- Links: الرئيسية · المتجر (with the souvenir categories as a sub-list) · الخدمات (hotel, taxi, car services, students, medical tourism, exchange, Qom guide) · طلباتي · من نحن · تواصل معنا · الأسئلة الشائعة.
- Bottom: language switch العربية / فارسی, dark/light switch, the Telegram bot button «ادخل إلى بوت الشارع».

**Floating bottom navigation (the main menu, phone and Mini App):** a rounded pill that floats above the page (about 12–16 px from the bottom and sides), like Telegram's. 5 items, icon + label: الرئيسية (home) · المتجر (storefront) · الخدمات (support_agent) · السلة (shopping_bag, with a gold count badge) · حسابي (person). The gold active indicator slides and morphs between items with a spring. It shrinks to icons only while scrolling down and grows back on scroll up.

**Desktop:** the floating pill can stay at the bottom centre, or a slim top bar: logo on the right, the main links in the middle (الرئيسية، المتجر، الخدمات، من نحن، تواصل معنا), and on the left search, language, theme toggle, account and cart.

**Live chat bubble:** bottom-left corner (in RTL the bottom-left is the free corner), sitting just above the floating navigation pill on phones, in the same rounded style. Goftino widget, recoloured gold on navy. Its greeting: «مرحباً بك في الشارع 🌹 كيف نقدر نساعدك؟».

**Footer:** logo + slogan + sub line «خدمات متكاملة للزوار العرب في قم», quick links, contact (Telegram @Sharea_qombot, WhatsApp, phone, address in Qom), eNamad badge spot, Zarinpal badge spot, copyright «© الشارع ٢٠٢٧».

## 2. Design order and what each page holds

### Page 1 — Home (الرئيسية)  ← start here
Sections from top to bottom:
1. **Story hero (no products here):** full-screen night Qom with the golden dome, stars and a slow parallax; the gold calligraphy slogan draws itself; the gold logo and the rotating «معتمد» seal; two lines on who Al-Sharea is («الشارع، رفيقك في قم: هدايا مختارة بعناية وخدمات تحتاجها أثناء زيارتك» → الشارع، همراه تو در قم: سوغات‌های انتخاب‌شده و خدماتی که در سفرت لازم داری); then two buttons «تسوّق الهدايا» (gold) and «خدماتنا» (outlined). A small animated arrow invites scrolling.
1b. **Our story in 3 cards (scroll-driven):** who we are · thousands of visitors trust us · everything in one place (bot + shop + support).
2. **Souvenir categories:** horizontal scroll of rounded category cards with photo + name: الزعفران · التمور والحلويات · السوهان والگز · ماء الورد والعطور · السجاد والمصنوعات اليدوية · هدايا دينية · علب الهدايا.
3. **Best sellers (الأكثر مبيعاً):** 2-column product cards on phone (photo, name, price in toman, add-to-cart icon button).
4. **Gift boxes banner:** «جهّز هدايا عائلتك في علبة واحدة فاخرة» with a button «اطلب علبة هدايا».
5. **Our other services (خدمات الشارع الأخرى):** a grid of 6–7 tonal tiles with the gold icons (hotel, taxi, car services, students, medical tourism, exchange, Qom guide). Each opens its service page.
6. **Why Al-Sharea (لماذا الشارع؟):** 3–4 trust points with icons: معتمد لدى آلاف المستخدمين · دعم مباشر بالعربية · توصيل إلى فندقك في قم · دفع آمن.
7. **Telegram strip:** «كل خدماتنا أيضاً في بوت الشارع» + button «ادخل إلى بوت الشارع».
8. Footer.

Texts to show Hossein (Arabic → Persian):
- كُلُّ احتياجاتِكَ في مكانٍ واحد → همه‌ی نیازهایت در یک جا
- خدمات متكاملة للزوار العرب في قم → خدمات کامل برای زائران عرب در قم
- تسوّق الهدايا → خرید سوغات
- خدماتنا → خدمات ما
- الأكثر مبيعاً → پرفروش‌ترین‌ها
- جهّز هدايا عائلتك في علبة واحدة فاخرة → سوغات خانواده‌ات را در یک جعبه‌ی لوکس آماده کن
- لماذا الشارع؟ → چرا الشارع؟

### Page 2 — Sign in / Register (تسجيل الدخول / إنشاء حساب)
- One simple screen: mobile number field (Iranian or international, with country code chips +98 / +964 / +966), button «أرسل رمز التحقق», then a 5-digit code screen. No passwords to remember. Option «المتابعة كضيف» for checkout without an account.
- Small logo at top, soft illustration of a gift box, link to terms.
- Texts: «أهلاً بك في الشارع» (به الشارع خوش آمدی) · «أدخل رقم جوالك» (شماره موبایلت را وارد کن) · «أرسل رمز التحقق» (کد تأیید را بفرست) · «أدخل الرمز المرسل إليك» (کد ارسال‌شده را وارد کن).
- Technical note for the builder: WooCommerce + an SMS OTP login plugin (e.g. Digits or an Iranian SMS service like Kavenegar/IPPanel); ask Hossein before paying for SMS.

### Page 3 — Shop / category page (المتجر)
- Top: page title + search field. Category chips under it (scrollable, one active in gold).
- Filter and sort buttons open an M3 bottom sheet (price range, category, in stock; sort by newest, best selling, price).
- Product grid: 2 columns on phone, 4 on desktop. Card = square photo, name, weight/size, price, rating stars if used, add-to-cart.
- Empty state: «لا توجد منتجات هنا بعد» (هنوز محصولی اینجا نیست).

### Page 4 — Product page (صفحة المنتج)
- Swipeable photo gallery (rounded, with dots), name, price, short description, options (weight/size chips), quantity stepper, big gold button «أضف إلى السلة», second button «اسأل الدعم عن هذا المنتج» that opens the live chat.
- Tabs or expandable sections: الوصف · طريقة الحفظ · الشحن والتوصيل.
- "You may also like" row.
- Sticky add-to-cart bar at the bottom on phones.

### Page 5 — Cart and checkout (السلة والدفع)
- Cart: list of items with photo, quantity stepper, remove; subtotal; delivery note; button «إتمام الطلب».
- Checkout in 3 clear steps with a progress indicator: 1) العنوان (hotel name or address in Qom, phone) 2) التوصيل (delivery to hotel / courier / pickup) 3) الدفع (Zarinpal online; card-to-card or pay on delivery until the gateway is live).
- Order confirmation page: big check animation, order number, «سيتواصل معك فريقنا قريباً», buttons to track the order and to open the bot.

### Page 6 — My account (حسابي)
- Greeting, list cards: طلباتي (orders with status chips) · عناويني · بياناتي · اللغة · الوضع الليلي · تسجيل الخروج.

### Page 7 — Services hub (الخدمات)
- Intro: «خدمات الشارع الأخرى — اختر الخدمة وسيتواصل معك فريق الدعم» (سایر خدمات الشارع؛ خدمت را انتخاب کن و تیم پشتیبانی با تو هماهنگ می‌کند).
- Grid of service cards with icon, name and one line. **Nothing is booked online here.**

### Page 8 — Service page template, starting with Hotel (حجز الفنادق)
Every service page has the same skeleton:
1. Hero with a photo and the service name.
2. What we offer: 3–6 points (for hotel: hotels near the Holy Shrine, all budgets, family rooms, booking for groups, transfer from the airport or station).
3. How it works in 3 steps: «تواصل معنا» → «نرسل لك الخيارات والأسعار» → «نؤكد حجزك».
4. A short info form (optional): name, phone, dates, number of people, notes. It only sends the request to support; it confirms nothing.
5. Big support buttons: «تحدث مع الدعم الآن» (opens live chat) · «اطلب عبر بوت الشارع» (t.me/Sharea_qombot) · WhatsApp.
6. FAQ for that service.
Then the same template for: Taxi / car with driver · Car services · Student services · Medical tourism · Currency exchange (can show the indicative rates like the bot, with the note that rates are approximate) · Qom guide (places from the bot: the Holy Shrine of Lady Fatima Masumeh, Jamkaran mosque, A'zam mosque, the shrine museum, Eram street and the old bazaar, restaurants). Service texts come from `../bot/BOT_MENU.md`, rewritten for the web.

### Page 9 — About, Contact, FAQ
- About (من نحن): story of Al-Sharea, the bot, trust and the «معتمد» seal.
- Contact (تواصل معنا): address in Qom, map, phone, WhatsApp, Telegram, working hours, live chat. eNamad needs a real address and phone.
- FAQ (الأسئلة الشائعة): delivery to hotels, payment, returns, languages.

### Page 10 — Legal and system pages
Terms · Privacy · Returns · Shipping (needed for eNamad), 404 page («الصفحة غير موجودة» with a button home), empty cart, loading states.

## 3. How to present each page to Hossein
For every page send:
1. Two screenshots (phone and desktop) and the preview link.
2. A short Persian list: what is on the page, top to bottom.
3. The page's texts as Arabic → Persian pairs, so he can check the meaning.
4. One question: «اوکیه بریم صفحه‌ی بعد، یا چیزی عوض بشه؟»
Do not start the next page before his OK. Keep a checklist of approved pages in `../DECISIONS.md`.
