# Learning Adventure — App Store / Google Play submission package

Prepared 2026-12-11. App: 6 subjects (Chemistry, Physics, Biology, World Geography,
World History, Mathematics), 273 lessons, question bank (random test + fixed sets),
12 languages (English default; incl. German, Portuguese, Hindi, Indonesian), optional Google sign-in via Firebase
(project `eiken-portal-29910`) to sync learning progress.

**Curriculum & question sources (stated in the listings):** per-lesson
standards codes for Chemistry (NGSS PS1), Physics (NGSS PS2–PS4) and
Biology (NGSS LS1–LS4); per-lesson C3 Framework indicator codes for
World History (D2.His, all 44 lessons) and World Geography (D2.Geo, all
36 lessons); Mathematics mapped at Common Core K–12 domain/cluster
level; each with clearly
labelled advanced/AP-style extensions. Most bank questions are adapted
(numbers/contexts changed) from published exams — NY Regents, NAEP, STAAR,
MCAS, Virginia SOL — labelled with source exam and, where available,
year and original question number; the rest are Original/AP-style practice. Nothing
is copied verbatim. **Disclaimer (in both listings):** independent app,
not affiliated with/endorsed/certified by NGSS, Common Core, C3
Framework, College Board, NAEP or NYSED; AP is a trademark of the
College Board.

**Business model (changed 2026-12-14):** **free download** with free trial
content — the first 3 lessons of each level (Elementary / Middle School /
High School) in each of the 6 subjects, plus the first test set of each
level in each subject (random test mode is part of the locked content).
A **single one-time in-app purchase of 0.99 USD** (¥160 in Japan; product
`full_unlock` via Play Billing Library 8.0.0 on Android; local price may vary by country,
currency and taxes) unlocks all 273 lessons and the entire test bank
(including random mode). No ads, no subscription. The private family web version has no paywall (sequential lesson unlocking only) and must not be published publicly; the purchase is made in the Android app.
Declare **in-app purchases = Yes** in both stores; the store processes the
payment and the app never collects card/payment details.

## Public details (updated 2026-12-15)
- [x] Support email: `ntcuongjp@gmail.com`
- [x] Developer / publisher name: `NTC EduLab`
- [x] Current Android build: **2.1 (versionCode 12)**, target SDK **36**, Play Billing Library **8.0.0**
- [x] Static pages ready in `pages/` (`index.html`, `privacy.html`, `support.html`, `account-deletion.html`) — push that folder to GitHub Pages, then paste the resulting URLs into Play Console
- [ ] Privacy policy URL after GitHub Pages push: `____________________`
- [ ] Support page URL after GitHub Pages push: `____________________`
- [ ] Account-deletion web URL after GitHub Pages push: `____________________`

## Checklist — Google Play
- [x] Developer account NTC EduLab created; identity and payout bank verified (2026-12-15)
- [x] App created on Play Console (`com.learningadventure.app`); internal testing release **2.1 (12)** uploaded, target SDK 36, Billing Library 8.0.0
- [ ] Store listing: name, short/full description (`docs/store-listing-en.md`, `-vi.md`)
- [ ] Icon 512×512 (downscale `assets/icon-1024.png`), feature graphic
      `assets/feature-graphic-1024x500.png`, phone screenshots (min 2, recommend 6–8:
      Portal, each subject home, a lesson, a test) — capture from the real app
- [ ] Privacy policy URL (above)
- [ ] Data safety form — answers in `docs/data-safety-disclosure.md`
- [ ] Content rating questionnaire (IARC) — educational, no violence/ads/UGC
- [ ] Target audience & content: children/families → comply with Families Policy;
      ads = none; data collection as disclosed
- [x] Account deletion in-app (Android store build): small **Delete account** link
      under **Delete data** in Portal Settings (12 languages), deletes learning
      data + Firebase Auth account with native Google re-auth when required.
      Web private build intentionally has Delete data only.
- [ ] Account-deletion web URL hosted from `pages/account-deletion.html` (above)
- [ ] App access: sign-in is optional; note for reviewers that the free
      trial content works without an account, Google sign-in only syncs
      progress, and the remaining content is unlocked by the one-time
      in-app purchase below
- [ ] Countries; app pricing = **Free**. Create the in-app product:
      Monetize → Products → In-app products → create one-time,
      non-consumable product `full_unlock` priced **0.99 USD (¥160 in Japan)**; verify
      localized prices/taxes per country before release
- [ ] Payments profile, tax forms and bank account completed in Play Console
- [ ] Test with license testers (Play Console → Settings → License testing):
      free download, free trial limits (first 3 lessons + first test set of
      each level in each subject; random mode locked), purchase of
      `full_unlock`, restore/reinstall on the same store account (no second
      charge), and the store refund flow
- [ ] Declare: free app, **in-app purchases = Yes** (one-time 0.99 USD
      `full_unlock`), no ads, no subscription in the listing/content
      rating/Families answers

