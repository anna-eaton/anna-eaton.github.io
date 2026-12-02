---
permalink: /
title: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I'm a third-year Ph.D. candidate in Electrical Engineering at Stanford, advised by [Caroline Trippel](https://cs.stanford.edu/people/trippel/) in the Stanford High Assurance Computer Architectures Lab, and supported by a Stanford Graduate Fellowship (Alma M. Collins Fellow).

I study security and formalizations of hardware-software contracts generally. A contract specifies hardware behavior for software to reason about, e.g. which executions a processor may exhibit (ordering properties, as in memory consistency models) and what those executions may reveal (security properties such as Spectre leakage). I am currently interested in utilizing formal specifications for test generation to validate hardware implementations more thoroughly.

## Research

**Security validation for hardware Spectre defenses.** Hardware defenses against Spectre come with security guarantees stated in prose. We formalize a defense's guarantee as a leakage predicate, synthesize minimal security litmus tests that would violate it, and steer those tests on the defense's prototype to check whether the violation actually happens. So far we have found six previously unknown bugs in published defense prototypes.

**Litmus tests for Arm's system-level memory model (ongoing).** Formal-model-driven litmus test synthesis covers ordinary loads, stores, and fences. Real Arm processors follow a much richer ordering contract that also covers virtual memory and TLBs, pick dependencies, the Memory Tagging Extension (MTE), and exceptions. I'm exploring extending synthesis to this system-level contract so that we can generate minimal test suites straight from the specification and use them to test state-of-the-art Arm cores.

**Memory Fit** (rotation with [Philip Levis](https://csl.stanford.edu/~pal/), fall 2024). During my first-year rotation I worked on early versions of hardware support that helps the OS decide where pages should live in systems with several kinds of memory. The project has since continued in Phil's group.

**Website fingerprinting through shared hardware** (undergraduate thesis, Princeton, Maria Apostolaki). In "Off-path Website Fingerprinting Through Shared Hardware Bottlenecks," I showed that an attacker who saturates a queue shared with a victim can tell which websites the victim is visiting just by watching the attacker's own traffic. The thesis received the Charles Ira Young Medal for the best senior thesis research in Princeton ECE. 

## Before Stanford

I graduated summa cum laude from Princeton in 2024 with a B.S.E. in Electrical and Computer Engineering and a certificate in Optimization and Quantitative Decision Science. Along the way I worked on neuromorphic photonic chips in Princeton's [Lightwave Lab](https://prucnal.princeton.edu/), used statistical-mechanics models to study U.S. Supreme Court dynamics at the [Complexity Science Hub](https://csh.ac.at/) in Vienna, interned as a software engineer on BlackRock's Aladdin Trading team, and was head of engineering at [Representable.org](https://representable.org/), a mapping tool that community groups and state governments used to document communities of interest during the 2021 redistricting cycle.

## News

- **Fall 2026:** Two papers currently under submission.
- **Oct 2026:** Talk and poster at the [Stanford Centaur](https://centaur.stanford.edu/) annual meeting, again.
- **Summer 2026:** Interned on Apple's CPU design-verification team in Austin, TX.
- **Jun 2026:** Talk and poster at the ISCA Young Architects Workshop (YArch).
- **Oct 2025:** Talk and poster on SimSpect at the FMCAD Student Forum.
- **Sep 2025:** Lightning talk and poster on SimSpect at the Stanford Centaur annual meeting.
- **Sep 2024:** Started my Ph.D. at Stanford.
- **May 2024:** Graduated from Princeton. My senior thesis received the Charles Ira Young Medal.

More on my [talks page](/talks/) and in my [CV](/files/cv.pdf).

## Outside research

I sing with the Stanford Chamber Chorale, sail J-70s in the Sequoia Yacht Club league, and train Brazilian jiu-jitsu.
