# Project Design Philosphies

> [!IMPORTANT]
> **This page is a Work in Progress! If you could help us add more information, please do so by submitting a PR.**

The project's design philosophies and its constraints are defined here, ranging from the conceptual design of the mod to the management methodologies of the project.

## Main Goal

The goal of The Grand Campaign is to create the definitive simulation of the Victorian Era, rendering Victoria II obsolete not by changing its spirit, but by perfecting its execution.\
Our development is centered around the construction of a synthesis, uniting the past and the present into one.

* From the past: Mechanical depth, player agency, and simulation granularity.
* From the present: Quality-of-life, engine stability, and accessibility.

## Hierarchy of Needs

If and when design goals conflict, the team must adhere to the following tiering system; lower tiers must never compromise higher tiers.

### Integrity & Simulation Coherence

The simulation must function without crashing or breaking fundamental mechanics. Any feature that breaks any major systems is rejected immediately.

### Playability & Performance

Despite the hundred years time-frame, a laggy game is still an unplayable game; unnecessary calculations, checks and needlessly granular features must be optimized as much as possible.

### Depth & Granularity

Provided the game runs smoothly, we will always choose mechanical complexity over abstraction.

### Historical & Narrative Integrity

Historical forces should drive events, not the other way around. Plausibility takes precedence over historical determinism or complete fantasy.

### Aesthetic Polish

Function precedes form. If all tiers have passed, appropriate visual elements must be included.

## Design Pillars

These are the fundamental, non-negotiable requirements of the project. If a feature is not supported by one of these pillars, it is likely out of scope.

### Labor & Wealth Logic

The current economic system is made to simulate early modern societies. We must script Pop-based wealth models where wages, capital, employment, and investment drive the simulation.

### Material Realities

Production processes and the economy drive the society and its simulation. Economic chains must reflect the Industrial Revolution and adhere to the material realities of the period.

### Political Granularity

Ideologies must move beyond Estates and simple factions. We must simulate ideologies and issues on a granular level, and create a world that feels politically volatile.

### Cartographic Accuracy

We must adjust the world map to 1836 borders all the way up to 1936, using professional mapping software to create an accurate map.

### User Experience (UX)

All complexity requires clarity and an explanation. Users must always understand why things are happening, and what they can do.

## Design Methodology

When designing a script, event, modifier, or situation, developers must always adhere to causal materialism. This means:

* **NO** to abstract buttons, contextless events, and instant problem-solvers like mana points.
* **YES** to process-driven outcomes, and material conditions that define situations.

_Processes define conditions, conditions create outcomes, and outcomes alter processes._

## Scope Constraints

Avoiding scope creep and ensuring the project actually progresses is critical for long-term survival, so a definition of what will NOT be done is necessary.

* Content beyond 1900 is out of scope during the initial phases of development.
* Base game mechanics cannot be removed or altered to the point of unrecognition<sup>[a](#notes)</sup>.
* The base game features 20k+ locations. Map hyper-granularity beyond moving locations and adjusting borders is out of scope.
* Functional code and mechanics take precedence over visual elements.

## Development Pillars

A high-trust, open charter that lets everyone contribute is essential for community support, we reject development methodologies that alienate the playerbase.

### Iterative Development

Instead of waiting for a "version 1.0" We release functional modules and features to gather feedback.

### Community Participation

The mod must be built based on what the users want, not just what the team thinks they should have.

### Contribution Autonomy

Contributors possess complete autonomy provided they adhere to the design pillars.

## Compatibility Policies

This is a total conversion mod. Exclusive control over core game files is a must to make the mod run.

### Incompatibility

Incompatibility with most mods is expected, we cannot compromise our simulation to maintain compatibility with other mods. And while core files will need to be in control of the mod, we still keep a compatibility layer with files the mod doesn't touch, namely visual elements and map graphics.

### Submod Ecosystem

The community is welcomed and encouraged to create submods and use our mod as a base framework to build upon.

## See Also

## Notes

[a.](#scope-constraints) This constraint can be more flexible in a way that users can still propose and design better implementation alternatives for these mechanics.

## References