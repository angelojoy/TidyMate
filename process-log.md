# Process log

Newest first. One entry per working session.

## 2026-12-15 — 06 Deploy readiness (privacy, terms, in-app browser warning)
- **What we did:** wrote privacy and terms pages, a consent line on sign-in, and an in-app browser warning.
- **Why:** closing the biggest launch gaps the case study lists.
- **What we learned:** Google blocks sign-in in embedded browsers on its own page, so the app cannot catch it as an error and has to detect the browser first.
- **Tools used / where AI helped (and what a human verified):** Claude drafted the pages and code; Firebase's documented error codes were checked. A lawyer has not reviewed the legal text.
- **Artifacts saved in:** `privacy.html`, `terms.html`, `legal.css`, `docs/DECISIONS.md`

## 2026-12-13 — 01 Research and 02 Gap (desk research only), then a feature
- **What we did:** two rounds of web research (CSO survey, 8 competitor listings, open-source apps, MIT Technology Review, vendor blogs), then built "Pass my turn" and raised the house size to six.
- **Why:** no interviews were possible, so the gap came from desk research, with strength noted per source.
- **What we learned:** my first gap claim was wrong: competitors already remind people. The best-supported gap is a kind handoff, plus free and zero-setup for the whole house.
- **Tools used / where AI helped (and what a human verified):** Claude searched and read pages; subagents read listings. The owner chose the feature and the house size. Nothing has been verified with real users.
- **Artifacts saved in:** `docs/RESEARCH.md`, `docs/DECISIONS.md`

## 2026-12-10 — 08 Case study (interactive demo)
- **What we did:** added a `?demo` sample house to the app.
- **Why:** people reading the case study can try the product, not just look at it.
- **What we learned:** reusing the real app took little code. User testing (steps 01 and 07) is still open.
- **Tools used / where AI helped (and what a human verified):** Claude Code built and tested it in a browser; owner review still to do.
- **Artifacts saved in:** `index.html`, `docs/DECISIONS.md`

## 2026-12-04 — 05 Hi-fi design and 06 Deploy (design tokens)
- **What we did:** moved the app's colours, radius, shadows and motion into two-layer tokens (`tokens.css`), mirrored them in Figma, wrote `DESIGN.md`, planned the case study and promo video.
- **Why:** one place to change a value, and true claims about the design system in the case study.
- **What we learned:** comparing styles before and after caught a broken bubble animation. No user testing or measurement yet, so primary research and step 07 are still open.
- **Tools used / where AI helped (and what a human verified):** Claude Code wrote the code and docs and created the Figma variables. The owner approved the plan; the Figma file is not yet reviewed by the owner.
- **Artifacts saved in:** `docs/`, `DESIGN.md`, `tokens.css`

## YYYY-MM-DD — <step, e.g. 01 Research>
- **What we did:**
- **Why:**
- **What we learned:**
- **Tools used / where AI helped (and what a human verified):**
- **Artifacts saved in:** `<folder>`
