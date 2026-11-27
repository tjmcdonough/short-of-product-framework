# Short Of Product Framework

Eight questions to answer before you build, so your first version feels closer to your fourth.

It usually takes three or four releases before a product feels right. Most of what gets learnt in beta could have been worked out before the first version was built. This framework is the set of questions that gets you there earlier, simple enough to remember and structured enough to hand to an AI assistant.

It works on any product, in any industry.

## The two questions that matter most

1. **What is each person short of?** Time, attention, patience, context, certainty. The product should spend as little of it as possible and give the rest back.
2. **What should they feel, at exactly which moment?** A feeling with no moment attached cannot be built or tested.

## The eight steps

| # | Step | The question |
|---|------|--------------|
| 1 | People | Who touches this, who can walk away, and who can stop it? |
| 2 | Evidence | What do they do today, and why is it still unsolved? |
| 3 | Scarcity | What is each person short of? |
| 4 | Feeling | What should each person feel when it works, and at which moment? |
| 5 | Scene | What does a good day look like, start to finish? |
| 6 | Collisions | Where does the ideal hit a trade-off, or a law? |
| 7 | Money | Will the payer pay more than it costs to deliver? |
| 8 | Test | Which assumption, if wrong, kills this, and what is the smallest way to find out? |

The full framework is in [docs/framework.md](docs/framework.md). A swipeable version is in [docs/short-of-product-framework.pdf](docs/short-of-product-framework.pdf), with light and dark alternatives alongside it.

## Use it with AI

The framework ships as a skill: a folder with one `SKILL.md` file of instructions. Give it a product idea, a brief or a feature, and it works through the eight steps and returns:

- the person to design for first, the feeling and moment to aim at, and the assumption to test first
- a table of everyone involved, what each is short of and what they should feel
- the good day, written as a short scene
- the trade-offs and legal limits to design around
- whether the money works
- the smallest test for the riskiest assumption
- three to five concrete changes to make to the prototype

Every claim is labelled as evidence or hypothesis, so you can see what still needs checking.

See [examples/shift-swap.md](examples/shift-swap.md) for a full run on a made-up product.

### Install in Claude

1. Download [short-of-product-framework.zip](https://github.com/tjmcdonough/short-of-product-framework/raw/main/short-of-product-framework.zip).
2. In Claude, open **Customize**, then **Skills**.
3. Click **+**, then **Create skill**, then **Upload a skill**, and choose the ZIP file.

Code execution and file creation must be turned on in your Claude settings for skills to run.

### Install with the skills command line tool

```bash
npx skills add tjmcdonough/short-of-product-framework
```

### Install in Claude Code

```bash
git clone https://github.com/tjmcdonough/short-of-product-framework.git
cp -r short-of-product-framework/skills/short-of-product-framework ~/.claude/skills/
```

### Use it anywhere else

The skill is plain Markdown. Paste the contents of [SKILL.md](skills/short-of-product-framework/SKILL.md) into any AI assistant as instructions, then give it your product idea.

### Try it

> Use the Short Of Product Framework on this idea: [your product idea]. Here is what I know about the people using it: [notes, interviews, data].

For a fast pass:

> Give me the sixty-second version of the Short Of Product Framework for [your idea].

## The sixty-second version

Before writing anything, ask:

1. Who is this for, and who else is affected?
2. What do they do today without it?
3. When it works, what should they be able to do or feel that they can't now?
4. What is out of scope?

Then say each edge case in terms of a person: "if this happens, [person] loses [the thing they came for]."

## Contributing

If you try it on a real product, open an issue and say what it changed about your first version. Improvements to the questions are welcome as pull requests.

## Licence

[Creative Commons Attribution 4.0](LICENSE). Use it, adapt it and share it, including commercially, with credit to Tom McDonough.

## Author

Tom McDonough, founder and Chief Technology Officer (CTO). [X](https://x.com/ImTomMcDonough)
