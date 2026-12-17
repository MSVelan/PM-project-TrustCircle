# TrustCircle

**Nannies your neighbours trust.** A community-backed, managed nanny service for working parents in India's gated communities, starting in Hyderabad.

> A product management case study covering customer research, competitive strategy, a business model that changed twice on the evidence, a 31-screen prototype, a gated pilot plan and a risk and compliance review.
>
> **Status:** pre-pilot proposal, seeking feedback. Key claims are tagged as *sourced* or *assumed* in the [evidence ledger](#what-is-proven-and-what-is-not).

*"Nanny" and "caregiver" are used interchangeably.*

**Timeline:** [Start and end dates] · **Tools:** [Tools used]

<p align="center">
  <img src="prototype/screens_png/parent/P04_shortlist.png" alt="Parent app: nanny shortlist" width="30%">
  <img src="prototype/screens_png/parent/P05_profile.png" alt="Parent app: nanny profile" width="30%">
  <img src="prototype/screens_png/parent/P10_visit_otp.png" alt="Parent app: home visit arrival code" width="30%">
</p>

**Explore:** [Pitch deck (PowerPoint)](deck/TrustCircle_Pitch_Deck_final.pptx) · [Pitch deck (HTML, download to view)](deck/TrustCircle_Pitch_Deck_Final.html) · [Business case](docs/current/TrustCircle%20Product%20Strategy%20and%20Business%20Case.pdf) · [Prototype screens](prototype/screens_png) · [Prototype walkthrough (1:08)](prototype/media/TrustCircle_Promo_68s_v4.mp4) · [Competitor analysis](docs/competitor-analysis/TrustCircle_Competitor_Analysis.docx)

## Contents

- [TrustCircle](#trustcircle)
  - [Contents](#contents)
  - [At a glance](#at-a-glance)
  - [The problem](#the-problem)
  - [The solution](#the-solution)
  - [How the strategy evolved](#how-the-strategy-evolved)
  - [Market and competition](#market-and-competition)
  - [Business model](#business-model)
  - [Product](#product)
  - [Go-to-market and pilot](#go-to-market-and-pilot)
  - [Risks and compliance](#risks-and-compliance)
  - [Key product decisions and trade-offs](#key-product-decisions-and-trade-offs)
  - [What is proven and what is not](#what-is-proven-and-what-is-not)
  - [What we'd test first](#what-wed-test-first)
  - [What is where](#what-is-where)
  - [Team](#team)

---

## At a glance

| | |
|---|---|
| **Problem** | Parents who need long-term childcare hire through informal referrals, with no consistent way to verify a caregiver and no support after hiring. |
| **Customer** | Working and single parents of children aged 0–12 who need recurring care. Launch wedge: gated communities. |
| **Solution** | Find → Verify → Trial → Hire → Support. Neighbour vouches, independent checks, a stepped trial and ongoing service after placement. |
| **Model** | Parent-funded managed service at ₹24,000/month (before GST). Caregivers pay nothing and are trained free. |
| **Moat (hypothesis)** | A per-society trust graph (neighbour vouches checked against resident lists), which a verification-only competitor can't copy quickly. |
| **North star** | 6-month retained placements: matches still active six months after placement. |
| **Next step** | 4-week concierge test, then a 6-month pilot in 2–3 societies with 30–50 households. |

---

## The problem

Parents want to hand a child to someone they can trust. The main tool many have is a neighbour's recommendation.

**Parent survey (n = 133)**

| What parents told us | Result |
|---|---|
| Found it difficult to arrange extra childcare | 78% |
| Cited trust as a barrier | 62% (cost was 26%) |
| Went to family or friends first | 55% |
| Rate recommendations from trusted people 4–5 out of 5 | 87% |
| Want a background check before booking | 79% |
| Want ID verification | 77% |
| Would find a trusted-recommendation service very or extremely useful | 64% |

**The insight that shaped everything:** trust beats cost as a barrier by more than 2 to 1. That is why verification, vouches and trials are "must-have" features, and why pricing is treated as an open risk.

## The solution

```mermaid
flowchart LR
  A[Parent: 7-question intake] --> B[Shortlist of 3 within 48h]
  B --> C[Video call]
  C --> D[Free 1-hour home visit<br/>+ 4-digit arrival code]
  D --> E[7-day trial]
  E --> F[Hire]
  F --> G[Check-ins day 7, 30, monthly<br/>Replacement + backup care]
```

```mermaid
flowchart LR
  N1[Register free] --> N2[Assess] --> N3[Train] --> N4[Verify] --> N5[Go live] --> N6[Matched] --> N7[Work + support]
```

**The trust stack**

- **Independent checks (planned):** ID, address and reference checks through a third-party provider, plus criminal or court record checks only where they can be lawfully obtained. The exact scope depends on vendor quotes and legal review. Results are shown with dates ("In review" while pending), and TrustCircle advertises only checks it actually runs.
- **Neighbour vouches:** each voucher is matched against the society's resident list; their flat number is never shown to other families.
- **Stepped risk reduction:** video call, then a home visit gated by a 4-digit code shown only once the parent sees the nanny at the door, then a 7-day trial.
- **Training that means something:** no "TrustCircle trained" badge until the nanny completes modules (childcare basics, first aid and CPR, child safety under the Protection of Children from Sexual Offences (POCSO) Act, hygiene, app and rules) and passes the final test.
- **Safeguarding:** suspected incidents go through a written escalation process. Where POCSO reporting applies, authorities are notified. An internal inquiry never replaces a legal report.
- **Privacy by design:** store check results and dates, not ID documents; collect only the child's age band and care needs; reveal addresses only for confirmed visits.

## How the strategy evolved

The business model changed twice because of what the research and competitor work showed.

| Version | Concept | Why it changed |
|---|---|---|
| **1. On-demand babysitting marketplace** | "Snabbit for childcare": 15% commission on ~₹800 bookings, parents of children aged 4–12 | Market research showed "very few people backed" last-minute babysitting. Occasional use means low frequency, weak retention and high re-acquisition cost. Signalling a Snabbit-style roadmap also invites well-funded fast-followers. |
| **2. Recurring nanny placement** | ₹6,999 placement fee + ₹1,499/month membership + nanny training fee repaid from salary | Recurring care is the larger need. A one-time fee, though, ties revenue to an introduction rather than ongoing value, and salary-repaid training adds nanny-side friction and collection risk. |
| **3. Managed service (current)** | ₹24,000/month; TrustCircle pays caregivers fixed tier payouts; free training; ₹0 caregiver fees | Monthly revenue is tied to ongoing value (payouts, leave and dispute support, re-verification, replacement). It also gives both sides a reason to stay on the platform. |

## Market and competition

**Sizing (all conversion rates are planning assumptions, not survey or census data)**

| | Households | Annualised billings at ₹2.88 lakh/household |
|---|---|---|
| TAM: recurring-nanny households in pilot cities | 100,000 | ₹2,880 cr |
| SAM: reachable gated communities (20% of TAM) | 20,000 | ₹576 cr |
| SOM: 5% of TAM / 25% of SAM | 5,000 | ₹144 cr (≈ ₹36 cr gross spread at ₹6,000/month) |

A separate bottom-up check for Hyderabad starts from [35.91 lakh residential units](https://www.deccanchronicle.com/southern-states/telangana/state-population-estimated-at-42-cr-plus-and-hyd-cure-region-at-142-cr-1963135) in the core urban region (preliminary 2026 Census house-listing figure) and narrows by assumption to ~32,400 households who need full-day care and can afford it.

**Competitive landscape (four arenas)**

| Arena | Examples | Their trust approach | Takeaway |
|---|---|---|---|
| Direct | Nanny app, BookMyBai, Broomees, local agencies | Tiered checks, document verification, vetted managed packages, or agency-level vetting that varies | Verification alone is replicable. BookMyBai has a decade of brand and supply. Local agencies have reach but inconsistent trust. |
| Substitutes | Daycare chains (KLAY, Footprints), informal networks | Licensed centres; personal trust with no formal checks | Informal networks (~90% of hiring, an unvalidated team estimate) are the real baseline competitor: free and frictionless. |
| Adjacent | Snabbit, Urban Company InstaHelp, Care24 | Platform-vetted workers | Capital and supply density. Could enter childcare within 6–12 months. |
| Global benchmarks | UrbanSitter, Bubble, Care.com | Social-graph referrals vs. self-reported vetting | Supports the community-graph idea. In 2019, around a Wall Street Journal investigation, Care.com [removed 46,594 day-care centre listings](https://www.engadget.com/2019/03/31/care-com-pulls-47000-daycare-listings) (about 72% of them by the Journal's count, 45% by the company's). Safety claims that aren't backed by checks are a serious liability. |

**Positioning:** *For working and single parents who need dependable long-term childcare, TrustCircle is a community-backed nanny placement service that finds and retains suitable caregivers through consistent verification, trial sessions and ongoing support. Unlike informal referrals or conventional agencies, it combines recommendations from trusted local communities with standardised checks and support after placement.*

**Why a society-by-society launch:** a city-wide launch has a severe two-sided cold start. A gated community concentrates target families (one visit reaches many), makes resident-list-checked vouches possible, and builds a trust graph that is hard to copy.

## Business model

**Primary model: parent-funded managed service**

| | |
|---|---|
| Parent fee | ₹24,000/month before GST for one full-day nanny (8 hrs/day, 6 days/week) |
| Caregiver payout | Fixed tiers: ₹15,000 / ₹18,000 / ₹21,000 per month |
| Caregiver fees | ₹0. No commissions, no registration or placement fees. Training is free. |

| Tier | Payout | Gross spread per household per month | Margin |
|---|---|---|---|
| 1 | ₹15,000 | ₹9,000 | 37.5% |
| 2 (reference case) | ₹18,000 | ₹6,000 | 25.0% |
| 3 | ₹21,000 | ₹3,000 | 12.5% |

**Break-even at ₹1,00,000/month fixed cost:** 50 households at ₹2,000 monthly contribution, 34 at ₹3,000, 25 at ₹4,000.

**The number that worries us most:** if 18% GST applies and the ₹24,000 is GST-inclusive, pre-tax revenue falls to about ₹20,339 and the Tier 2 spread drops from ₹6,000 to about ₹2,339. So the price is quoted before GST, pending tax advice. Variable costs (verification, support, replacement, acquisition) are not yet measured, so these are spreads, not profit.

**Earlier model, kept as a fallback:** ₹6,999 placement fee (₹3,499 contribution after ₹3,500 of sourcing, checks and trial cost) plus an optional ₹1,499/month membership (₹1,149 contribution). At 70% uptake and ₹8,000 assumed CAC, payback is about 5.6 months, with break-even at about 94 households (lean) to 187 (with a team).

## Product

- **Prototype:** 31 screens ([17 parent](prototype/screens_png/parent), [14 nanny](prototype/screens_png/nanny)), two boards ([parent](prototype/boards/Parent_App_Board.svg), [caregiver](prototype/boards/Caregiver_App_Board.svg)) and a [walkthrough video](prototype/media/TrustCircle_Promo_68s_v4.mp4).
- **MVP principle:** *manual process comes before automation.* Phase 0 runs on WhatsApp, forms, a spreadsheet and UPI links. Software gets built only once demand and costs are proven.
- **Architecture:** WhatsApp Business (Cloud API) as the front door; mobile web in Telugu, Hindi and English with nothing to download; an operations dashboard; Razorpay UPI links; a third-party verification provider; external meeting links for video.

**Prioritisation (MoSCoW)**

| Priority | What |
|---|---|
| Must | Verification and vouches; nanny assessment and training; shortlist, profiles, video call, home visit and trial; agreement and payments; check-ins, issue reporting and replacement; operations dashboard; manual backup care |
| Should | Subscription billing, in-app backup booking, reviews and referrals (after trust and demand are proven) |
| Later | Matching algorithm, verification automation, analytics, payroll (need data and legal clearance); babysitting, elder care, after-school care, new cities |

**Deliberately left out of the MVP:** in-app video (costly; meeting links are enough), automated billing and check-ins (support cost must be known before pricing is changed), matching algorithm (needs historical data), payroll (needs legal clearance), and last-minute babysitting (a different business with different economics).

## Go-to-market and pilot

**Acquisition**

| Side | Channels | What we'd measure |
|---|---|---|
| Parents | Residents' welfare association (RWA) committees, society WhatsApp groups (7-question intake link), neighbour vouches, prototype walkthroughs, later referral rewards | Societies agreed, requests per week, confirmed vouches per society by week 3 |
| Nannies | Community referrals, training institutes, nanny networks, placement agencies held to the same verification standard, word of mouth | Qualified registrations, training enrolments, assessment completion, referral-to-placement conversion |

**Plan**

1. **Pre-pilot:** 30+ parent and 20+ nanny interviews, vendor quotes for training and verification, legal and CA review.
2. **Phase 0, concierge test (4 weeks, 1–2 societies):** the team runs intake, shortlists, vouches, verification, trials, payments and check-ins by hand.
3. **Phase 1, 6-month pilot (2–3 societies, 30–50 households):** build the web app, operations dashboard and WhatsApp automation; test pricing, retention, replacement and backup care.
4. **Scale (months 11–15):** about 130–190 active households in Hyderabad, only if each new society repeats the results.

**Go / no-go gates (minimum to continue)**

| Gate | Pass mark |
|---|---|
| Vouch (week 3) | 5+ nannies with 2+ confirmed vouches each, where available |
| Trial (day 30) | 12+ requests and 4+ completed trials |
| Payment (day 30) | 3+ families pay |
| Training | First batch completes the programme and is assessed |
| Month 2 retention | 50%+ of first subscribers renew into month 2 |

**Stop rules:** fewer than 2 paying families means rethink price, model or segment. More than half refusing the upfront price means test a different pricing structure. Trained nannies not getting placed means pause new training batches and find out why.

**Pilot targets (what success looks like, set higher than the gates):** shortlist within 48 hours, match within 7 days, 60%+ of trials become placements, 85% of placements active at 3 months and 75% at 6 months, family satisfaction 4/5 or higher.

*Note: the gates were written for the placement-fee model. They carry over to the managed service by treating "pays" as "pays the first monthly fee". Locking one pricing model before Phase 0 is the first pre-pilot decision.*

## Risks and compliance

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Child-safety incident | Medium | Very high | Independent checks, trials, check-ins, written safeguarding process. Checks reduce risk but cannot guarantee safety, and the product says so. |
| Not enough nannies | High | High | Referrals, training institutes, caregiver networks, vetted agencies. Confirm family demand before training large batches. |
| Families and nannies bypass the platform | High | High | Keep earning the margin: on-time payouts, leave and dispute support, re-verification, replacement, backup care. Contact blocks are easy to defeat and non-circumvention clauses can't be assumed enforceable. |
| Legal, tax and caregiver classification | Medium | High | Legal and CA review before launch: caregiver status, labour rules, insurance, aggregator obligations, GST. |
| Children's data privacy | Medium | High | Design for the Digital Personal Data Protection (DPDP) Act: minimum data, logged consent, restricted access, legal advice before collecting any child's data. |
| Costs above estimates | Medium | High | Track sourcing, verification, support, replacement and backup costs separately; watch tier mix monthly. |

Also tracked: replacement costs (explicit eligibility rules and limits), slow or costly verification (vendor quotes first), fake vouches (resident-list matching), and WhatsApp dependency (own database, backup channel).

## Key product decisions and trade-offs

1. **Recurring nanny care over on-demand babysitting.** *Chose* the larger, stickier need. *Gave up* an unoccupied niche and faster transaction velocity.
2. **Managed service over commission or one-time placement fee.** *Chose* revenue tied to ongoing value and zero fees for caregivers. *Gave up* low-touch marketplace economics and took on payout, labour-classification and GST exposure. It also requires proving families will pay a premium over free informal options.
3. **Gated communities over a broad urban launch.** *Chose* density, resident-checked vouches and a defensible trust graph. *Gave up* city-wide scale and independence from RWA approvals.
4. **Independent checks and stepped trials over fast booking.** *Chose* the trust the survey says parents need, and the lesson of Care.com. *Gave up* same-day supply and lower verification costs. Pending checks show "In review", and unvouched nannies show as "Provisional".
5. **Manual concierge and a WhatsApp-first MVP over a native app.** *Chose* to learn willingness to pay and real support cost cheaply. *Gave up* a polished app at launch and per-household efficiency during the pilot.
6. **Retention through service over contact restrictions.** *Chose* to make TrustCircle worth staying on. *Gave up* simple technical lock-in, so margin must be earned continuously.

## What is proven and what is not

| | Sourced | Assumed or untested |
|---|---|---|
| **Customer problem** | n = 133 parent survey (percentages above) | **[CONFIRM: number of parent and nanny interviews completed]** (30+ parent and 20+ nanny planned). The nanny persona is an assumption. The ~90% informal-hiring figure is a team estimate. |
| **Market size** | [35.91 lakh Hyderabad residential units](https://www.deccanchronicle.com/southern-states/telangana/state-population-estimated-at-42-cr-plus-and-hyd-cure-region-at-142-cr-1963135) (preliminary). India pre-school and daycare market of USD 5.1–5.6B (covers daycare, not babysitting). | Every conversion rate and the 100,000 / 20,000 / 5,000 household counts. |
| **Pricing and economics** | Nothing. The survey does not prove willingness to pay. | ₹24,000/month (30–50% above first-year agency benchmarks), tier payouts, CAC, support and replacement costs. |
| **Competitors** | Public funding, scale and press (e.g. Snabbit funding, Urban Company bookings, the Care.com investigation) | Organised-market share estimates, competitor pricing from marketing material |

The pilot is designed around the weakest rows: it tests willingness to pay, nanny supply and real service cost before any large build.

## What we'd test first

1. **Price:** run the parent interviews and test reactions to ₹24,000/month against ₹6,999 plus ₹1,499/month.
2. **Nanny pay:** run the nanny interviews and test whether ₹15,000–₹21,000 attracts the nannies we need.
3. **Legal and tax:** close the review, especially caregiver classification and GST, because GST alone could cut the reference spread by more than half.
4. **Pricing model:** lock one for the pilot and make the gates match it.
5. **Phase 0:** run it by hand in 1–2 societies and hold the line on the stop rules.

## What is where

| Folder | Contents |
|---|---|
| [`deck/`](deck) | Pitch deck (HTML and PowerPoint) |
| [`docs/current/`](docs/current) | Current product strategy, vision and business case |
| [`docs/competitor-analysis/`](docs/competitor-analysis) | Competitor analysis |
| [`docs/earlier-versions/`](docs/earlier-versions) | Lean canvas, business model canvas, market needs and product-market fit work |
| [`prototype/boards/`](prototype/boards) | Parent and caregiver app boards |
| [`prototype/screens_png/`](prototype/screens_png) | Parent and nanny screens |
| [`prototype/media/`](prototype/media) | Walkthrough video |
| [`research/interview-pics/`](research/interview-pics) | Interview photos |

## Team

- **Muthiah Sivavelan S** · [LinkedIn](https://www.linkedin.com/in/muthiahsivavelan/)
- **Sanjana V** · [LinkedIn](https://www.linkedin.com/in/sanjana-cse/)
- **Pavan Kumar Ponnaganti** . [LinkedIn](https://www.linkedin.com/in/pavan-kumar-ponnaganti-b0a5b91bb/)

*Portfolio project. Figures marked as assumptions are estimates to be validated, not forecasts.*
