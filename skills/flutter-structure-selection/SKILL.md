---
name: flutter-structure-selection
description: "Compare and recommend architecture options for a new Flutter application or early prototype before its structure is established. Use for greenfield tradeoffs, starter layouts and growth triggers. Excludes migrating an established app or adding a feature to one."
---

# Select a structure for a new Flutter app

Give a conditional recommendation in the user's language. Do not scaffold or install anything unless requested. A blank template is a new app. If an established product must retain working flows, scope the advice as a migration instead.

## Gather decision inputs

Use the brief first. Identify the first two user journeys, expected lifetime, ownership and parallel work, rule complexity, data sources, offline or sync needs, platform integrations, reused code across apps, release constraints and test requirements. Ask only questions that could change the recommendation. If uncertain, state assumptions and what answer would change the decision.

Separate four choices that can coexist: folder organization, dependency direction, deployment or package boundaries, and state management. Do not equate a state library with an architecture. Respect existing team expertise and constraints.

## Compare credible options

Select two or three plausible alternatives. Apply the same criteria and the same product scenarios to each.

| Candidate | Fits when | Cost or warning sign |
| --- | --- | --- |
| Small app with views, local state and a data boundary where needed | Short-lived prototype, few independent flows | Shared rules can spread across screens |
| Feature-first folders with explicit UI and data responsibilities | Product growing by independent journeys | Cross-feature imports need clear ownership |
| Feature-first modules with selective domain rules and public contracts | Complex workflows, multiple contributors or volatile integrations | More mapping and wiring to maintain |
| Workspace with separately tested packages | Demonstrated cross-app reuse or a need for enforced ownership | Coordinated dependency resolution, builds and generation |

Consider a layer-first layout if the product is small and organized around a few common services. A modular monolith can use ordinary folders first. LEGO-style composition means features expose small interfaces to an app shell. It does not require a package for every feature.

For each candidate, simulate adding a sibling journey and changing an existing business rule or data provider. Name what changes, what stays stable and which tests protect it. Weigh delivery speed, reading a feature end to end, dependency isolation, testing and build effort. Explain tradeoffs without invented scores or universal team-size thresholds.

## Deliver the decision

1. Lead with a recommendation, assumptions and the strongest reason another choice could win.
2. Include a compact comparison table and a minimal directory tree for the first real feature. Show a UI action, state transition, data call, error return and test location. Omit unused layers.
3. Define who owns composition, navigation, shared UI, persistence and rules when relevant. Introduce a use case for meaningful orchestration or repeated policy. Avoid pass-through classes on every operation.
4. Give a first implementation slice with acceptance criteria and explicit triggers to revisit the structure. For example, extract policy when two flows repeat it, define a public contract when features reach into internals, or consider a package when a second app consumes stable code.
5. State what to defer. Do not make claims about server capacity based on client folder choices.
