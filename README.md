# Grill the why

**Your AI agrees with you too much. This skill makes it push back.**

[中文说明](README.zh-CN.md)

## Why

A feature used to take several people several days. Much of that was meetings and waiting, and that's where someone asked *why this, why not the other one, how will we know it works?*

Now an agent writes it in minutes. The code got faster, and the thinking got dropped. What's left happens in one head, while the agent is already running and new ideas keep pulling you sideways.

This skill puts the thinking back in five places:

- **Direction first.** Most of the questions go here. A wrong detail costs an hour. A wrong direction costs everything built on it.
- **Before the build.** Goal, approach, risk, finish line. One sentence each, in your words. It looks for something to reuse before anything gets written.
- **Around the edges.** Seven questions that find what nobody pictured, then a cut to the three that matter.
- **While it runs.** A new idea gets parked, unless it proves the goal wrong. Then you stop. If you've gone too deep, it asks whether you'd still start down this path today.
- **After each round.** Test, delete the slop, remove the twins. Refactor on the third copy. Write a rule on the second mistake.

## Install

```bash
npx skills add ShayChen817/grill-the-why
```

Or copy `skills/grill-the-why` into `~/.claude/skills/`, or wherever your agent keeps its skills. It's one Markdown file, with no scripts and no keys.

## What it does

Give it a plan, an opinion or a chat log. It picks out the claims that won't hold, says why, then asks one question at a time until they do.

> **You:** Testing matters most. And AI does in five minutes what took a team days.
>
> **It:** Wrong order on the first one. If the direction is wrong, a green test suite is still wasted work. The second is exaggerated. Writing code got faster. Alignment and review didn't, so the bottleneck moved into your head. First question: who needs this, and what happens if nobody builds it?

*An illustration of the style. Your model will word it differently.*

- **It stops you before you build.** A sentence you can't write is your next piece of work.
- **It's sharp.** "Three days of code, to find out whether they like the layout?"
- **You answer first.** It holds back its own answer until you've tried.
- **It has to be fair.** No invented objections. If your plan is sound, it says so and stops.
- **You can say "grill back".** Then it has to defend its own advice.
- **You can say "just build it".** It will, with the unanswered question left at the top. It still asks before anything you can't take back.

## Edge cases, seven ways

Walk the main action through each one and say what should happen.

**Nothing** · **Too much** · **Twice** · **Halfway** · **Together** · **Out of order** · **Someone else**

Rank them by damage, likelihood and *how long until anyone notices*. A crash gets fixed today. A wrong number that looks right gets copied for months. Take the top three and handle, block or knowingly accept each. Guarding all of them is how slop gets in.

## When it backs off

Small, reversible changes go straight through. It also steps aside when production is on fire, when nobody is there to answer, when the task came from someone else, when you're building for fun, and when what you need isn't a grilling.

## The three deeper questions

Most plans fail on ordinary questions. When those run out, it borrows one of these.

| Question | From | Use it on |
| --- | --- | --- |
| **Did it have to happen?** Which conditions had to meet, and which will be missing next time? | Late Althusser, the encounter | "It worked because we're good" |
| **What stops being yours?** Which part could you still do or judge without the tool? | Stiegler, the *pharmakon* | "AI did it in five minutes" |
| **Who are you assuming can't?** What did they see that you didn't? | Rancière, equality of intelligence | "Users just don't get it" |

Rancière studied under Althusser and broke with him, so don't expect the three to agree. The third is also aimed at mentors, this one included.

The examples in the skill are ours. None of them is a quotation. To read the originals:

- Louis Althusser, "The Underground Current of the Materialism of the Encounter", in *Philosophy of the Encounter: Later Writings, 1978–87*, trans. G. M. Goshgarian (Verso, 2006)
- Bernard Stiegler, *What Makes Life Worth Living: On Pharmacology*, trans. Daniel Ross (Polity, 2013)
- Jacques Rancière, *The Ignorant Schoolmaster: Five Lessons in Intellectual Emancipation*, trans. Kristin Ross (Stanford, 1991)

## Thanks

The one-question-at-a-time interview was made popular by Matt Pocock's [grill-me](https://github.com/mattpocock/skills). Use his for a pure interview about a design. This one challenges your claims first, and the text is written from scratch.

Apache-2.0
