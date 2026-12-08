---
title: "Projects"
description: "Four complementary efforts. One shared goal: better Perl."
draft: false
---
PerlFoundry is organized into four complementary projects, each addressing a different part of the challenge of developing better AI for Perl. Together, they form a continuous process of evaluation, refinement, development, and measurement.

Each project is also intended to produce tools and knowledge that are independently useful to the Perl community.

## Assay — Understanding the Material

Before we can teach a model to write good Perl, we need a systematic way to recognize it.

Assay develops tools and methodologies for evaluating Perl code and distributions. Drawing upon established community tools such as Perl::Critic, Perl::Tidy, Devel::Cover, CPANTS, and CPAN Testers, Assay will establish a multidimensional picture of software quality.

Its evaluations will account for correctness, maintainability, security, documentation, test coverage, and the capabilities of different versions of Perl. Rather than prescribing a single programming style, Assay seeks to identify meaningful indicators of quality while respecting the diversity of approaches within the Perl ecosystem.

## Refine — Preparing the Material

Good training data is more than a collection of source files.

Refine develops the processes and tools necessary to transform responsibly sourced, explicitly authorized Perl code into structured training material. This includes preserving relevant documentation, tests, context, provenance, and the quality assessments produced by Assay.

Refine will explore how to present both exemplary code and instructive shortcomings, helping models learn not only how Perl can be written, but why certain approaches may be preferable to others.

Transparency, author consent, and traceability are fundamental to this work.

## Forge — Building the Model

Forge is where carefully evaluated and refined material becomes the foundation for model development.

This project explores open language models, fine-tuning techniques, training methodologies, and other approaches to developing specialized competence in Perl.

Our goal is to produce models that prioritize correctness, maintainability, security, and appropriate modern Perl practices. We also aim to make those models practical to run on locally available hardware, reducing dependence on commercial services and centralized computing infrastructure.

Forge will document its experiments, methodologies, successes, and failures so that others can learn from, reproduce, and build upon our work.

## Measure — Demonstrating the Results

Claims about the capabilities of artificial intelligence should be supported by evidence.

Measure develops reproducible benchmarks for evaluating AI-generated Perl. Through standardized programming challenges, automated testing, and the quality assessment methodologies developed by Assay, Measure will examine not merely whether generated code works, but how well it is written.

These benchmarks will be applicable to both PerlFoundry's own models and other open or commercial AI systems. They will help establish baselines, identify weaknesses, track improvements, and make meaningful comparisons across models and versions.

Measure seeks to replace anecdotal impressions of AI's Perl capabilities with transparent, objective, and reproducible results.