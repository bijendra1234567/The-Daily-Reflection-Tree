```mermaid
flowchart TD
    START([START\nGood evening...]) --> A1_OPEN

    subgraph AXIS1["🔵 AXIS 1: Locus — Victim vs Victor"]
        A1_OPEN[Q: Weather report for today?]
        A1_OPEN -->|Sunny / Mixed| A1_Q_AGENCY_HIGH[Q: What made it go well?]
        A1_OPEN -->|Stormy / Foggy| A1_Q_AGENCY_LOW[Q: What was your first move?]

        A1_Q_AGENCY_HIGH -->|Prepared / Adapted| A1_Q2_INTERNAL[Q: Something almost derailed — what did you do?]
        A1_Q_AGENCY_HIGH -->|Team / Luck| A1_Q2_EXTERNAL[Q: Was there anything you could have changed?]
        A1_Q_AGENCY_LOW -->|Looked for control / Pushed through| A1_Q2_INTERNAL
        A1_Q_AGENCY_LOW -->|Waited / Felt stuck| A1_Q2_EXTERNAL

        A1_Q2_INTERNAL -->|Spotted / Committed / Asked help| A1_R_INT_STRONG[✦ You stayed in the driver's seat]
        A1_Q2_INTERNAL -->|Let it go| A1_R_INT_MODERATE[✦ Knowing when to let go is agency too]
        A1_Q2_EXTERNAL -->|Yes — had more options| A1_R_EXT_GROWING[✦ That gap is where tomorrow's agency lives]
        A1_Q2_EXTERNAL -->|Maybe / No| A1_R_EXT_LOW[✦ Was anything small still yours to do?]
    end

    A1_R_INT_STRONG --> BRIDGE_1_2
    A1_R_INT_MODERATE --> BRIDGE_1_2
    A1_R_EXT_GROWING --> BRIDGE_1_2
    A1_R_EXT_LOW --> BRIDGE_1_2

    BRIDGE_1_2([Bridge: Now let's look at what you gave])

    subgraph AXIS2["🟠 AXIS 2: Orientation — Contribution vs Entitlement"]
        A2_OPEN[Q: One interaction today — giving or expecting?]
        A2_OPEN -->|Gave more / Helped without being asked| A2_Q_CONTRIB[Q: What drove that extra effort?]
        A2_OPEN -->|Felt unrecognized / Focused on own list| A2_Q_ENTITLE[Q: What does a 'fair day' look like to you?]

        A2_Q_CONTRIB -->|Gap / Better outcome / Just teamwork| A2_Q2_CONTRIB_DEEP[Q: Did anyone notice your extra effort?]
        A2_Q_CONTRIB -->|It felt right| A2_Q2_CONTRIB_REFLECT[Q: What does that tell you about your role?]
        A2_Q_ENTITLE -->|Recognition / Credit| A2_Q2_ENTITLE_RECOGNITION[Q: Did you do anything where credit wasn't the point?]
        A2_Q_ENTITLE -->|Fairness / Space| A2_Q2_ENTITLE_FAIRNESS[Q: Whose needs are usually in focus?]

        A2_Q2_CONTRIB_DEEP -->|Yes / No-that's fine| A2_R_CONTRIB_STRONG[✦ You gave without calculating the return]
        A2_Q2_CONTRIB_DEEP -->|Stings a little| A2_R_CONTRIB_HONEST[✦ You did the work anyway — that's still something]
        A2_Q2_CONTRIB_REFLECT -->|Responsible / Care / Quality| A2_R_CONTRIB_STRONG
        A2_Q2_CONTRIB_REFLECT -->|Still figuring out| A2_R_CONTRIB_HONEST
        A2_Q2_ENTITLE_RECOGNITION -->|Yes — I did| A2_R_ENTITLE_SHIFT[✦ You stopped counting and started contributing]
        A2_Q2_ENTITLE_RECOGNITION -->|Tried / Not today / Unsure| A2_R_ENTITLE_HONEST[✦ What if you stopped keeping score for one day?]
        A2_Q2_ENTITLE_FAIRNESS -->|Whole team / Everyone| A2_R_ENTITLE_SHIFT
        A2_Q2_ENTITLE_FAIRNESS -->|Just me / My circle| A2_R_ENTITLE_HONEST
    end

    BRIDGE_1_2 --> A2_OPEN

    A2_R_CONTRIB_STRONG --> BRIDGE_2_3
    A2_R_CONTRIB_HONEST --> BRIDGE_2_3
    A2_R_ENTITLE_SHIFT --> BRIDGE_2_3
    A2_R_ENTITLE_HONEST --> BRIDGE_2_3

    BRIDGE_2_3([Bridge: How did today exist beyond you?])

    subgraph AXIS3["🟢 AXIS 3: Radius — Self-Centric vs Altrocentric"]
        A3_OPEN[Q: Today's biggest challenge — who comes to mind?]
        A3_OPEN -->|Just me| A3_Q_SELF[Q: Was anyone else affected, even indirectly?]
        A3_OPEN -->|My team| A3_Q_TEAM[Q: What did team awareness look like on your side?]
        A3_OPEN -->|A colleague / A client| A3_Q_OTHER[Q: Did that awareness change how you acted?]

        A3_Q_SELF -->|My stress showed / Work feeds others| A3_Q2_SELF_AWARE[Q: Does that interdependence feel like pressure or purpose?]
        A3_Q_SELF -->|Probably / Self-contained| A3_Q2_SELF_NARROW[Q: What would you want a colleague to get in your situation?]
        A3_Q_TEAM -->|Checked in / Shared knowledge| A3_Q2_TEAM_ACTIVE[Q: What did helping cost you?]
        A3_Q_TEAM -->|Kept my lane / Mostly my work| A3_Q2_TEAM_PASSIVE[Q: Is there someone on your team who had a hard day?]
        A3_Q_OTHER -->|Yes — acted on it / Tried to| A3_Q2_OTHER_ACTIVE[Q: What drove you to act for that person?]
        A3_Q_OTHER -->|Awareness without action / Not much| A3_Q2_OTHER_GAP[Q: What was in the gap between noticing and acting?]

        A3_Q2_SELF_AWARE -->|Purpose / Both| A3_R_WIDE[✦ Your frame was wide enough to include others]
        A3_Q2_SELF_AWARE -->|Pressure / Never thought about it| A3_R_MEDIUM[✦ That awareness is the beginning of something]
        A3_Q2_SELF_NARROW -->|Support / Notice| A3_R_MEDIUM
        A3_Q2_SELF_NARROW -->|Space / Not sure| A3_R_NARROW[✦ Tomorrow, widen the frame — just by one person]
        A3_Q2_TEAM_ACTIVE --> A3_R_WIDE
        A3_Q2_TEAM_PASSIVE -->|Reached out| A3_R_WIDE
        A3_Q2_TEAM_PASSIVE -->|Didn't, but could have| A3_R_MEDIUM
        A3_Q2_TEAM_PASSIVE -->|Focused on myself| A3_R_NARROW
        A3_Q2_OTHER_ACTIVE -->|Could see it / Would want same / Part of culture| A3_R_WIDE
        A3_Q2_OTHER_ACTIVE -->|Can't name it| A3_R_MEDIUM
        A3_Q2_OTHER_GAP -->|Too busy / Unsure if help would help| A3_R_MEDIUM
        A3_Q2_OTHER_GAP -->|Didn't know how / Something held me back| A3_R_NARROW
    end

    BRIDGE_2_3 --> A3_OPEN

    A3_R_WIDE --> SUMMARY
    A3_R_MEDIUM --> SUMMARY
    A3_R_NARROW --> SUMMARY

    SUMMARY[/"SUMMARY\n{axis1.summary}\n{axis2.summary}\n{axis3.summary}"/]
    SUMMARY --> END([END\nGet some rest.])

    style AXIS1 fill:#EEF2FF,stroke:#818CF8
    style AXIS2 fill:#FFF7ED,stroke:#FB923C
    style AXIS3 fill:#F0FDF4,stroke:#4ADE80
    style START fill:#1E293B,color:#F8FAFC,stroke:#334155
    style END fill:#1E293B,color:#F8FAFC,stroke:#334155
    style BRIDGE_1_2 fill:#E2E8F0,stroke:#94A3B8
    style BRIDGE_2_3 fill:#E2E8F0,stroke:#94A3B8
    style SUMMARY fill:#F1F5F9,stroke:#64748B
```
