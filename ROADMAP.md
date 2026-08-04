# SafeRUSL — Project Roadmap

**Anti-ragging campus safety app for Rajarata University of Sri Lanka (RUSL)**
_Respect. Support. Report. — Together we can make RUSL a safer place._

Recommended stack: **Flutter (mobile + web)** · **Firebase or Supabase** (auth / DB / realtime / storage) · **flutter_map + OpenStreetMap** · **Firebase Cloud Messaging** (push) · **`tel:` links** for calls. Everything is free-tier except optional iOS App Store publishing.

The interactive visual reference for every screen lives in [`saferusl.html`](saferusl.html).

---

## Phase 0 — Foundation _(Week 1)_
- [ ] Finalise brand tokens (maroon `#7d1f2b`, gold `#e9a83a`, SOS red `#e11d2a`) as a Flutter `ThemeData`.
- [ ] Create Flutter project (`saferusl`), set up folders: `lib/screens`, `lib/widgets`, `lib/services`, `lib/models`, `lib/theme`.
- [ ] Add packages: `firebase_core`, `firebase_auth`, `cloud_firestore` (or `supabase_flutter`), `firebase_messaging`, `geolocator`, `url_launcher`, `flutter_map`, `latlong2`, `image_picker`, `flutter_riverpod`.
- [ ] Set up Git repo, CI (GitHub Actions build), and a Firebase/Supabase project.
- [ ] Add RUSL crest + illustration assets.

## Phase 1 — Shell & Onboarding _(Week 1–2)_
- [ ] Splash / onboarding screen ("Get Started").
- [ ] Bottom navigation shell: **Home · Notices · My Cases · Profile**.
- [ ] Reusable widgets: header bar, card, icon-tile, list-row, contact-row, primary/emergency buttons.
- [ ] Routing (GoRouter) between all screens.

## Phase 2 — Authentication _(Week 2)_
- [ ] Student sign-up / login (email or university ID) via Firebase/Supabase Auth.
- [ ] **Anonymous mode** support for reporting without identity.
- [ ] Profile screen: name, trusted contacts, privacy settings.
- [ ] Firestore/Postgres security rules (users read own data only; reports write-restricted).

## Phase 3 — Home Dashboard _(Week 2–3)_
- [ ] Personalised greeting + notification bell.
- [ ] Emergency SOS entry card.
- [ ] Quick-action grid: Report Incident, Talk to Counselor, Safe Friends, Campus Map, Freshers Guide, Resources.
- [ ] Important Contacts list wired to `tel:` dialer via `url_launcher`.

## Phase 4 — Emergency SOS _(Week 3–4)_ — **core feature**
- [ ] Pulsing SOS button UI + confirmation.
- [ ] Capture live location (`geolocator`, with permission flow).
- [ ] Write an SOS event to Firestore/Supabase realtime → fan-out to Campus Security, Anti-Ragging Committee, Trusted Contacts, Counselor.
- [ ] Push notification to responders (FCM topics / tokens).
- [ ] "Call Campus Security" direct-dial CTA.
- [ ] Offline handling + retry queue.

## Phase 5 — Report Incident _(Week 4–5)_
- [ ] Category picker (Ragging, Harassment, Bullying, Sexual Harassment, Cyberbullying, Other).
- [ ] Report type: Anonymous vs. named, with confidentiality notice.
- [ ] Details form + evidence upload (`image_picker` → Storage).
- [ ] Submit → create a case record; generate tracking reference.
- [ ] **My Cases**: status timeline (Submitted → Under Review → Resolved).

## Phase 6 — Guidance & Map _(Week 5–6)_
- [ ] Freshers' Guide: rights, rules, anti-ragging policy, facilities, hostel, clubs, library (content as bundled JSON/CMS — works offline).
- [ ] Campus Map with `flutter_map` + OSM, colored pins & legend (You Are Here, Security, Medical, Counselor, Hostels, Bus Stop, Lecture Halls).
- [ ] "Talk to Counselor": start confidential chat / request callback.
- [ ] Resources & Safe Friends screens.

## Phase 7 — Notifications & Notices _(Week 6)_
- [ ] Notices feed (campus announcements, alerts).
- [ ] FCM push for new notices and case updates.

## Phase 8 — Admin / Responder side _(Week 7, optional)_
- [ ] Lightweight web dashboard (Flutter Web or React) for Security / Anti-Ragging Committee to receive SOS + triage reports.

## Phase 9 — Hardening & Launch _(Week 8)_
- [ ] Accessibility (font scaling, contrast), Sinhala/Tamil/English localisation.
- [ ] Security review (rules, PII handling, confidential reports).
- [ ] QA on real devices; battery/permission edge cases.
- [ ] Build & distribute: Android APK/Play Store; Flutter Web on Firebase Hosting/Vercel; iOS if Apple account available.

---

## Feature → Screen → Data map

| Feature | Screen | Backend collection/table | Realtime? |
|---------|--------|--------------------------|-----------|
| SOS alert | `sos` | `sos_events` | ✅ fan-out |
| Report | `report` + `cases` | `reports` / `cases` | on update |
| Contacts | `home` | `contacts` (static/seed) | — |
| Notices | `notices` | `notices` | push |
| Guide | `guide` | bundled JSON / `guide_articles` | — |
| Map pins | `map` | `campus_places` (geo) | — |
| Auth/profile | `profile` | `users` | — |

## Cost summary
| Item | Cost |
|------|------|
| Flutter, flutter_map, OSM, all packages | Free |
| Firebase Spark / Supabase free tier | Free (pilot scale) |
| FCM push | Free |
| Phone calls (`tel:` dialer) | Free |
| Android APK / direct distribution | Free |
| Google Play publishing | $25 one-time (optional) |
| iOS App Store publishing | $99/yr (optional) |
| SMS/voice gateway (Twilio) | Paid (only if auto-SMS wanted — not required) |
