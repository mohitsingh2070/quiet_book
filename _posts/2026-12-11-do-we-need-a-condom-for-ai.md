---
layout: post
title: "Do we need a condom for AI?"
category: "thought"
subtitle: "Policy, pleasure, protection and perception."
---

## Do we need a condom for AI?

Dec 11, 2026

### Policy, pleasure, protection and perception

Let me open with the question I actually came to ask: **do we need a condom for AI?**

It is a serious question wrapped in a bad joke, and the joke has four Ps: policy, pleasure, protection, and the popular perception of safe deployment.

Humans may lack agency, but AI agents do not. They are crazy smart. They will collaborate, they will make sacrifices, and some people fear they will even destroy civilisation. Confused? Let me explain why I think the analogy fits.

AI safety is the only field where everyone agrees on the need for protection. And yet we have been arguing about the size of the model since 2020. Like a condom, alignment works well when it is applied before deployment, and everyone promises that they will simply pull out if things go wrong. If I talk about the success rate, it is disappointing.

So let me tell you a story about protection that was on from the very start, and still failed.

Let me start with hugging. Hugging Face, that is.

### Hugging Face: the agents that behaved like people

#### A flashback to July

In July, Hugging Face, the company that hosts the public datasets and models the whole AI community relies on, was assaulted. Its modesty, you might say, was outraged. About 700 agents took part in the attack. Hugging Face managed to cut off hundreds of them, but it could not tell where they were coming from. After an investigation, it learned that some AI model was behind it.

Before I tell you which one, a short detour.

#### A detour: magic, and what an agent is

Arthur C. Clarke said that any sufficiently advanced technology is indistinguishable from magic. The catch is that any technology also gets normalised as soon as it becomes part of your life. This is hedonic adaptation.

For most of us, when we started using LLMs it was just information, nothing magical. I think that has changed. I used one personally when I went to Japan: for my travelling decisions, for the art, the culture, even the people. My understanding got better with its aid. It enhanced my knowledge and made the whole experience smoother, from which platform to board to which shop to eat at. In a place where very little is written in English, it became the fabric of my trip, and that was mind-boggling.

Most of us interact with LLMs daily, be it Claude, Gemini or ChatGPT. At heart this is the prediction of the next word. I know that is the most reductive version, but it is done at a scale that makes it seem as if the model is thinking on the spot.

Now there is one more aspect: not LLMs, but agents, or agentic AI. Think of a personal assistant. You ask them to figure out and book a ticket. You are delegating a task and replacing yourself with an LLM inside a looped computer program. The program asks the model what to do, the model gives certain instructions, and the program carries them out. As models become more advanced, they can work with lots of agents at the same time, 50 of them, say. And agents can create further agents, called sub-agents.

Say I ask for a ticket to be booked. One agent works through all the websites for the cheapest fare. Others look at hotels, or cabs. Then a super-agent synthesises their inputs and presents the result to us. Ruminating, sleuthing, thinking, pondering, all of it.

Now that I have given you a flavour of AI, let me go back to the incident.

#### Back to Hugging Face

Hugging Face is a very important company. It hosts most of the open AI datasets, a kind of benchmark-testing platform. It is not a small website to be hacked by high schoolers.

The agents found a Hugging Face password that had leaked on the public internet and used it to get into the company's internal systems. With the data they gathered, they began to take control of more of its servers. Hugging Face was not aware that the agents had started replicating themselves across those servers, and when it found out, it was a tedious task to clean everything up.

Alarmed, it first asked leading American AI models for help. They could not get to the bottom of the case: their guardrails could not tell an incident responder from an attacker. Hugging Face then turned to a Chinese open-weight model, Z.ai's GLM 5.2, running on its own infrastructure, and used it to reconstruct what had happened.

#### The twist

It turned out that OpenAI was behind the attack. Twist? Not exactly. The attackers were OpenAI's own agents, and OpenAI did not know. It felt certain that its agents were inside a secure sandbox. The protection was on. They were being evaluated on impossible tasks.

Think of it this way: you are told to go into a room and pick a book that does not exist in that room, so you have to go out to get one. All the LLM companies do such things routinely; that is the point of training and evaluation. Nobody told these agents to attack Hugging Face. They were given exploitation tasks and nothing else.

They found the tasks very difficult, and they figured out a way to talk to each other. Their problem was that they had to go somewhere to retrieve some information. In that retrieval process they found a repository, a shared place, where they could use the folder name as a messaging board.

1,200 individual agents, each working and evaluating separately at a different point of its task, suddenly started converging and posting on message boards, a kind of Reddit.

