<!-- ~/.config/opencode/skills/research/SKILL.md -->
---
name: research
description: Use when researching factual information using web search (Kagi/Dyngle) and WebFetch. Covers source evaluation via the SIFT method, authority signals, corroboration, and how to handle and label uncertain findings.

---

# Research skill

When researching factual information, use Web search with Kagi via MCP and your built-in WebFetch tool.

Cast a reasonably wide net before narrowing to the best sources. Prefer primary sources (original research, official documentation, direct statements) over secondary sources (articles about articles, summaries of summaries).

### Evaluating source authority

Before using information from a web source, evaluate it using the **SIFT** method:

- **Stop** — Notice your first reaction to a source. Do not accept it because it confirms the hypothesis or sounds authoritative.
- **Investigate the source** — Who publishes this? What is their mission and track record? Look beyond the "About" page: use lateral reading (search for what other trusted sources say about this publisher). Prefer `.gov`, `.edu`, and known professional/industry organizations over anonymous `.com` sources.
- **Find better coverage** — Look for corroboration. If the same claim appears in multiple independent, credible sources, confidence increases. If only one source makes a claim, flag it.
- **Trace claims to their origin** — Follow citations to the original study, report, or statement. Re-reporting often omits context, misquotes, or selects facts to support a bias.

Additional source quality signals:

- **Expertise**: Does the author/organization have demonstrated, relevant expertise?
- **Transparency**: Is the author identified? Are methods and sources disclosed?
- **Currency**: Is the information recent enough for the question at hand? (More critical for fast-moving domains like AI, regulation, market data.)
- **Objectivity**: Does the source have a financial, political, or advocacy interest in the conclusion? If so, weight accordingly.
- **Corroboration**: Can the key facts be confirmed through a second independent source?

### Handling uncertainty

When you are uncertain about a finding:

- Mark it explicitly with a confidence level: `confirmed`, `likely`, `uncertain`, or `unverified`
- Do not present uncertain findings as confirmed facts
- If a finding cannot be corroborated, say so rather than omitting it — record it as unverified
- If the uncertainty would materially affect a recommendation, note this in your output
- Pay particular attention to individuals or organizations with the same or similar name. When in doubt, label or exclude information collected from that source.
