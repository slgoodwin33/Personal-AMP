# 00 — Vision

## Working title

**Personal Operations Hub** — placeholder. Naming decision open.
Candidates should feel personal and calm, not enterprise. (The product will
say "your house," not "Facility #001.")

## One-sentence definition

A private, map-native operations platform for everything a person owns —
property, vehicles, equipment, marine, and the systems inside them — where
every asset has a profile, a location, a maintenance rhythm, and a paper trail.

## What it is NOT

- Not a budgeting or net-worth app (Mint, Monarch). Money data appears only
  in service of asset stewardship (purchase price, insured value, resale).
- Not a smart-home dashboard (Home Assistant replaces nothing here;
  it feeds this).
- Not a GIS viewer. Maps serve assets, not the other way around.
- Not multi-tenant SaaS in Version 1. It is built for one household,
  designed so that generalizing later is possible but never taxed now.

## Who it serves

One primary user (owner/operator of the household) with a possible second
read-mostly user (spouse/family). Design for N=1 with grace for N=2.
No roles, no permissions system in V1.

## The core experience

**The Asset Profile is the heart of the application.** Every navigation path
— map pin, search result, due-maintenance alert, document link — eventually
lands on an Asset Profile. If a screen doesn't help someone reach or
understand an Asset Profile, question its existence.

## Design philosophy (inherited from Beverly, still true)

The application should feel calm. Avoid busy dashboards, unnecessary color,
clutter. Whitespace is intentional. Progressive disclosure throughout.
Closer to Apple / Linear / Notion than to enterprise software.
Every interaction should feel intentional.

## Design philosophy (new, because this is personal)

- **Stewardship, not administration.** The emotional register is "taking
  care of your things," not "managing inventory." Copy, imagery, and
  interactions should reflect pride of ownership.
- **The product should reward attention.** Logging an oil change should feel
  satisfying and take under thirty seconds. Friction in data entry is the #1
  killer of personal tools — treat entry speed as a hard requirement.
- **Honest about staleness.** A personal system goes unwatered for weeks at
  a time. The product must degrade gracefully: nothing should break, shame,
  or nag disproportionately when the user has been away.

## Product goals

1. Every significant asset the household owns exists in the system with a
   profile, location, and documents within 90 days of V1 launch.
2. Recurring maintenance (vehicles, HVAC, marine, seasonal) is tracked in
   Programs, and nothing with a legal deadline (registration, inspection,
   insurance renewal) is ever missed.
3. The system becomes the household's institutional memory: "when did we
   replace the water heater, who did it, what did it cost, where's the
   receipt" is answerable in under ten seconds.
4. Long-term: the structured data and document vault become the retrieval
   corpus for a personal AI layer (see 04-roadmap.md, Phase 4).

## Success definition

The product succeeds when checking it feels like walking the property —
and when, at resale or insurance-claim time, the complete history of any
asset can be produced in minutes.
