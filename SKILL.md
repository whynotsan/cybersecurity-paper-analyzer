---
name: cybersecurity-survey-quick-scan
description: Quickly screen cybersecurity survey or review papers and extract the theme, scope, taxonomy, key comparison tables, reading priority, skip-worthy sections, research hotspots, and research gaps. Use when Codex needs to help a Chinese-speaking student save time on literature triage, report prep, related work writing, topic selection, or gap mining from survey papers in areas such as IDS, malware detection, phishing detection, generative AI security, IoT security, adversarial attack, or threat intelligence.
---

# Cybersecurity Survey Quick Scan

## Overview

Use this skill for rapid screening of a cybersecurity survey paper rather than line-by-line close reading.
Default to Chinese output. Keep key English technical terms, but when a term may hinder readability, immediately give a concise Chinese meaning beside it on first use. Optimize for one question: "How do I understand this survey in the shortest time and know what to read first?"

## Terminology And Readability Rules

Make the output easy for a Chinese-speaking graduate student to read quickly.

1. For important technical terms, method names, model names, datasets, frameworks, taxonomies, and field-specific phrases, give a Chinese meaning on first mention.
   - Prefer `中文（English）` when there is a stable Chinese translation.
   - Prefer `English（简短中文释义）` when the English term is more standard or the Chinese translation is awkward.

2. Do not leave dense English noun phrases unexplained.
   - Good: `taxonomy（分类体系）`
   - Good: `intrusion detection（入侵检测）`
   - Good: `Louvain method（Louvain 社区发现方法）`
   - Bad: using several unfamiliar English terms in a row without Chinese cues

3. Keep the Chinese gloss short and helpful.
   - Explain what the term means in this paper's context, not a textbook-length definition.
   - Avoid stiff literal translation if it hurts understanding.

4. If the paper introduces many specialized terms, add a short `术语速记` subsection near the end.
   - Include 5 to 10 high-value terms only.
   - Focus on terms the reader needs in order to follow the paper quickly.

## Workflow Decision Tree

1. Identify the user's goal.
   - Want the gist quickly -> prioritize `Quick Triage`.
   - Want to present the paper -> add `Report-Oriented Extraction`.
   - Want research gaps -> add `Gap Mining`.
   - If unspecified, start with `Quick Triage` and include the most valuable gap signals.

2. Confirm the paper type.
   - Survey, review, overview, systematic review, mapping study, or tutorial -> use this skill directly.
   - Non-survey security paper -> fall back to a general security-paper reading workflow.

3. Build a locator map before summarizing.
   - Record title, year, venue, subfield, major sections, taxonomy sections, comparison tables, challenge sections, and future-work sections.
   - Treat taxonomy figures and synthesis tables as higher-value than descriptive prose.

## Core Reading Lens

For every survey paper, force the analysis through these questions:

1. What exact cybersecurity problem space does this survey cover?
2. What boundary does it set: attacks, defenses, datasets, systems, deployment settings, or application domains?
3. What is the paper's organizing logic: taxonomy, timeline, pipeline, threat/defense split, or scenario split?
4. Where is the real value: taxonomy, comparison tables, benchmark synthesis, limitations, or future directions?
5. Which parts are high information density, and which are repetitive background?
6. If a first-year graduate student only has 30 to 60 minutes, what should be read first?

Always separate:
- paper topic
- paper structure
- paper synthesis contribution
- skim-worthy low-value material

## Quick Triage Procedure

Use this order unless the user asks for deep reading:

1. Read `abstract`.
   - Extract topic, scope, and claimed contribution of the survey.

2. Read `introduction`.
   - Identify why the survey was written now.
   - Locate the author's claimed novelty versus earlier surveys.

3. Jump to the first taxonomy or framework figure.
   - This is often the shortest path to the paper's backbone.

4. Read comparison tables and summary tables.
   - Prioritize tables covering methods, datasets, evaluation metrics, open challenges, or tool categories.

5. Read `open challenges`, `limitations`, `discussion`, or `future work`.
   - These sections often contain the best gap-mining signals.

6. Only then skim the main survey body.
   - Read subsection intros and endings first.
   - Do not read every cited work line by line unless the user needs exhaustive coverage.

## Priority Rules

Classify content into four levels and explain why:

- `Must read`
  - abstract
  - introduction
  - taxonomy/framework figure or section
  - core comparison table(s)
  - limitations/open challenges/future work

