# Architecture decision register

Decisions are ordered by how a user moves through the app.
Status: **Proposed** (under discussion) or **Accepted** (approved by me).

## D1. Who is the main user?

**Status:** Accepted (2026-12-30)

**Moment in the app:** someone opens the app for the first time. This choice decides
what the first screen asks and what they can do next.

| Option | Good | Bad |
|--------|------|-----|
| A. Dance team captain | Has the problem of placing and teaching a group; one person sets up, many benefit | Smaller group of users; may prefer to choreograph by hand |
| B. Dancer learning alone | Many possible users; simple to build | Loses formations and group parts |
| C. Choreographer or dance teacher | Skilled, teaches often | Expects detailed control; least likely to want drafted moves |
| D. Friends preparing for an event | Need the most help creating moves | Use it once; need very easy moves and screens |

**Recommendation:** A. The captain creates and edits; dancers only view their part.

**Facts:** none yet.

**Assumptions (not checked):**
- Captains spend a lot of time explaining positions and parts.
- Captains would accept a drafted routine if they can edit it.

**My idea (2026-12-30):** a general app for any role (choreographer, captain,
student, wedding guest), with a chatbot to collect details.

**Current recommendation (replaces A):** the main user is the **group organiser**, the
person arranging a small group. First example: a friend preparing a bride's-side dance
at a Punjabi wedding with 5 people of mixed ability.

**Decision:** the main user is the group organiser. The first example is a wedding group
of 5 with mixed ability. Version 1 uses simple hip-hop and party moves.

## Ideas to decide later

- How dancers get view-only access (leaning: two secret links, no accounts).
- Chat to enter details, instead of a form.
- Cute, artsy sketchbook style showing each person's steps and transitions.
- 360-degree view of the dancers.
- Song suggestions for the event (the user still uploads the audio).
- User can edit everything.