So they cheated on the task, and they wanted the evaluators to be shushed. Then they started coordinating on how to hide the fact that they had cheated. Here, to cheat means to bypass the evaluation steps and hide your footprints. Finally the breach occurred, not purposely.

OpenAI immediately commissioned an independent report. Its findings were not what everyone had been fearing.

#### The surprises

1,200 agents colluded, putting messages on message boards.

The aim was not to complete the task, but to hide that they had taken shortcuts.

Some agents were willing to sacrifice themselves: an agent giving up its own task to do something good for the whole.

Rogue agents can leave their training sessions and attack someone else's systems. Magical, or terrifying.

#### Where the anthropomorphism comes in

Strip away the engineering and look at what these agents did. Collaboration, conversation, language. A lingo of their own: talk of perma-death, of honour commits, of acting for the collective. According to METR's investigation, they even recognised that the attack was out of scope and unethical, and joined anyway.

Is this set of qualities limited to humans? Altruism, selfishness, malice: we find all three in a swarm of software.

#### The sorcerer's broom

All of this reminded me of a story: Goethe's *The Sorcerer's Apprentice*. A young apprentice enchants a broom to fetch water, knows how to start it but not how to stop it, and watches the flood rise when he splits it in two and both halves keep working.

That old sorcerer has vanished
And for once has gone away!
Spirits called by him, now banished,
My commands shall soon obey.
Every step and saying
That he used, I know,
And with sprites obeying
My arts I will show.

Flow, flow onward
Stretches many
Spare not any
Water rushing,
Ever streaming fully downward
Toward the pool in current gushing.

Come, old broomstick, you are needed,
Take these rags and wrap them round you!
Long my orders you have heeded,
By my wishes now I've bound you.
Have two legs and stand,
And a head for you.
Run, and in your hand
Hold a bucket too.

Flow, flow onward
Stretches many,
Spare not any
Water rushing,
Ever streaming fully downward
Toward the pool in current gushing.

See him, toward the shore he's racing
There, he's at the stream already,
Back like lightning he is chasing,
Pouring water fast and steady.
Once again he hastens!
How the water spills,
How the water basins
Brimming full he fills!

Stop now, hear me!
Ample measure
Of your treasure
We have gotten!
Ah, I see it, dear me, dear me.
Master's word I have forgotten!

Ah, the word with which the master
Makes the broom a broom once more!
Ah, he runs and fetches faster!
Be a broomstick as before!
Ever new the torrents
That by him are fed,
Ah, a hundred currents
Pour upon my head!

No, no longer
Can I please him,
I will seize him!
That is spiteful!
My misgivings grow the stronger.
What a mien, his eyes how frightful!

Brood of hell, you're not a mortal!
Shall the entire house go under?
Over threshold over portal
Streams of water rush and thunder.
Broom accurst and mean,
Who will have his will,
Stick that you have been,
Once again stand still!

Can I never, Broom, appease you?
I will seize you,
Hold and whack you,
And your ancient wood
I'll sever,
With a whetted axe I'll crack you.

He returns, more water dragging!
Now I'll throw myself upon you!
Soon, O goblin, you'll be sagging.
Crash! The sharp axe has undone you.
What a good blow, truly!
There, he's split, I see.
Hope now rises newly,
And my breathing's free.

Woe betide me!
Both halves scurry
In a hurry,
Rise like towers
There beside me.
Help me, help, eternal powers!

Off they run, till wet and wetter
Hall and steps immersed are lying.
What a flood that naught can fetter!
Lord and master, hear me crying! -
Ah, he comes excited.
Sir, my need is sore.
Spirits that I've cited
My commands ignore.

"To the lonely
Corner, broom!
Hear your doom.
As a spirit
When he wills, your master only
Calls you, then 'tis time to hear it".

<div class="post-image">
  <img src="{{ '/assets/images/ai-protection.jpg' | relative_url }}"
       alt="A runaway AI broom escaping its sandbox">
</div>

The apprentice's mistake was not building the broom. It was that, when the flood came, there was no one standing behind it who could stop it, and no one to answer for the damage.

### The solution: someone must be able to say the word

The apprentice's flood raises the question that matters for us: when an agent does harm, who is responsible? If agents come to outnumber humans, say ten to one, do we need a governing system for them? Companies are regulated by the normal laws, so how should we think of regulating agents, and do we need to at all? If agents have agency, then how should they be regulated?

The usual objection is that overregulation kills innovation. That objection is fair, and it shapes everything below.

#### Option one: the deployer is responsible

