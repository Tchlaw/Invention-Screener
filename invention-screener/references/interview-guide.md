# Interview guide

Ask 2–4 questions per turn. Rounds with more questions (Discovery, Round 4) take two turns. Use the founder's own words back to them. When an answer is vague, show what "specific" looks like with a short example, then move on. Every "I don't know" becomes a gap, not a dead end.

**Standing rule:** whenever the founder mentions an earlier patent filing, or a demo, launch, pitch, pilot, sale or offer from the past ~12 months, or one coming up, flag it right away (see "Flag deadlines immediately" in the framework). Capture the event facts, then continue.

---

## Opening questions

Ask these in the welcome turn (skip any the first message already answered):

1. "Do you have a specific invention in mind, or would you like help finding candidates in something you've built?"
   - **Specific invention** → Round 1.
   - **Help finding candidates** → Discovery, then Round 1 on the candidate they pick.
   - **Unsure** → Discovery.
   - **Already clear from the first message** ("Is our new valve design patentable?" = specific; "Did we invent anything?" = discovery): don't re-ask. Confirm in a clause and move on.
2. "What's your name, your company (or project) name, and your role? Are you one of the people who came up with the technical idea?" (A first name is fine.)
   - If they're **not** the inventor (for example, a CEO answering for the CTO): say that's fine, and that they can answer at a high level now. Suggest bringing in the technical lead for Rounds 2–3, or running the screener again with them. In the worksheet, mark technical answers as second-hand ("per the CEO; to confirm with [name]").

---

## Discovery (optional): finding candidate inventions

Goal: surface 2–3 candidates from what the team has built, without a long interview. Founders usually describe the customer-facing product; inventions often hide in the engineering underneath.

Ask in two turns, 3 questions each (the first three, then the last three):
- In a sentence or two, what does the product do, and for whom?
- What was **hardest to make work**? Where did the team get stuck the longest?
- Where did **standard tools, libraries, models or off-the-shelf parts fall short**, so you had to build your own?
- What have you built **internally that customers never see**: infrastructure, pipelines, tooling, data handling, testing, hardware fixtures?
- What would a competitor **struggle most** to replicate, and why?
- Has anything **performed better than you expected**, or worked in a way that surprised the team?

Then offer **2–3 candidates**, each with:
- a working name and a one-line description in the founder's terms;
- **why it surfaced** (for example, "you said off-the-shelf sync libraries failed on interrupted uploads and you built your own");
- a quick first impression of whether it looks technical or business-focused.

Ask them to pick one to screen now. List the others under "Other candidates worth screening" in the worksheet, and offer to run the screener again for each one later.

If nothing surfaces, say so kindly. List what to watch for as they build ("when the team builds around a limit in standard tools, write it down"). The result is "Too early to screen."

---

## Round 1: The problem and the product

- In one or two sentences, what does this invention do, and who uses it?
- What problem does it solve? What was painful, slow, expensive or impossible before?
- Is it a product, a feature, a process, hardware, or something else?
- Where is it now: idea, prototype, working internally, or with customers?

*Vague-answer nudge:* "Uses AI to optimize logistics" → "Which part of logistics, and what decision does it make that a person or an existing tool used to make?"

---

## Round 2: How it works (the most important round)

Goal: move from the *result* to the *mechanism*.

- Walk me through what happens step by step, from input to output.
- What are the main components (hardware parts, software modules, data sources, models), and how do they connect?
- Which step is the clever one, the part that took the most work to get right?
- Can you give one concrete example with realistic numbers or data?
- Are there other ways it could be built that would still work (variations, alternative parts)?

*Vague-answer nudge:* "Our algorithm figures out the best route" → "What does it look at, and what does it do with that? For example: 'It combines live traffic and driver shift limits into one cost score, then re-plans only the affected stops when a delivery fails.'"

*Confidentiality reminder (use if they start pasting code or secret values):* "You don't need to share code or exact values. Describing the steps and the reason for each one is enough."

---

## Round 3: Difference and non-obviousness

