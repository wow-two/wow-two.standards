# Standard Standard

**Status:** active

## Subject Philosophy

A standard is a document that standardizes how a piece of work — technical or non-technical — should be done across the wow-two ecosystem: the SDK, the platforms themselves, and any team adopting wow-two. Its purpose is to give those entities one citable line to point at when a question would otherwise be re-litigated. The form follows from that purpose: **citable** — a stable address (file, section, item) the ecosystem can rely on across releases; **bounded** — it codifies the rules and nothing else; teaching lives in `wow-two-kb`, versioning in the publishing mechanism; **auditable** — every rule carries the reasoning that earned its place, so future readers can challenge it without archaeology.

## Scope

**Applies to:** every file matching `*-standard.md` under `standards/`, including this one.

## Standard Specification

### Form

1. **MUST conform to [`standard-template.md`](./standard-template.md).** The template encodes section order: `Status` field · `Subject Philosophy` · `Scope` · `Standard Specification` · `Standard Decision Record`. **MAY include** the optional `Compliance Verification` and `Related Standards`.

2. **MUST live under `standards/{domain}/`.** Filename is `{topic}-standard.md` — topic singular, lowercase, hyphenated.
   - *Example — good:* `standards/management/repo/issues/issue-standard.md`
   - *Example — bad:* `standards/issues_standard.md` (underscore, plural, no domain folder)

3. **MUST set H1 to `# {Topic} Standard`** — mirrors the filename's topic in title case.
   - *Example — good:* file `commit-messages-standard.md` → H1 `# Commit Messages Standard`
   - *Example — bad:* file `branching-standard.md` → H1 `# Branching` (missing "Standard" suffix)

### Section content

4. **Subject Philosophy MUST be one narrative paragraph (≤200 words).** It defines what the subject IS and what it is FOR. Principles are named inline as the paragraph's closing thought — `**name**` + em-dash gloss. **MUST NOT** use RFC 2119 keywords. **MUST NOT** contain bulleted lists, sub-headings, or sub-blocks.

5. **Standard Specification items MUST use RFC 2119 keywords (MUST · SHOULD · MAY).** Each item MUST be independently verifiable — a reviewer can point at the work product and say conforms / does not conform. Items MAY be grouped under H3 sub-headings; numbering MUST run continuously across groups. Examples MUST live inside the item they illustrate.
   - *Example — good:* `MUST set H1 to '# {Topic} Standard'.`
   - *Example — bad:* `Headings should be clear and consistent.` (no RFC 2119 keyword, not verifiable)

6. **Standard Decision Record MUST explain rationale, not restate rules.** SHOULD cover every non-obvious specification item with a short `Specification.N — …` entry naming what was decided and what was rejected.

### Boundaries

7. **MUST NOT contain tutorials.** When background context is needed, link to `wow-two-kb`.

8. **MUST NOT carry version, changelog, supersession, or `Owner` metadata in-file.** All of these are handled by the repo-wide publishing mechanism (see [README](../../README.md)).

9. **SHOULD cross-reference sibling standards** rather than duplicate rules. Cite as `[topic-standard](url), Specification.N`.

## Standard Decision Record

**Why this shape:** every standard is a public commitment. Predictable structure (same sections, same order) means readers don't hunt; reviewers don't re-litigate format; consumers can cite by section without breakage when content evolves.

**Per item:**

- **Specification.1** — anchoring conformance to a single template gives one source of truth for shape; the remaining specifications make individual rules citable. Rejected: skeleton-only — drift creeps in undetected. Rejected: rules-only — no canonical starting artifact for new authors.
- **Specification.2** — fixed filename and `{domain}` location let consumers compute a URL from a topic. Allowing arbitrary paths would force a registry. `{domain}` left flexible so technical and non-technical standards coexist without taxonomy disputes.
- **Specification.3** — H1-from-filename keeps GitHub previews and search results predictable. Rejected: free-form titles ("Git Commit Style Guide") — readable but breaks scan and citation.
- **Specification.4** — single paragraph forces compression; named-inline principles keep the philosophy as continuous prose, not a checklist. Banning RFC 2119 keywords keeps philosophy and specification cleanly distinct.
- **Specification.5** — RFC 2119 vocabulary is industry-standard; any reviewer knows what MUST means. Verifiable-or-cut filters out aspirational rules that can't be enforced. "Work product" rather than "code" because standards apply to non-technical work too. H3 grouping introduced for readability when item counts grow; continuous numbering preserves stable citation across re-groupings. Inline examples save a click and keep the reader grounded.
- **Specification.6** — SDR earns its keep when a reviewer asks "why this and not X?" If every non-obvious item has a one-liner, the file survives the third reader who wants to challenge it.
- **Specification.7** — tutorials drift faster than rules. Standards stay short; teaching belongs in a repo whose job is to teach.
- **Specification.8** — version metadata in-file rots and contradicts the repo-wide publishing source. One source per kind of fact.
- **Specification.9** — cross-references force a single home per rule. Duplication is the failure mode that kills standards repos.
