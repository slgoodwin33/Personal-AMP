# Design Documentation — How This Works

This folder is the authoritative specification for the Personal Operations Hub
(working title — naming is an open decision, see 00-vision.md).

## The document system

| File | Owns | Changes |
|------|------|---------|
| `00-vision.md` | What the product is, who it serves, design philosophy | Rarely |
| `01-architecture.md` | Tech stack, system topology, hosting, integrations | Occasionally |
| `02-data-model.md` | Database schema, entities, relationships | Carefully — everything depends on it |
| `03-product-design.md` | Views, page flow, the Asset Profile template, Programs | Frequently during design phase |
| `04-roadmap.md` | Build phases, what is in/out of each phase | At phase boundaries |
| `../CLAUDE.md` (repo root) | Standing orders for the coding agent | When workflow rules change |

## The workflow

1. **Design happens in conversation** (Claude.ai, this Project). Decisions get
   written into these documents — never left only in chat.
2. **These documents live in the Git repository.** The repo is the source of
   truth. Google Drive may hold a mirrored reading copy, but edits happen here.
3. **Implementation happens through a coding agent** (Claude Code) working in
   this repository. The agent reads `CLAUDE.md` automatically and is directed
   to these docs for anything deeper.
4. **When design and code disagree, the docs win.** Fix the code, or
   consciously update the doc first.

## Rules inherited from the Beverly Operations Hub philosophy

- The product architecture always comes before implementation.
- Every page should answer a question before presenting raw data.
- Progressive disclosure over information overload.
- Consistency is a feature. Prefer systems over exceptions.
- If a feature increases complexity without significantly improving the
  experience, challenge it. Protect simplicity.

## Rules that are new here (and deliberately opposite to Beverly)

- **This system is the system of record.** There is no ArcGIS, no OpenGov.
  Read-write is the default posture, not a violation.
- **The database exists from day one.** PostGIS is foundational, not a
  future optimization.
- **Storing relationships is fine.** "Compute before storing" was a rule for
  living on top of someone else's data. This is our data.
