# Worked example: a shift-swap app for hospital nurses

This is the skill's output for a made-up product, to show what you get back. Nothing here describes a real company. Every line is labelled **Evidence** (given in the brief) or **Hypothesis** (inferred, still to check).

## The brief given to the skill

> An app that lets hospital nurses swap shifts with each other. Today swaps happen in a WhatsApp group and a paper book on the ward. The hospital would pay for it. We have spoken to six nurses and two ward managers.

## 1. Summary

- **Design first for:** the nurse looking for cover, who will go straight back to the WhatsApp group if the app is slower.
- **The feeling and moment to aim at:** within minutes of posting a shift, the nurse sees it covered and approved, and feels "sorted", not "I'll be chasing this all week".
- **Test first:** that ward managers will approve swaps in the app within an hour. If they won't, every nurse is left waiting and goes back to the group.

## 2. People

| Person | Mark | Short of | Feels today | Should feel | At which moment | Basis |
|---|---|---|---|---|---|---|
| Nurse needing cover | Can walk away | Time | "I'll be chasing this all week" | "Sorted" | The swap shows as approved | Evidence: six interviews |
| Nurse picking up a shift | Can walk away | Certainty | "Will this push me over my hours?" | "Safe to say yes" | Before tapping accept | Hypothesis |
| Ward manager | Approves | Attention | "Another thing to check between patients" | "One tap and done" | Approving from a notification | Evidence: two interviews |
| Hospital workforce team | Pays | Visibility | "We find out about swaps after the fact" | "The rota is true" | Opening the rota on Monday | Hypothesis |
| Union or staff representatives | Can stop it | Trust | "Is this being used to monitor us?" | "This protects staff" | Reading the data policy | Hypothesis |

## 3. Evidence and why now

**What people do today (Evidence):** post in a ward WhatsApp group, wait for a reply, then write the swap in a paper book for the manager to sign. Four of six nurses said a swap takes "days of chasing".

**The workaround is the competitor:** the group is free, instant and already on every phone. The app must be faster than posting a message, or it loses.

**Missing:**
- How often swaps are refused, and why
- Whether approved swaps ever breach rest rules today
- Who updates the official rota after a paper swap

**Questions to ask next:**
1. "Talk me through the last shift you swapped."
2. "What did you do next?"
3. "What was the worst part?"
4. "What did it cost you?"

**Why now (Hypothesis):** staff shortages have made swaps far more frequent, so the paper book no longer keeps up.

## 4. The scene

At 21:40 on a Sunday, Priya, a ward nurse, finds out she has a family commitment on Thursday's early shift. She opens the app, taps the shift and posts it. The app shows it only to the eleven colleagues who are qualified for the ward and would not break their rest hours. Sam accepts at 21:52. The ward manager approves from a notification at 07:15 on Monday, and the rota updates itself. Priya posts once and never chases.

**Features not in the scene, which must argue their way in:** chat, shift bidding, a calendar view, gamified reliability scores.

## 5. Collisions

**Trade-offs:**
- **Speed for the nurse against control for the manager.** Auto-approving like-for-like swaps protects the nurse's time; manual approval protects the manager's oversight. Choice: auto-approve when grade and skills match, manual otherwise.
- **Showing the shift to everyone against showing it only to those eligible.** Wider reach fills shifts faster; filtering protects colleagues from accepting a shift that breaks their rest hours. Choice: filter.

**Hard limits (Hypothesis, to be checked with a specialist in each market):**
- Working-time and rest-period rules for healthcare staff
- Data protection rules for employee data, including any rota or location data
- Any staffing ratio a ward must keep, which may block some swaps outright
- The hospital's own policy on who can approve a swap

**Measures:**
- Share of swaps done in the app rather than the group
- Time from posting to approval
- How many nurses post again within a month

## 6. Money

- **Will they pay?** Hypothesis: yes, if the app reduces paid agency cover. Unfilled shifts are often covered by agency staff at a premium.
- **Will they pay enough?** Anchor the price to agency spend avoided per ward, not to a per-user licence.
- **Does it cost less to deliver?** Hypothesis: the main cost is integrating with each hospital's rostering system, which could outweigh the licence for small hospitals.

**Collision added:** without a rostering integration the rota is not "true", and the payer's feeling fails. With it, onboarding is slow and expensive.

## 7. Riskiest assumption and smallest test

**Assumption that kills it if wrong:** ward managers will approve swaps in the app within an hour.

**Smallest test:** on one ward for two weeks, run swaps through a shared form that sends the manager a text message with an approve link. No app built.

**Result that would change the decision:** if the median approval time is over four hours, the product needs auto-approval rules before anything else, or it will not beat the WhatsApp group.

## 8. What this changes in the prototype

1. Posting a shift takes one tap from the home screen, with no forms.
2. The shift is shown only to colleagues who are eligible and within their rest hours.
3. Like-for-like swaps are approved automatically; the manager gets a one-tap notification for the rest.
4. The first screen after posting shows who has seen the shift and when it is likely to be covered.
5. No chat. The WhatsApp group already does that, and it would pull the app away from the scene.
