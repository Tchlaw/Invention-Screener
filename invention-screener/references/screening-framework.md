# Screening framework

Eight factors, each rated **Green / Yellow / Red / Not enough information**. On top of those, a separate **timing status** and an overall **readiness level**.

Every rating is a screening signal about how the invention looks *from what the user described*. None of them is a legal conclusion. No prior-art search has been done, so a Green never means "confirmed."

**Rate the mechanism, not the concept.** Factors 1–4 rate the *technical way* the invention works, not the business idea it serves. A comparison at the business level ("Company X does this for restaurants; we do it for gyms") is not a Green on Factor 2, because it's a difference in *what* is done, not *how*. If the only mechanism is standard off-the-shelf components wired together as intended (for example a no-code app connected to standard third-party APIs), rate Factors 1–4 based on that mechanism: usually Red or Yellow. Say plainly that the business concept itself isn't what patents protect.

**Second-hand answers.** If the person answering isn't the inventor (a CEO answering for the CTO, for example), rate only what was actually described, and treat "the engineer would know" as a gap, not a positive signal. Note in the reason that the rating rests on second-hand information.

---

## Factor 1: Patent eligibility (US §101)

The question: is this a concrete technical solution, or an abstract idea, law of nature or natural phenomenon? This is the biggest hurdle for software, AI, fintech and business-process inventions.

In plain terms, US examiners and courts ask two things:
1. Is the claim *directed to* an abstract idea? Common examples: mental processes (things a person could do in their head or with pen and paper), mathematical concepts, and ways of organizing human activity (commerce, contracts, advertising, scheduling, managing relationships). Laws of nature and natural phenomena also count.
2. If so, does it add something more? That means a specific technical improvement to how a computer, network or physical system works, or a practical application, beyond "do the idea on a computer."

| Rating | Signals |
|---|---|
| **Green** | A physical device, hardware, chemistry, materials or manufacturing process. Or software that improves how the computer, network, sensor or machine itself works: faster processing, less memory or bandwidth, better security, a new data structure, a new way to control a physical device, or a specific ML architecture or training technique that solves a technical problem. |
| **Yellow** | Software with a technical angle mixed with business logic. AI applied to a domain, where the advantage could be framed technically but the user described it mostly by its results. Diagnostics or methods built on natural correlations. |
| **Red** | The value lies in the business idea, rules, pricing or content: "use an app to match X with Y," "automate what an analyst does," a new financial or insurance product, the rules of a game, a way to organize information for people. |
| **Not enough information** | The user described what it achieves, not how it works. |

Missing details that typically move Yellow or Red toward Green: what technical problem the implementation solves; what changes in how the system computes, stores, transmits or controls; measurable technical improvements (latency, accuracy, compute, power); why a generic computer doing the same steps wouldn't get the same result.

Suggested wording: "The way you described it leans on the business result, and that tends to draw eligibility challenges for software. The technical details below could change that."

---

## Factor 2: Difference from known alternatives

The question: has the user named the closest existing approaches and pinned down a specific, concrete difference from them?

This rates the *quality of the comparison the user gave*, not whether the invention is novel. Novelty depends on prior art the user may not know about.

| Rating | Signals |
|---|---|
| **Green** | The user named the closest products, tools or published approaches and stated a specific, concrete difference from each. |
| **Yellow** | The difference is stated in general terms ("ours is more accurate"), or the user hasn't looked at what exists. |
| **Red** | The user describes a well-known approach, or says competitors already do essentially this. |
| **Not enough information** | No comparison was given. |

Always add: "A prior-art search could turn up closer prior art than the alternatives you named." The alternatives must come from the founder. Don't supply named products, companies, patents or papers yourself.

---

## Factor 3: Non-obviousness signals

The question: would an experienced practitioner, starting from the closest known approach, have found this step obvious?

The core test to apply: **what would an expert have expected from the closest known approach, and how did the actual result differ?** Look for a concrete gap between expected and actual.

Positive signals: a result better than, or different in kind from, what experts expected (ideally measured); a problem others tried and failed to solve; a long-felt need; going against conventional wisdom; a non-intuitive combination where the parts work together in a new way, not just side by side.

Supporting but weak signals on their own: the team's own failed attempts, significant experimentation, hard work.

