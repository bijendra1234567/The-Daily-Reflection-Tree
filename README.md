# The Daily Reflection Tree
### DT Fellowship Assignment — Deterministic Reflection Agent

---

## Overview

An end-of-day reflection tool that walks an employee through a structured conversation using a decision tree. **Zero LLM calls at runtime.** The tree is loaded from a JSON data file; every branch, reflection, and summary is pre-authored.

The tree covers three psychological axes in sequence:
1. **Locus** — Victim ↔ Victor (Rotter, 1954; Dweck, 2006)
2. **Orientation** — Entitlement ↔ Contribution (Campbell et al., 2004; Organ, 1988)
3. **Radius** — Self-Centric ↔ Altrocentric (Maslow, 1969; Batson, 2011)

---

## Repository Structure

```
/tree/
  reflection-tree.json     ← Part A: the full tree data (60 nodes)
  tree-diagram.md          ← Part A: Mermaid diagram of branching structure

/agent/
  agent.py                 ← Part B: deterministic CLI agent (Python 3, no dependencies)

/transcripts/
  persona-1-victor-transcript.md   ← Part B: Priya (victor/contribution/wide radius path)
  persona-2-victim-transcript.md   ← Part B: Arjun (victim/entitlement/narrow radius path)

write-up.md                ← Part A: design rationale (2 pages)
README.md                  ← this file
```

---

## Part A: Reading the Tree

The tree is `tree/reflection-tree.json`. Each node has the following fields:

| Field | Purpose |
|-------|---------|
| `id` | Unique node identifier |
| `parentId` | Parent node (builds tree hierarchy; `null` for root and cross-tree nodes) |
| `type` | Node type — determines rendering and interaction |
| `text` | What the employee sees. `{NODE_ID.answer}` interpolates prior answers; `{axis1.summary}` etc. interpolates final summary text |
| `options` | For `question` nodes: array of fixed choices. For `decision` nodes: routing rules (`"answer=val1\|val2:TARGET"`) |
| `target` | Explicit next node (bridges, start, reflections). `null` means follow parent→child decision chain |
| `signal` | What this node records: `"axis1:internal"`, `"axis2:contribution"`, etc. |

### Node types

| Type | Employee sees | Auto-advances? |
|------|--------------|---------------|
| `start` | Opening greeting | Yes → first question |
| `question` | Question + fixed options | No — waits for input |
| `decision` | Nothing (invisible routing) | Yes → resolves routing rule |
| `reflection` | Insight/reframe text | Yes, after "Continue" |
| `bridge` | Transition between axes | Yes |
| `summary` | End-of-session synthesis | Yes, after "Continue" |
| `end` | Closing message | End of session |

### Decision node routing

```
"answer=Productive|Mixed:NODE_A;answer=Tough|Frustrating:NODE_B"
```
Reads: if the last answer was "Productive" or "Mixed", go to `NODE_A`. Decision nodes route based on `state.last_question_id` and `state.answers[last_question_id]`.

### Signals and tallies

As the employee answers, the tree accumulates per-axis tallies:
```
signal: "axis1:internal"  →  state.tallies.axis1.internal += 1
signal: "axis2:entitlement" →  state.tallies.axis2.entitlement += 1
```
The `SUMMARY` node uses `dominant_pole(axis, state)` to select the correct summary template from `summaryTemplates` and interpolates it into the summary text.

### Node count

- **Total nodes:** 60
- **Question nodes:** 22
- **Decision nodes:** 22
- **Reflection nodes:** 11
- **Bridge nodes:** 2
- **Summary:** 1
- **Start/End:** 2

Each full conversation path visits approximately 26 nodes (questions + routing + reflections + summary).

---

## Part B: Running the Agent

**Requirements:** Python 3.7+, no external dependencies.

```bash
# From the project root:
python3 agent/agent.py

# To save a transcript:
python3 agent/agent.py --save
```

The agent:
1. Loads `tree/reflection-tree.json` (path resolved relative to script location)
2. Walks from `START`, rendering each node
3. Waits for numbered input at `question` nodes
4. Routes invisibly through `decision` nodes
5. Interpolates `{NODE_ID.answer}` placeholders in reflection/summary text
6. Produces a personalized summary based on accumulated axis tallies
7. Optionally saves a session transcript to `transcripts/session_TIMESTAMP.json`

---

## Design Philosophy

> The tree is the product. The LLM is the power tool.

LLMs were used extensively during *design* — to roleplay employee personas, pressure-test question options, critique branching logic, and research the source psychology. No LLM is called at runtime. The intelligence is encoded in the structure.

For the full design rationale, see [`write-up.md`](write-up.md).
