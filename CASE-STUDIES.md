# Pawtel Studio | Selected project case studies

Independent portfolio work by **Agnieszka Pawtel**. These are public showcases and prototypes, not client engagements or claimed commercial outcomes. I define the problem, creative or product direction, constraints and acceptance criteria; the project notes identify the AI contribution and the limits of each result.

## Ten Worlds Within — hide the next place inside the picture

**Problem.** Let someone travel through ten illustrated places by looking closely, without a menu or a visible cut between scenes.

**Approach and contribution.** I led the concept and art direction, chose the transitions and reviewed the result. AI tools assisted with the illustrations; OpenAI Codex assisted with the renderer, spatial viewer, passport and verification. Each picture contains a small, precisely aligned part of the next scene, so zooming into the right detail leads there.

**Evidence.** A browser atlas with ten passport stamps, a guided route and two one-minute films. A stamp is recorded only after a successful forward crossing into the next scene, and repeating a crossing does not add a duplicate. The site needs no account and includes no analytics. These are implementation facts, not measured visitor engagement.

**Try it:** [Explore the atlas](https://pawtelstudio.github.io/ten-worlds-within/#explore) · [Follow the guided route](https://pawtelstudio.github.io/ten-worlds-within/guided/#explore) · [Project notes](https://github.com/pawtelstudio/ten-worlds-within)

## The Fourth Note — make a musical pause visible

**Problem.** A short film needs to communicate a call and reply, including the pause, even to someone watching without sound.

**Approach and contribution.** I set the story, creative direction and visual design. Working with OpenAI Codex, I used three glowing points and a gap in the composition; the returning voice completes the pattern. The film and interactive score share the same musical idea.

**Evidence.** A 56-second film and a playable score. The renderer samples each voice's amplitude 240 times per second to drive pearl glow and scale. The publishing workflow checks the reconstructed film against its expected SHA-256. These are implementation facts, not measured audience comprehension.

**Try it:** [Watch the film and tap the pearls](https://pawtelstudio.github.io/the-fourth-note/) · [Project notes and publishing workflow](https://github.com/pawtelstudio/the-fourth-note)

## CueToMove 3D — fix a slipping grip without changing the gesture

**Problem.** The mug slips relative to the character's hand during a staged movement. Changing the whole animation could undermine an otherwise approved performance.

**Approach and contribution.** I defined the motion and preservation requirements and worked with AI on the agent skill and measurement workflow. Compare two frame-aligned takes using a pair of supplied 3D landmarks. Change the mug's path rather than the hand movement.

**Evidence.** At frame 70, the measured gap drops from 44 mm to 0 mm. The corrected take passes all 97 samples at a 2 mm tolerance; the original fails at frames 58–82. A second 29-frame switch example shows why intentional release must be excluded from a contact interval. The checker measures one landmark pair, not full mesh contact or physical collision.

**Try it:** [Compare the two takes](https://pawtelstudio.github.io/cue-to-move-3d/#compare) · [Reproduce the checks](https://github.com/pawtelstudio/cue-to-move-3d#quick-start)

## Video Export Check — compare two exports before delivery

**Problem.** An export may look fine in a player while failing selected technical requirements or the intended delivery brief.

**Approach and contribution.** I defined the checks, product direction and release boundaries; OpenAI Codex implemented the browser tool, UI, tests and documentation. Run the reader and scoring logic on the device, with no media upload. Compare selected platform rules separately from a custom brief.

**Evidence.** In the public A/B example, A is 1280 × 720, 3 seconds, 30 fps with audio; B is 640 × 360, 2 seconds, 25 fps without audio. Using the demo brief, A passes and B fails. Metadata review signals are separate. The public release notes describe the validation scope; this does not guarantee upload acceptance, rights clearance or support on every browser.

**Try it:** [Open A/B demo and compare](https://pawtelstudio.github.io/video-export-check/) · [Validation, privacy and limitations](https://github.com/pawtelstudio/video-export-check)

## Catalog Intake Triage — know what needs attention before catalog review

**Problem.** A fictional digital-design marketplace receives submissions with different deadlines, incomplete data and different review requirements. Urgency must not override missing rights declarations, QA failures or unclear data.

**Approach and contribution.** I set the portfolio brief, privacy limits and verification requirements; an AI assistant proposed sample rules and created synthetic data, deterministic Python code, tests and documentation. Separate deadline pressure from readiness, retain every known blocker, and route each record to a proposed next team and action. The code is public. On every push to `main`, a GitHub Actions workflow runs the tests, rebuilds the queue from the CSV and lists the urgent records on the run page. It does not assign, send or publish anything. The browser demo filters a fixed illustrative snapshot. Its separate practice case lets a visitor change the synthetic rights declaration and QA status of an overdue pack. It selects from 12 precomputed outcomes generated by the same deterministic rules, not a live production engine. It does not accept uploads or publish submissions.

**Evidence.** Of 20 fictional records, four are urgent and only one of those is ready for human catalog review. The overdue pack is still waiting for a rights declaration; all three records with missing or contradictory timestamps remain unassessed. A local regeneration of the same synthetic snapshot reproduced all four generated artifacts byte-for-byte, and the 34 automated tests passed in the first GitHub Actions run on 23 December 2026. The 12 practice outcomes preserve P1 and the two-hour overdue status, route to the appropriate team and retain all known blockers. Only Declared + Pass supplies the required evidence for a final human catalog check. This is a prototype validation, not a measured productivity gain, rights decision or production deployment.

**Try it:** [Code and workflow](https://github.com/pawtelstudio/catalog-intake-triage) · [Workflow runs](https://github.com/pawtelstudio/catalog-intake-triage/actions/workflows/triage.yml) · [Show the four urgent submissions](https://pawtelstudio.github.io/pawtelstudio/catalog.html) · [Practice changing an overdue submission](https://pawtelstudio.github.io/pawtelstudio/catalog.html#practice) · [Share feedback on the public showcase](https://github.com/pawtelstudio/pawtelstudio/issues/1)

---

[All public projects](https://pawtelstudio.github.io/pawtelstudio/) · [Feedback](https://github.com/pawtelstudio/pawtelstudio/issues/1) · Agnieszka Pawtel / Pawtel Studio
