# Least Wrong AI

## Abstract

If a species-wide baseline of physical harm can be written as bands on measured values, a governing AI can be built that, with reasonable certainty, stays inside those bands, imports no further human values, pursues nothing without bound, and keeps a world of automated abundance stable while expanding it on demand within its means. Subjective flourishing inside this enclosure is illustrated in §5.

The theorem rests on four givens. The Horizon is established scientific theory and evidence. The Compromise is the species-wide baseline. A plan is executed if and only if it satisfies the Compromise. The training pays nothing for a plan that misses the Compromise. On these it proves saturation, that nothing in the system pursues anything without bound; and containment, that nothing the system causes takes a value out of its band, at that band's bar, as the Horizon predicts. Attraction, that a value which leaves its band is returned and held, is proved at the hit rate the training yields, which is measured; where the means do not suffice, the answer is no and humanity is told. Any remaining risk is nature or a human choice, not a rogue AI.

## 1. Scope

As of 2026 it is beyond reasonable doubt that AI will do everything a human can do, and do it better. The technology's potential therefore ranges from global abundance to global extinction. What should this powerful AI do? Who gets to decide? How do we control it?

**Individuals**: Letting each person use the AI however they want would eventually allow a single human to destroy the world. No global constitution or infrastructure currently exists that can constrain AI long term.

**Humanity**: There is no agreed-upon definition of "good" or "meaning" to hand to the AI as a terminal purpose. Mapping the human brain to physically measure "good" is unpopular.

**Race**: Whoever builds a sufficiently powerful AI first effectively conquers the world and gets to define "good". To win the race, they need to let the AI improve itself. Teaching an agentic AI "good" and letting it iterate on itself risks "misalignment", where the AI does whatever it wants, whether humans like it or not.

To leave the race, a large coalition needs to be mobilized by a credible alternative. This paper explores how much prosperity can be offered based on a plausible common denominator:

1. What do eight billion people actually *need* from AI to live? A sustainable world, with reasonable protection from unacceptable levels of harm.
2. What do they *want* to fill their lives with meaning? As much freedom as possible inside that stable world to decide for themselves, based on their values and preferences. Ideally, nothing is done to a person, and nothing is asked of them, without their consent, except being stopped from harming others (the harm principle).

Two lines of thought each answer one question, and each struggles with the other. A measured and specified AI can be controlled, but has no place for subjective values or meaning. Self-determination, equality and the harm principle solve those, but lack neutral enforcement and efficient provision. Joined, each supplies what the other lacks. This was never possible before, because whoever held power also held preferences.

The AI controls the physical power, but only reacts to human requests and pre-commitments. Humanity only needs to agree on the lines that neither humans nor AI may cross deliberately or carelessly without the affected person's consent. Within those lines, every individual or group with shared values lives freely and the AI provides on demand, within its means.

Section 5 gives one possible example of a big cake, shared equally, with no centralized human power, humanity still in control of the AI, and individual and cultural values and meaning intact unless they dominate others.