If an area file from `references/state-of-tech/` matches, add its 2–3 most relevant questions here, in plain language. Ask what alternatives the founder knows of. Don't suggest specific products, companies, patents or papers yourself.

- What's the **closest existing approach**: the product, open-source tool, paper or common method you'd compare against?
- What exactly does yours do differently from that closest approach?
- Starting from that closest approach, **what would an experienced engineer have expected** to happen if they tried to solve this problem? **What actually happened** with your approach? Do you have numbers?
- What did you try first that didn't work, and why?
- If it combines known pieces, why wouldn't an expert have combined them this way? Do the pieces do something together they don't do alone?
- Have you seen anything close to this in patents, papers or products? (It's fine if you haven't looked.)

---

## Round 4: Timing, events and filings (always ask)

Goal: find every event that might start a deadline, and capture its facts. Don't decide whether it did.

Ask:
- **Have you filed any patent application for this or anything related, including a provisional?** If yes, follow up (one turn):
  - When was it filed, and what type was it (provisional, US nonprovisional, PCT, foreign)?
  - Has anything been filed since that claims it (for example a nonprovisional or PCT application after a provisional)? When?
  - Is each application still pending, granted, or abandoned, if you know?
  - Which countries matter to you or your investors?
  - Did a patent attorney or agent prepare it, or did you file it yourselves?
  - Roughly what did it describe? Did it include drawings or claims?
  - What has been added or changed in the design since then?
  - Can you bring a copy of the filed application and the filing receipt to an attorney?
  (Split these follow-ups over two turns if needed, to stay within 2–4 questions per turn.)
- Has the invention, or how it works, been shown or described outside the company? Think about launches, public demos, websites, app store listings, blog posts, talks, papers or preprints, open-source code, social media, demo days, and pitch decks or investor meetings.
- Has it been sold, offered for sale, licensed, piloted, or used by customers or beta testers, even under confidentiality? Has an outside lab, university or partner tested it?
- If anything was sold or used by customers: when did you **first** send a quote, proposal or price, or sign an agreement? Were there free pilots or betas before that? (The earliest of these matters, not the launch date.)
- Is anything coming up: a launch, demo day, paper deadline, open-source release, fundraise or sale?
- Do you or your investors care about protection outside the US?

For **each** event or filing, capture (see the framework for details): date; audience; confidentiality (NDA or written terms, informal, none); what was shown, offered or filed; and which version existed then. For pilots and sales, also capture whether there was a commercial offer (price and terms) and whether the invention was working or fully designed at the time.

---

## Round 5: Ownership and inventorship

**Ownership**
- Have all contributors (employees, founders, contractors, advisors) signed IP assignment or invention agreements with the company?
- Was anyone employed elsewhere or at a university when the idea arose? Was any government, university or grant funding involved?
- Was any of it built before the company was incorporated?

**Inventorship**
- Who came up with the key ideas, and what did each person contribute to the core solution?

**AI tools (always ask this one short question):**
- "Did anyone use AI tools (chat assistants, coding assistants) while coming up with or designing this?"

If yes, follow up:
- What did each person conceive, meaning the problem framing, the approach, and the specific solution?
- What did the AI tool supply? Code, suggestions, alternatives, the core idea itself?
- How did the team evaluate, select or change what the tool produced?

Record the answers in the worksheet. Don't conclude anything; flag open questions for an attorney.

---

## Round 6: Business value

- If a competitor copied this, how much would it hurt you?
- Could you tell if someone was copying it from their product, outputs or documentation? Or is it hidden on their servers?
- *(Only if the mechanism isn't visible to customers or competitors)* Could you keep it secret instead, as a trade secret?
- How long will this approach matter in your market: 1–2 years, or 10?
- Do investors, acquirers or partners ask about your IP?

---

## Wrapping up the interview

Do the playback and the results check in **one** turn, in under ~250 words. If timing is urgent, **lead** with it. Then play back your understanding in 3–5 short bullets and give the chat summary (readiness, timing flags if not already given, top 3 gaps, next step), and ask: "Did I get anything wrong or miss anything important before I build your worksheet?" Don't make these two separate turns.
