# To Survive in the Era of AI, You Need a Good Sense of Taste

**Status:** DRAFT — not published. Drafted 2026-12-18 from the agreed outline (v5, five review rounds); revised per draft review round 1. One placeholder remains: the author's own worked example in "The honest limits" — do not invent it.
**Alt title:** When Generation Is Free, Taste Is Everything

---

Ira Glass has a famous description of how creative work begins. You get into it because you have good taste. Then, for the first couple of years, what you make isn't very good. It has ambition, but it falls short — and your taste is exactly what lets you see the shortfall. Your taste, he says, is "still killer," good enough to tell you that what you're making is a disappointment to you. His remedy is volume: do a huge amount of work, on a deadline, until your ability catches up with your taste and closes the gap.

AI flipped that gap around. This flip is the shared starting point of three essays that shaped my thinking here — "The Taste Gap," Andrew Hosken's "The Taste Premium," and "When AI Made 'Good' Free" — and I'll credit them as I go, because several of the arguments below are theirs before they are mine.

Now your ability — borrowed from the model — runs ahead of your taste. Ask for a draft and you get five before your coffee cools. Ask for ten product names, ten forecast scenarios, ten versions of the email. Making stopped being the hard part. The hard part is staring at five decent versions and knowing which one earns the cut. The model won't settle that for you: it has no preference of its own to consult, only patterns absorbed from other people's work, which pull its output toward the average of what everyone else already did. The bottleneck moved from making to choosing. Choosing is the job now.

## What taste actually is

Taste is not personal preference. Paul Graham made the point by reductio: if there is no such thing as good taste, then we can't say any painter is better than a randomly chosen eight-year-old — Leonardo and Bellini would rank no higher than Graham himself. He doesn't believe that, and neither do I. The distance between a master and the rest of us is not imaginary, so taste is real. Graham's quieter version of the argument is the one I find most useful: judgments of quality form something like a partial order. You can't rank everyone, but some people's judgment is clearly better than others', and pretending otherwise doesn't make you humble. It makes you blind.

Taste is not popularity either. Jason Liu puts it flatly: "Taste isn't consensus." And: "Taste is a kind of risk-taking. You're choosing to deviate from the safe average." Liu retells a story from *The Book of Tea* about two tea masters. In his retelling, Kobori Enshū considered himself the lesser man because he chose things most people would like, while Rikyū had the courage to love things only he could see. Liu's own gloss matters here: curiosity comes first, and "what's left after the curiosity is courage." Taste, in that telling, is the willingness to stand behind a choice the room hasn't approved yet.

So what is it, positively? I'd call it judgment with mileage. "The Taste Gap" walks through the mechanism: you make call after call, you see which ones held up, and eventually the verdict starts arriving before the reasoning does. It's the analyst who can tell a forecast is wrong from the shape of the chart, before she checks a single number. That speed isn't instinct. It's a record of past calls, compressed until it feels instant. And it isn't pure feeling, either — press on it and there's usually a reason underneath. Taste can be argued for, not just felt.

Graham's "Taste for Makers" gives the argument a working vocabulary. Four of his fourteen principles do most of the work in the AI era: good design is simple; good design solves the right problem; good design looks easy; good design is often daring. The other ten — timeless, suggestive, often slightly funny, hard, uses symmetry, resembles nature, is redesign, can copy, is often strange, happens in chunks — are worth reading, but the point here is the vocabulary itself. You cannot choose well among five options if the only word you have for the difference is "better."

## Why the bottleneck moved

Hosken describes any piece of cognitive work as a chain: choosing, then doing, then owning. Choosing is deciding which question is worth attempting and how to frame it. Doing is the production — the drafting, the gathering, the grind. Owning is deciding whether the result is worth keeping, putting your name on it, or killing it. Hosken separates upstream taste from downstream judgement; I merge them under the one word in this post, but the distinction is his and it's a useful one.

Hosken's point is that the doing is what got cheap. Gathering, drafting, first-pass analysis: near-zero cost, in seconds. And when doing gets cheap, doing stops being the scarce part. What's scarce now are the two ends of the chain — what to attempt in the first place, and whether the result deserves to survive.

The output itself hints at why. A model generates plausible continuations, and its defaults tend toward the conventional continuation — the phrasing, structure, and angle most common in its training. That's why AI output so often reads as fluent and forgettable at the same time: nothing in it is wrong, and nothing in it is yours. Andrej Karpathy, talking about AI-generated code at Sequoia Ascent in April 2026, said it more bluntly: "It can be bloated, copy-pasted, awkwardly abstracted, brittle. It works, but it is gross." Bad drafts got rarer. Great ones didn't get more common.

