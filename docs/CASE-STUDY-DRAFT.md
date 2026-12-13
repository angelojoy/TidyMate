# TidyMate case study: draft copy v1

For your review. **[OWNER: ...]** marks a fact only you can confirm or a personal detail only you can add. Nothing here claims results, because there is no user testing or measurement yet. Lines marked *(accordion)* open on click in the page.

---

## Header

**TidyMate: shared chores without the awkward conversation**

A shared chore tracker for housemates. One tap to log a chore, and the app tells the next person it's their turn.

| | |
|---|---|
| Year | 2026 |
| Role | Product designer, solo, building with AI |
| Type | Self-initiated product |
| Platform | Mobile web app |
| Tools | Figma, Claude Code, Firebase, GitHub |

*Hero: the promo video (20 seconds, vertical).*

---

## 01 Background: Nobody says "it's your turn"

Housemates are friendly and busy. The house still needs vacuuming and the washrooms still need cleaning, but nobody says "I did it" or "it's your turn". Jobs get skipped, or the same person quietly does them, and resentment builds without anyone arguing. **[OWNER: one sentence on where you saw this, e.g. your own house.]**

The gap is communication, not motivation. People are willing. They just don't know whose turn it is, or whether it already happened.

*(accordion)* **Skipped jobs.** Nobody is sure whose turn it is, so nobody does it.
*(accordion)* **Silent resentment.** One person ends up doing most of it, and nobody talks about it.
*(accordion)* **No record.** There is nothing to point to for "I did that on Tuesday".

**Who it's for:** young professionals sharing a house of three to five, with different schedules.

---

## 02 Approach: One tap, no download

Five principles shaped every decision:

1. **The app does the talking.** Handoffs and nudges are the core, not an extra.
2. **One tap to log.** If logging takes effort, people stop.
3. **A house, not a competition.** Shared progress, no ranking, no shaming.
4. **Calm first, playful second.** Personality shows up in small moments, never in the way.
5. **Joining is one tap.** A link, then Google or just a first name.

**Constraints:** a web app, not a native one, so it opens from a link on any phone with nothing to install. A house holds up to four people, to keep the screens simple. **[OWNER: confirm the four-person reason.]**

---

## 03 Research: Many chore apps sell competition

I compared 11 chore and roommate apps on the iPhone App Store, reading each app's icon and store screenshots. That was two searches; the store then refused further requests, so I could not open individual app pages.

What I found:
- **Blue and green dominate.** They read as "clean" and "home".
- **Many apps sell competition:** leaderboards, duels, points.
- **Mascots with soft colour are common.** A mascot alone will not make us different.
- **Type is mostly plain.** That is the cheapest place to stand out.

This changed the work. A claim that violet was the most distinctive colour turned out to be wrong, because three roommate apps already use purple. I corrected it. It also confirmed the "a house, not a competition" principle: a light, calm look separates us from the neon and the scoreboards.

**Limits, stated plainly:** I looked at screenshots, not at the apps in use. Store screenshots are marketing images, so colour and tone are reliable and exact typefaces are not. I did not interview or test with anyone yet. **That is the next step.**

*(accordion: the eleven apps and what each looked like)*

---

## 04 Design: From three directions to sticker press

**Colour and type.** I put three directions side by side (Splash, Marmalade, Grape soda) on the same two screens, with the same content and layout, so only colour and type changed. Comparing on real screens says more than a swatch sheet.

**Feel.** Then I explored how the app should feel under the thumb, with two options: *living bubbles* (a quiet ambient layer) and *sticker press* (chunky offset shadows that press in when you tap). I chose sticker press and kept the bubbles from the first option as a light ambient layer, with a small fizz when you finish a chore. Everything stops for people who turn on "reduce motion".

**Design system.** The values became design tokens: raw values underneath, named roles on top, with the same names in code and in Figma. The roles are named the way MUI names its palette, and the components are documented the way shadcn/ui documents its own. Neither library is used. **[OWNER: confirm you're happy with "informed by".]**

*Visuals: the three directions, the two options compared, token and Figma variable screenshots.*

---

## 05 Try it

*Interactive phone mock-up (the `?demo` build). Start from Welcome, create a house or join one. Nothing is saved. A Reset button starts over.*

---

## 06 Deliverables: The app does the talking

**Finish a chore in one tap.** The tick plays a short bubble fizz and shows who is next: "Next up: Priya". One more tap sends her the message, so nobody has to ask.

**Turns and a house streak.** Chores can take turns between everyone, and the house builds a shared streak. It counts the house, not a person.

**Invite by link.** Send one link in the group chat. A housemate opens it, signs in with Google or as a guest, and picks their name.

**Private houses.** Only people who were let in can see a house. The owner can reset the invite link, remove someone, or delete the house.

*Each with a short looping clip.*

---

## 07 How I used AI, carefully

I made the product decisions. Claude Code wrote most of the code, and it also did research legwork and first drafts.

**What I decided:** the problem, the five principles, the look and feel, the trade-offs.
**What AI did:** wrote and tested code, set up Firebase, drafted documents.

**Guardrails**
- A written brief and a project rules file the AI reads every session.
- A decision log with what was chosen, why, and what was rejected.
- The AI asks before design changes, and nothing is shipped without my say.
- Before the token change, I compared the app's styles before and after to prove nothing changed. That check caught a bug the AI had introduced.

**Where AI was wrong or limited**
- It claimed violet was the most distinctive colour. Research showed it wasn't.
- The security rules were written but could not be run on the emulator I had, so I tested them against the live project instead. **[OWNER: confirm what you actually tested with two real phones.]**
- It could not do the Firebase sign-in setup, so I did that part myself.

**Tools used:** Claude Code, Figma (variables), Inspo for reference research, Firebase (sign-in, database, security rules, hosting), GitHub and GitHub Pages, plain HTML, CSS and JavaScript. Mobbin was planned but unavailable.

---

## 08 Build: From a file to a live product

The first version was one HTML file where each phone kept its own copy. To share a house live I added Firebase: a database that pushes changes to every phone, and sign-in.

The first version of sharing had a weakness: anyone holding a house's link could edit it. Before opening it up I moved to accounts, with Google or guest sign-in, private houses, and invite codes that can be reset. A guest who later signs in with Google keeps their house, because the same user ID is upgraded in place.

*(accordion)* **One real bug.** A housemate tapped an invite link and saw onboarding with no explanation. I added an "Opening your house" state and a message for each way it can fail.

*Visual: a simple diagram of phone, sign-in, database, security rules and hosting.*

---

## 09 Takeaways

**What I learned.** Research can overturn your first idea. A hand-made check (comparing styles before and after) is worth more than trust. And a feature isn't finished when it runs, it's finished when someone who has never seen it can use it.

**What's next, honestly.** I haven't tested TidyMate with people yet, so I can't tell you it works. The next step is a small test with four or five housemates, then measuring whether they log chores without being reminded.

*Link to the live app and the demo. Promo video again.*

---

## Not in this draft, on purpose

No quotes, no numbers about usage, no "results". Add them only after testing.
