# Daily Reflection Tree — DT Fellowship Submission

## Structure

```
/tree/
  reflection-tree.json        ← Part A: full tree data (47 nodes)
/agent/
  reflection-agent.html       ← Part B: runnable interactive agent
/transcripts/
  persona-1-victor-transcript.md    ← Part B: Victor / Contributing / Altrocentric
  persona-2-victim-transcript.md    ← Part B: Victim / Entitled / Self-centric
write-up.md                   ← Part A: design rationale
README.md                     ← this file
```

---

## How to Run the Agent

Open `agent/reflection-agent.html` in any modern browser. No server, no install, no dependencies. The tree is embedded in the file and runs fully client-side.

The agent:
- Loads the full 47-node tree
- Walks it node by node, auto-advancing through decision/bridge nodes
- Waits for user input at question nodes
- Accumulates signals as the session progresses
- Interpolates earlier answers into reflection text
- Produces a personalized summary based on the signals from all three axes

**No LLM is called at any point during the session.**

---

## How to Read the Tree File

`tree/reflection-tree.json` is the complete tree as structured data. Every possible conversation path can be traced by following the `next` fields and `routing` arrays.

**Node types:**

| Type | Description | User interaction |
|------|-------------|-----------------|
| `start` | Opens the session | None — auto-advances |
| `question` | Fixed-option question | Employee picks one option |
| `decision` | Internal routing based on prior answer | None — invisible, auto-advances |
| `reflection` | Insight/reframe based on path taken | Employee reads, clicks Continue |
| `bridge` | Transition between axes | None — auto-advances |
| `summary` | End-of-session synthesis | Employee reads their reflection |
| `end` | Closes the session | None |

**Signal system:**
Reflection nodes carry a `signal` field (e.g. `"axis1:internal"`). As the employee moves through the tree, signals accumulate in state. The summary node reads the dominant signal per axis to select the right summary text from a lookup table.

**Interpolation:**
Text fields with `{A1_OPEN}` get replaced at render time with the employee's earlier answer to that question node.

---

## Tree Size (Part A Requirements)

| Requirement | Minimum | This submission |
|-------------|---------|-----------------|
| Total nodes | 25+ | 47 |
| Question nodes | 8+ | 12 |
| Decision nodes | 4+ | 9 |
| Reflection nodes | 4+ | 14 |
| Bridge nodes | 2+ | 2 |
| Summary nodes | 1+ | 1 |
| Axes covered | All 3 | All 3 |
| Options per question | 3-5 | 4 each |

---

## Design Philosophy

The three axes are not independent quizzes — they form a deliberate progression:

**Axis 1 (Locus)** asks: *Did you see your own hand in today?*
Having located your agency, the natural next question is:

**Axis 2 (Orientation)** asks: *What did you do with that agency?*
Having examined what you gave, the radius naturally expands:

**Axis 3 (Radius)** asks: *Who else did that agency touch?*

The tree is designed so that the insight from each axis creates the psychological ground for the next. The bridges make this explicit.

---

## Psychological Sources

- Rotter (1954) — Locus of Control
- Dweck (2006) — Growth Mindset
- Campbell et al. (2004) — Psychological Entitlement
- Organ (1988) — Organizational Citizenship Behavior
- Maslow (1969) — Self-Transcendence
- Batson (2011) — Perspective-Taking

See `write-up.md` for the full design rationale.
