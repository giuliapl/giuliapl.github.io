+++
title = "Waiting for the Next Note"
slug = "waiting-for-the-next-note"
aliases = ["/posts/what-the-gradient-keeps/", "/posts/where-in-the-ratio-is-the-waiting/"]
date = "2026-12-08"
draft = false
tags = ["ai", "mathematics", "consciousness", "essays"]
categories = ["machine-learning"]
description = "What does a network learn when it gets good at predicting the next note?"
+++

A friend hums a phrase from Linkin Park's “Easier to Run” and stops halfway through. I know the song, and I can already hear the next note in my head. Someone who has never heard it hears the same notes and the same silence. They have no reason to expect that particular note.

I thought about that pause while reimplementing Andrej Karpathy's micrograd in C. Micrograd is a small tool for training neural networks. Say a network predicts that I'll take a breath half a second after my friend stops humming. In the recording, I breathe sooner. You can turn the difference into an error score. Micrograd traces the calculation backward to work out how a small change to each of the network's weights would affect that score. You can use those gradients to adjust the weights and try again. [Karpathy's micrograd](https://github.com/karpathy/micrograd)

Do that across enough recordings and the network might learn when I tend to breathe. The recordings give me a way to check how well it predicts the timing. What would tell me whether it had learned why I breathe at that moment?

## What prediction takes

Imagine two ways of getting the timing right. One program takes the recording and looks up when I usually breathe. Another models how I recognize the tune, expect the high note, and get ready to sing. Change a note early enough that I stop recognizing the tune, and the second program has a way to explain why I might stay quiet. That's closer to explaining why I breathe.

Calling a language model a parrot makes prediction sound easier than it is. A familiar phrase can be completed from memory. Put the model in a situation it hasn't seen before, and getting the next word right consistently takes an internal model of how things relate. If I leave a glass on the edge of a table and someone bumps it, what happens next depends on which thing gets bumped and where the glass is. The same goes for the next note in a melody the network has never heard. It has to pick up how the notes lead into one another. Those relationships can be learned statistically. I think grasping them well enough to use them in a new situation is a kind of understanding in its own right. It takes neither a soul nor a biological consciousness to do that.

## Picking up where I left off

A few days ago a friend sent me an interview with Giorgio Vallortigara, a neuroscientist who studies animal cognition. An experiment can tell us whether an animal can distinguish two stimuli. Designing one that tells us what either stimulus feels like to the animal is a separate question, and a much stranger assignment. [Vallortigara's interview](https://youtu.be/jiWV469n0Bs)

I can adapt a thought experiment from Derek Parfit. Just before the high note, a machine makes a replica of me. Suppose she remembers the tune and expects the same note. In what sense is she me? We both remember hearing the opening, and we both draw breath. Then someone plays the high note on my side and cuts the sound on hers. I hear it. She's still waiting. Our memories trace back to the same person hearing the opening. If we were both literally that person, we'd have to be one and the same person as each other.

The replica might remember my friends, keep my promises, and finish something I'd been working on for years. Parfit asks how much of what I care about in having a future she could carry forward. I can picture her picking up where I left off, even as the two of us start making different memories. [Parfit, *Reasons and Persons*, Part III, ch. 12, p. 279](https://academic.oup.com/book/12484/chapter-abstract/163166818)

## Why Orpheus turns around

Orpheus is allowed to lead Eurydice out of the underworld on one condition. He has to make it out without looking back at her. He turns too soon and loses her. That tells me what happened. Tell the story slowly, and I have time to imagine walking in the dark with no way to tell whether she's still behind me. By the time he turns, I can understand why he couldn't bear to wait.

## After the proof checker returns

I can know how Orpheus's story ends and still wonder why he looked back. I have a similar experience reading a long mathematical proof. I can follow each step and still wonder how someone thought to try that argument in the first place.

Scott Aaronson describes a dinner interrupted by news of AI-generated proofs. He compares the moment to looking through an early microscope or telescope. I like that image because a microscope changes what you can ask about a drop of water. A proof can do that too, when it reveals a structure nobody knew to look for. [Aaronson's post and discussion](https://scottaaronson.blog/?p=10379)

Aaronson mentions Lean, a tool for checking mathematical proofs written in a formal language. It can check that a proof establishes a particular statement from the definitions and assumptions it uses. Someone still has to check that the statement says what they meant to prove. And it may take years to see which step in the argument gives us a new way to think.

Often the most valuable thing a mathematician gets from proving a theorem is a technique they can carry into the next problem. Translating an AI-generated proof into an argument someone else can use is mathematical work. Find the assumption it leans on. Try weakening it. Find the smallest example where the argument breaks. I'm trying to compress the steps into an idea I can explain and reuse. Sometimes doing that makes you realize that two seemingly unrelated proofs used the same idea. Now you have a third problem you want to try it on.

I want the next person who opens that proof to have the checker and the examples where earlier attempts failed. Those examples might show why someone needed an assumption that now looks arbitrary. I want the reader to have time to ask whether they still need it.

There’s pleasure in working through a proof this way. I can start with a step a model suggests, try it on an example of my own, and see how far it takes me.

If I hum the tune and stop, you might hear the same next note I do. You might also hear a way for it to go somewhere else. That's what I want when I read a proof. I want to follow the argument far enough to see where else it might go.