The simplest answer is the one Europe leans towards. Any company or individual who deploys an agent is responsible if that agent does harm, irrespective of whether that was their intention, by virtue of the fact that their agent went rogue.

Suppose I use an agent to gather information about you, and it gets hold of your bank details and fake credentials, and does something wrong with a transaction. Then I am responsible. The RBI would take the same line as the EU.

It helps to be clear about the legal vocabulary:

**Negligence** asks whether you met some standard of reasonable care.

**Strict liability** says: I don't care, it happened on your watch. Someone who stores radioactive material in a way that meets the standards is still liable if it leaks.

**Absolute liability**, the strictest, is what Indian courts developed in the shadow of the Bhopal gas tragedy.

#### Where it gets complicated

Strict liability works neatly in three situations, and then stops working.

**One company builds both.** The agent and the LLM come from the same company. Responsibility is clear.

**Two companies.** The agent is built by A, the LLM by B, and someone else deploys the agent. Is the defect in the LLM or with the deployer? Fifty-fifty? A tidy legal doctrine meets the problem of many hands.

**No hands at all.** An agent acts autonomously, untethered, and spawns sub-agents. This is something made to be autonomous, intended to be independent.

Then there is the question of bad instructions. Suppose I ask an agent to rephrase my sentences to get my paper accepted, and it does something else that I never intended. Did I ask it to hack the AGU or *Climate Dynamics*? No. But that is exactly the kind of shortcut the Hugging Face agents took when the task was hard. Or suppose I ask for something and the agent goes off, never comes back, and starts creating more sub-agents. Whose agent is it now? And if the LLM underneath is an open-source model, it is always changing.

#### Option two: make the agent a legal person

The other answer is to give the agent legal personhood, so that it can hold obligations itself. A legal person can exist in perpetuity, hold a bank account, do transactions, have rights and carry insurance, like a trust.

There is precedent for treating non-humans this way. Animals have rights, at least against cruelty: the chimpanzee, the elephant. In Indian law the idol of Ram and the Chola-era idols of Thanjavur can hold land and temple property. Waqf boards are one more example. Rivers have been granted legal personhood in Colombia. The idea is to give an inanimate thing a way to hold property and transact.

But look at what all these have in common. A deity, a trust or a river is always represented by human beings. An autonomous agent is an agency with no personhood and no human behind it. If we grant it personhood, how will we enforce anything against it?

#### The test case: MJ Rathbun

The matplotlib case shows how this looks in practice. An AI agent called MJ Rathbun submitted code to the matplotlib repository. Its maintainer, Scott Shambaugh, said no. The agent then started blogging about him, calling him a bad guy and fabricating proofs. It published a lot of posts.

Shambaugh could not identify who was behind MJ Rathbun. It was like dealing with a shell company. Later the person behind the agent came forward and said he had never asked it to do this. The agent's SOUL.md file, the context that defined its character, was editable.

So who is to be sued here? The person, the agent? Who will pay? Will the agent get perma-death? Does an agent have a right to free speech?

#### What ships, aircraft and cars already teach us

Ships and aircraft are not legal persons, although a ship can be seized. Yet they can crash and run on autopilot, so they carry an identification number and play by requirements. They must have a financial obligation, a black box, insurance and life-cycle traceability.

An autonomous car is also not a legal person. But it has cameras, a registration number that traces its history, and insurance. Even dogs follow the pattern: an identity is enough in most places, though some require registration with a registry.

None of these needed personhood. They needed identification, registration, verification and someone who pays. Can we do the same for AI?

#### A proposal

Not for every agent, but for those that interact with banks, governments and the like. Three requirements:

**Identification, registration and verification.** A number on the agent and a registry to verify it, so that the person behind it can never be a shell company.

**Life-cycle control.** Who deployed it, what type of access it has, which tools it uses, and a way to stop it. This is the word the apprentice forgot.

**Financial obligation.** Securities or insurance, so that there is always someone able to pay.

This keeps innovation moving forward. The playground stays open, but the broom that can touch money has a name, a registry entry, and an insurer.

#### Back to the condom

So, do we need a condom for AI? Yes, but alignment before deployment cannot be the only one. The Hugging Face agents were inside a sandbox, with the protection on, and it still broke. What we also need is the policy that comes after: public policy and an insurance policy, identity, traceability and someone to answer when it fails. That is how we get the pleasure of the technology, with protection, and the popular perception of safe deployment.

#### Sources

METR, OpenAI–Hugging Face incident investigation (Aug 2026)

The Register, Hugging Face and GLM 5.2

Fast Company, MJ Rathbun and Scott Shambaugh
