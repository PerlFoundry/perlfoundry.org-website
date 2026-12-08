---
title: "About PerlFoundry"
description: "Good Perl. Responsibly sourced. Carefully refined. Objectively measured."
draft: false
---

# About PerlFoundry

## Forging a Better Future for Perl and AI

Generative artificial intelligence is changing the way software is written. Developers increasingly turn to large language models for assistance with everything from understanding unfamiliar code to designing applications, writing tests, and implementing new features.

But how well do these models actually understand Perl?

Perl has a rich history spanning decades, an enormous ecosystem of reusable software, and a remarkable capacity for adapting to new problems. That history, however, presents a particular challenge for AI. A model trained indiscriminately on decades of Perl code may learn outdated idioms, deprecated practices, insecure programming techniques, and approaches that no longer reflect the capabilities of modern Perl.

The availability of code does not necessarily make it good training material. And the availability of code does not necessarily mean that its authors have consented to its use in training artificial intelligence.

PerlFoundry exists to address both of these challenges.

Our long-term goal is to develop an ethically trained, openly available, locally runnable AI model with a demonstrable ability to write good Perl. Along the way, we intend to develop tools, datasets, methodologies, and benchmarks that are independently useful to the broader Perl community, regardless of whether its members choose to use generative AI.

## What Is Good Perl?

Perl has long embraced the philosophy that There's More Than One Way To Do It. PerlFoundry embraces that philosophy, too. We are not interested in establishing a single canonical way to write Perl.

But not every way of doing something is equally effective, maintainable, secure, or appropriate.

At its most fundamental level, good Perl is Perl that works. It does what it claims to do, and its behavior can be demonstrated through testing.

Beyond that baseline, there are numerous characteristics we can evaluate:

- Functional correctness and test results
- Test coverage
- Distribution Kwalitee
- Readability and maintainability
- Consistency of formatting and style
- Appropriate use of language features
- Quality and completeness of documentation
- Security and resilience
- Compatibility with declared versions of Perl

Many of these characteristics can already be evaluated using tools developed and maintained by the Perl community. PerlFoundry intends to build upon that existing work rather than reinvent it.

We also recognize that good Perl must be evaluated in context. Code written for Perl 5.8 should not be penalized for failing to use a language feature introduced in Perl 5.10. Different applications may have different performance, portability, and compatibility requirements.

Defining good Perl is not about enforcing personal preferences. It is about establishing transparent, reproducible, and meaningful measures of software quality.

## An Ethical Approach to Artificial Intelligence

The Perl ecosystem exists because generations of developers have freely contributed their time, knowledge, creativity, and labor. Their contributions deserve respect.

PerlFoundry intends to build its training datasets around informed, affirmative participation. We believe that permission to use, modify, and redistribute software under an open-source license should not automatically be treated as an author's affirmative consent to participate in AI training.

Our approach is founded on several principles:

- **Opt-in participation.** Contributors should be able to make an informed decision about whether their work is included in training datasets.
- **Transparency.** The origins of training material, the criteria used to evaluate it, and the methods used to prepare it should be documented.
- **Attribution.** The people whose work makes the project possible should receive appropriate recognition.
- **Reproducibility.** Wherever practical, our evaluation, data preparation, training, and benchmarking processes should be reproducible by others.
- **Accessibility.** The resulting tools and models should be available to the community without requiring dependence on a commercial AI provider.
- **Responsible resource use.** We favor practical, efficient models that can run on reasonably accessible hardware.

We recognize that ethical AI development involves difficult questions, some of which do not yet have universally accepted answers. We intend to address those questions openly, with the participation of the community.

## The Foundry

Before a material can be forged, it must be understood, evaluated, and refined. The same is true of the material used to train an AI model.

PerlFoundry is organized around four major areas of work.

### Assay — Understanding the Material

Before we can determine whether a piece of Perl code is suitable for training, we need to understand its characteristics.

Assay is the evaluation component of PerlFoundry. Its purpose is to develop a systematic, reproducible approach to evaluating Perl code and distributions.

We intend to draw upon established tools and resources, including Perl::Critic, Perl::Tidy, Devel::Cover, CPANTS, CPAN Testers, and the extensive testing infrastructure already available within the Perl ecosystem.

Rather than relying on a single measure of quality, Assay will bring together multiple observations about a distribution, providing a richer understanding of its strengths, weaknesses, and intended operating environment.

The resulting tools should be useful not only to PerlFoundry, but also to Perl developers seeking to better understand and improve their own software.

### Refine — Preparing the Material

A collection of good Perl distributions is not, by itself, a good training dataset.

Refine is concerned with transforming evaluated, appropriately authorized source material into structured, meaningful training data.

This includes identifying useful examples, preserving relevant context, connecting code with its documentation and tests, identifying duplication, and recording the provenance and evaluation results associated with each contribution.

There is value in understanding both what to do and what not to do. Code that works but falls short of particular quality standards may provide useful instructional material when its shortcomings are clearly identified and explained.

Refine will explore how to represent these distinctions in ways that help a model learn not merely to reproduce Perl code, but to make better choices when writing it.

### Forge — Building the Model

Forge is where the prepared material becomes the foundation for model development.

We intend to investigate existing openly available language models, fine-tuning techniques, training methodologies, and other approaches to developing specialized competence in Perl.

Our objective is not necessarily to build the largest or most powerful model possible. It is to build a model that is demonstrably useful to Perl developers, with particular attention to correctness, maintainability, modern language practices, and security.

We are especially interested in models that can operate locally, allowing developers to work with their own code without having to transmit it to an external service.

The technical decisions involved in Forge will be informed by experimentation, available resources, and the results of our evaluation processes.

### Measure — Demonstrating the Results

How do we know whether an AI model actually writes good Perl?

Measure is the benchmarking and evaluation component of PerlFoundry. It will develop representative programming challenges, establish evaluation criteria, and apply those criteria consistently to AI-generated Perl code.

Where practical, generated code will be executed, tested, and evaluated using the same quality measures developed through Assay.

Measure is not limited to models developed by PerlFoundry. Commercial models, general-purpose open models, and other specialized models can be evaluated against the same benchmarks.

This gives us a means of establishing baselines, identifying common weaknesses, measuring improvements, and determining whether our training efforts are producing meaningful results.

We want to replace anecdotal claims about AI's ability to write Perl with evidence.

## More Than a Model

Although developing a specialized AI model is a major objective of PerlFoundry, it is not the only measure of the project's success.

The tools developed to evaluate Perl distributions, the methodologies used to assess software quality, and the benchmarks created to measure generated code all have potential value independent of artificial intelligence.

A distribution author might use Assay to identify opportunities for improvement. A development team might use its tools to establish consistent quality standards. Researchers might use Measure to compare different approaches to code generation. Educators might find value in carefully documented examples of effective and ineffective programming practices.

We want the work that goes into PerlFoundry to benefit the Perl ecosystem, not merely consume its resources.

## Built With the Community

PerlFoundry is an ambitious undertaking, and it is not something that should be developed in isolation.

We welcome participation from Perl developers, CPAN authors, software quality specialists, security researchers, AI and machine learning practitioners, technical writers, educators, and anyone interested in the responsible application of artificial intelligence to software development.

We also welcome participation from people who are skeptical of AI. Questions about consent, copyright, resource consumption, security, and the reliability of generated code are legitimate and important. Addressing them is part of the work, not an obstacle to it.

Perl has always been more than a programming language. It is a community of people who share their knowledge, build useful things, and find creative solutions to difficult problems.

PerlFoundry hopes to continue that tradition.

**Good Perl. Responsibly sourced. Carefully refined. Objectively measured.**