## Checklist — Apple App Store
- [ ] Apple Developer Program (99 USD/year)
- [ ] Capacitor iOS build, App Store Connect record
- [ ] Icon 1024×1024 `assets/icon-1024.png` (no alpha — file is opaque PNG)
- [ ] Screenshots: 6.7" and 6.5" iPhone (+ iPad if universal)
- [ ] Description, keywords, subtitle (`docs/store-listing-en.md`)
- [ ] Privacy policy URL + support URL (above)
- [ ] App Privacy labels — answers in `docs/data-safety-disclosure.md`
- [ ] Age rating questionnaire; Kids Category optional (stricter rules — decide)
- [ ] Account deletion in-app (App Review Guideline 5.1.1(v))
- [ ] Sign in with Google is offered → Guideline 4.8: also offer Sign in with
      Apple or an equivalent privacy-focused option, OR make sign-in clearly
      optional with full functionality without it (current design) and explain
      in review notes; safest is adding Sign in with Apple
- [ ] App pricing = **Free**; create one-time non-consumable in-app
      purchase `full_unlock` at **0.99 USD**; check localized prices/taxes;
      complete the agreements, tax and banking in App Store Connect.
      Declare in-app purchases = Yes
- [ ] Test free download, free trial limits, `full_unlock` purchase and
      restore in Sandbox (Ask to Buy/family approval, refund flow handled
      by Apple)
- [ ] Review notes: free app with free trial content (first 3 lessons +
      first test set of each level in each subject; random mode locked),
      one-time 0.99 USD in-app purchase unlocks all 273 lessons and the
      entire test bank, no account needed to learn; demo of progress sync
      optional
- [ ] Copyright check: question bank items are Adapted (source labelled; year/question number where available) or
      original exam-style; no verbatim College Board/NYSED papers

## Files
- `assets/icon-1024.png` — 1024×1024
- `assets/splash-2732.png` — 2732×2732 (Capacitor splash source)
- `assets/feature-graphic-1024x500.png` — Google Play feature graphic
- `docs/store-listing-en.md` / `docs/store-listing-vi.md`
- `docs/privacy-policy-en.md` / `docs/privacy-policy-vi.md`
- `docs/support-en.md` / `docs/support-vi.md`
- `docs/data-safety-disclosure.md`
- `docs/account-deletion.md` — deletion spec/flows
- `docs/account-deletion.html` — public EN/VI account-deletion request page (support email filled in)
- `pages/` — ready-to-push GitHub Pages bundle: `index.html`, `privacy.html`, `support.html`, `account-deletion.html`, `README-GITHUB-PAGES.md`
- `make_assets.py` — regenerates the images from the approved mockup

## Screenshots & promo video
- `screenshots/phone-en/` — 9 phone screenshots 1080x1920 (English headlines, incl. `09-curriculum.png` curriculum-framework card with the 3 school levels — Elementary / Middle School / High School, 273 lessons; `09-curriculum-v3.png` is the same image under a fresh name to avoid cache, and `01-portal-v2.png` adds the levels subtitle), upload to Play Console phone screenshots.
- `screenshots/phone-vi/` — 9 phone screenshots 1080x1920 (Vietnamese headlines, incl. `09-curriculum.png` / `09-curriculum-v3.png` with Tiểu học / Trung học cơ sở / Trung học phổ thông, 273 bài học, and `01-portal-v2.png`) for the vi-VN store listing.
- `screenshots/tablet-en/` — 4 tablet screenshots 2560x1600 for 10-inch tablet listing.
- `screenshots/promo-video-1080x1920.mp4` — 30s vertical promo video (upload to YouTube, then paste link into Play Console promo video field).
- `screenshots/promo-video-12-languages-1080x1920.mp4` — 40.5s vertical promo video: 12 scenes, one per app language, bouncing mascot strip, curriculum-framework scene (NGSS/Common Core/C3/AP-style + adapted real-exam questions + disclaimer), cheerful synthesized music (royalty-free).
- `screenshots/promo-video-12-languages-v2-1080x1920.mp4` — 43s updated main promo video: adds a "3 school levels — Elementary / Middle School / High School, 273 lessons" scene right after the intro (animated level cards + bouncing mascots), keeping the 12 language scenes, curriculum scene and cheerful music. Recommended main promo video; upload to YouTube, then paste link into Play Console.
- `screenshots/promo-video-12-languages-v3-guitar-1080x1920.mp4` — same 43s video as v2 with a gentle synthesized acoustic-guitar soundtrack (fingerpicked/strummed C–G–Am–F, warm and soft, royalty-free) replacing the piano/xylophone music.
- `screenshots/promo-video-12-languages-v4-acoustic-1080x1920.mp4` — **recommended main promo video**: same 43s visuals as v2/v3 with a real acoustic-guitar recording, "Smile" by Michael Ramir C. (children folk-pop, happy, acoustic guitar + bass), trimmed/faded to 42.9s. Source: Mixkit free stock music, https://mixkit.co/free-stock-music/discover/for-kids/ (track file https://assets.mixkit.co/music/1076/1076.mp3). License verified 2026-12-11 on https://mixkit.co/license/ and https://mixkit.co/llm-info/ : Mixkit Stock Music Free License — free for commercial projects (YouTube videos, social media marketing, online ads, music videos) and personal projects, no attribution required; not permitted in CDs, DVDs, video games, or TV/radio broadcasts. This promo video (YouTube / Play Store listing / online ads) is within the permitted use.