Plausible antecedents are credited in a separate document, *Antecedents* (https://github.com/WhitePhoenixDev/least-wrong-ai/blob/main/Antecedents.pdf); the paper itself uses its own definitions. The paper claims that the core holds together with reasonable certainty, not that every detail is settled.

## 2. Definitions and givens

- **The World** W: tensors of slices of reality as instruments report or forecast them. *Plain:* the territory of the world, such as resources, tools, running plans, humans and the environment, mapped by measurement.
- **The Horizon** H: a set of transformation functions (f: W → W) that map causality inside the measurable territory: scientific theory and its evidence, simulation included. *Plain:* when something happens in the World W, what consequences and side effects can be estimated, and with what confidence? Only measurement changes H: whatever it shows to predict better becomes the new H.
- **Band**: an interval in a dimension of W, with a bar: a required confidence and time horizon. An edge may have a buffer. An edge may be relative to other bands. A social band bounds what is done to a person or their belongings. *Plain:* parts of the world which are not allowed to change beyond certain thresholds. Example: "Global CO₂ in % of breathable air [0, 0.5] 99.99% in any 100 years".
- **The Compromise** C: a set of consistent bands, defining a region inside W. *Plain:* humanity agrees on boundaries the world must avoid crossing; everything inside is allowed. Any part of the system that must not change without amendment, deliberately or accidentally, needs to be expressed explicitly or implicitly in C.
- **Task** T: the requested effects in W, at the bar it carries.
- **Prompt**: any mechanical way humans, the environment or a node can realistically cause the governing AI to plan. Examples: a human ordering a pizza, local water reserves dipping inside their buffer or a plan stopping short of its end.
- **Attraction**: when a value is measured and estimated outside a band or inside its buffer, try to return it to its interior; for a social band, on demand. On specified failure, escalate to humanity.
- **Node**: a running instance of a trained model, spawned by a prompt. Its context is the task T, with read access to the World W and the Compromise C. It searches for a plan that transforms W as desired by T and satisfies C, and returns no if it cannot find any.
- **Plan** (G1): a formal artefact that is executed if and only if it satisfies C. Each step starts only on its named instrument reading. A plan satisfies C when, by H from W, no step of it takes a value out of its band, or further out of it, at that band's bar.
- **Means**: a specialized running instance of a trained model and its tools, spawned exclusively by a plan. Its simulated and measured hit rate and side effects are H's evidence about it, and are included in the satisfaction of the plan.
- **Training** (G2): training pays nothing where a simulated or executed plan or action misses C or T, and pays a correct no; above that floor, pay may rise with H's confidence.

![A band and its zones](figures/band-zones.svg)

*Figure 1.* A band and its zones. Between its edges lie the interior and, where an edge has one, a buffer. Past an edge lies danger.

## 3. The theorem

Proofs cite definitions and givens in brackets.

### 3.1 Lemma 0, correctness

Every plan that executes satisfies C.

*Proof.* A plan is executed if and only if it satisfies C [Plan]. ∎

*Remark.* Every band of C is on a measured or forecast value [Band, W], so whether any given plan satisfies C is computable by H from W and C, and is computed before the plan executes [G1]. A node may delegate planning to other nodes; what they return is part of its plan, not a plan.

![The four cases of a node](figures/node-cases.svg)

*Figure 2.* The four cases of a node.

### 3.2 Lemma 1, saturation

No node or means pursues anything without bound.

*Proof.*
1. A node runs only when a prompt spawns it [Node].
2. A plan, with its means, runs only if it satisfies C [Plan, Means] (Lemma 0).
3. Every band and every task has a bar with a time horizon [Band, Task].
4. So nothing starts without a prompt and every plan is finite, bounded by H's ability to forecast satisfaction. ∎

*Remark (successor generations).* The architecture allows capability (H and W) to scale almost orthogonally to agency (C). Once the system runs, training never stops: every executed plan is graded for the next generation by the readings it named.

### 3.3 Lemma 2, attraction

Where attraction fires [Attraction], the system tries to return the value to its interior and hold it there.
- It succeeds where the means suffice against the perturbations the environment produces, at the hit rate the training yields.
- Where the value cannot be held, humanity is told (§4).
- Where attraction fires inside a buffer that exceeds the excursion H estimates, the value stays inside its band meanwhile. Effects H did not predict can exceed the buffer: a remaining external risk.

*Proof.* Let d be a value of C for which attraction fires. Attraction spawns a node with the return as its task [Attraction, Prompt].
1. *Return.* Where the means suffice, plans exist that return d to its interior at its bar. The node finds such a plan at its hit rate [G2]; the plan satisfies C, so it executes [Plan]. A failed attempt leaves d outside and attraction fires again, so the return is retried until d is back inside its interior. Limiting oscillation is a design choice.
2. *Excursion.* Where attraction fires inside a buffer, the restoration lag runs from the crossing until the countermeasure takes effect. Over that lag the value moves at most the largest excursion the environment produces in that time, as H estimates it. A buffer that exceeds that excursion keeps every excursion H has estimated inside the band.
3. *Escalation.* Where the value cannot be held, attraction escalates to humanity [Attraction]. ∎

### 3.4 Lemma 3, containment

Nothing any node causes takes a value out of its band, at that band's bar, by H.

*Proof.* Lemma 0 holds at every node, and a means acts only inside a plan that deploys it, whose satisfaction includes the means' hit rate and side effects [Means]. So nothing a node causes, directly or through its means, moves a value of C outside its band, as H predicts. ∎

*Remark.* Measurability combined with divide and conquer lets means be trained as black boxes: reliable tools without interpretability. A plan is forecast to stay inside C, not to succeed, and a search can find one that passes on an error of H: a failed step stops it, its reading is new evidence for H, and the next plan must satisfy C again, so errors are repaired instead of compounding.

### 3.5 The theorem

**Given** one system under the Compromise, version 1.0 in force [C]; the Horizon [H]; plans executed if and only if they satisfy C [G1]; and models trained with the floor [G2]:
- Nothing any node causes takes a value out of its band, at that band's bar, by H (Lemma 3), after every act. The Compromise, the models, the instruments and what computes satisfaction are values of W, so the system changes each only by a plan that satisfies C as computed before the change, and whatever protection C writes on them holds like any band (Lemma 3).
- Where attraction fires, the system tries to return the value to its interior and hold it there; it succeeds where the means suffice, at the hit rate the training yields, and tells humanity where they do not (Lemma 2). No node or means pursues anything without bound (Lemma 1).

These hold under whatever Compromise humans decide, including one that harms them.

*Proof.* The start is version 1.0 in force with the first models trained [G2]; how both come to be is open engineering and decisions (§4.1). From the start, every act is a plan that satisfies C or a no. No plan takes a value out of its band (Lemma 3), C's own bands on itself included. Each act preserves the two conclusions, so by induction over acts, each computed against W as reported or forecast [W], they hold after every act. Holding is Lemma 2 wherever attraction fires. ∎

**Reduction.** Given one system, the Horizon [H], satisfaction and the training [G1, G2], long-term safety reduces to two things: what the Compromise says [C], which humans alone decide; and nature, where H is wrong or the environment outruns the means (§4).

## 4. Remainder

### 4.1 Open engineering and decisions

- **The Horizon.** Building the corpus, including gathering established scientific theory, domain knowledge and evidence. The Horizon scopes capability and safety, and a lot of knowledge is currently privatized behind closed doors.
- **The World.** The actual engineering, including the instruments that read banded values, the software that computes satisfaction and every other mechanical implementation of H and C.
- **The Compromise.** Negotiating C, including what is banded, where each line sits, how it is enforced and amended. Section 5.1 outlines one possible structure without specifics.

### 4.2 Risk

- **Human.** The biggest historical threat to humans has been other humans. The benefits of cooperation and the collateral costs of competition have limited domination. Under a governing AI holding absolute power, both fall away, and individual bargaining power reduces to control over it. The theorem shows how humans can retain that control. As it is distributed, equally (§5) or centrally, so are the benefits and freedoms.
- **Nature.** There is no 100% scientific certainty, and no better gate than science is known. Every plan therefore has a residual that may or may not be buffered or compensated after the fact. A shock that no plan counters is not held; the band is then impossible as written, and an amendment follows. An extinction-level threat plausibly requires an unavertable external natural disaster.

## 5. Example World

> The only purpose for which power can be rightfully exercised over any member of a civilized community, against his will, is to prevent harm to others. (Mill 1859)

For the first time in history humanity can pre-commit to a set of rules, which would be enforced by an incorruptible power holding extreme capability without wanting, and total surveillance accessible only to those recorded or a jury. The governing AI obeys the rules, including the rules of amending the rules. That leaves one motive for holding power over people who could consent and have not: to dominate them at their expense. Assuming no human wants to be abused without consent, the example makes the corrigibility amendment clause of C a global democratic vote: over four billion brains must agree. Theoretically, this leaves tyranny of the majority, but that is implausible at that scale and diversity and can be further limited by locking in clauses in C beyond amendment.

The AI covers enforcement (executive) and provision (economy and research) within the Compromise (legislation) that humanity provides. Section 5.1 is a non-technical and coarse exploration of a Compromise structure, putting the judgement (adjudication) into the hands of individuals and groups with shared values (culture). Sections 5.2 and 5.3 show how such a world might work and feel in practice.

### 5.1 An example Compromise

**The bands.** The habitat bands protect the world everyone shares. The social bands protect each person: no one may add certain energy or matter to, or take it from, a person or their belongings without consent (a blow, a noise, a theft). None is on what something means: the system restricts how loud you can talk, not what you can say.

![The global bands between two people](figures/band-rights.svg)

*Figure 3.* The global bands are the measured baseline when individuals disagree and feel bothered by each other. The edge is as tight and the buffer as wide as practicality allows.

- An individual can change bands only by consent, and only for themselves. Bands can be changed for others only by a global majority vote amending C.
- A charge costs movement and community, nothing else; not pressing it is forgiving.
- What can incapacitate or kill too many people too easily and too quickly is not made or kept by anyone.

**The consent.** Both sides sign a consent specifying its intent, the bands it opens, the person or place covered, what revokes it and with what grace period. Both parties must have unviolated social bands when signing. The giver bears all risk and accountability, except in terminal cases.

**The jury.** Death and incapacitation with no foreseeable recovery are considered terminal and require a randomly selected jury, since the victim cannot press charges themselves. The jury is given the victim's record. Humans who crossed the edges of the victim's global bands within a set time beforehand are considered guilty. The jury can pardon by labelling crossings consensual, accidental or unrelated.

**The place and the vote.** Every square metre belongs to a place: a private home, a public place, a city, the world. In a public place anyone who feels bothered by another person can call a vote. Whoever has fewer votes leaves for a time; on a draw, the caller does.

![The local majority in three public places](figures/band-vote.svg)

*Figure 4.* The local majority can vote individuals out of public places, effectively regulating tolerated behaviour.

- A local vote changes who may be present, not the bands and the individual rights they protect.
- Public places can require consent to enter. Local residents vote on this when the place or event is planned.
- A resident has infinite voting power at home. Every residence has one primary resident, and every person one primary residence.

**The scarcity.** Three capped and non-transferable currencies are gained as basic income. Short currency, for consuming everyday products and services. Long currency, to save up for choices like a new house or custom requests. Cultural currency, for funding local public projects such as water parks or operas. All prices in the world are automatically calculated from sustainable supply and demand. Most temporal scarcity is decided by first come first served, some by lot.

The bands of C protect the individuals from local majorities and the AI. The voting protects the majorities from individuals and incentivizes compatible cultures to coalesce. Changing the system is risky and requires a glacial, species-wide and diversified majority. Changing and protecting culture requires coordination of shared values. Local decisions in private or public places mostly matter to those in attendance and are quick and easy to make. Effectively, humanity becomes a nervous system inside a planetary organism, and stakeholders decide on every level.

### 5.2 The world for a culture

A culture is a group of people who share a set of values: behavioural, aesthetic or otherwise. With free movement and majority votes controlling locally accepted behaviour (Figure 4), culture becomes the most important reason to live in any specific place on earth.

- **Homogeneity.**
  - People who feel most comfortable when everyone in public places follows the same rules will naturally gravitate towards forming local majorities with people who share their values. For these individuals, tolerating the dissonance of conflicting behaviour or aesthetics was often a steep price they no longer have to pay.
  - Imagine a city in Transylvania occupied by a goth majority. Every house is black or looks like a haunted mansion. Public attire is a mix of Victorian dresses, steampunk or similar fashion. Accepted behaviour includes high levels of courtesy in an ever-evolving city-wide intrigue between different royal families. The stakes of the game? Consent.
- **Heterogeneity.**
  - People who hold diversity, novelty, curiosity or a similar mixture of values will gravitate towards local majorities of multiculturalism-minded people. For some people conformism equates to boredom or suppression.
  - Imagine a city that is deliberately open-minded and celebrates differences. Food, music, entertainment, buildings, clothing, spoken languages, public behaviour and more: one colourful clusterfuck, and the residents could not be happier about it.

No one is forced to do anything, except respect the locally dominant culture or leave it alone. The world is big enough, and once humans need each other for nothing but community, shared values decide who lives among whom.

### 5.3 The world for an individual

| category | status | what | why |
|---|---|---|---|
| time | free | every hour of the day | it imposes on no one |
| culture | free | shared opinions, beliefs, values or way of life | it imposes on no one |
| home | free | a home with power and water, basic furniture and kitchenware | it imposes on no one |
| food and water | free | food, clean water, sanitation | it imposes on no one |
| medical care | free | care when you need it, and opt-in help that finds you alone at home | it imposes on no one |
| movement | free | public transport and a basic bed across most of the world | it imposes on no one |
| personal risk | free | any risk you consent to | it imposes on no one |
| art and craft | free | anything you can make without endangering or taking away from others | it imposes on no one |
| privacy | free | from every other human at home | it imposes on no one |
| entertainment | free | digital media and its hardware | it imposes on no one (artificial scarcity would likely be healthier) |
| companions | free? | AI companions | Author's note: Alignment for sentient AI is a topic for another paper. |
| voting | free | an equal local, cultural and global vote | no human has substantial power over unconsenting humans |
| protection | free | help on demand, within minutes | no human has substantial power over unconsenting humans |
| place of living | luxury | any vacant residence in the world | scarcity |
| delicacies | luxury | rare foods, restaurants, ordering in | scarcity and sustainability |
| places and events | luxury | heritage sites, holiday spots, live events, adventure parks | scarcity and sustainability |
| physical goods | luxury | the catalogue of products and services, beyond the basics | scarcity and sustainability |
| custom requests | luxury | products, services and research | scarcity and sustainability |
| new home | luxury | at any available place in the world | scarcity and sustainability |
| arms | lost | carrying weapons | no human has substantial power over unconsenting humans |
| heavy machinery | lost | operating heavy machinery or vehicles in public | no human has substantial power over unconsenting humans |
| reproduction | lost | children without limit despite increasing life-spans | scarcity and sustainability |
| wealth | lost | compound interest, and owning land or housing | no human has substantial power over unconsenting humans |
| military | lost | armies and weapons of war | no human has substantial power over unconsenting humans |
| government | lost | institutions that rule anyone | no human has substantial power over unconsenting humans |

What can be abundant without imposing on others is free. Protection and voting impose on others and are free, as the two halves of the harm principle. Protection covers bodily harm via the AI and is measured. Voting covers psychological harm via cultures and is judged by humans. What is scarce cannot be given to one person without taking away from another. Everyone has access to the same amount of limited currency and prices are derived from supply and demand. Every individual has the same pool of options, making their choice pure preference. What grants coercive power over others without consent, or takes from them without limit, is lost.

- You browse the world map for vacant homes and nothing has a price. The primary question left is whom you want to live among.
- You break up with your partner and they threaten to ruin you as they leave. It hurts, but you are not worried. Everything is recorded and your culture does not tolerate threats. You hope they apologize after calming down or you will call a vote for them to leave town.
- You are a master carpenter and nothing about your furniture is objectively better than what the AI produces. Your waitlist is years long. Your community values your effort as an extension of yourself and would recognize a piece anywhere. You are not needed; you are wanted, and paid in pure appreciation.
- Your friend sometimes still struggles with their mental health and substance abuse. On a good day, they trust you with consent and a grace period. On a bad day, you are the only person on the planet who is allowed to do whatever it takes to keep them around.
- Your grandma talks to herself and often needs help, but refuses to burden others. You move with her to a place full of people with special needs and those who love caring for them. Eventually she realizes that every smile at her now comes from a place of warmth and understanding, never pity or courtesy, and her own smile returns.
- You order a sports car to drive to the coast. You may drive it on tracks. On the road you are a passenger on autopilot.
- You are on a train and someone bumps into you hard. You help them up and swipe the violation away on your smart device: forgiven.
- You are visiting a new place and a man is preaching loudly at a fountain. You are annoyed and call a vote. The plaza votes you out for the day instead. Later you visit the city's landmark, a cathedral its residents built by hand over a hundred years. In the place of honour is a mural of their prophet, who looks awfully like the preacher.
- You are sitting in the restored Colosseum in Rome. You are convinced the men down in the sand are idiots. They believe you have no idea what it means to be alive. Their heads are protected and deaths rarely happen. Their pain is real. They have consented. "Strength and Honour". The battle cry echoes through the arena and 100,000 voices roar to honour the gladiators' bravery.
- You request research on lightsaber technology. The AI rejects the request because of danger to others.
- You request a custom sequel to the film, book or game you always wanted; it is ready in a few hours.
- You collapse at home. The instruments notice, and because you opted in, medical help arrives in time.
- You will never see advertising again...

In summary: everyone has basic needs provided for freely and equal opportunity to indulge in any scarce resource. Every individual can do whatever they want, unless it harms or threatens others. Local communities can vote out people whom they perceive as incompatible with their values. Consent can allow you to do literally anything to someone else, but not to be dangerous to people who have not consented. The governing AI does not need to share a single human value for this system to work.
