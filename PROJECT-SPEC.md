# New brand website — prompt summary

Source prompt doc shared by Success 2026-12-24:
https://docs.google.com/document/d/1zOt5uH7_KytpRSLKYi6xax_E9CcpTOpZoA0_sShGHGU/edit?usp=sharing

Reference site:
https://www.litbeaconmedia.org/editorial (and whole LitBeacon site)

Status: DO NOT START BUILDING yet. Success will share the brand name to use first.
Working title in prompt: "BOOK RADIO" — "Where Authors, Stories & Readers Connect"

## Vision
Global literary broadcasting platform: premium international radio network + literary magazine + podcast platform + streaming service. Authors on live radio/video, readers discover books/authors, live + on-demand listening, publishers promote, hosts manage shows, follows, book submissions, events, central admin.

## Primary areas (21)
Home, Live Radio, Live Video, Shows, Schedule, Authors, Books, Podcasts/Episodes, Events, Literary News, Book Clubs, For Authors, For Publishers, Membership, About, Contact, User Dashboard, Host Dashboard, Author Dashboard, Publisher Dashboard, Admin Dashboard.

Nav: HOME LIVE SHOWS AUTHORS BOOKS EPISODES EVENTS BOOK CLUBS FOR AUTHORS FOR PUBLISHERS; right SEARCH LOGIN SIGN UP; prominent LISTEN LIVE. Mobile bottom nav Home|Live|Discover|Library|Profile. Persistent live player.

## Homepage hero
BOOK RADIO / Where Authors, Stories & Readers Connect. Current program/host/guest, artwork, LIVE indicator, listener count, animated waveform, play. CTAs LISTEN LIVE / EXPLORE SHOWS (also EXPLORE AUTHORS in copy section). Literary/radio background: books, microphones, studio, author photography, subtle waveform.

## Key systems in prompt
- 24/7 live radio: scheduled/pre-recorded/automated/live, failover to backup, stream health, now-playing metadata, HLS/Icecast/RTMP-SRT, CDN (app server not handling media traffic)
- Persistent player: play/pause/volume/mute/waveform/program/host/guest/book/logo/LIVE/listeners/share/favorite
- Live video: interviews, launches, panels, readings, workshops, festivals; chat, reactions, viewer count, adaptive bitrate
- Now Playing component; 12 example shows (Author Spotlight, The Book Talk, Literary Conversations, New Release Hour, Publisher's Corner, Behind the Book, Writers' Room, Book Club Live, Poetry Hour, Children's Story Hour, Global Author Hour, The Publishing Desk)
- Scheduling engine w/ timezones, recurrence, conflicts, reminders/countdowns
- Author directory + profiles + follow + filters; Book directory (never fabricate ISBN/publisher/awards/reviews)
- On-demand library, podcast RSS, transcripts w/ review workflow
- Global search w/ autocomplete, typo tolerance
- Accounts (email/Google/Apple), user/author/publisher/host dashboards, author submission workflow Submitted→Under Review→Approved→Scheduled→Published, book submission form
- Live chat moderation, community, events, book clubs, notifications (email/push/in-app)
- Membership tiers Free/Premium/Author/Publisher; payments Stripe/Paystack, multi-currency, never store raw cards
- Advertising, analytics, enterprise admin dashboard, RBAC (Visitor→Super Admin, enforced server-side)
- PostgreSQL normalized schema, modular /api/v1, object storage→processing→CDN media pipeline, Redis/queues, security, copyright/rights workflow, privacy/GDPR, SEO schema, i18n/RTL-ready, mobile-first, performance, accessibility, design system
- Newsletter, social sharing, transactional email, observability, backups/DR, testing, dev→staging→prod, deployment docs
- Demo data: 10 authors, 15 books, 8 programs, 20 episodes, 5 events, 5 hosts, example live broadcast — clearly marked demo, no fabricated claims about real people
- Admin content editor without code changes; future expansion extensible, not built now
- Critical rule: not just frontend mockups; functional where credentials available, clean integration layer + env vars otherwise; no fake functionality

## Visual identity (from prompt)
BOOKS + RADIO + TECHNOLOGY + TRUST + GLOBAL COMMUNITY. Premium editorial typography, deep navy/charcoal, warm gold accents, cream/white, professional photography, subtle waveform animation, book-cover grids, elegant cards, modern radio controls. Avoid excessive gradients, childish graphics, generic SaaS.

## Success's own direction (voice, 2026-12-24)
- Something really, really good, charming, realistic, engaging — not obviously AI-built
- Authors/people he recommends it to should love the work when they visit
- No color palette of his own; trusts Muse to propose something astonishing (prompt palette above is a starting point to elevate)
- Wait for brand name before starting
