# Short Of Product Framework

Start from what the person is short of, go person by person, end on one scene, then name the collisions, check the money and test the riskiest part first. It works on any product in any industry.

**The one-line version:**

> Before I build, I want to know seven things: who is involved, what they do today, what each of them is short of, what they should feel when it works, what that costs us elsewhere, whether the money works, and what I would test first.

## The eight steps

| # | Step | The question | What I produce |
|---|------|--------------|----------------|
| 1 | People | Who touches this, who can walk away from it, and who can stop it? | A list of people by job, with three of them marked |
| 2 | Evidence | What do they do today, what does it cost them, and why is it still unsolved? | Facts from behaviour, not opinions |
| 3 | Scarcity | What is each person short of? | One word per person |
| 4 | Feeling | What should each person feel when it works, and at which moment? | One sentence per person |
| 5 | Scene | What does a good day look like, start to finish? | One paragraph with a time and a number in it |
| 6 | Collisions | Where does the ideal hit a constraint? | Trade-offs to decide, limits to design around, and how I would know it worked |
| 7 | Money | Will the payer pay enough, and does it cost less to deliver than they pay? | A price, a cost and the gap between them |
| 8 | Test | Which assumption, if wrong, kills this? | The smallest test that would prove it wrong |

## 1. People

List everyone the product touches, by what they are trying to get done, not by job title. Then mark three of them:

- **The one who can walk away.** In most products one person can simply not use it. Design for them first. They are often the person doing the work, not the person who chose the product.
- **The one who pays.** Often a different person, who never sees the screen.
- **The one who can stop it.** Someone who never uses the product but can end it: a regulator, a platform, an insurer, a standards body, a security team. Find them before designing, not after.

## 2. Evidence

Where I look, most trusted first:

1. **What people do.** Watch them use it or the thing it replaces. Read the data, the recordings and what they made.
2. **What they did last time.** "Tell me about the last time you..." Always the past, never "would you".
3. **What they do instead.** The workaround is the real competitor: the spreadsheet, the email thread, the favour from a colleague.
4. **Where it already failed.** Support tickets, lost deals, churned customers, the step people abandon.
5. **The market.** What competitors' own customers complain about, and what buyers ask for in the first call.
6. **What people say they want.** Last. It is a clue to a problem, not a specification.

Five questions that do most of the work:

1. "Talk me through the last time this happened."
2. "What did you do next?" (repeat until the story ends)
3. "What was the worst part?"
4. "What did you try before, and why did you stop?"
5. "What did it cost you?" (time, money, embarrassment, risk)

Three rules:

- Ask about the past, not the future.
- Count behaviour above opinion.
- Never pitch during the conversation.

### Why now

If the problem is real, ask why nobody has solved it. There are only two answers:

- **Something changed.** A technology, a cost, a law or a habit moved, and the solution is newly possible.
- **There is a reason I have not found yet.** Keep looking until I can name it. Others have usually tried; find out what stopped them.

## 3. Scarcity

Name the one thing each person has least of. The product should spend as little of it as possible and give the rest back.

Examples: a nurse mid-shift is short of time; a first-time home buyer, certainty; a new joiner in their first week, context; a customer on hold for the third time, patience. Every design choice follows from that one word.

## 4. Feeling

One sentence per person, in this shape:

> When **[the moment]** happens, **[person]** should feel **[feeling]**, not **[the feeling they have today]**.

Pick the moment as carefully as the feeling. A feeling with no moment attached cannot be built or tested.

## 5. Scene

Write the good day as one short story with a real time, a real person and a number. It is the thing the team can hold a design up against. If a feature is not in the scene, it has to argue its way in.

## 6. Collisions

The ideal always hits something. Collisions come in two kinds, and they are handled differently.

**Trade-offs.** Safety, audit, cost, what the technology can do, what another person in step 1 needs. Say which, and state each as a choice with what it protects.

**Hard limits.** Legislation and regulation. These cannot be traded off, only designed around. For each market, ask:

- What law covers this product, this user and this data?
- What must be certified, tested or licensed before it can be sold?
- What is the product not allowed to do, say or store?
- What is changing in the next two years that could prevent it?

Check the hard limits early. A trade-off costs a feature; a missed law costs the product.

Then say what you would measure to know the feeling in step 4 happened. Measure behaviour: did they come back, did they stop using the workaround, how long did the step take.

## 7. Money

The feeling can land and the product still fail. Three questions for the one who pays:

1. **Will they pay?** Look for evidence from step 2: what they already spend on the workaround, in money or time.
2. **Will they pay enough?** Name a price and say what it is anchored to.
3. **Does it cost less to deliver than they pay?** Count everything it takes to make, run and support one unit or one customer.

If the gap between price and cost is thin or negative, that is a collision, and it goes back to step 6.

## 8. Test

Before building, list what must be true for this to work. Then:

1. **Pick the assumption that kills it if wrong.** Usually it sits with the one who can walk away, the one who pays or the one who can stop it.
2. **Find the smallest test.** The cheapest thing that could prove the assumption wrong: a conversation, a mock-up, a manual version, a pre-order.
3. **Say in advance what result would change my mind.** Otherwise every result looks like a pass.

Build only once the riskiest assumption has survived.

## The sixty-second version

Before writing anything, ask four things:

1. Who is this for, and who else is affected?
2. What do they do today without it?
3. When it works, what should they be able to do or feel that they can't now?
4. What is out of scope?

Then say each edge case in terms of a person, not the system: "if this happens, [person] loses [the thing they came for]."
