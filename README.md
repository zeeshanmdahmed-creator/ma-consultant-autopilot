# MA Consultant and Services — Business Autopilot

Design + execution autopilot for MA Consultant and Services, Hyderabad: chat answering design & execution questions, lead qualification, estimate-range calculator, lead dashboard, message templates, knowledge base, SOP and settings — one self-contained `index.html`, no build step.

**Live:** https://zeeshanmdahmed-creator.github.io/ma-consultant-autopilot/
**Repo:** https://github.com/zeeshanmdahmed-creator/ma-consultant-autopilot

## What's inside
- **Chat autopilot** — 45-question keyword knowledge base (floor plan, elevation, interior, 2D/3D, BOQ, approval support; cost/sq ft range, timeline, materials, labour, supervision, quality, payment stages), suggested chips, human-handoff fallback instead of guessing.
- **Lead qualification** — in-chat flow + form: name, phone/WhatsApp, location, plot size, facing, floors, design/execution/both, budget, timeline, site-visit date. Saves lead, generates a `wa.me` deep link with prefilled summary (official number set in Settings — empty by default, never invented).
- **Estimate range calculator** — area/floor × floors × package (economical/premium/luxury), design-only vs execution vs both. Rates are **EDITABLE PLACEHOLDER RATES — BOSS APPROVAL REQUIRED**, editable in Settings, with a clear "range, not final quote" disclaimer.
- **Dashboard** — localStorage leads, hot/warm/cold scoring, status (new/contacted/visit/quoted/won/lost), conversation summary, Day 1/3/7 follow-ups, search/filter, CSV export, delete.
- **Templates** — WhatsApp (greeting, qualification, estimate, site visit, follow-up Day 1/3/7, quotation, payment reminder), Instagram/Facebook DM scripts, copy buttons.
- **Knowledge Base** — searchable 45 Q&A (also `KNOWLEDGE-BASE.md`).
- **SOP** — boss/Zeeshan roles, handoff rules, SLAs (also `SOP.md`).
- **Settings** — WhatsApp number, areas served, placeholder rates; saved in localStorage.

## Deployment (done)
GitHub Pages from `main` branch root. To update: edit `index.html`, push to `main`, Pages redeploys automatically. No server, no cost.

## Honest automation options & costs
| Channel | Option | Cost | Reality |
|---|---|---|---|
| Website chat | This page (GitHub Pages) | Free | Works now; leads stored per-device (localStorage) |
| WhatsApp | WhatsApp Business **app** + manual templates/quick replies, catalogue, greeting/away messages | Free | Manual sending; best starting point. `wa.me` links in this app open prefilled chats |
| WhatsApp | WhatsApp Business **Platform/API** via a provider (e.g. Meta direct or BSPs) | Paid — per-conversation pricing + provider fees; template approval; needs official number, business verification, payment method | True 24×7 auto-replies, multi-agent inbox, CRM. Only after boss approves number + budget. Prices change — check provider/Meta pricing before committing |
| Instagram/Facebook | Meta Business Suite saved replies + FAQ automation | Free (basic) | Limited auto-replies inside Meta tools |
| Instagram/Facebook | Third-party DM automation tools | Paid subscriptions | More flows; check Meta policy compliance; avoid tools asking for passwords |

**Not claimed:** this page does not auto-reply inside WhatsApp/Instagram by itself — that requires the API/provider route above. It gives instant answers on the website, qualifies leads, and generates ready-to-send WhatsApp summaries.

## Boss approval checklist (before client use)
1. Official WhatsApp number → enter in Settings.
2. Real rates/packages → replace placeholder rates in Settings.
3. Areas served in Hyderabad.
4. Payment-stage percentages & terms for quotations.
5. Design fee scope, site-visit charge policy, warranty wording.

## Next steps
1. Boss approves checklist above; Zeeshan updates Settings.
2. Put the live link in Instagram/Facebook bio, WhatsApp catalogue/status, visiting card QR.
3. Use WhatsApp Business app quick replies from `TEMPLATES.md` daily; follow SOP.
4. When lead volume justifies it: WhatsApp Business Platform/API provider + shared CRM/backend so leads sync across devices (localStorage is per-device today).
5. Add project photos/testimonials and a custom domain when ready.

## Files
- `index.html` — complete app (self-contained CSS/JS)
- `SOP.md`, `TEMPLATES.md`, `KNOWLEDGE-BASE.md` — operations docs
- `MA-Consultant-Autopilot-Boss-Presentation.pdf` — boss presentation
- `screenshots/` — desktop + mobile verification screenshots
