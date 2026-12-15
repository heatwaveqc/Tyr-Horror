# Tyr-Horror — agent bootstrap

Shared repository: Tyr-Development/Tyr-Development-Standards
Governance ref: main (resolve full SHA at session startup)
Profile: minecraft

Resolve current [shared main](https://github.com/Tyr-Development/Tyr-Development-Standards/blob/main/AGENTS.md) SHA at startup; retrieve shared core, applicable routes and Minecraft profile at that exact SHA. Recheck before mutations/build decisions, material scope changes and handoff; reload at a safe transaction boundary. If unavailable stop affected mutations. Follow [adoption and downstream review](https://github.com/Tyr-Development/Tyr-Development-Standards/blob/main/workflows/adoption.md) and [integration-manager role](https://github.com/Tyr-Development/Tyr-Development-Standards/blob/main/roles/integration-manager.md). Before build selection/dispatch, flag open standards-review issues, applicable tooling upgrades, compatibility gaps, owner and next action. Executable CI/build tooling and software artifact pins remain immutable; preserve stricter local authority and QA gates.

## Local contract

- **Purpose and scope:** experimental systemic Minecraft horror mods. Preserve player agency; bound AI, pathfinding, chunk loading, world mutation, persistence and multiplayer costs. Irreversible griefing, destructive inventory operations or save-corruption risks require explicit design approval, safeguards and recovery tests.
- **Design paths:** [README](README.md) and [concept register](docs/concepts/README.md). The Stalker and Liminal are separate concepts; packaging, dependencies, game/loader version and architecture remain undecided. Tentative ideas are not implementation approval.
- **Writers and integration authority:** one writer per workstream under shared standards; the owner or explicitly delegated integration writer may merge reviewed, approved scope. Do not infer delegation from another repository.
- **Permanent branches and targets:** main only; short-lived topic branches target main. New permanent branches require owner approval.
- **Quick checks:** documentation/source validation, targeted compilation and unit tests when available. No CI or mod source exists at bootstrap; report actual evidence.
- **Build/runtime/release authorization:** each full Minecraft boot (server or client), expensive gameplay smoke, client/package build, assembly or release requires explicit per-run owner authorization. No automatic triggers for these; no authorization inherited from TMM.
- **Owner-approved exceptions:** none.
