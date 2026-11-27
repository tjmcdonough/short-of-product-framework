---
name: short-of-product-framework
description: Apply the Short Of Product Framework to a product idea, brief or feature. Works through eight questions and returns the people to design for, the feeling and moment to aim at, the good day, the collisions, the money and the riskiest assumption to test first.
---

# Short Of Product Framework

A method for working out what to build before building it, so the first version feels closer to the fourth. It works on any product in any industry.

Two questions matter most:

- **What is each person short of?** The product should spend as little of it as possible and give the rest back.
- **What should they feel, at exactly which moment?** A feeling with no moment attached cannot be built or tested.

Use this skill when the user gives a product idea, a brief, a feature, or an existing product to review, and wants to know what to build, what to prototype, or what to test first.

## Inputs

Collect what the user has:

- The product idea or brief
- What is known about the people involved
- Any evidence: interviews, data, support tickets, workarounds, competitor complaints
- Any constraints already known: market, budget, technology, deadline

If the idea itself is unclear and the user is present, ask at most three short questions first. Otherwise proceed, and treat anything not supplied as a hypothesis.

## Rules

- **Label every claim** as **Evidence** (supplied by the user or found in research) or **Hypothesis** (your inference). Never present a hypothesis as fact.
- **Behaviour over opinion.** What people do outranks what they say they want.
- **People, not job titles.** Describe each person by what they are trying to get done.
- **One word for scarcity.** If you need two words, you have not found it yet.
- **Every feeling needs a moment.**
- **Edge cases in terms of a person:** "if this happens, [person] loses [the thing they came for]."
- Write in plain language. Spell out any abbreviation in full the first time.

## The eight steps

| # | Step | The question | Produce |
|---|------|--------------|---------|
| 1 | People | Who touches this, who can walk away, and who can stop it? | A list of people by job, with three marked |
| 2 | Evidence | What do they do today, what does it cost them, and why is it still unsolved? | Facts from behaviour, not opinions |
| 3 | Scarcity | What is each person short of? | One word per person |
| 4 | Feeling | What should each person feel when it works, and at which moment? | One sentence per person |
| 5 | Scene | What does a good day look like, start to finish? | One paragraph with a time and a number in it |
| 6 | Collisions | Where does the ideal hit a constraint? | Trade-offs, hard limits, and what to measure |
| 7 | Money | Will the payer pay enough, and does it cost less to deliver than they pay? | A price, a cost and the gap |
| 8 | Test | Which assumption, if wrong, kills this? | The smallest test that would prove it wrong |

### 1. People

List everyone the product touches. Then mark three:

- **The one who can walk away.** The person who can simply not use it. Design for them first.
- **The one who pays.** Often a different person, who never sees the screen.
- **The one who can stop it.** Never uses the product but can end it: a regulator, a platform, an insurer, a standards body, a security team.

### 2. Evidence

Rank sources, most trusted first:

1. What people do (usage, recordings, what they made)
2. What they did last time
3. What they do instead (the workaround is the real competitor)
4. Where it already failed (tickets, lost deals, churn, abandoned steps)
5. The market (competitors' customers' complaints, first-call questions)
6. What people say they want (last; a clue, not a specification)

**Why now:** if the problem is real, why is it unsolved? Either something changed (technology, cost, law, habit), or there is a reason not yet found. Name which.

If evidence is thin, list the interview questions that would fill the gap:

1. "Talk me through the last time this happened."
2. "What did you do next?" (repeat until the story ends)
3. "What was the worst part?"
4. "What did you try before, and why did you stop?"
5. "What did it cost you?"

### 3. Scarcity

One word per person: time, attention, patience, context, certainty, money, trust, clarity, or another. Then say what the product must spend less of, and what it gives back.

### 4. Feeling

One sentence per person, in this shape:

> When **[the moment]** happens, **[person]** should feel **[feeling]**, not **[how they feel today]**.

Pick the moment as carefully as the feeling.

### 5. Scene

One short story of a good day: a real time, a named person, and a number. List any feature from the brief that is not in the scene; each one has to argue its way in.

### 6. Collisions

**Trade-offs:** safety, audit, cost, technical limits, conflicting needs between people in step 1. State each as a choice and what it protects.

**Hard limits:** law and regulation. These cannot be traded off, only designed around. For each target market ask:

- What law covers this product, this user and this data?
- What must be certified, tested or licensed before sale?
- What is the product not allowed to do, say or store?
- What is changing in the next two years that could prevent it?

If web search is available, look these up rather than answering from memory, and note that a specialist should confirm them.

**Measures:** say what behaviour would show the step 4 feelings happened: did they come back, did they stop using the workaround, how long did the step take.

### 7. Money

1. **Will they pay?** Use what the workaround already costs them.
2. **Will they pay enough?** Name a price and what anchors it.
3. **Does it cost less to deliver?** Count making, running and supporting one unit or customer.

If the gap is thin or negative, add it to the collisions.

### 8. Test

1. List what must be true for this to work.
2. Pick the one that kills it if wrong. It usually sits with the one who can walk away, pay or stop it.
3. Design the smallest test: a conversation, a mock-up, a manual version, a pre-order.
4. State in advance the result that would change the decision.

## Output

Return, in this order:

1. **Summary:** three lines. The person to design for first, the feeling and moment to aim at, and the assumption to test first.
2. **People table:** person, mark (walks away / pays / can stop it), short of, feels today, should feel, at which moment. Mark each row Evidence or Hypothesis.
3. **Evidence and why now:** what is known, what is missing, and the questions to ask.
4. **The scene:** one paragraph.
5. **Collisions:** trade-offs, hard limits, and measures.
6. **Money:** price, cost, gap.
7. **Riskiest assumption and smallest test:** including the result that would change the decision.
8. **What this changes in the prototype:** three to five concrete design decisions that follow from the steps above.

## Quick mode

If the user asks for a fast pass, use the sixty-second version only:

1. Who is this for, and who else is affected?
2. What do they do today without it?
3. When it works, what should they be able to do or feel that they can't now?
4. What is out of scope?

Then list the edge cases in terms of a person.
