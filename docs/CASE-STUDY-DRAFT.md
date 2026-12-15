# TidyMate case study: draft copy v2

For your review. **[OWNER: ...]** marks a fact only you can confirm. Nothing here claims results, because there is no user testing or measurement yet. Lines marked *(accordion)* open on click in the page.

What changed from v1: the real research (two rounds, including the gap claim I had to withdraw), "Pass my turn", houses of six, your own experience in the background, and a new section that says plainly where the MVP stands and what is missing.

---

## Header

**TidyMate: shared chores without the awkward conversation**

A free chore tracker for housemates. One tap to finish a chore, and a kind way to pass the turn on.

| | |
|---|---|
| Year | 2026 |
| Role | Product designer, solo, building with AI |
| Type | Self-initiated MVP |
| Platform | Mobile web app |
| Status | Working MVP, not yet tested with real housemates |
| Tools | Figma, Claude Code, Firebase, GitHub |

*Hero: the promo video (20 seconds, vertical).*

---

## 01 Background: Nobody says "it's your turn"

I have lived this in rented houses in Ireland, in a student setting: the awkwardness of asking, the isolation when nobody talks about it, and the resentment that builds without anyone arguing. **[OWNER: add one or two sentences of your own, in your voice.]**

It isn't only me. A national survey by the CSO found that 49% of people in Irish house shares sometimes or often disagree about chores.

The gap is communication, not motivation. People are willing. They just don't know whose turn it is, and saying "it's your turn" feels awkward between equals.

*(accordion)* **Skipped jobs.** Nobody is sure whose turn it is, so nobody does it.
*(accordion)* **Silent resentment.** One person quietly does most of it.
*(accordion)* **Awkward to ask.** There is no manager in a house of equals, so nobody can say it without sounding like one.

**Who it's for:** people sharing a rented house, especially students, with different schedules.

---

## 02 Approach: One tap, no download, no manager

Five principles shaped every decision:

1. **The app does the talking.** Handoffs and nudges are the core.
2. **One tap to log.** If logging takes effort, people stop.
3. **A house, not a competition.** Shared progress, no ranking, no shaming.
4. **Calm first, playful second.**
5. **Joining is one tap.** A link, then Google or just a first name.

**Constraints.** A web app, so it opens from a link with nothing to install. Houses started at four people, which I picked without research, then raised to six after learning Irish house shares are often larger.

---

## 03 Research: Finding the gap without interviews

I could not run interviews, so I did desk research in two rounds and wrote down how strong each source was.

**Round 1: how the category looks.** I compared 11 chore apps on the App Store. Blue and green dominate, many apps sell competition (points, leaderboards), and plain type is the norm. This shaped the look and confirmed "a house, not a competition".

**Round 2: what is the real problem, and who already solves it?**
- The problem is real: **49% of Irish sharers disagree about chores** (CSO, 2021).
- I read eight competitor listings in full (Flatastic, Sweepy, WeDivvy, Besties, Chore Chores, Housy, BoBo, YurUp). Several already rotate chores and send reminders.
- **I was wrong first.** My first idea was that no app helps you avoid the awkward conversation. Chore Chores sells "reminders from the app instead of from each other", and WeDivvy notifies people when a chore is done. I withdrew that claim.
- Open-source apps like Donetick have rich features but need a server, so a student house cannot use them.
- MIT Technology Review reports that most apps make one person the manager and that people get defensive when notified. A developer's own roommate-bot spec landed on the same fix: nudge privately, never shame the group, allow a swap.

**What was left:** two supported gaps. First, **a kind handoff**, including a way to say "I can't" (pass my turn). Second, **free and easy for the whole house**, because several apps charge or require email or QR to invite housemates.

**Limits, stated plainly.** No interviews or tests with real people. Reddit blocked the search tool. I read listings, not the apps in use, and "not stated" in a listing does not mean a feature is missing. This is a hypothesis, not a proven gap.

*(accordion: the eight apps compared, with sources)*

---

## 04 Design: From three directions to sticker press

**Colour and type.** Three directions (Splash, Marmalade, Grape soda) on the same two screens, with the same content, so only colour and type changed.

**Feel.** Two options: *living bubbles* and *sticker press* (chunky offset shadows that press in when tapped). I chose sticker press and kept the bubbles as a light ambient layer, with a small fizz when you finish a chore. Everything stops for people who turn on "reduce motion".

**Design system.** Raw values underneath, named roles on top, with the same names in code and Figma. The roles are named the way MUI names its palette, and components are documented the way shadcn/ui documents its own. Neither library is used. **[OWNER: confirm "informed by".]**