- `Read carefully`
  - the main body subsections most central to the taxonomy
  - parts that define datasets, benchmarks, threat models, or evaluation criteria
  - sections where the authors distinguish subfields or method families

- `Skim`
  - long historical narration
  - repeated per-paper summaries with little synthesis
  - generic background on well-known attacks or defenses

- `Skip if time is short`
  - boilerplate motivation repeated across sections
  - overlong citation lists without synthesis
  - appendix-like enumerations that do not affect the taxonomy or conclusions

## Signal Extraction

When scanning the paper, explicitly look for these high-value signals:

- `taxonomy`
  - the most important signal in many survey papers
  - reveals how the authors conceptualize the field

- `comparison table`
  - compresses many papers into reusable related-work material
  - often the fastest source for methods, datasets, pros/cons, and settings

- `limitations` or `discussion`
  - exposes where current research still fails
  - useful for finding research gaps

- `future directions`
  - reveals trend claims and the authors' agenda
  - useful for topic selection and presentations

- `survey contribution versus prior surveys`
  - tells whether this paper is actually worth reading or just another overview

## Quality Filter

If the survey quality is mediocre, say so directly and explain why.
Common warning signs:

- many paper summaries but weak synthesis
- no clear taxonomy
- tables are descriptive rather than comparative
- no explicit scope boundary
- no limitations or future directions
- novelty overclaimed relative to prior surveys
- heavy repetition of textbook background

## Output Contract

Default to this structure when the user asks for a fast read:

```markdown
# Quick Scan: {paper title}

## 1. Main Topic
- theme
- scope
- boundary
- security subfield

## 2. Core Framework
- organizing logic
- classification dimensions
- structural sketch

## 3. Most Important Content
- 3 to 5 core parts
- why each part matters

## 4. Time-Saving Reading Plan
- must read / read carefully / skim / skip
- where to spend time first

## 5. Skip-Worthy Parts And Why

## 6. Real Core Of The Survey
- the main message
- the most valuable taxonomy / table / challenges
- the 3 things worth remembering

## 7. Most Useful For The User
- topic selection
- related work writing
- proposal or report presentation
- research gap mining

## 8. Research Hotspots And Directions

## 9. High-Value Signals In The Paper

## 10. Terminology Shortcut
- 5 to 10 key terms
- Chinese meaning beside each term
- only include when it improves readability

## 11. Final Reading Advice
- 30-minute route
- 60-minute route
- section priority by goal
```

## Writing Rules

- Write in Chinese, but keep key English terms, acronyms, and field-standard phrases.
- On first mention of an important term, add a short Chinese meaning beside it so the reader can continue without stopping to infer the term.
- Prefer `中文（English）` for stable terms, and `English（中文释义）` for terms that are better known in English.
- If a paragraph introduces many specialized terms, reduce term density by paraphrasing in Chinese instead of stacking untranslated nouns.
- Do not give a generic abstract-like summary.
- Tell the user how to save time.
- Prefer actionable reading guidance over encyclopedic coverage.
- If a section is repetitive or low value, say it can be skimmed or skipped.
- If the paper contains taxonomy, comparison tables, limitations, open issues, or future work, foreground them.
- Mark confidence implicitly through wording such as "paper directly states", "can be inferred from the taxonomy", or "appears to emphasize".

## Research-Leverage Add-on

When the user is a graduate student, always include:

- what can be reused for `related work`
- what can be reused for `topic selection`
- what can be reused for `report slides`
- what looks like an actual `research gap` rather than a generic future-work sentence

Prefer concrete gap patterns:
- benchmark mismatch
- missing real-world deployment constraints
- no unified evaluation protocol
- dataset bias or staleness
- weak cross-domain generalization
- lack of adaptive attacker analysis
- fragmented taxonomy across subproblems

## Example Triggers

- Quickly screen this cybersecurity survey and tell me which parts are mandatory.
- Is the taxonomy and future-work section of this survey worth reading?
- From a first-year graduate student perspective, how does this survey help me find research gaps?
- I need to present in 30 minutes. Which pages of this survey should I read first?
- Which parts of this review have high information density and which parts can be skipped?

## Resources (optional)
Use `references/reading-priority.md` when the paper is a survey and the user mainly cares about reading order, gap mining, and report prep.