A VC-industry blog, The VC Corner, gave the shift a name in April 2026: "We are leaving the creation economy and entering the taste economy, an era where value comes from editing, not output." Filters beat generators, curators beat creators. I wouldn't take investment advice from a slogan, but the direction is right. When everyone can generate, the person who can tell good from merely competent is the one holding the scarce skill.

## Why the machine can't hand you its taste

"The Taste Gap" raises two of the reasons below; I'll add a third and then take the obvious objection seriously.

First, self-review is soft. AWS's failure-mode taxonomy for agents names the pattern "self-review softness": when the same model grades its own output without independent ground truth, the critique tends to come back implausibly gentle, because the grader shares the blind spots of the graded. That's a tendency, not a law — but it's the default you should design around. A verifier needs teeth the working model doesn't have.

Second, the training never pushed on it. Karpathy again, same talk: "The reason it does not improve right now is probably that it is not part of the reinforcement learning. There may be no aesthetics reward, or it is not good enough." A system gets better at what gets measured. Correctness got measured. Speed got measured. Taste mostly didn't. His conclusion is the job description for the rest of us: "You basically still have to be in charge of the aesthetics, the judgment, the taste, and a little bit of oversight."

Third, there's a trap on the human side: reading good work feels like understanding it. Roediger and Karpicke's testing-effect research showed that restudying material inflates people's confidence that they know it, even when a test would prove otherwise. Robert Bjork's work on "desirable difficulties" makes the broader point that conditions which make learning feel harder often make it stick better — with his caveat that a difficulty is only desirable when it engages productive effort and the learner can still respond successfully. That research is about retention and transfer, not aesthetic discrimination, so applying it to taste is my inference, not their finding. But the inference is hard to avoid: if fluent input makes you feel like you've learned, fluent output will make you feel like you've judged. You haven't. You've skimmed.

The one study that touches taste-as-discrimination directly is Kornell and Bjork's 2008 work on learning painters' styles. Across a series of experiments, participants studied paintings by twelve artists, some artists' work shown in blocks, others interleaved. Interleaved study produced better identification of new paintings — even though many participants believed the blocked version had taught them more. The authors' proposed mechanism is discriminative contrast: mixing categories forces you to notice what separates them. I think choosing among drafts works the same way, and for the same reason it feels like work.

Now the objection. Models *can* encode taste. RLHF is, in a real sense, taste distillation: human preferences turned into a reward signal. Reward models rank outputs; verifiers check work. Karpathy himself hedges — "I hope it improves." So the honest claim is narrower than the slogan. Taste is the moat for now, and the moat is about ends, not means. Even if taste can be partially encoded, someone still has to decide whose taste, and which standard, and that decision is itself an act of taste. The gap that matters is not how well something is done. It's whether it was worth doing.

Hosken lists three things the model lacks: a life of its own to draw a point of view from; a reason to care whether something is good or merely adequate; and the nerve to pick the unusual answer when the unusual answer is the right one. I haven't found a better list.

## How taste is actually built: the rep

The most actionable practice I found comes from "The Taste Gap," and it's small enough to do today. Generate a handful of options. Pick one. Write one sentence on why. That's a rep.

The sentence is the important part, because it forces the verdict out of the realm of vibes and into a claim you can check later. Did the option you picked actually work? Was the reason you wrote down the real reason? A month of those sentences is a training log for your own judgment, and it's the closest thing I know to a taste workout that fits inside a working day.

Around the rep, Hosken and "When AI Made 'Good' Free" describe a similar method, and it's unglamorous. Spend your attention on the best work you can find, not the average of your feed — your standard can only rise to the level of what you regularly look at. Put two things side by side and commit to a ranking before you look up the answer; that's the Kornell and Bjork result turned into a habit. And keep going past the point where it feels productive, because the distinctions you can't see yet only show up after the easy ones are exhausted.

Liu calls his version eating slowly. "I don't just listen to the single the algorithm hands me. I listen to the whole album, on record… Who's the drummer? Who's the bassist? Who produced it?" And he treats spending as voting: "When I spend money, I'm voting. For a designer, for a way of making things, for a set of decisions I want more of in the world." Both are the same move — refusing the default serving, and paying attention on purpose.

One guardrail, because taste has a failure mode: it calcifies. Experts disagree, and taste that never meets feedback curdles into snobbery. The defense is built into the method. Keep forcing the verdict, and keep checking the call against outcomes. The rep only works if reality gets a vote.

