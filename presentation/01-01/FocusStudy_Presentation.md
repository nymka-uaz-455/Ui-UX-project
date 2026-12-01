# FocusStudy — Final UX/UI Presentation

**Design, UX and Ergonomy | University of Pécs**  
**Presented by:** Nyamryenchin Tuvshin  
**Format:** 10 slides, approximately 7–9 minutes including demonstration (suggested)

---

## FocusStudy

### A flexible study planner for university students

- Organize academic tasks and deadlines.
- Identify what to study next.
- Adapt study plans when circumstances change.

**Visual:** Final Home Dashboard screenshot.


---

## Problem and Target Users

- University students manage multiple courses and competing deadlines.
- Digital distractions and unexpected events interrupt study plans.
- Tasks can take longer than expected.
- Students may struggle to decide what to study next.

**Design question:** How might we help students create realistic study plans and recover when those plans change?

**Target user:** A university student independently managing academic tasks and deadlines.


---

## User Research

Questionnaire: **12 respondents**, including 8 optional open-ended responses.

| Research finding | Respondents |
|---|---:|
| Digital distractions disrupt study plans | 10/12 (83.3%) |
| Unexpected events disrupt study plans | 9/12 (75%) |
| Tasks usually take longer than estimated | 8/12 (66.7%) |
| Preferred next-task recommendation as the most helpful feature | 5/12 (41.7%) |
| Never used a Pomodoro or study timer | 9/12 (75%) |

**Key insights:** Students need support with maintaining focus, prioritizing tasks and adapting schedules.

**Visual:** HW2 affinity map or questionnaire chart.


---

## Persona and Design Direction

**Persona:** The Deadline-Driven Student (research-informed composite).

- Goal: Complete academic tasks on time.
- Challenges: Distractions, competing deadlines and changing availability.
- Needs: Clear priorities, realistic durations and easy rescheduling.

| Selected features | Postponed features |
|---|---|
| Next-task recommendation | Automatic daily planning |
| Quick rescheduling | Gamified streaks |
| Adjustable study duration | Pomodoro countdown timer |
| Distraction-free study mode | Advanced recommendation algorithms |
| Deadline reminder preferences | University system integration |

**Visual:** Persona, journey map or impact–feasibility matrix from HW2/HW4.


---

## Information Architecture and User Flows

Four primary navigation destinations:

- **Home:** Recommended next task, daily plan and deadlines.
- **Tasks:** Academic task management.
- **Study Plan:** Scheduled sessions and rescheduling.
- **Settings:** Reminder preferences.

### Primary user journey

Home → Create Task → Schedule Task → Confirmation → Study Plan

**Alternative journeys:** Start studying, reschedule a task, recover from invalid input and create the first task from an empty state.

**Visual:** HW5 sitemap or primary user-flow diagram.


---

## Wireframes and Interactive Prototype

- Mobile-first, monochrome wireframes.
- Desktop dashboard adaptation.
- Consistent navigation and primary actions.
- Empty, error and confirmation states.
- Five named prototype starting points:
  1. Main Application Flow
  2. Task Creation, Scheduling and Validation
  3. Study Session and Rescheduling
  4. Empty State and First Task Creation
  5. Desktop Dashboard

**Visual:** Screenshot of the Figma prototype frames.


---

## Live Prototype Demonstration

**Prototype link:** [Insert shareable Figma prototype URL]

### Demonstration sequence

1. Open the Home Dashboard and identify the recommended task.
2. Add an academic task, select a deadline and estimated duration.
3. Schedule the task and show its confirmation and Study Plan entry.
4. Reschedule an existing task and show the updated schedule.
5. Start a study session and explain Complete Task versus End Session.
6. Briefly show the invalid-input or empty-state flow if time permits.


---

## Evaluation and Design Iteration

| Preliminary usability concern | Design response | Expected benefit |
|---|---|---|
| Recommended task may be overlooked | Increase its dashboard prominence | Easier task discovery |
| Rescheduling may be difficult to locate | Use consistent, visible rescheduling actions | Reduced navigation effort |
| Session-ending actions may be ambiguous | Explain Complete Task and End Session | Clearer consequences |

**Evaluation status:** These concerns originated from simulated usability evaluations. Independent participant validation and measured before-and-after results remain unconfirmed.

**Proposed validation criterion:** Three students identify the recommended task within 15 seconds without assistance.

**Visual:** Actual before-and-after screenshots of the three iterations.


---

## Mini Design System and Developer Handoff

- Semantic colour variables for backgrounds, text, actions and feedback.
- Inter typography with consistent heading and body styles.
- Four-pixel base spacing system.
- Reusable buttons, input states, task cards and navigation variants.
- Accessibility targets: 4.5:1 contrast for normal text, visible focus, descriptive labels and 48 × 48 px recommended touch areas.
- Create Task developer handoff: field specifications, interaction rules and validation requirements.

**Visual:** Figma mini design system and annotated Create Task screen.


---

## Conclusion and Future Work

### What FocusStudy delivers

- A research-informed study planning concept.
- A clickable prototype for core academic planning journeys.
- Flexible scheduling and clear task prioritization.
- A mini design system and developer handoff documentation.

### Limitations and next steps

- Small initial research sample.
- Simulated data and interactions; no backend or persistent storage.
- No live recommendation engine or reminder notifications.
- Independent usability validation and long-term effectiveness require further evidence.
- Future work: test recommendation trust and scheduling flexibility in everyday academic use.


**Thank you — Questions?**