Negative signals: a known technique applied to a new domain with no adaptation; a predictable combination of known parts, each doing what it normally does; a design choice among a few known options; automating a manual process with standard tools.

| Rating | Signals |
|---|---|
| **Green** | A specific expected-vs-actual gap, ideally measured, plus at least one other strong positive signal. Failed prototypes alone do **not** earn Green. |
| **Yellow** | Positive signals that are general or anecdotal, a mix of positive and negative signals, or only the team's own failed attempts. |
| **Red** | Mostly negative signals. |

---

## Factor 4: Technical detail

The question: is there enough concrete detail for a patent application to describe how to make and use the invention, and to support claims of useful breadth?

| Rating | Signals |
|---|---|
| **Green** | Clear steps and components, how they interact, at least one worked example, and known variations or alternatives. |
| **Yellow** | The main steps are known, but key parts are a black box ("the model figures it out"), or there is only one narrow embodiment. |
| **Red** | Mostly the goal or result; the mechanism isn't worked out yet. |

This factor drives most of the "details to work out" list.

---

## Factor 5: Ownership

The question: does the company actually own it? This isn't a patentability factor, but ownership problems can block a filing or a financing.

| Rating | Signals |
|---|---|
| **Green** | All contributors have signed IP assignment or invention agreements with the company. No outside employer, university or government involvement. |
| **Yellow** | Unsure about the agreements. Contractors, advisors, or outside testing labs or partners contributed (including test results or suggested improvements). Founders built it before the company was incorporated. |
| **Red** | A contributor was employed elsewhere or at a university when the idea arose and may owe it to that institution. Government or grant funding. A dispute. |

---

## Factor 6: Inventorship

The question: is it clear which people conceived the claimed idea?

Inventors are the people who contributed to *conceiving* the claimed invention: the definite idea of the complete solution. Building it, testing it, or managing the project doesn't make someone an inventor.

**AI-assisted inventions:** using an AI tool doesn't by itself prevent patenting. Under current USPTO guidance, AI is treated as a tool, and the question is whether a human conceived the claimed invention under the ordinary standard. Don't rate this Red just because AI was used. Ask the follow-ups in the interview guide (what each person conceived, what the tool supplied), and flag unresolved questions for an attorney.

| Rating | Signals |
|---|---|
| **Green** | The key contributors are identified, and each one's contribution to the core idea is clear. |
| **Yellow** | Unclear who conceived which part. Outside advisors or contractors shaped the core idea. An AI tool supplied significant parts and the human contribution hasn't been described yet. |
| **Red** | A disagreement about who invented it, or the user says the core idea came from an AI tool with little human contribution to the solution. Flag this for an attorney's review; don't conclude it's unpatentable. |

---

## Factor 7: Business value

The question: is it worth patenting, regardless of whether it can be patented?

