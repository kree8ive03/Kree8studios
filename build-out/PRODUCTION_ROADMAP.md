# Kree8studios — Production Roadmap

**Document version:** 1.0
**Last updated:** 13 May 2026
**Author:** Studio / Claude

---

## Where we are today

A 15-page static HTML prototype with every design decision locked, every page content-complete to first-draft, and prototype-level interactions working. The site is internally consistent, uses real photography and video, and reads at the same craft level as competent agency sites on the open web.

**Honest position against the top tier:** 7.4 / 10. The brand work and editorial scoring are 9.0; the motion stack and production technical foundation are the gap.

---

## Where we need to go

A production Next.js 15 site on a real domain, served from Vercel, content managed in Sanity, video hosted on Mux, intake form wired to Notion via Resend, analytics in Plausible/Fathom, accessible, fast, monitored.

**Estimated effort:** 8–12 weeks for one senior full-stack with motion-design comfort. Less if split across the network — say 4–6 weeks with two devs and the founder doing content + QA.

---

## The five phases

### Phase 1 · Content finalization
*Estimate: 1–2 weeks · mostly studio-side work*

- [ ] Decide and lock Foundation Pack pricing for real (the ₦850K / ₦1.2M / ₦1.8M tiers were placeholders to demonstrate the design pattern)
- [ ] Approve all copy across all 15 pages
- [ ] Decide what stays and what gets cut before launch (`/providers` is built; confirm activation. More case studies? Sound work?)
- [ ] Write 3–4 real journal essays (the 6 listed are titles with synthetic excerpts; only the first essay is real long-form copy)
- [ ] Source or shoot real photography for any remaining gaps
- [ ] Get real testimonials in writing from Dorcas (Dee Cooks) and the Penchant founder — the case study quotes need real attribution
- [ ] Final pass on founder name display (Kelechi Nwachukwu now confirmed on studio + journal author block)
- [ ] Decide what to do about empty pillars: Community (zero posts), Sound (no case studies)

### Phase 2 · Technical migration to Next.js
*Estimate: 3–4 weeks · dev-led*

- [ ] Set up Next.js 15 + TypeScript + Tailwind v4 + App Router
- [ ] Import `design-tokens.json` into Tailwind config + emit `tokens.css` via `@theme`
- [ ] Componentize: shared Nav, Footer, Marquee, MagneticButton, CaseCard, JournalCard, Filter primitives, FloatingLabelInput, HorizontalPin, CustomCursor, MediaFrame
- [ ] Migrate each page: `/` `/foundation-pack` `/services` `/services/sound` `/services/frame` `/services/visual` `/work` `/work/[slug]` `/studio` `/journal` `/journal/[slug]` `/start` `/contact` `/providers`
- [ ] Sanity Studio setup: schemas for Project, JournalPost, Division, PageBlock, FoundationPackTier, ProviderRole
- [ ] Migrate existing content from prototype into Sanity
- [ ] Mux setup for video hosting — replaces direct MP4 serving; gives adaptive bitrate + posters + signed playback
- [ ] `next/image` for all static images with proper srcset + AVIF/WebP + LCP optimisation
- [ ] `next-themes` for the dark/light toggle (already wired in UI)
- [ ] Lighthouse target: 90+ across Performance, Accessibility, Best Practices, SEO

### Phase 3 · Motion stack
*Estimate: 2–3 weeks · dev with motion comfort*

- [ ] Lenis smooth scroll integration — the Cuberto baseline
- [ ] Motion (the new Framer) or GSAP for choreography
- [ ] Custom cursor component with skew on velocity + contextual `data-cursor` states (`view`, `drag`, `action`, `read`)
- [ ] Magnetic CTA component with real physics: proximity detection (80px / 50px / 100px tiers), spring snap-back, sub-element parallax (0.3× / 0.15×)
- [ ] WebGL via Three.js or `curtains.js` for image distortion on: founder portrait, case study covers, journal grid covers
- [ ] FLIP shared-element transition from journal index card → article hero
- [ ] Curtain page transitions between internal routes (Violet Core sheet sweep)
- [ ] Reading-progress sync to Lenis events on article pages
- [ ] `prefers-reduced-motion` audit on every motion surface

### Phase 4 · Backend & integrations
*Estimate: 1–2 weeks · dev-led*