*Visuals: the three directions, the two options compared, tokens and Figma variables.*

---

## 05 Try it

*Interactive phone mock-up (the `?demo` build). Start from Welcome, create a house, or join one by a sample invite. Nothing is saved.*

---

## 06 Deliverables: The app does the talking

**Finish a chore in one tap.** A short bubble fizz, then "Next up: Priya". One more tap opens a private message to her.

**Pass my turn.** Can't do it? One tap hands your chore to the next person, due date unchanged, with a kind private message and Undo. Nothing is posted to the group, so nobody is called out.

**Turns and a house streak.** Chores rotate, and the streak counts the house, not a person.

**Invite by link.** One link in the group chat. A housemate signs in with Google or as a guest and picks their name. Houses hold up to six people.

**Private houses.** Only people let in can see a house. The owner can reset the invite link, remove someone, or delete the house.

*Each with a short looping clip.*

---

## 07 How I used AI, carefully

I made the product decisions. Claude Code wrote most of the code, and it did research legwork and first drafts.

**What I decided:** the problem, the principles, the look, which feature to add, the trade-offs.
**What AI did:** code, Firebase setup, reading and summarising sources, drafts.

**Guardrails**
- A written brief and a rules file read every session.
- A decision log: what was chosen, why, what was rejected.
- Design changes were checked with me first, and nothing was shipped without my say.
- Before the token change, I compared the app's styles before and after, which caught a bug the AI had introduced.
- Every research claim carries a source and a strength, and vendor marketing is labelled.

**Where AI was wrong or limited**
- It said violet was the most distinctive colour. The research showed three roommate apps already use purple.
- It claimed no app solved the awkward-conversation problem. Reading the real listings disproved it.
- It could not test the security rules on an emulator, and it could not do the Firebase sign-in setup, so I did that part.

**Tools used:** Claude Code, Figma (variables), Inspo for reference research, Firebase (sign-in, database, rules, hosting), GitHub, plain HTML, CSS and JavaScript. Mobbin was planned but unavailable.

---

## 08 Build: From a file to a live product

The first version was one HTML file where each phone kept its own copy. To share a house live I added Firebase: a database that pushes changes to every phone, and sign-in.

The first sharing model had a weakness: anyone with a house's link could edit it. Before opening it up I added accounts, Google or guest sign-in, private houses, and invite codes that can be reset. A guest who later signs in with Google keeps their house.

*(accordion)* **One real bug.** A housemate tapped an invite link and saw onboarding with no explanation. I added an "Opening your house" state and a message for each way it can fail.

*Visual: a simple diagram of phone, sign-in, database, security rules and hosting.*

---

## 09 Where it stands: an MVP, not yet a launch

This is a working MVP built to learn from. It is ready for a first test with one real house. It is **not** ready for a public launch, and these are the gaps I know about:

| Gap | Why it matters | Plan |
|---|---|---|
| **No testing with real people** | I cannot yet say it works for anyone | Test with one real house, then measure |
| **No measurement** | The brief says no tracking, but proof needs evidence | Decide a privacy-respecting way to measure |
| **Privacy policy and terms: plain-language drafts only** | I store names and Google sign-in details, and EU data law applies | Have them reviewed by someone qualified before any public launch |
| **No error logging** | If someone gets stuck, I would not know | Add basic logging without tracking people |
| **Security rules never run on a test emulator** | I tested them myself, not against an attacker | Run them on the Firebase emulator |
| **Database region not confirmed** | Where data lives matters under EU rules | Check and document it |
| **No abuse protection or budget alert** | A script could fill the free tier | Turn on App Check and a budget alert |
| **Google sign-in fails in some chat apps' built-in browsers** | Invite links arrive in chat apps, so people could get stuck | Warning and "copy link" built. Detection guessed from the browser's identity string, not yet tried inside a real chat app |
| **Competitor claims come from listings** | I did not use the apps | Test the closest two in real use |

**Why call it an MVP:** it takes the riskiest idea (a kind handoff in a free, one-link app) to a state where real housemates can try it, and it is honest about what is not yet proven.

---

## 10 Takeaways

**What I learned.** Research can overturn your first idea: I had to withdraw my own gap claim. Naming the weak parts of a project is part of the work, not a flaw in it. And a feature isn't finished when it runs, it's finished when someone who has never seen it can use it.

**What's next.** Test with a real house, then close the gaps above, in that order.

*Link to the live app and the demo. Promo video again.*

---

## Not in this draft, on purpose

No quotes, no usage numbers, no "results". Add them only after testing.
