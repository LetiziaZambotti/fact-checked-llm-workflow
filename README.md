# Fact-checked document generation with LLMs

A method for producing tailored documents with a large language model (LLM) without introducing invented facts.

> This repository documents a workflow. It contains no code. The examples use fictional people and fictional data.

## The problem

LLMs are good at adapting tone, structure and vocabulary to an audience. They also tend to fill gaps with plausible details: a date that was never there, a number rounded up, a tool or a job title that "sounds right". In a document that describes a real person's experience (a professional profile, a speaker bio, a project-team description), a single detail like that makes the whole document unreliable.

The aim: keep the LLM's strength in wording, and take away its freedom over facts.

## The approach

1. **Single source of truth.** All facts live in one master document: roles, dates, titles, responsibilities, numbers, tools and qualifications. A fact that is not in the master does not exist for the workflow. Corrections go into the master first.
2. **Base versions and an approved phrase bank.** Each recurring type of audience has a base version (sections, order, emphasis). A phrase bank holds sentences already checked against the master, so common statements are reused rather than regenerated.
3. **Constrained generation.** The tailored text is generated only from the master and the phrase bank, guided by the brief (the text the document responds to). Hard rules: never invent experience, numbers, titles, dates, tools or certifications; keep names, titles and dates exactly as in the master; reword and reorder, never add.
4. **Claim-by-claim verification.** Every statement in the draft is traced to a line in the master. Anything that cannot be traced is removed from the document and listed under **CHECKS** for a human decision.
5. **Keyword mapping.** The key terms of the brief go into a table showing where each one appears in the document, or "Not in my experience". Gaps stay visible instead of being papered over.
6. **Format checks.** The final document is rendered and checked against its format constraints (for example page count, length, layout) before use.

```
master ───────┐
phrase bank ──┼──> constrained draft ──> claim check ──> keyword map ──> format check ──> document
brief ────────┘                              │
                                             └──> CHECKS (human review)
```

## Example: Jane Doe (fictional)

Jane Doe is a fictional transport planner. She needs a speaker profile of at most 120 words for a panel on passenger data at an invented public-transport conference.

### Master (excerpt)

| ID | Fact |
|----|------|
| J1 | Transport Planner, Example City Transit, 2012 – present |
| J2 | Leads the quarterly passenger-survey report for the city council |
| J3 | Runs monthly ridership counts at 30 stations |
| J4 | Coordinated the redesign of 12 bus routes in 2013 |
| J5 | Tools: GIS software, spreadsheets |
| J6 | BSc in Geography, Example University, 2011 |

### Approved phrases (excerpt)

- **P1** (J1, J2): "Leads the quarterly passenger-survey report for the city council at Example City Transit."
- **P2** (J4): "Coordinated the redesign of 12 bus routes in 2013."

### Brief (excerpt)

> "We are looking for panellists with hands-on experience in passenger data, route planning, open data and autonomous vehicles."

### Output (excerpt)

> Jane Doe is a Transport Planner at Example City Transit, where she leads the quarterly passenger-survey report for the city council and runs monthly ridership counts at 30 stations. She coordinated the redesign of 12 bus routes in 2013. She holds a BSc in Geography from Example University.

### Claim check

| Claim | Source | Result |
|-------|--------|--------|
| Transport Planner at Example City Transit | J1 | Verified |
| Leads the quarterly passenger-survey report | J2, P1 | Verified |
| Monthly ridership counts at 30 stations | J3 | Verified |
| Redesign of 12 bus routes in 2013 | J4, P2 | Verified |
| BSc in Geography, Example University | J6 | Verified |

**CHECKS**
- The first draft said Jane "led the city's autonomous-shuttle pilot". No source line: removed.
- The first draft called Jane an "open-data expert". Not in the master: removed. Jane to decide whether any open-data work belongs in the master.

### Keyword map

| Keyword in the brief | Where it appears |
|----------------------|------------------|
| passenger data | Sentence 1 |
| route planning | Sentence 2 |
| open data | Not in my experience |
| autonomous vehicles | Not in my experience |

### Format check

- Within the 120-word limit; one paragraph; renders correctly in the conference template.

## Limits

- Verification is only as good as the master: an error there carries through to every document.
- An LLM checker can miss a paraphrase that changes meaning (for example "supported" becoming "led"). Human review of CHECKS and of verbs of responsibility remains necessary.
- Keyword mapping is lexical; synonyms need judgement.
- The method trades some speed for reliability.

## Repository contents

- `README.md` – the method and a first worked example (Jane Doe, a speaker profile).
- `templates/` – blank templates, one for each step of the method:
  `01-master.md`, `02-base-version.md`, `03-phrase-bank.md`, `04-claim-check.md`, `05-keyword-map.md`, `06-format-check.md`.
- `examples/proposal-team-section.md` – a second worked example (Alex Roe, the team section of a project proposal), including a corrected number.
- `LICENSE` – MIT.

## License

MIT – see [LICENSE](LICENSE).

## Acknowledgements
Method developed with support from NHNCD (https://nhncd.ai), an AI strategic advisory and integration firm based in Dubai. NHNCD's methodology is grounded in MIT and Oxford executive AI programmes.
