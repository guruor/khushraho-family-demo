# Family Demo — Scope and Experience

**Status:** V1 learning prototype  
**Primary purpose:** Learn whether a small, low-pressure activity picker helps real families create a positive shared moment.

## 1. Target experience

A family member opens the page, chooses who is joining and what kind of moment would feel good, then gets a short activity that the group can try immediately.

The intended flow:

`Who's joining? → What's everyone's mood? → Pick an activity → Enjoy together → Try another or finish`

The prototype currently implements the group-size choice, mood choice, activity suggestion and finish/try-another actions. It does not yet collect a combined mood from every participant.

## 2. Who is included?

All family structures are welcome:
- one person;
- two people;
- nuclear family;
- joint or extended family;
- a larger gathering with relatives or friends.

The group-size bands currently shown are:
- Just me;
- 2 people;
- 3–5 people;
- 6–10 people;
- 10+ people.

Activity design should account for the group's broad age mix, mobility and comfort needs, available space, time and energy. The current prototype uses group-size compatibility only; age mix and other adaptive inputs are future considerations.

No participant names or accounts are needed.

## 3. Inclusion rules

- Everyone may join at their own pace.
- Observing, cheering or passing is welcome.
- Offer seated and low-movement variants when relevant.
- Avoid jumps or demanding movements as the default.
- Prefer cooperative activities over elimination.
- Keep instructions short and allow people to adapt them.
- Do not make a person explain why they do not want to participate.
- A shared laugh or quiet moment together is a successful experience; finishing an activity is not required.

## 4. Mood choices in the current UI

- Have a laugh;
- Move a little;
- Feel calmer;
- Connect;
- Surprise us.

The broader product may later use a more expressive mood check-in such as “How are you feeling today?” The family demo deliberately keeps the choice simple and action-oriented.

## 5. Current activity catalogue

The current JavaScript catalogue contains nine short activities:

| Activity | Main intent | Inclusion/adaptation note |
|---|---|---|
| The silly story chain | Laugh, connect, surprise | Solo version with three twists |
| Mirror, mirror | Gentle movement and laughter | Seated movements; observers can cheer |
| A little appreciation circle | Connection and calm | Solo self-appreciation version |
| The one-minute reset | Calm | Comfortable posture and natural breathing |
| Living-room dance break | Movement and joy | Seated dancing, hand moves, toe taps or cheering |
| What was on the tray? | Memory and playful surprise | Adjust number of objects; cooperate as a team |
| Three good things | Reflection and connection | Small, ordinary positives count; no forced positivity |
| No-words charades | Laughter and creativity | Face/hand acting or guessing role |
| Chai-break shoulder reset | Gentle reset | Comfortable range only; skip painful movement |

The activity pool is filtered by selected mood and group-size band. If no activity exactly matches, the code falls back to mood matches. A random suggestion is shown, with a basic attempt to avoid immediately repeating the last suggestion.

## 6. Current implementation boundaries

Implemented:
- responsive single-page interface;
- group-size selector;
- mood selector;
- activity suggestion;
- activity duration, instructions and gentle adaptation note;
- try-another and finish actions;
- static PWA manifest;
- GitHub Pages workflow.

Not yet implemented:
- individual mood input from multiple family members;
- age-band or mobility/comfort selection;
- explicit available-space/time/energy adaptation;
- activity filtering by age suitability;
- EQ/SEL tags, prompts or reflection layer;
- language/localisation controls;
- offline service worker and installability verification;
- user feedback or analytics;
- activity authoring/content data separated from JavaScript.

Do not describe planned items as existing features.

## 7. V1 learning questions

1. Can a family understand the experience and start without help?
2. Do group-size and mood choices feel natural?
3. Are suggested activities appropriate for the group that is actually present?
4. Do participants feel included, especially older adults, children and people who prefer not to move?
5. Are the instructions short and clear enough to use in a noisy living room?
6. Do people enjoy the activity, and do they feel free to stop?
7. Which activities are repeated, adapted, skipped or misunderstood?
8. Does the experience create a moment of connection rather than another task to complete?

Observe and discuss rather than instrumenting family members by default. Do not infer happiness from clicks.

## 8. Acceptance criteria for the family demo

- A first-time visitor can understand the purpose quickly.
- Group size and mood can be selected on a phone.
- The suggestion is relevant to the selected mood and group-size band, or a clearly reasonable fallback is used.
- Instructions are short and actionable.
- Every activity has a considerate adaptation note.
- No account, name, personal profile or sensitive information is requested.
- No points, streaks, ranking or guilt-based completion mechanics are present.
- Users can try another suggestion or finish without penalty.

## 9. Next validation step

Use the current prototype in a real family setting. Ask lightweight questions afterwards: what felt fun, awkward, confusing, too active, too childish, or surprisingly good? Use those observations to improve the catalogue and interaction before expanding the feature set.
