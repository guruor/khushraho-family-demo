# Product Decisions and Roadmap

**Status:** Living decision record  
**Last consolidated:** 2026-12-31

This document distinguishes agreed direction from ideas that still need validation. New decisions should include a date, rationale and consequence.

## 1. Agreed decisions

### D-001 — Happiness is the primary product outcome
**Decision:** The platform focuses on happiness and everyday well-being. EQ/SEL contributes to that outcome but is not the headline product or a traditional score-based system.  
**Rationale:** People should come for a better moment and naturally practise emotional and relationship skills along the way.  
**Consequence:** Lead with mood, joy, connection and useful experiences. Do not lead with EQ tests, grades or dashboards.

### D-002 — Start with a family demo
**Decision:** Build and test a small family experience before expanding into the full platform.  
**Rationale:** Real family use will reveal whether the experience is welcoming, understandable and genuinely enjoyable.  
**Consequence:** Prioritise a working, testable activity flow over broad feature development.

### D-003 — Include every family structure
**Decision:** Nuclear, joint and extended families are all in scope.  
**Rationale:** Family participation should not assume a particular household structure or size.  
**Consequence:** Use flexible group-size bands and inclusive activities.

### D-004 — Participation is voluntary and adaptable
**Decision:** Passing, observing, cheering and adapting are valid forms of participation.  
**Rationale:** Age, mobility, energy, confidence and comfort differ.  
**Consequence:** Avoid elimination and compulsory movement; add seated/low-impact variants.

### D-005 — No scoring of happiness or EQ
**Decision:** Do not use emotional intelligence scores, child rankings, streak pressure or public leaderboards as the core experience.  
**Rationale:** The goal is growth and connection, not performance or comparison.  
**Consequence:** Reflection remains optional and non-judgemental.

### D-006 — Static-first, privacy-conscious implementation
**Decision:** Start with plain static web technology and no backend or accounts.  
**Rationale:** Minimise cost, operational complexity and data collection while validating the experience.  
**Consequence:** Prefer HTML, CSS and vanilla JavaScript; consider backend services only when a validated need exists.

### D-007 — EQ/SEL is woven into play, connection and reflection
**Decision:** Use CASEL's five competencies as a content-design lens, not as a diagnostic rubric.  
**Rationale:** Skills can be practised naturally through games, stories, conversations and reflection.  
**Consequence:** Tag and review future activities for the skills they may exercise, without assigning participant scores.

### D-008 — KhushRaho is a working name
**Decision:** Continue using KhushRaho as the working project name.  
**Rationale:** It feels warm, memorable and culturally rooted.  
**Consequence:** Avoid legal/commercial commitment until domain and trademark clearance is completed.

## 2. Product roadmap (directional)

Roadmap stages are hypotheses, not promises or delivery dates.

### Stage 0 — Family demo (current)
- Mood and group-size activity picker.
- Small catalogue of 1–5 minute activities.
- Inclusive, zero-pressure experience.
- Try with real family members and learn.

### Stage 1 — Everyday happiness
Potential additions after validation:
- clearer mood moments and micro-challenges;
- family bingo or playful shared challenges, without guilt mechanics;
- more social play, movement and everyday connection activities;
- a better activity catalogue and content authoring model.

### Stage 1.5 — Mental and emotional well-being
- gentle emotional awareness and reflection;
- calming and decompression activities;
- general well-being education with clear non-clinical boundaries;
- professional support pathways where appropriate.

### Stage 2 — Social well-being
- family and friendship experiences;
- relationship skills, empathy, appreciation and cooperative play;
- group formats for different household sizes and contexts.

### Stage 2.5 — Work-life harmony
- desk resets and short work breaks;
- transitions between work and personal time;
- rest, routines and sustainable everyday rhythms.

### Stage 3 — Global and regional adaptation
- language and localisation;
- culturally adaptable activity catalogues;
- regional examples and community contributions;
- accessibility and device-context refinement.

The six strategic pillars (Move Well, Feel Well, Eat Well, Connect Well, Live Well, Grow Well) may inform future organisation, but they should not force premature navigation or feature expansion.

## 3. Open questions

These are intentionally unresolved:
- Should the mood input represent the person choosing the activity, the group collectively, or a quick consensus?
- How much additional context (age mix, mobility/comfort, space, available time, energy) can be requested without making the flow burdensome?
- Should activities be selected by rules, tags, curated sequences or a combination?
- What is the simplest way to capture optional feedback without collecting unnecessary personal data?
- Which language options are most useful for the first real audience?
- What offline/PWA capabilities are actually needed after observing use?
- What is the right long-term brand and domain after clearance?

## 4. Decision hygiene

When a decision changes:
1. Record the new decision and date.
2. Explain what changed and why.
3. Update affected product and technical docs.
4. Identify any implementation or migration work.
5. Do not silently replace an earlier principle with an unreviewed assumption.

## 5. External reference

CASEL framework: https://casel.org/what-is-sel/
