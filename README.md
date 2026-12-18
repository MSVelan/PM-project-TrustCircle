# TrustCircle

**Childcare you can trust.** A community-backed nanny training and placement service for working parents in India's gated communities, starting in Hyderabad.

> A product management case study covering customer research, competitive strategy, a business model that changed on the evidence, a 31-screen prototype, a gated pilot plan and a risk and compliance review.
>
> **Status:** pre-pilot proposal, seeking feedback. Research so far: a 133-response parent survey and 13 parent interviews (5 written up in this project, 8 conducted and still being written up). No nanny interviews yet. Key claims are tagged as *sourced* or *assumed* in [What is proven and what is not](#what-is-proven-and-what-is-not).

*"Nanny" and "caregiver" are used interchangeably.*

<!-- TODO (owner): add project timeline (start and end dates) and tools used. -->

<p align="center">
  <img src="prototype/screens_png/parent/P04_shortlist.png" alt="Parent app: nanny shortlist" width="30%">
  <img src="prototype/screens_png/parent/P05_profile.png" alt="Parent app: nanny profile" width="30%">
  <img src="prototype/screens_png/parent/P10_visit_otp.png" alt="Parent app: home visit arrival code" width="30%">
</p>

**Explore:** [Pitch deck (PowerPoint)](deck/TrustCircle_Pitch_Deck_final.pptx) · [Pitch deck (HTML, download to view)](deck/TrustCircle_Pitch_Deck_Final.html) · [Business case](docs/current/TrustCircle%20Product%20Strategy%20and%20Business%20Case.pdf) · [Prototype screens](prototype/screens_png) · [Prototype walkthrough (1:08)](prototype/media/TrustCircle_Promo_68s_v4.mp4) · [Competitor analysis](docs/competitor-analysis/TrustCircle_Competitor_Analysis.docx)

## Contents

- [At a glance](#at-a-glance)
- [The problem](#the-problem)
- [The solution](#the-solution)
- [How the strategy evolved](#how-the-strategy-evolved)
- [Market and competition](#market-and-competition)
- [Business model](#business-model)
- [Product](#product)
- [Go-to-market and pilot](#go-to-market-and-pilot)
- [Roadmap and success metrics](#roadmap-and-success-metrics)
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
| **Problem** | Parents who need long-term childcare hire through informal referrals, with no consistent way to verify a caregiver and no support after hiring. People who want to become nannies lack training and a route to good families. |
| **Customer** | Working and single parents of children aged 0–5 who need recurring care, starting in gated communities in Hyderabad. Older children come only after the pilot. |
| **Solution** | Train, check, place, support. Neighbour vouches, independent checks, a stepped trial (video call, home visit, 7-day trial) and ongoing support after placement. |
| **Model** | Parents pay a one-time placement fee (only after a successful trial) and can add a monthly membership. Families pay the nanny's salary directly. Nannies are trained free and never repay training. Pilot prices: ₹6,999 placement fee and ₹1,499/month optional membership, both before GST. |
| **Evidence so far** | n = 133 parent survey; 13 parent interviews conducted (5 written up). Parents put trust and accountability first, rejected emergency care from a stranger, and asked for references, background checks and a trial. No nanny interviews yet, and willingness to pay is untested. |
| **Moat (hypothesis)** | A per-society trust graph (neighbour vouches checked against resident lists), which a verification-only competitor can't copy quickly. |
| **North star** | 6-month retained placements: nanny–family matches still active six months after placement. |
| **Next step** | A 4-week concierge test, then a 6-month pilot in 2–3 societies with 30–50 households. |

---

## The problem

Parents want to hand a child to someone they can trust. The main tool many have is a neighbour's recommendation. On the other side, an aspiring nanny often has some experience but little training and no organised way to reach good families. Most services help only one side.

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

**Parent interviews (13 conducted; 5 written up as Person 1 to Person 5)**

The survey shows what parents want. The interviews show how they think about handing over a child. Eight more interviews have been conducted but are not yet written up, so the findings below come from the five that are.

| What we heard | Who | What it means for the product |
|---|---|---|
| Accountability comes first. Person 1 asked who would take responsibility for the child if something went wrong. Person 2 said "it is easy to get cheated". Person 5 described a friend's nanny stealing and said she can't leave her child "without a supervision or someone i know considering how the society is". | Persons 1, 2, 5 | Checks, written agreements and a clear escalation path matter as much as the match itself. |
| Emergency drop-off with a stranger is rejected. Person 2 said she would not use the service in an emergency, even with familiarity sessions. | Persons 1, 2, 5 | Supports dropping last-minute babysitting and building for recurring care. |
| Familiarity and recommendations build trust. Person 2 liked familiarity sessions. Person 4 would consider the service if someone she knows recommended it. | Persons 2, 4 | Direct support for neighbour vouches and the home visit. |
| A real trial and references are expected. Person 5 asked for references from friends, background checks, experience and training, and a 1–2 week trial ("Trial is necessary for me, for such a sensitive thing"). | Person 5 | Supports the stepped trial. Our 7-day trial is shorter than what this parent wanted, so trial length is a pilot question. |
| Cost and market size were raised. Persons 1–3 raised affordability. Person 3 questioned the size of the Indian market, but also described a dual-working couple already paying about ₹30,000/month for a babysitter. | Persons 1–3 | The ₹30,000 figure is one anecdote, not proof of willingness to pay. It does suggest focusing the pilot on working and single parents with an active need. |
| Wording matters. Person 5 advised: "Call it nanny not babysitter". | Person 5 | Use "nanny" in all parent-facing copy. |

The interview sample is small and not random, so these findings shape hypotheses; they do not size the market or prove demand. Trust and affordability both came up, so the survey's "trust beats cost" result is treated as a priority order, not a sign that price doesn't matter.

## The solution

**Parent journey: Find → Verify → Trial → Hire → Get support**

```mermaid
flowchart LR
  A["7-question intake"] --> B["Shortlist of 3 within 48 hours"]
  B --> C["Video call"]
  C --> D["Free 1-hour home visit with 4-digit arrival code"]
  D --> E["7-day trial"]
  E --> F["Hire"]
  F --> G["Check-ins on day 7, day 30, then monthly; replacement and backup care"]
```

**Nanny journey: Register → Train → Verify → Match → Work → Support**

```mermaid
flowchart LR
  N1["Register free"] --> N2["Skills assessment"]
  N2 --> N3["Training and final test"]
  N3 --> N4["ID and background checks"]
  N4 --> N5["Profile goes live"]
  N5 --> N6["Matched with a family"]
  N6 --> N7["Work and support"]
```

**The trust stack (four layers)**

- **Checked:** ID, address and reference checks through a third-party provider, plus background checks where they can be lawfully obtained. The exact scope depends on vendor quotes and legal review. Results are shown with dates ("In review" while pending), and TrustCircle advertises only checks it actually runs.
- **Community referred:** neighbours vouch for nannies they know. Each voucher is matched against the society's resident list, and their flat number is never shown to other families.
- **Tried:** a video call, then a home visit gated by a 4-digit code shown only once the parent sees the nanny at the door, then a 7-day paid trial. Seven days cover a full work week, so the parent sees the whole routine before deciding.
- **Supported:** check-ins, replacement coordination and backup care.

**Also built in**

- **Training that means something:** no "TrustCircle trained" badge until the nanny completes the modules (childcare basics, first aid and CPR, child safety under the Protection of Children from Sexual Offences (POCSO) Act, hygiene and food, app and rules) and passes the final test.
- **Safeguarding:** suspected incidents go through a written escalation process. Where POCSO reporting applies, authorities are notified. An internal inquiry never replaces a legal report.
- **Privacy by design:** store check results and dates, not ID documents; collect only the child's age band and care needs; reveal addresses only for confirmed visits.

## How the strategy evolved

The concept changed because of what the research and competitor work showed.

| Version | Concept | Why it changed |
|---|---|---|
| **1. On-demand babysitting marketplace** | "Snabbit for childcare": 15% commission on ~₹800 bookings, parents of children aged 4–12 | Market research showed "very few people backed" last-minute babysitting, and three of the five documented parent interviewees would not use emergency care from someone they didn't know. Occasional use means low frequency, weak retention and high re-acquisition cost. Signalling a Snabbit-style roadmap also invites well-funded fast-followers. |
| **2. Recurring nanny placement with training** | Parent placement fee plus optional monthly membership, with nanny training fees repaid from salary (training repayment later dropped) | Recurring care is the larger need. Salary-repaid training added nanny-side friction and collection risk, so the final pitch makes training free for nannies. |
| **3. Current: placement and membership, free training** | Parents pay a ₹6,999 placement fee after a successful trial plus an optional ₹1,499/month membership (both before GST). Families pay the nanny directly. Nanny training is free. | Revenue follows value delivered at each step, without TrustCircle handling salaries or taking a cut from them. Interviewees also asked for familiarity sessions, referrals and a trial, which the stepped trial and vouches already provide. |
| **Considered, not chosen for the pilot** | Parent-funded managed service at ₹24,000/month, with fixed caregiver payouts of ₹15,000 / ₹18,000 / ₹21,000 | It brings payout, caregiver-classification and GST exposure, and nothing shows families will pay ₹24,000. The latest pitch deck does not use it. Details are in the [business model section](#business-model). |

## Market and competition

**Sizing for Hyderabad (primary, bottom-up).** The starting figure is [35.91 lakh residential units](https://www.deccanchronicle.com/southern-states/telangana/state-population-estimated-at-42-cr-plus-and-hyd-cure-region-at-142-cr-1963135) in the core urban region (preliminary 2026 estimate). Every conversion rate below is a planning assumption, not survey or census data.

| Step | Assumption | Households |
|---|---|---|
| Residential units | Sourced | 35.91 lakh |
| With children aged 0–5 | 15% | 5.39 lakh |
| Needing full-day childcare | 30% | 1.62 lakh |
| Able to pay ₹25,000/month for a nanny | 20% | **32,400 (TAM)** |
| Living in gated communities | 20% of TAM | **6,480 (SAM)** |
| Won by TrustCircle in Year 1 | 3% of SAM | **195 (SOM)** |

Family spend on nannies is about ₹972 crore a year across the TAM, ₹194.4 crore for the SAM and ₹5.85 crore for the SOM. That is what families spend, not TrustCircle's revenue. Illustrative first-year parent revenue per new household is about ₹19,591 (₹6,999 placement fee plus 70% taking the ₹1,499 membership for 12 months), or about ₹38.2 lakh across the 195-household SOM. These are illustrations, not forecasts.

**Competitive landscape (four arenas)**

| Arena | Examples | Their trust approach | Takeaway |
|---|---|---|---|
| Direct | Nanny app, BookMyBai, Broomees, local agencies | Tiered checks, document verification, vetted managed packages, or agency-level vetting that varies | Verification alone is replicable. BookMyBai has a decade of brand and supply. Local agencies have reach but inconsistent trust. |
| Substitutes | Daycare chains (KLAY, Footprints), informal networks | Licensed centres; personal trust with no formal checks | Informal networks (about 90% of hiring, an unvalidated team estimate) are the real baseline competitor: free and frictionless. |
| Adjacent | Snabbit, Urban Company InstaHelp, Care24 | Platform-vetted workers | Capital and supply density. Could enter childcare within 6–12 months. |
| Global benchmarks | UrbanSitter, Bubble, Yoopies, Care.com | Social-graph referrals vs. self-reported vetting | Supports the community-graph idea. After a 2019 Wall Street Journal investigation, Care.com [removed about 47,000 day-care listings](https://www.engadget.com/2019/03/31/care-com-pulls-47000-daycare-listings). Safety claims that aren't backed by checks are a serious liability. |

The gaps shown for each competitor still need to be confirmed against each real service.

**Positioning:** *For working and single parents of young children (the pilot covers ages 0–5) who need dependable long-term childcare, TrustCircle is a community-backed nanny placement service that finds and retains suitable caregivers through consistent verification, trial sessions and ongoing support. Unlike informal referrals or conventional agencies, it combines recommendations from trusted local communities with standardised checks and support after placement.*

**Why a society-by-society launch:** a city-wide launch has a severe two-sided cold start. A gated community concentrates target families (one visit reaches many), makes resident-list-checked vouches possible, and builds a trust graph that is hard to copy.

## Business model

**Decision:** the pilot uses a parent-paid placement fee plus an optional membership, with free nanny training and no fees for nannies. This matches the latest pitch deck. The deck says exact prices are still being set, so the figures below are the pilot's test prices. They are assumptions the pilot will test, not validated prices. GST classification is to be confirmed by a CA before launch.

**Pilot pricing: placement fee, optional membership, free nanny training**

| Item | Proposed price (before GST) | What it covers |
|---|---|---|
| Placement fee | ₹6,999, one time, paid after a successful trial | Finding and checking nannies, references, shortlist, trial coordination, day-7 check-in |
| Support membership (optional) | ₹1,499 a month | Check-ins, issue and dispute support, priority replacement coordination, backup-care access (subject to availability) |
| Backup care | Backup nanny's agreed charge plus a coordination fee, per use | A verified backup nanny when the regular nanny is unavailable |
| Nanny salary | Paid by the family directly to the nanny | TrustCircle takes nothing from it |
| Nanny training | Free for nannies | Assessment, training modules, final test |

**Replacement policy (proposed):** one free replacement if the placement ends within the first 30 days for reasons not caused by the family, subject to agreed terms and availability. After that, membership gives priority replacement coordination. Terms must state clearly whether the replacement itself is free or only the coordination.

**Unit economics (starting estimates, to be measured in the pilot)**

| Item | Figure |
|---|---|
| Placement cost (sourcing ₹1,800, ID and background checks ₹1,200, references and trial coordination ₹500) | ₹3,500 |
| Contribution per placement (₹6,999 − ₹3,500) | ₹3,499 |
| Membership servicing cost per month (support ₹150, coordination ₹100, issue resolution ₹100) | ₹350 |
| Contribution per paying member per month (₹1,499 − ₹350) | ₹1,149 |
| Contribution per active household per month at 70% uptake | about ₹804 |
| Assumed parent acquisition cost (CAC) | ₹8,000 |
| Payback ((₹8,000 − ₹3,499) ÷ ₹804) | about 5.6 months |
| Break-even at ₹75,000/month fixed cost (lean) | about 94 active households |
| Break-even at ₹1,50,000/month fixed cost (with a team) | about 187 active households |

**Why these prices.** They come from the Product Strategy document and are the only priced model with a worked cost build-up. At the assumed ₹25,000/month nanny salary, the placement fee is about 28% of one month's salary, paid once and only after a successful trial, and the membership is about 6% of it. This is our own arithmetic, not evidence that families will pay. Interviewees raised affordability, so the stop rules below apply from week 1.

Membership alone will not make a profit with 10 families; it approaches break-even as active families grow. These figures leave out replacement, backup-care, unsuccessful placements, taxes and other running costs, so they are contribution estimates, not profit. Payback also assumes families join the membership and keep paying.

**Considered and not chosen: parent-funded managed service.** Families would pay TrustCircle ₹24,000 a month before GST, and TrustCircle would pay caregivers fixed tier payouts of ₹15,000 / ₹18,000 / ₹21,000 (gross spread ₹9,000 / ₹6,000 / ₹3,000 a month). It was dropped for the pilot for three reasons:

- **GST:** if 18% GST applied and ₹24,000 were GST-inclusive, pre-tax revenue falls to about ₹20,339 and the Tier 2 spread drops from ₹6,000 to about ₹2,339.
- **Exposure:** paying caregivers directly brings payout, labour-classification and insurance obligations that the placement model avoids.
- **Price:** ₹24,000 is about 30–50% above first-year agency benchmarks, and the survey does not show families will pay it. One interviewee (Person 3) described a dual-working couple paying about ₹30,000/month for a babysitter, but that is a single anecdote.

It is revisited only if the pilot shows families want to pay monthly for a managed service.

## Product

- **Prototype:** 31 screens ([17 parent](prototype/screens_png/parent), [14 nanny](prototype/screens_png/nanny)), two boards ([parent](prototype/boards/Parent_App_Board.svg), [caregiver](prototype/boards/Caregiver_App_Board.svg)) and a [walkthrough video](prototype/media/TrustCircle_Promo_68s_v4.mp4).
- **MVP principle:** *manual process comes before automation.* Phase 0 runs on WhatsApp, forms, a spreadsheet and UPI links. Software gets built only once demand and costs are proven.
- **Architecture:** WhatsApp Business (Cloud API) as the front door; mobile web in Telugu, Hindi and English with nothing to download; an operations dashboard; Razorpay UPI links for TrustCircle's own fees (never nanny salaries); a third-party verification provider; external meeting links for video.

**Prioritisation (MoSCoW)**

| Priority | What |
|---|---|
| Must | Verification and vouches; nanny assessment and training; shortlist, profiles, video call, home visit and trial; agreement and placement fee; membership offer; check-ins, issue reporting and replacement; operations dashboard; manual backup care |
| Should | Subscription billing, in-app backup booking, reviews and referrals (after trust and demand are proven) |
| Later | Matching algorithm, verification automation, analytics, payroll (need data and legal clearance); babysitting, elder care, after-school care, new cities |

**Deliberately left out of the MVP:** in-app video (costly; meeting links are enough), automated billing and check-ins (support cost must be known before membership pricing is changed), matching algorithm (needs historical data), payroll (needs legal clearance), and last-minute babysitting (a different business with different economics).

## Go-to-market and pilot

**Acquisition**

| Side | Channels | What we'd measure |
|---|---|---|
| Parents | Residents' welfare association (RWA) committees, society WhatsApp groups (7-question intake link), neighbour vouches, prototype walkthroughs, later referral rewards. One interviewee (Person 5) named society groups, parent groups and society ads as places she would look | Societies agreed, requests per week, confirmed vouches per society by week 3 |
| Nannies | Community referrals, training institutes, nanny networks, placement agencies held to the same verification standard, word of mouth | Qualified registrations, training enrolments, assessment completion, referral-to-placement conversion |

**Plan**

1. **Pre-pilot:** prototype walkthroughs, 30+ parent interviews (13 done, about 17 to go) and 20+ nanny interviews (none done), vendor quotes for training and verification, legal and CA review.
2. **Phase 0, concierge test (4 weeks, 1–2 societies):** the team runs intake, shortlists, vouches, verification, trials, payments and check-ins by hand, and recruits a small nanny training batch.
3. **Phase 1, 6-month pilot (2–3 societies, 30–50 households):** build the web app, operations dashboard and WhatsApp automation; test pricing, training, placement, retention, replacement and backup care. The pitch deck frames this as one month of build and society sign-up followed by the 6-month pilot (months 1–7).
4. **Scale (months 11–15):** about 130–190 active households in Hyderabad, only if each new society repeats the results.

**Go / no-go gates (minimum to continue)**

| Gate | Pass mark |
|---|---|
| Vouch (week 3) | 5+ nannies with 2+ confirmed vouches each, where available |
| Trial (day 30) | 12+ requests and 4+ completed trials |
| Payment (day 30) | 3+ families pay the placement fee |
| Training | First batch completes the programme and is assessed |
| Placement | Track how many trained nannies get job offers and accept placements |
| Membership (pilot month 3) | 50%+ of first subscribers renew into month 2 |

**Stop rules (decided in advance):** fewer than 2 paying families means stop and rethink the price, model or segment. More than half refusing because of the upfront price means test a different pricing structure. Trained nannies not getting placed means pause new training batches and find out why.

## Roadmap and success metrics

| Phase | Goal | Timing |
|---|---|---|
| 0. Concierge test | Prove parents pay and community trust works | Weeks 1–4 |
| 1. MVP and 6-month pilot | Make the flow repeatable and test both sides | Months 1–7 (pitch deck) |
| 2. Post-placement support | Subscription billing, automated check-ins, in-app backup booking, reviews and referrals | Months 8–10 |
| 3. Scale in Hyderabad | Matching, verification automation, analytics; about 130–190 active households | Months 11–15 |
| 4. Adjacent services and new cities | Babysitting, after-school care, elder care and new cities, each validated separately | Later |

Each phase opens only when the one before it works. Safety comes before growth, training quality before training badges, and successful placements before more training batches.

**Pilot targets (set higher than the gates; our targets, not industry figures)**

| Metric | Target |
|---|---|
| Request to shortlist | 48 hours or less |
| Request to match | 7 days or less |
| Trials that become placements | 60% or more |
| Placements still active at 3 / 6 months | 85% / 75% |
| Family satisfaction | 4 out of 5 or higher |
| Cost per successful placement | ₹3,500 or less |
| Servicing cost per paying member per month | ₹350 or less |
| Parent acquisition cost | ₹8,000 or less |
| Membership uptake | 70% or more of placed families |

**Also tracked, no fixed target yet:** training completion, training-to-placement conversion, backup-care fulfilment, replacement frequency and cost, and every safety incident with whether the escalation process was followed.

## Risks and compliance

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Child-safety incident | Medium | Very high | Independent checks, trials, check-ins, written safeguarding process. Checks reduce risk but cannot guarantee safety, and the product says so. |
| Not enough nannies | High | High | Referrals, training institutes, caregiver networks, vetted agencies. Confirm family demand before training large batches. |
| Families and nannies bypass the platform | High | High | Keep adding value: replacement, backup care, support and re-verification. Contact blocks are easy to defeat and non-circumvention clauses can't be assumed enforceable. |
| Legal, tax and caregiver classification | Medium | High | Legal and CA review before launch: labour rules, insurance, aggregator obligations, GST, contracts. |
| Children's data privacy | Medium | High | Design for the Digital Personal Data Protection (DPDP) Act: minimum data, logged consent, restricted access, legal advice before collecting any child's data. |
| Failed matches and nanny attrition | Medium | High | Structured matching, video call, home visit, 7-day trial, exit-reason tracking, clear replacement terms. |
| Costs above estimates | Medium | High | Track sourcing, verification, support, replacement and backup costs separately. |
| Low membership uptake or cancellations | Medium | High | Show value after placement; track monthly renewals and cancellation reasons. |
| Trained nannies not placed | Medium | High | Confirm family demand before training large batches; track placement rates; pause training if placements lag. |
| Competition | Medium | Medium | Differentiate through community vouches, verification, trials and post-placement support. |

Also tracked: slow or costly verification (vendor quotes first), fake vouches (resident-list matching), inaccurate training records (attendance and assessment before a badge), and WhatsApp dependency (own database, backup channel).

## Key product decisions and trade-offs

1. **Recurring nanny care over on-demand babysitting.** *Chose* the larger, stickier need, which interviewees reinforced by rejecting emergency care from strangers. *Gave up* an unoccupied niche and faster transaction velocity.
2. **Parent-paid placement and membership, with free nanny training.** *Chose* revenue that follows value at each step, no cut from nanny salaries and no fees for nannies. *Gave up* the managed service's recurring monthly billings and any training-repayment income. Nannies never repay training. The managed service is revisited only if pilot data favours it.
3. **Gated communities over a broad urban launch.** *Chose* density, resident-checked vouches and a defensible trust graph. *Gave up* city-wide scale and independence from RWA approvals.
4. **Independent checks and stepped trials over fast booking.** *Chose* the trust the survey and interviews say parents need (references, background checks and a trial were all requested), and the lesson of Care.com. *Gave up* same-day supply and lower verification costs. Pending checks show "In review", and unvouched nannies show as "Provisional". One interviewee wanted a 1–2 week trial, so the 7-day length is a pilot question.
5. **Manual concierge and a WhatsApp-first MVP over a native app.** *Chose* to learn willingness to pay and real support cost cheaply. *Gave up* a polished app at launch and per-household efficiency during the pilot.
6. **Retention through service over contact restrictions.** *Chose* to make TrustCircle worth staying on. *Gave up* simple technical lock-in, so value must be earned continuously.

## What is proven and what is not

| | Sourced | Assumed or untested |
|---|---|---|
| **Customer problem** | n = 133 parent survey (percentages above). 5 written-up parent interviews (Person 1 to Person 5), covering trust, accountability, emergency-care refusal and trial and reference needs. | 8 more parent interviews are conducted but not yet written up (13 total, of 30+ planned). No nanny interviews yet (20+ planned), so the nanny persona is an assumption. The ~90% informal-hiring figure is a team estimate. The interview sample is small and not random. |
| **Market size** | [35.91 lakh Hyderabad residential units](https://www.deccanchronicle.com/southern-states/telangana/state-population-estimated-at-42-cr-plus-and-hyd-cure-region-at-142-cr-1963135) (preliminary). India pre-school and daycare market of USD 5.1–5.6B (covers daycare, not babysitting). | Every conversion rate (15%, 30%, 20%, 20%, 3%) |
| **Pricing and economics** | Nothing firm. The survey does not prove willingness to pay. One interviewee reported a couple paying about ₹30,000/month for a babysitter, which is an anecdote only. | ₹6,999 placement fee, ₹1,499 membership, 70% uptake, ₹8,000 CAC, support and replacement costs. These are the pilot's test prices. |
| **Competitors** | Public funding, scale and press (e.g. Snabbit funding, Urban Company bookings, the Care.com investigation) | Organised-market share estimates, competitor pricing from marketing material, gaps not yet checked against each real service |

The pilot is designed around the weakest rows: it tests willingness to pay, nanny supply and real service cost before any large build.

## What we'd test first

1. **Interviews:** write up the 8 parent interviews already conducted, then complete the remaining parent interviews (about 17 to reach 30+) and the 20+ nanny interviews. Focus the remaining parent interviews on working and single parents with an active childcare need. Test reactions to ₹6,999 plus ₹1,499/month, whether a 7-day trial is long enough, and whether the nanny persona and training and pay assumptions hold.
2. **Legal and tax:** close the review, especially caregiver classification, children's data and GST (GST classification for the placement fee and membership must be confirmed before charging anyone).
3. **Prices:** run the price test in Phase 0. Check whether the ₹6,999 placement fee and ₹1,499 membership hold against the payment gate and stop rules.
4. **Phase 0:** run it by hand in 1–2 societies and hold the line on the stop rules.
5. **Supply:** confirm vouched nannies (the week-3 gate) and that trained nannies actually get placed before running more training batches.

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
| [`research/interview-pics/`](research/interview-pics) | Interview photos (13 parent interviews conducted; 5 written up) |

## Team

- **Sanjana V** · [LinkedIn](https://www.linkedin.com/in/sanjana-cse/)
- **Pavan Kumar Ponnaganti** · [LinkedIn](https://www.linkedin.com/in/pavan-kumar-ponnaganti-b0a5b91bb/)
- **Muthiah Sivavelan S** · [LinkedIn](https://www.linkedin.com/in/muthiahsivavelan/)
- **Srivatsan Ramesh** · [LinkedIn](https://www.linkedin.com/in/srivatsanr/)
- **Kavyanth Munagala** · [LinkedIn](https://www.linkedin.com/in/kavyanthm/)

*Portfolio project. Figures marked as assumptions are estimates to be validated, not forecasts.*
