# BVILLAGE  
*A Deterministic Architectural Generation System*

BVILLAGE is a rule-based architectural generation engine focused on historically grounded building systems.  

It separates structural logic, spatial topology, and contextual variation into clearly defined layers and models architecture as a taxonomic system rather than a collection of predefined house types.

This wiki documents the architectural taxonomy currently being implemented and refined alongside the engine.

---

# Project Scope

BVILLAGE does not generate random meshes.

It generates buildings based on:

- Construction domains (structural systems)
- Archetype families (plan topology)
- Context policies (region × epoch × wealth × settlement)
- Deterministic variation rules

The goal is architectural coherence, scalability, and long-term extensibility.

---

# Core Architectural Model

BVILLAGE distinguishes three primary axes:

## 1. Construction Domain
Defines structural grammar and load paths.

Examples:
- Timber Frame (Fachwerk)
- Block Construction
- Load-Bearing Masonry

A domain answers:
> How does the building stand?

---

## 2. Archetype
Defines spatial organization independent of structure.

Examples:
- Hall Houses
- Flur-Based Houses
- Urban Narrow-Parcel Houses

An archetype answers:
> How is the building organized?

---

## 3. Style / Context Policy
Modulates parameters without redefining structure or topology.

Context includes:
- Region
- Epoch
- Settlement type
- Wealth
- Climate tendencies

Policy answers:
> How does it vary historically?

---

# Structural Principles

- Structural members define canonical truth.
- Load paths are explicit.
- Determinism is mandatory.
- Variation occurs within controlled parameter ranges.
- Architecture is layered and non-overlapping.

No structural decisions occur in rendering layers.

---

# Current Focus

The current development phase concentrates on:

- Formalizing Construction Domains
- Defining Archetype Families
- Documenting historically grounded parameter ranges
- Mapping historical knowledge into policy envelopes

The wiki serves as the research and taxonomy companion to the implementation.

---

# Architecture Taxonomy (Work in Progress)

## Construction Domains
- [[Timber Frame (Fachwerk)]]

## Archetype Families
- Hall Houses  
  - [[Niederdeutsches Hallenhaus]]

(More domains and archetypes will be added incrementally.)

---

# Guiding Principles

- Physics is universal.
- Construction culture is historical.
- Archetypes define topology, not dimensions.
- Domains define structure, not style.
- Variation must remain deterministic.
- The system must scale without architectural rewrites.

---

# Status

This wiki documents an evolving architectural taxonomy.

It is intentionally structured to reflect the system’s layered model:

Construction → Topology → Context → Variation.

Expansion follows taxonomy rules, not ad-hoc additions.