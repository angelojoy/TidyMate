# Plan: TidyMate case study and promo video

Status: **questions answered, awaiting review. Nothing is built yet.** Written 2026-12-04.

## 1. What the reference does (jackylo.design, Splunkbase case study)

| Part | How it works | Why it works |
|---|---|---|
| Opening | Large title, one row of facts (year, duration, company, role, industry), full-width hero | Answers "what, when, my part" in five seconds |
| 01 Background | Short context, pain points as numbered accordions with "Open all", then original vs new | Skimmers see headlines, readers open detail |
| 02 Approach | Two constraints (time, engineering cost) | Explains scope before judging the work |
| 03 Research | Method labels, board and whiteboard images, insights in accordions, pull quotes beside the text | Evidence is visible, not just claimed |
| 04 Deliverables | One headline per feature, one or two sentences, looping muted video | Shows behaviour instead of describing it |
| 05 Takeaways | Two short reflections and a thank you | Ends on what the designer learned |

**Writing style:** very short (roughly 500 words), plain sentences, headlines that state a point, one idea per block, images and video carry the detail. A sticky side index tracks the five sections. Narrow reading column (about 640px).

## 2. Fitting your portfolio

Source: `~/Documents/Portfolio` (Astro), the same case-study template as SkyRay. It already gives a facts row, side index, `## Label / Headline` sections, captions, image grids and before/after compare. We keep your type, colour and spacing.

**New pieces to build:** accordion block, interactive phone mock-up, inline video player, "toolkit" grid for the AI and stack section.

Your SkyRay write-up is long and detailed. TidyMate should be shorter, like the reference: about 600 to 800 words on show, extra detail inside accordions.

**Safety:** the portfolio folder is on `feature/illustrated-home` with uncommitted work. I will work in a separate copy branched from `main` and not touch it.

## 3. Case study structure

**Header.** "TidyMate: shared chores without the awkward conversation". Facts: Year 2026 · Role Product designer (solo, AI-assisted) · Type Self-initiated · Platform Mobile web app · Tools. Hero: the promo video.

| # | Section | Headline | Content | Visuals |
|---|---|---|---|---|
| 01 | Background | Nobody says "it's your turn" | Problem, who it is for. Accordions: skipped jobs, silent resentment, no record | Hero screens |
| 02 | Approach | One tap, no download | Constraints and the five principles | Principle cards |
| 03 | Research | Many chore apps sell competition | 11 App Store apps compared, patterns, limits stated | Competitor colour grid |
| 04 | Design | From three directions to sticker press | Three colour directions, Option A vs B, why B | Compare views |
| 05 | Try it | Tap around | **Interactive phone mock-up** | Live demo |
| 06 | Deliverables | The app does the talking | Tick and handoff, turns and streak, invite and join, accounts and privacy | Short looping clips |
| 07 | AI | How I used AI, carefully | See section 4 | Toolkit grid, decision table |
| 08 | Build | From file to live product | Firebase sign-in, database, security rules, hosting, GitHub; simple system diagram | Diagram |
| 09 | Takeaways | What I learned, what is next | Two reflections, honest gaps, link to the live app | Promo video again |

## 4. "How I used AI, carefully"

- **Split of work:** what I decided (problem, principles, direction, trade-offs) and what AI did (code, research legwork, drafts).
- **Guardrails:** written brief, project rules file, decision log with rejected options, approval before design changes, nothing pushed without my say.
- **Where AI was wrong or limited:** a claim that violet was the most distinctive colour was corrected by research; Mobbin was unavailable; security rules could not be tested locally.
- **Toolkit, only what was really used:** Claude Code, Inspo, App Store research, Firebase (Authentication, Firestore, Hosting, security rules), GitHub and GitHub Pages, plain HTML, CSS and JavaScript.

## 5. Interactive mock-up

A **demo copy** of the app: sample house and names, no sign-in, nothing saved to the cloud, "Reset demo" button. Shown in a phone frame on desktop and full width on phones, loaded only when tapped. Visitors never create real accounts or junk data.

## 6. Promo video (matched to `trace-promo-v3.mp4`)

**What Trace does:** 20 seconds, 1080×1920 (9:16), 24 fps, no audio track. Opens on a question that sharpens in from blur. One small square travels between shots over a faint pixel field. Each shot is one large rounded card holding real app UI, a tiny spaced label with a step counter above, and one short sentence below. Shapes grow into the next shot. Ends on the app icon, name, a web address typing itself and a one-line footnote.

**TidyMate version:** same skeleton, our look. White ground, our cobalt and type, the app's bubbles in place of pixels, and one travelling bubble that becomes the tick. Built as code from real app screens, no AI video generator.

| Time | Shot | Label | Caption |
|---|---|---|---|
| 0–3s | Question sharpens in, one bubble drifting | | "Whose turn is it?" |
| 3–5s | Bubble grows into the card, welcome screen | TIDY MATE | "No more guessing." |
| 5–8s | Chore list | TODAY · 01 / 03 | "See what needs doing." |
| 8–11s | Tick pressed, bubbles fizz | DONE · 02 / 03 | "One tap." |
| 11–14s | Handoff card, next person | NEXT UP · 03 / 03 | "The app tells Priya." |
| 14–16s | Activity list filling | ACTIVITY | "Nobody has to ask." |
| 16–20s | Icon, name, web address types in | footnote: FREE · NO DOWNLOAD · TEST VERSION | |

Silent like Trace, so it reads on LinkedIn with sound off. The same 9:16 file goes in the case study. Also: LinkedIn post text and a cover frame.

## 7. Gaps to be honest about

- **No shadcn or MUI in TidyMate.** It is hand-written CSS. Design tokens, the component library and Figma variables (roadmap phases 2 to 4) are not built.
- **No user interviews or usability tests yet.** No quotes will be invented.
- **Accounts release:** the two-phone check has not been confirmed.
- The mascot is a low-resolution stand-in, so it stays out of the case study and video.

## Decisions (answered 2026-12-04)

- **Design system:** build TidyMate's own tokens and palette first, with colour roles named the way MUI does it and components documented the way shadcn does it, plus Figma variables. The case study says "informed by", never "built with".
- **Video:** match the Trace video (received 2026-12-04, analysed in section 6).
- **Testing:** publish without user testing, listed honestly as the next step.
- **Mock-up:** demo copy with sample data.

## 8. Build order (one step per session where possible)

1. Review of this plan.
2. Design tokens, `DESIGN.md` and Figma variables (roadmap phase 2), then document the main components.
3. Demo copy of the app.
4. Capture screens and clips.
5. Write the copy; you review the words.
6. Build the page and new blocks in the portfolio; check at 375px.
7. Storyboard frames in the Trace style, you review, then render the video.
8. Final review, then publish only when you say.

## 9. Still open

1. Position in the work list: proposed first, before SkyRay.
2. This plan is committed locally only. Pushing makes it public in the TidyMate repository.