Consider: how much copying would hurt; detectability (can infringement be seen from outside?); durability (will the approach matter for years?); fit with the core product; interest from investors or acquirers; whether trade secret is the better tool (invisible back-end processes that competitors can't reverse-engineer).

| Rating | Signals |
|---|---|
| **Green** | Core to the product, detectable in competitors' products, durable, and competitors would want it. |
| **Yellow** | Valuable but hard to detect (consider trade secret), or peripheral to the core product. |
| **Red** | Short-lived, easy to design around, or not something competitors would want. |

---

## Factor 8: Timing and filings

Rated like the others, and it also sets the timing status below.

| Rating | Signals |
|---|---|
| **Green** | No disclosure, sale, offer, public use or open provisional was reported, nothing is planned in the next 3 months, and the user answered the timing questions with confidence. |
| **Yellow** | Any possible triggering event or open provisional less than ~9 months ago. A pending application whose follow-on options haven't been reviewed. A public event planned in more than ~30 days. Confidential sharing (NDA) that needs confirming. Some timing facts are unknown. |
| **Red** | Any possible triggering event or open provisional ~9 months ago or older. A PCT national-stage date or a foreign-priority date (when non-US protection matters) within ~3 months or already past. A public event planned within ~30 days. Public disclosures without NDAs (decks, posts, demo days) combined with an upcoming launch. Foreign protection matters and something has already been disclosed. |

### Background rules, stated simply (US-centric)

- **Earlier patent filings.** Deadlines depend on *what* was filed, *what has already been filed after it*, and *which countries matter*. Don't apply one 12-month rule to everything. See "Earlier filings" below. In every case, an earlier filing helps only for subject matter it actually described and supported, and improvements made after it may not get its date.
- **The inventor's own public disclosures.** In the US, the inventor's own public disclosure is generally excluded from prior art if the application is filed within 1 year. Many major markets (for example Europe and China) generally have no comparable grace period. Some, such as Japan and Korea, have limited grace periods with conditions.
- **Sales and offers.** In the US, a commercial offer for sale or a sale (even a confidential one) can start the 1-year period. Whether it does depends on facts like whether there was a real commercial offer and whether the invention was ready for patenting. **Public use** can too.
- **Confidential sharing.** Sharing under an NDA is generally not a public disclosure. Pitch meetings without an NDA are a gray area. Demo days, public decks, launches, talks, papers and open-source releases are typically disclosures.

**Don't decide whether an event triggered a deadline.** The tool's job is to spot events that *might* matter, capture their facts, and send them to an attorney.

### Facts to capture for every event

For every disclosure, demo, pitch, pilot, sale, offer or filing, record:
- **Date** (approximate is fine).
- **Audience**: public, customers, investors, partners.
- **Confidentiality**: NDA or written terms, informal, or none.
- **What was shown, described, offered or filed**, at a high level.
- **Which version** of the invention existed then, compared with the current version.
- For sales or pilots: whether there was a commercial offer (price, terms), and whether the invention was working or fully designed at the time.
- **For anything sold or used by customers, find the earliest commercial event, not the go-live date.** That means the first quote, proposal or price sent, the first signed agreement or order, and any free or paid pilot or beta before launch. Treat the earliest of these as the possible starting point. If the founder doesn't know, record "earliest offer date unknown" as a priority gap.
- **For earlier patent filings**, also capture: the type (provisional, nonprovisional, PCT, foreign); whether a patent attorney or agent prepared it, or the founder filed it themselves; roughly what it described, and whether it had drawings and any claims; what has been added or changed since; and whether the founder can bring a copy of the filed text and the filing receipt. A self-filed provisional is worth a specific flag: its value depends heavily on how much it actually described, so an attorney should review the filed text against the current design.

### Timing status: one primary status plus secondary flags

**Dates near a threshold.** If an approximate date could fall on either side of a threshold (the ~30-day, ~9-month or 12-month lines), use the more urgent status. Then ask for the earliest possible date.

Check every status below against everything the user reported. The **primary status** is the first one in this table that applies, so the table runs from most urgent to least. Every *other* status that also applies becomes a **secondary flag**, listed under the primary in the output (one line each). Never let a less urgent primary status hide a more urgent fact.

| # | Status | Class | When |
|---|---|---|---|
| 1 | **Deadline may have passed: needs review** | t-urgent | A possible triggering event more than 12 months ago, or an open provisional more than 12 months old, or a PCT national-stage or foreign-priority date that has passed (per "Earlier filings"). Say that rights in what was disclosed or filed *may* be affected, that later improvements may still be protectable, and that this needs an attorney. Never say rights are lost. |
| 2 | **Possible deadline soon: talk to an attorney now** | t-urgent | A possible triggering event or an open provisional about 9–12 months ago, or a PCT national-stage or foreign-priority date within ~3 months (per "Earlier filings"). |
| 3 | **Public event soon: talk to an attorney before it** | t-urgent | A launch, demo day, talk, paper, open-source release, public post or sale planned within ~30 days. |
| 4 | **Possible filing deadline: confirm the event** | t-watch | A possible triggering event or an open provisional less than ~9 months ago, or a pending application whose follow-on options should be reviewed (per "Earlier filings"). This includes pitch decks or posts shared without an NDA. |
| 5 | **Upcoming event: talk to an attorney before it** | t-watch | A public event planned more than ~30 days out. |
| 6 | **Timing unclear** | t-watch | The user couldn't say whether or when events happened. Treat this as a priority gap. If an unknown could change the urgency (for example, beta use that might predate a known event), say so. |
| 7 | **No timing events identified** | t-ok | None of the above. Note that this reflects only what the user reported. |

**Foreign-rights flag** (always a secondary flag when it applies): if the user, a co-founder or an investor cares about protection outside the US, then:
- if anything has already been disclosed, add: "Rights outside the US may already be affected. Ask an attorney about this specifically."
- if a public event is planned, add: "Many countries outside the US have no grace period, so filing before the event matters even more for protection there."

**Example** (hypothetical: a conference talk in 2 weeks, plus a product demo shared with prospects without an NDA 4 months ago):
- Primary: #3 "Public event soon: talk to an attorney before it" (urgent).
- Secondary flag: #4 "The demo shared without an NDA about 4 months ago may also matter. Confirm with an attorney."

### Earlier filings

First ask: what was filed and when; **what follow-on filings have already been made** (and when); whether each application is still **pending, granted or abandoned**; and **which countries matter**. Then use this table. An "open provisional" means a provisional with no later nonprovisional or PCT application claiming its benefit yet.

| What was filed | What generally matters | How to flag it |
|---|---|---|
| **Provisional, no follow-on yet** (open) | A nonprovisional or PCT application claiming its benefit generally must be filed within 12 months of the provisional. | Rows 1, 2 or 4 by age. A date is OK: "generally due around [provisional date + 12 months]." |
| **Provisional, follow-on already filed** | The provisional's 12-month window is generally no longer the issue. | Don't flag the provisional's age. Treat the follow-on application per the rows below. |
| **US nonprovisional, pending** | No 12-month clock from its own filing for US follow-ons. A continuation or continuation-in-part generally must be filed **while the application is still pending**. If non-US protection matters, foreign or PCT filings claiming its priority are generally due 12 months from the **earliest** filing in the family. | US-only: row 4 at most ("worth reviewing with an attorney whether improvements need a follow-on filing while this is pending"). Never row 1 just because it's more than 12 months old. If non-US protection matters, apply the foreign-priority rule. |
| **US nonprovisional, granted or abandoned** | Follow-on options generally depend on copendency, so they may be limited. | Secondary flag only: "Ask an attorney what follow-on options remain." |
| **PCT application** | National or regional filings are generally due about **30 months from the earliest priority date** (31 months in some places). | Row 2 within ~3 months of that date, row 1 if it has passed, otherwise a secondary flag. A date is OK: "generally around [earliest priority date + 30 months]." |
| **Non-US protection matters** (any filing) | Foreign or PCT filings claiming priority are generally due **12 months from the earliest filing** in the family, including a provisional. | Row 2 within ~3 months, row 1 if passed. Otherwise a secondary flag. |
| **Unsure what was filed or its status** | Unknown. | Row 6 "Timing unclear," plus: "Bring the filing receipt and application to an attorney." |

**Improvements made after an earlier filing:** always add a secondary flag: "Improvements added after the earlier filing may not be covered by it. Ask an attorney whether they need their own filing."

**Improvements made after a public disclosure, sale or offer:** add a secondary flag: "Versions improved after [the event] may have a different timeline from what was disclosed or sold. Note which features existed at the time." Record the version in the events table.

**Dates:** give an approximate "generally due around" date **only** where the "Earlier filings" table allows one: an open provisional (12 months from it), a PCT national stage (about 30 months from the earliest priority date), or foreign priority when non-US protection matters (12 months from the earliest filing). Never for a pending US nonprovisional's own age. For disclosures, sales and offers, don't compute a date. Say the US window generally runs about 1 year from the **earliest** such event, and that an earlier event they haven't mentioned could make it sooner.

### Flag deadlines immediately

When the user mentions, at **any** point in the conversation (including their very first message), a **concrete** event (a specific filing, a launch, demo, pitch, post, sale, pilot or offer, with or without an exact date) that happened in the past ~12 months or is coming up, pause and flag it in one or two plain sentences **before** continuing. Flag each event **once**: don't repeat the flag elsewhere in the same or the next turn (for example, in the confidentiality note). If one reply raises several events, give one combined flag. If an upcoming event has no date ("launching soon"), it still counts: flag it and ask for the date. Then capture the event facts and continue the interview. Don't save it for the worksheet. Vague remarks ("we shipped a lot this year") aren't events: don't flag them, but make sure Round 4 covers them.

Example: "Quick flag before we go on: a provisional filed in March, with nothing filed since, means a follow-on application would generally be due around the following March, and it covers only what that provisional described. That's worth raising with a patent attorney soon. Let's capture a couple of details about it, then keep going."

---

## Overall readiness level

Choose the level that fits best. Timing is reported separately and never changes this.

| Level | Typical pattern |
|---|---|
| **Strong candidate to explore** | No Red among eligibility, difference and non-obviousness, with at most one Yellow among them (the same test as a High outlook). Detail Green, or Yellow when only one component is under-described and the rest is clear. Value Green. |
| **Promising: needs more detail** | Positive signals, but the detail or comparisons are thin. This is the most common result. Frame it positively: the gaps list is the to-do list. |
| **Significant hurdles to discuss** | Eligibility, difference, non-obviousness or value rated Red. Explain that hurdles aren't necessarily dead ends; a narrower technical angle may exist. |
| **Too early to screen** | Mostly "Not enough information," or no mechanism yet. |

---

## Patent outlook (the simple view)

The worksheet opens with a plain-language simple view: a **patent outlook**, a deadlines box, seven quick answers, and three next steps. The full worksheet sits underneath behind "See the full worksheet." Write the simple view for a busy executive or a smart 12th grader.

### The outlook score (fixed rule)

Derive it from the Factor 1–4 ratings, applying the rows in order. **Don't re-judge it.** The same ratings must always produce the same outlook.

| # | Outlook | Class | Rule |
|---|---|---|---|
| 1 | **Not enough information yet** | o-na | Readiness is "Too early to screen," or two or more of Factors 1–4 are "Not enough information." |
| 2 | **Low** | o-low | Factor 1, 2 or 3 is Red. |
| 3 | **High** | o-high | No Red in Factors 1–3, at most one Yellow among them, and Factor 4 is Green (or Yellow only because a single component is under-described). |
| 4 | **Medium** | o-med | Everything else. |

The outlook covers only *whether it looks patentable*. Business value, ownership, inventorship and timing are **not** averaged in: they appear as their own quick answers, and timing gets its own box. A High outlook with an urgent deadline must show both, clearly.

The outlook matches the readiness level in the full worksheet (Strong → High, Promising → Medium, Significant hurdles → Low, Too early → Not enough information yet), except when the readiness was driven by business value. That's fine, because the two measure different things. Make sure any difference is explained by business value, not by a different judgment of Factors 1–4.

### Outlook wording

- **The label is always "Patent outlook," never "patentability score," and never "patentable."** The caveat line in the template ("Based only on what you told us…") stays unchanged.
- **OUTLOOK_WHY** is 1–2 sentences: the main reason, and the biggest thing that could change it. Examples:
  - High: "It's a physical device that works in a new way, and it's clearly different from the closest products. The main gap: nothing has been built or tested yet."
  - Medium: "There's a real technical idea here, but it's not yet clear how it differs from what's already out there. Naming the closest products could move this up."
  - Low: "As described, it combines standard tools that each do their usual job, which is hard to patent. A narrower technical piece might still qualify."
  - Not enough information yet: "We don't know enough yet about how it works. Answering the gaps below would let us give an outlook."

### The seven quick answers

Each gets an icon, the question exactly as written, and one plain sentence (under ~25 words).

| # | Question | Source | Icon mapping |
|---|---|---|---|
| 1 | Is it the kind of thing patents cover? | Factor 1 | Green ✓ · Yellow ~ · Red ✗ · NA ? |
| 2 | Is it different from what's already out there? | Factor 2 | same |
| 3 | Would an expert have come up with it easily? | Factor 3 | Green ✓ ("probably not easily") · Yellow ~ · Red ✗ ("likely yes") · NA ? |
| 4 | Is it described well enough? | Factor 4 | same as 1 |
| 5 | Is it clear who owns it and who invented it? | Factors 5 + 6 (use the worse) | same as 1 |
| 6 | Is it worth protecting? | Factor 7 | same as 1 |
| 7 | Is there a clock running? | Factor 8 | Green ✓ ("no clock running") · Yellow ~ · Red ✗ ("yes, act soon") · NA ? |

Icon classes: ✓ = ic-yes, ~ = ic-some, ✗ = ic-no, ? = ic-unk.

### Deadlines box

- **TIMING_BOX_CLASS:** o-high for t-ok, o-med for t-watch, o-low for t-urgent.
- **TIMING_HEADLINE:** 2–6 words, such as "No clock running," "File before you show anyone," "Talk to an attorney soon" or "Talk to an attorney now."
- **TIMING_PLAIN:** 1–2 sentences, with the same rules as the full timing section (no deadline stated as fact; dates only where "Earlier filings" allows).

### Plain-language rules for the simple view

- Use short sentences and everyday words.
- Don't use these terms in the simple view: eligibility, non-obvious(ness), prior art, novelty, enablement, conception, assignment, §101, embodiment. Say "earlier patents and products," "came up with," "who owns it," and so on.
- The "Do these 3 things next" items are the same as the top 3 gaps, rewritten in plain words, each starting with a verb.
- Accuracy still wins: if a plain phrase would change the legal meaning, keep the accurate meaning and simplify the words around it.

## Writing the gaps list ("details to work out")

This is the most practical part of the output. Make every item:
- **Specific.** Write "Describe how the scheduler decides which job to move when two jobs conflict," not "add more detail."
- **Actionable.** Something the founder can write down this week.
- **Prioritized.** The top 3 go in "Start here"; group the rest by factor.

---

## Two outputs, two standards

**Private inventor worksheet (default).** This is the founder's own record. It *should* capture the technical substance in the founder's words: the mechanism, the closest approach, the difference, a worked example, what failed, the expected-vs-actual result, the people involved and the dates. It's marked private and confidential. The founder keeps it and brings it to a patent attorney **after** that attorney has cleared conflicts and agreed to receive it. Don't tell the user to email it to anyone.

**Shareable summary (optional, on request).** Technical implementation details are omitted. Include the problem, the field, the type of advantage, the ratings for Factors 1–4 and 7, high-level next steps, and the readiness level. The summary never claims to be "safe to share." Its label is "Technical details omitted. Review before sharing."

Before building it, ask **three separate opt-in questions**. They can go in one turn as three numbered questions. Each defaults to *excluded*. A blanket "include everything" counts as yes to all three, but still give the sensitivity warnings below and get one confirmation.
1. **Timing:** the timing status, flags and event dates. When included, show only event types, dates and status, never design changes or what was added when (those reveal the technical story).
2. **Ownership:** agreement gaps, outside obligations.
3. **Inventorship:** who conceived what, AI-tool questions.

Then:
- **Warn before including anything sensitive.** If an opted-in item would reveal something a founder may not want an investor to see (disclosures made without an NDA, an unsigned IP assignment, a possible university claim, a possibly missed deadline), name it in one sentence and confirm before including it.
- **Issues that span categories.** If the user excludes an issue in any category, leave it out of every section. For example, if an outside lab's ownership question is excluded, the lab's testing also stays out of the timing section, and the summary says that some items are being reviewed separately.
- **Excluded issues still shape the wording.** If an excluded issue would materially change how an investor reads the rating, the readiness explanation must not overstate confidence. Add a neutral line such as "Some diligence items (ownership, timing) are being reviewed separately." Don't name the excluded issue.
- **Summary titles and file names must be generic.** Use the product area or problem ("water heating efficiency," "document capture"), never a word that hints at the mechanism. The summary gets its own generic slug; don't reuse the worksheet's.

---

## Wording rules

| Don't say | Say instead |
|---|---|
| "This is patentable." | "This looks like a strong candidate to explore with a patent attorney." |
| "This isn't patentable." | "As described, this faces significant hurdles. Here's what might change that." |
| "This is novel." / "What's new: Green" | "You identified a specific difference from the closest alternatives you know of. A search could turn up closer prior art." |
| "Your clock is running." / "Your deadline is X." | "This event may have started a filing deadline. Confirm the details with an attorney." |
| "You've lost your rights." | "A deadline may have passed for what was disclosed. That needs an attorney's review." |
| "AI generated it, so it can't be patented." | "Whether a person conceived the claimed idea is a question to work through with an attorney." |
| "You should file." / "You should file before launch." | "A question to bring to a patent attorney before your launch: whether to file anything first, and what it would need to cover." |
| "Patents aren't the right tool for this." | "As described, the value is mainly in the business concept, which patents don't protect on their own. Whether there's a protectable technical angle, or whether other protection fits better, is worth asking an attorney." |
| "Safe to share." | "Technical details omitted. Review before sharing." |
| "Patentability score: High" / "This is patentable (High)." | "Patent outlook: High. Based only on what you told us…" |
| "Tchakerian Law will get you a patent." | "Tchakerian Law can review this with you." |
