# Write-Up: Design Rationale for The Daily Reflection Tree

## Why These Questions

The hardest design constraint in this assignment was not the tree structure — it was writing questions that a tired employee at 7pm would actually pause over, rather than click through.

### Axis 1: Locus of Control

Rotter's original scale uses explicit framing ("Do you believe your own actions determine your outcomes?"). That framing is too on-the-nose for a reflection tool — people answer it as they *wish* they believed, not as they actually behaved today. So I inverted the approach: instead of asking about beliefs, I asked about **behavior under pressure**.

The opening question — *"If today had a weather report, what would it be?"* — uses a weather metaphor deliberately. Weather is the archetypal external-locus metaphor: things that happen to you, not things you do. Choosing "Stormy" versus "Sunny" already reveals something about how the employee frames the day — as a climate they endured, or a road they drove. The metaphor does psychological work without the employee noticing.

The follow-up questions then narrow from framing to action: *"When things got difficult, what was your first move?"* — not "what do you believe about control" but "what did you actually do?" This operationalizes Rotter's construct into concrete, observable behavior rather than abstract belief, which reduces the gap between self-report and truth.

### Axis 2: Contribution vs Entitlement

Campbell et al.'s work on psychological entitlement identifies it as a **stable trait invisible to the person holding it**. Entitled people don't believe they're entitled; they believe they're right. This made question design particularly difficult — any direct question ("Do you feel you deserve more?") would be rejected or rationalized.

The approach I took was indirect: ask about fairness, then ask about giving. The "fair day at work" question is revealing precisely because it surfaces what the employee is *tracking*. Someone oriented toward contribution might say "I have the space to do my best work" — a condition for giving, not receiving. Someone with higher entitlement tends to describe fairness in terms of recognition and credit.

But I didn't want to pathologize this. The Organ (1988) OCB framework treats discretionary contribution as something people opt *into* — not a moral baseline they're measured against. So the reflections on the entitlement branch are non-judgmental: *"It's hard to give when you feel like the score isn't even. That's fair."* The tree acknowledges the legitimacy of wanting recognition before asking the harder question.

### Axis 3: Radius of Concern

Maslow's 1969 self-transcendence paper is less known than his hierarchy, but his core observation — that the healthiest humans orient outward, finding meaning in service to something beyond themselves — is directly applicable here. The question I was trying to trigger was not "are you a good person?" but "where does your attention go when something hard happens?"

The opening question (*"When you think about today's biggest challenge — who comes to mind?"*) offers four options in a spectrum from narrow to wide: just me → my team → a specific colleague → a client or user. This is borrowed loosely from Batson's (2011) perspective-taking framework, which distinguishes between egocentric perspective (*how does this affect me*), team-centric (*how does this affect us*), and other-centric (*how does this affect them*).

The branching then tests whether the awareness was active or passive: did the wider frame actually change behavior, or was it just a thought? This is the gap Maslow pointed to — between knowing others matter and actually letting that knowing move you.

---

## How I Designed the Branching

The core trade-off in tree design was **depth vs. breadth**. A wide shallow tree (many opening questions, few follow-ups) covers more ground but feels like a survey. A deep narrow tree feels like a conversation but might miss important signals.

I chose a **mixed branching strategy**: the first question on each axis determines which *sub-tree* the employee enters (high-agency vs. low-agency; contribution-oriented vs. entitlement-oriented; wide vs. narrow radius). Within each sub-tree, there's a second branch point that further personalizes the path — so the conversation feels responsive without being a binary quiz.

**Decision nodes are invisible to the employee.** This was crucial. Every routing decision in the tree is triggered by prior answers, not by asking the employee to categorize themselves. The employee never sees "You are in the external locus path." They just experience slightly different questions.

**Reflections don't moralize.** Every reflection was written and then re-read through the lens of: *would this make someone feel ashamed, or seen?* The "victim" branch reflections don't tell employees they need to work harder. They say: *"you had more options than you used — and you already found that."* That's an observation, not a lecture.

**The axes flow as a sequence, not three separate quizzes.** The bridge nodes connect them: moving from "how you handled things" (agency) to "what you gave" (contribution) to "who else was in the picture" (radius). The progression follows a natural psychological arc — from self-efficacy to service to transcendence — that mirrors Maslow's own hierarchy if read bottom-up.

---

## What Would Improve With More Time

1. **A "previous sessions" node.** The most powerful reflection tool would ask: *"Last Wednesday you said today felt stormy. How does today compare?"* That requires session state across conversations — but it would transform this from a daily exercise into a growth tracker.

2. **Calibration questions.** Right now, the tree has no way to detect inflated self-reporting. A calibrating question like *"Did you make any promises today you're not sure you'll keep?"* would introduce some productive friction that keeps the tree honest.

3. **Axis weighting.** Not every axis matters equally to every employee on every day. Someone in a creative individual-contributor role might need more Axis 1 depth; someone in a people-manager role might need more Axis 3 depth. A short role-type intake at the start could personalize which axis gets the most questions.

4. **Soft reframes, not just hard branches.** The current tree branches cleanly at each decision node. A richer version might allow a question to accumulate *tendency* rather than categorize — so someone who gives mostly internal-locus answers but one external-locus answer gets a different reflection than someone who's consistently external. The signal/tally system already supports this; I'd use it more aggressively.

5. **Tone calibration.** The current tree speaks in one register — warm, direct, non-judgmental. A production tool might adjust tone based on accumulated signals: if someone is consistently on the external/entitlement/self-centric path over multiple sessions, the tree might gently increase its directness, not its volume. Still never moralizing — just less cushioning.
