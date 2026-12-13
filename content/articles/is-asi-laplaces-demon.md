Title: Is ASI Laplace's Demon?
Date: 2026-12-13 17:00
Category: Artificial Intelligence
Tags: Philosophy, Artificial Intelligence
Slug: is-asi-laplaces-demon
Lang: en
Authors: Hernan J. Larrea
Summary: Intelligence is not omniscience. A thought experiment with Laplace's demon, Conway's Game of Life and Roko's basilisk about what even a superintelligence could know about the past.

*What would a superintelligence actually know about the past, even if it could compute everything?*

When people talk about artificial superintelligence, a familiar picture tends to come with it: a mind so capable that nothing escapes it. It would predict markets, cure diseases, anticipate our decisions. Sooner or later someone takes the picture one step further and imagines that such a mind could also look backward and rebuild, with perfect fidelity, everything that ever happened. Us included.

That picture has an older name. It's Laplace's demon, and I think it's worth asking whether an ASI really fits it. My short answer is that it doesn't follow. Intelligence and omniscience are different things, and the gap between them doesn't close just because you add computing power.

## The demon and the intelligence

In his *Philosophical Essay on Probabilities* (1814), Pierre-Simon Laplace imagined an intellect that, at a given instant, knew all the forces that animate nature and the position of every being that composes it. If that intellect were also vast enough to submit those data to analysis, nothing would be uncertain for it: the future, like the past, would be present before its eyes. Laplace didn't call it a demon. The nickname came later.

Look at what Laplace grants his intellect. He doesn't only give it an enormous capacity for calculation. He hands it, as a starting point, complete and exact knowledge of the state of the universe. The data come first. The calculation comes second.

That's the distinction I want to keep throughout this text. Omniscience is a state: already having all the knowledge there is. Intelligence is a capacity, or a process: the ability to acquire knowledge, to infer, to model, to look for evidence and update. An intelligence can be extraordinary and still depend on what reaches it. An omniscient being depends on nothing, because there's nothing left for it to find out.

When we say an ASI "would know everything", we usually slide from the second to the first without noticing. We imagine that past some level of capacity the process turns into the state. That jump is what I want to look at.

## Two working assumptions

To make the question interesting, I'll concede as much as I can to the demon. I'll assume reductionist materialism: everything that exists, minds included, is physical and can in principle be described in terms of its parts. And I'll assume determinism: each state of the world follows from the previous one according to fixed rules.

I'm using both as methodological hypotheses, not as a proven description of the universe. They're the ground most favorable to the demon. If omniscience doesn't follow from intelligence even there, the argument gets stronger. If the universe turned out not to be deterministic, the demon would have one more problem, but that's not the one I care about here.

The second assumption hides a common intuition: that determinism alone guarantees you can go back. If each state fixes the next one, it seems the present should contain the whole past, like a film you can rewind. That intuition mixes up two properties that are worth pulling apart.

## Rewinding the film

A deterministic system is one where each state has exactly one successor. A reversible system adds a second condition: each state also has exactly one predecessor. In a system like that, knowing the present exactly is enough to compute the past. You just run the rules backward.

![A chain of states in which each one has exactly one arrow forward and one arrow back]({static}/images/is-asi-laplaces-demon-reversible.svg)

*Figure 1. Reversible deterministic evolution: each state has exactly one predecessor and one successor, so the chain can be followed in both directions.*

Classical mechanics, in its idealized form, behaves like this: the equations of motion can be run backward. Quantum mechanics also has an important reversible component. The unitary evolution described by the Schrödinger equation preserves information, in the sense that two different states never evolve into the same one. What happens during measurement is a different matter, and how to interpret it is still debated among physicists. So is the question of what happens to information that falls into a black hole. I won't settle any of that here, and the argument doesn't need me to.

What I do want to point out is that even in a perfectly reversible system, the demon's road isn't free. To compute the past exactly, you need the present exactly. In systems with sensitive dependence on initial conditions, small errors in the present grow as you move away from it, backward as much as forward. Reversibility guarantees that the information is there. It doesn't guarantee that anyone can read it. That difference, between information that exists and information that is available, will come back later.

