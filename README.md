# Invention Screener

**"Is this patentable?" "Did we invent anything worth patenting?"**

Find promising inventions in what your team has built, understand what makes each one worth a closer look, and prepare for a more productive first conversation with patent counsel.

Invention Screener is a free, self-guided AI skill for founders and inventors. It runs in your own AI assistant account and helps you do four things:

1. **Find candidate inventions** in what your team has built: what was hardest to make work, where standard tools fell short, and what you built that customers never see.
2. **Screen one invention** on the factors a patent attorney would weigh. It flags possible filing deadlines the moment they come up.
3. **Give a plain-language patent outlook** (High, Medium or Low, with the reasons why) and seven quick answers anyone can follow, such as "Is it the kind of thing patents cover?" and "Is there a clock running?"
4. **Produce a private inventor worksheet** that captures how the invention works, how it differs from the closest alternatives, a worked example, who contributed, and the dates that matter. You bring the worksheet to a patent attorney, so the first meeting starts with substance instead of background.

If you'd like something to share with a co-founder or investor, it can also produce an optional **summary** with technical details left out.

Built by [Tchakerian Law](https://tchakerianlaw.com/), fractional in-house IP counsel for startups.

> **Not legal advice.** This is a self-screening and education tool. It does not give patentability opinions, it does not search prior art, and it does not create an attorney-client relationship. Timing notes flag events that *may* matter; only an attorney can confirm a deadline. See [LICENSE.md](LICENSE.md).

---

## What it checks

| Factor | What it asks |
|---|---|
| Patent eligibility | Is this a concrete technical solution, or an abstract idea? This is the big hurdle for software and AI. |
| Difference from known alternatives | Have you named the closest existing approaches and a specific difference from each? |
| Non-obviousness signals | What would an expert have expected, and what actually happened? |
| Technical detail | Could a patent application explain how to make and use it? |
| Ownership | Does the company actually own it? |
| Inventorship | Who conceived it? This includes how to think about AI-assisted work. |
| Business value | Is it worth patenting, or is it better kept as a trade secret? |
| Timing and filings | Is there an earlier provisional, a launch, demo, pitch, pilot or sale, or an upcoming event that may affect a filing deadline? |

## The two outputs

| | Private inventor worksheet | Shareable summary (optional) |
|---|---|---|
| Purpose | Your record, to bring to a patent attorney | Something to show a co-founder or investor |
| Layout | Simple view on top (outlook, quick answers, next steps); full detail one click below | One page |
| Technical details | Yes, in your own words | Left out |
| Timing, ownership and inventorship issues | Yes | Left out unless you opt in |
| Label | Private & confidential | "Technical details omitted. Review before sharing." |

Keep the worksheet private. Bring it to a patent attorney **after** the attorney has cleared conflicts and agreed to receive it, and use an NDA before sharing technical details with anyone else.

## Your information

- The skill runs inside **your own** AI assistant account. It's a set of instructions and templates, not an offline program. Your conversation is processed by your AI provider under its terms. Tchakerian Law never sees what you type.
- The skill does not search the web for your invention.
- The skill won't point you to specific patents, papers or competing products. It uses general, technology-area guidance to ask sharper questions, and leaves any prior-art search to your patent attorney.
- If your invention is sensitive, check whether your account allows your conversations to be used for model training, and switch that off if you can. Never share a public link to the chat.

**Is describing my invention to an AI tool a "public disclosure"?** No court has decided this yet. Prior art has to be available to the public, and a private conversation under a provider's normal terms generally isn't. The clearer risks are publicly shared chat links, and countries with no grace period (much of the world outside the US). If you're about to launch, or the invention is highly sensitive, talk to a patent attorney before putting details into any AI tool.

## Install

**Claude (claude.ai or the Claude desktop app)**
1. Download [invention-screener.zip](https://github.com/Tchlaw/Invention-Screener/raw/main/dist/invention-screener.zip) (direct download).
2. Add it as a skill in Claude's settings. Skills must be enabled for your account.
3. Start a chat and say: *"Screen my invention"* or *"Help me find what's patentable in what we've built."*

**Tip:** if you have a write-up, blog post or spec, attach it as a PDF rather than pasting a link. Many sites block AI assistants from opening links.

**Claude Code**
```bash
git clone https://github.com/Tchlaw/Invention-Screener.git
cp -r Invention-Screener/invention-screener ~/.claude/skills/
```

**Other AI assistants**
Paste `invention-screener/SKILL.md` and the files in `references/` into a project or custom-instructions area, and ask it to fill in the templates in `assets/` at the end. Results vary by assistant.

## What's in the repo

```
invention-screener/
  SKILL.md                            the skill
  references/interview-guide.md       opening choice, discovery path, interview rounds
  references/screening-framework.md   factor ratings, timing rules, wording rules
  references/state-of-tech/           general guidance for 16 technology areas (AI, robotics, chips, energy, biotech, space and more)
  assets/worksheet-template.html      private inventor worksheet (default output)
  assets/summary-template.html        optional shareable summary
examples/sample-worksheet.html        worksheet for a fictional invention
examples/sample-summary.html          summary for the same fictional invention
dist/invention-screener.zip           ready-to-upload skill
```

## Ready to talk to a patent attorney?

Email **shant@tchakerianlaw.com** to book a call. Please don't send the worksheet or other confidential details before you've spoken.

## License

Free for inventors and companies to use on their own inventions. Law firms, IP service providers and legal-tech companies may not use it to serve others, build on it, or redistribute it. See [LICENSE.md](LICENSE.md).

---

*Attorney advertising. Tchakerian Law · Shant Tchakerian · 1146 N Central Ave #393, Glendale, CA 91202 · shant@tchakerianlaw.com.*