- [ ] Form submit endpoint (Vercel function or Edge function)
- [ ] Notion API integration for the Intake database — one row per brief
- [ ] Resend integration for SLA-timer email triggers (within 4 hours of submit)
- [ ] Newsletter: ConvertKit, Mailchimp, or Resend Audiences
- [ ] Rate limiting on the form submit (Upstash Redis or Vercel KV)
- [ ] Honeypot + Cloudflare Turnstile for bot protection
- [ ] Idempotency key on submit (uuid v4)
- [ ] 4-hour SLA timer: backend cron that fires the alert if no human response logged
- [ ] BroadcastChannel cross-tab sync for the intake form (started but not finished in prototype)

### Phase 5 · Launch checklist
*Estimate: 1–2 weeks · dev + founder*

**Domain & hosting**
- [ ] Domain registration: kree8studios.com
- [ ] DNS configuration (A, AAAA, MX, TXT records)
- [ ] Vercel deployment + preview branches per PR
- [ ] SSL automatic via Vercel

**Email deliverability**
- [ ] SPF record on the sending domain
- [ ] DKIM key generation + record
- [ ] DMARC policy (start `p=quarantine`, escalate to `p=reject` after 30 days clean)
- [ ] hello@kree8studios.com mailbox set up + tested

**Legal**
- [ ] Privacy Policy reviewed by counsel (current build uses a defensible starter template — needs legal sign-off for Nigeria + EU exposure)
- [ ] Terms of Service reviewed by counsel
- [ ] Cookie consent if serving EU users — yes, you'll have EU users

**SEO & social**
- [ ] Sitemap.xml + robots.txt
- [ ] Open Graph images per page (1200×630)
- [ ] Twitter card metadata
- [ ] Schema.org JSON-LD: Organization, BreadcrumbList, Article on journal posts, FAQPage on Foundation Pack
- [ ] Favicon set: favicon.ico, favicon-32, apple-touch-icon-180, manifest.json
- [ ] Canonical URLs

**Observability**
- [ ] Analytics: Plausible or Fathom (privacy-respecting) or GA4
- [ ] Error monitoring: Sentry
- [ ] Uptime monitoring: Better Stack or UptimeRobot
- [ ] Performance: Vercel Speed Insights

**QA**
- [ ] Real-device testing: iPhone (current + 2 prior), iPad, Android (Samsung + Pixel), MacBook, Windows laptop, external 27" monitor
- [ ] Cross-browser: Chrome, Safari (push hard — Safari breaks more often than the others), Firefox, Edge
- [ ] Accessibility audit: axe DevTools + manual keyboard-only walk-through + VoiceOver test
- [ ] Form delivery test from 5 different email providers
- [ ] WhatsApp deeplink test on iOS + Android

**Error pages**
- [ ] 404 page (built in prototype)
- [ ] 500 error boundary

**Launch sequence**
- [ ] Soft launch to a private list of 5–10 people
- [ ] Fix what comes back (allow 1 week)
- [ ] Public launch — pin first journal essay to the same day
- [ ] Press kit / launch announcement on LinkedIn + Instagram
- [ ] Watch logs hard for the first 72 hours

---

## Recommended order

**If runway is tight:** Phase 1 → Phase 2 → Phase 4 → Phase 5 → Phase 3 as a post-launch upgrade

The motion polish is the only phase a paying client wouldn't notice the absence of in week one. Real content depth, working backend, and a deployed site will gate the launch; WebGL ripples on the founder portrait will not.

**If runway is healthy:** Sequential 1 → 5. The motion stack rewards visitors who've already converted by deepening the "this is a serious studio" feeling. Worth doing if you can afford the three weeks.

---

## Out-of-scope of the prototype (and intentionally so)

These were called out in the design brief but explicitly deferred — they are production work, not prototype work:

- WebGL image distortion (all surfaces)
- Lenis smooth scroll
- Custom cursor with skew + contextual states (basic version exists)
- Magnetic CTAs with real physics (`data-magnetic` hooks present)
- FLIP shared-element transitions (journal index → article)
- Curtain page transitions
- BroadcastChannel cross-tab sync (intake form)
- Idempotency keys
- Honeypot rate-limiting on the server
- Real-time SLA timer (currently a fake 1.1s simulated submit)

---

## My honest recommendation

Phases 1, 2, and 4 are the launch-blocking work. Together that's 5–8 weeks of focused effort. Phase 5 is the launch event itself, 1–2 weeks. Phase 3 is the polish that takes the site from "very good agency" to "top-tier agency" — schedule it for month 4 post-launch, when you've shipped the first 2 client projects on the new site and have evidence the motion polish is worth the investment.

The prototype is at the point where every further hour spent on the static HTML is an hour not spent on real launch work. Migrate.