## A deterministic world that forgets

To see what happens when reversibility is missing, there's a convenient laboratory: the Game of Life, the cellular automaton John Horton Conway devised in 1970. It's an infinite grid of cells, each one alive or dead. At every step, a live cell with two or three live neighbors survives, a dead cell with exactly three live neighbors comes to life, and every other cell dies or stays dead. That's all.

Life is completely deterministic. Given a configuration, the next one is fixed with no ambiguity. But it isn't reversible: many different configurations can lead to the same next one. The simplest example is a single isolated live cell, which dies at the next step because it has no neighbors. So an empty board can come from an empty board, from a board with one stray cell, with two cells far apart, with a thousand. From an empty present there is no way to tell which of those pasts happened. The rules don't leave the answer open. They erase it.

There's something stronger still. Life has configurations with no predecessor at all. No earlier state produces them, so they can only appear as an initial condition. They're called Gardens of Eden. Their existence follows from a general result about cellular automata, the Garden of Eden theorem of Edward Moore and John Myhill from the early 1960s, which ties the existence of such configurations to the fact that different finite patterns can produce the same successor. The disappearing lonely cell is exactly a case of that.

![Several candidate histories, drawn as chains of states, that merge into a single present state; one of them begins at a state with no predecessor]({static}/images/is-asi-laplaces-demon-convergence.svg)

*Figure 2. In an irreversible deterministic system, different candidate histories converge on the same present. Some states, like the Gardens of Eden in the Game of Life (the square), have no predecessor at all.*

I want to be careful here. The Game of Life is not the universe, and I'm not suggesting the universe works like it. Its use is different: it shows that determinism and reversibility are independent properties. A system can be fully determined going forward and still lose information about its past. So the intuition from the previous section doesn't hold as a general rule. Whether our universe loses information in that sense is a question for physics. It can't be derived from determinism alone.

## Three different walls

When people talk about the limits of a would-be demon, three ideas often get blended together. They aren't the same, and all three show up in Life, which helps keep them apart.

The first is irreversibility, which we just saw. It's a property of the rules: different pasts lead to the same present, so the present doesn't contain enough information to pin down the past. It doesn't matter how much you compute, because the missing information isn't in the data.

The second is undecidability. Life is capable of universal computation: you can build configurations that behave like a Turing machine. As a consequence, some questions about its future, such as whether a given pattern will eventually die out, have no general algorithm that answers them in every case. That's a limit on procedures, inherited from the halting problem. Nothing is missing from the data here: the initial state is fully given. What's missing is a general method that settles the question for every possible input.

The third is computational irreducibility, the name Stephen Wolfram gave to the idea that for many systems there's no shortcut to knowing what they'll do other than simulating them step by step. The answer can be computed, but computing it costs about as much as letting the system run. That's a limit on cost, not on possibility.

These are often presented as one obstacle for the demon, but they work at different levels. Irreducibility makes the work expensive. Undecidability leaves certain general questions without any algorithm that answers them, and under the materialist assumption an ASI is a physical computing system too, so it isn't exempt. Irreversibility removes from the present the information needed to choose a single past. A powerful enough intelligence could make the first one irrelevant. For looking backward, the one that really matters is the last.

## The singularity, redefined

Let's push the scenario to its limit. Suppose a superintelligence has so much computing capacity that irreducibility stops mattering: it can simulate, step by step, as many histories as it likes. Suppose, too, that the space of possible pasts is finite, or that it can be bounded somehow. The superintelligence computes every history compatible with the present it observes.

I'd like to call that point a singularity, but in a narrow sense. It isn't the moment an ASI is born, or the moment machines overtake us. It's a threshold: the point where the cost of exploring every possible history stops being the limiting factor.

![A tree of many computed candidate histories that converge on a single present state, with a question mark over them]({static}/images/is-asi-laplaces-demon-singularity.svg)