"When AI Made 'Good' Free" is blunt about the timeline, and I think it's right: nobody is born with this, and the people who have it built it by looking at good work, repeatedly, longer than is comfortable. They aren't gifted. They've spent more hours paying attention than everyone else.

## What taste looks like in practice: the two ends

Hosken's chain gives taste two places to act. Upstream, it's the choosing: which problem is worth a week of your life, which framing nobody else has tried, what is worth building at all. A perfect answer to a question nobody thought to ask is still a waste, and AI will happily produce it for you, polished and complete.

Downstream, in Hosken's terms, it's judgement and the signature — standing behind the choice, putting your name on it, accepting the outcome. Downstream is where you sort through a pile of polished, shippable options and commit to one, or, as both Hosken and "When AI Made 'Good' Free" emphasize, reject the pile entirely and start again. Sometimes the most valuable button is delete. Knowing when to throw the whole pile out — that is the work now.

Chamath Palihapitiya said a version of this on the Joe Rogan Experience in 2024, in a conversation about education: computers will be able to do "a lot of the rote thinking for us," and "the way that humans differentiate ourselves is that we're gonna have to have judgment and taste." Applying that to ownership and commitment is my extension, not his context — but I'd add the part that usually gets dropped. Taste that never commits is just a preference. Commitment without taste is just a gamble. You need both, and the committing is where it stops being an opinion and starts being a career.

## The honest limits

Let me be straight about the evidence. This argument rests mostly on practitioner essays — Graham, Liu, Hosken, and others — not on experiments. The empirical anchors are real but narrow. Doshi and Hauser's 2024 experiment on short-story writing found that AI assistance made individual stories more novel while making them more similar to each other. METR's Q4 2026 capability update found models' judgment on open-ended work lagging behind their execution. Kornell and Bjork is about paintings, not drafts. The rest is a well-argued claim, not a measured effect. I'd rather say that plainly than dress essays up as data.

Taste is also slow. There is no shortcut and no prompt that installs it. That's the bad news, and it's also why it's a moat: anything that could be acquired in an afternoon would not stay scarce for long.

And taste is not deviation for its own sake. Rikyū's courage only counts because the things he loved turned out to be worth loving. The test of a deviation is whether it works over time, on a real audience — not whether it felt brave in the moment.

[AUTHOR'S EXAMPLE NEEDED — a decision where taste changed the result. Do not invent one.]

## The shelves are full

The shelves are full now. Every draft, every version, every idea, there for the asking, generated in seconds and priced at nothing. What isn't on the shelf is the person who can walk down the aisle and say: this one, not that one.

Ability is free now. Taste is the job.

---

*Three essays shaped this argument and are worth reading directly: "The Taste Gap," Andrew Hosken's "The Taste Premium," and "When AI Made 'Good' Free."*

## Sources

- Paul Graham, "Taste for Makers" (Feb 2002), paulgraham.com/taste.html.
- Paul Graham, "Is There Such a Thing as Good Taste?" (Nov 2021), paulgraham.com/goodtaste.html.
- Jason Liu, "If You Want Taste, You're Gonna Have to Eat" (July 5, 2026), jxnl.co/writing/2026/07/05/taste/. The Rikyū/Enshū story is Liu's retelling of *The Book of Tea*.
- Andrej Karpathy, Sequoia Ascent 2026 (event April 20, 2026; his writeup April 30, 2026, karpathy.bearblog.dev). Some quoted wording follows his cleaned transcript.
- Chamath Palihapitiya, The Joe Rogan Experience #2206 (2024) — quoted fragments verified against the episode transcript, 2026-12-18; original context is education and human differentiation.
- "Ira Glass on Storytelling" (posted online 2009) — "still killer" is a cleaned quotation from the transcript.
- Kornell & Bjork (2008), "Learning Concepts and Categories: Is Spacing the 'Enemy of Induction'?", *Psychological Science* 19, 585–592.
- Roediger & Karpicke (2006) on the testing effect and inflated confidence after restudy; Robert Bjork (1994) on desirable difficulties, including the successful-response caveat.
- Doshi & Hauser (2024), *Science Advances* — AI assistance and short-story novelty/diversity.
- METR, Q4 2026 capability update (Nov 20, 2026), §3.B.2 — judgment gap in open-ended work.
- AWS, agent failure-mode taxonomy — "self-review softness."
- The VC Corner, "The Rise of the Taste Economy in the AI Era" (April 14, 2026).
- Influences, credited in text: "The Taste Gap" (alhaol.github.io, June 30, 2026); Andrew Hosken, "The Taste Premium" (Substack, Oct 15, 2026); "When AI Made 'Good' Free" (pinaldave.com, June 7, 2026).