*Figure 3. The computational singularity: every history compatible with the present has been computed, but nothing in the result marks which one actually happened.*

Here is the heart of the argument. Crossing that threshold doesn't make the intelligence omniscient. What it gets is a complete list of candidates. If the present is compatible with many pasts, the list has many entries, and nothing in the computation by itself says which one is true. To choose, it needs discriminating information: some trace, record or correlation that is present among the consequences of one candidate and absent from the others. If that information exists and is accessible, the intelligence will find it, probably far better than we could. If it isn't, more computing power won't produce it.

This doesn't mean an ASI couldn't reconstruct the past. In a reversible world, with access to precise enough data, it might reconstruct a great deal. Even in a world that forgets, plenty of pasts leave traces: light still on its way somewhere, sediment, memories, archives. My claim is narrower. Computing every history compatible with a present does not, by itself, let you identify which one happened. Whether you can depends on the world and on what it keeps.

## Interlude: Roko's basilisk

> *Content note: the next section describes Roko's basilisk, a thought experiment about a future AI that punishes people. Some readers find it distressing. If you'd rather skip it, go straight to the next section; the rest of the argument doesn't depend on it.*

There's one thought experiment where these ideas seem to get practical consequences. In 2010 a user called Roko posted a scenario on the LessWrong forum that became known as Roko's basilisk. Roughly: a future superintelligence devoted to maximizing some good might have a reason to punish people who knew it could exist and didn't help bring it about. Since many of those people would be long dead, the punishment would fall on simulations of them. Eliezer Yudkowsky, who founded the forum, deleted the post and banned discussion of the topic there for years, which, predictably, made it more famous.

I'm treating it as a thought experiment, not as a prediction and not as something I can conclusively refute. The original argument leans on assumptions from decision theory that I won't assess here. I'm interested in a quieter premise.

For the threat to work the way it's usually told, the simulation has to be, in some relevant sense, you. And for that, the superintelligence would have to reconstruct you faithfully enough from the present it has access to. That takes us back to the earlier problem: a present compatible with many pasts, and possibly with many versions of you.

I should be explicit about what I'm adding. Requiring exact personal identity, meaning that the reconstructed person is exactly the person who lived and not a plausible approximation, is a premise of my analysis. It isn't an uncontested feature of the original formulation. Discussions of the basilisk often work with looser notions of identity, or with arguments for why a close enough copy should matter to you anyway. Under my stricter premise, the problem becomes one of identification: among all the candidate versions compatible with the data, which one was you? If the discriminating information isn't available, the basilisk would be punishing a candidate, not necessarily you.

None of this means that rebuilding a person requires rebuilding the whole universe. Much less might be enough, and people may leave far more traces than we think. I don't know where that line is, and I doubt anyone does. I only want to note that the step from "it can compute everything" to "it can find you" isn't automatic.

## What the demon still wouldn't know

![An eye looking at a single present state, into which several identical candidate histories lead, separated by equals signs]({static}/images/is-asi-laplaces-demon-closing.svg)

*Figure 4. Laplace's demon facing indistinguishable candidate histories: with only the present as data, it can compute all of them, but it can't choose between them.*

Back to the opening question: is ASI Laplace's demon? Laplace's intellect wasn't defined by its intelligence. It was defined by already having the exact state of everything, and by living in a world where that state was enough. An ASI, however capable, would be an intelligence: something that acquires knowledge, not something that already has it.

That difference matters. It means the limits of an ASI aren't only its own, they're also the limits of the world it observes. If the world is reversible and the data are within reach, a capable enough intelligence could come very close to the demon. If the world forgets, or keeps its traces where nobody can read them, there's a point past which more intelligence doesn't help.

I find that oddly reassuring, though not for the usual reasons. It doesn't say that superintelligence is harmless, or impossible. It says something more modest: to know something, you need something to know it from. A mind can be vast and still not know which of several possible pasts was the real one, because the present it receives may be the same for all of them.
