# ZQM Labs

ZQM Labs develops browser-first, location-based scavenger-hunt games and the quest tools, content workflows, and playtesting practices that support them.

> **ZQM Computing develops reusable open-source geospatial capabilities and infrastructure patterns. ZQM Labs puts selected capabilities into practice as location-based games and community experiences.**

[Play the free Wisp’s Lost Lanterns browser demo](https://zqmlabs.com/games/hunt-for-wisps/play/?demo=1) · [Game information](https://zqmlabs.com/games/hunt-for-wisps/) · [Browse Labs repositories](https://github.com/ZQM-Labs?tab=repositories) · [ZQM Computing profile](https://github.com/ZQM-Computing)

ZQM Labs focuses on playful experiences in real places, with browser-first delivery and practical tools for creating, validating, hosting, and improving quests. A local pilot or example is not a promise of availability in other locations.

## How ZQM Computing and ZQM Labs fit together

| Project | Purpose |
| --- | --- |
| **[ZQM Computing](https://github.com/ZQM-Computing)** | Develops reusable open-source geospatial capabilities, technical patterns, and infrastructure; professional GIS services help fund the open work. |
| **[ZQM Labs](https://github.com/ZQM-Labs)** | Puts selected capabilities into practice through location-based games, browser quests, and community experiences. |

Both share branding, [zqmlabs.com](https://zqmlabs.com), and the tagline **Play more. Plan less.** They remain separate projects with distinct audiences and responsibilities. See the [ZQM Computing profile](https://github.com/ZQM-Computing) for open-source geospatial work and services.

## Start here

### For players

- **[Wisp’s Lost Lanterns browser demo](https://zqmlabs.com/games/hunt-for-wisps/play/?demo=1)** — play the complete six-stop demo trail in your browser; no paid kit or access code is required, and progress is stored on the current device.
- **[Wisp’s Lost Lanterns game information](https://zqmlabs.com/games/hunt-for-wisps/)** — read about the game and its checkpoint experience.

### For developers and contributors

- **[Quest Player](https://github.com/ZQM-Labs/quest-player)** — browser-based quest-player experience and client behavior.
- **[Quest Packs](https://github.com/ZQM-Labs/quest-packs)** — structured quest-pack content and examples.
- **[Quest Authoring](https://github.com/ZQM-Labs/quest-authoring)** — content format, authoring guidance, and validation.
- **[Organizer Toolkit](https://github.com/ZQM-Labs/organizer-toolkit)** — host-facing setup, print, event-day, and troubleshooting workflows.
- **[Playtests](https://github.com/ZQM-Labs/playtests)** — playtest protocols, findings, and evidence.
- **[Playwright Cookbook](https://github.com/ZQM-Labs/playwright-cookbook)** — browser-testing patterns and examples.

For prospective hosts, review the organizer tooling and confirm scope, actual availability, and fulfillment arrangements before representing an event as scheduled.

## What is playable, usable, and exploratory?

| Area | Current entry point | Status boundary |
| --- | --- | --- |
| **Wisp’s Lost Lanterns** | [Browser demo](https://zqmlabs.com/games/hunt-for-wisps/play/?demo=1) · [Game page](https://zqmlabs.com/games/hunt-for-wisps/) | Free, self-guided demo of the complete six-stop trail; paid-kit checkout is currently paused, so the demo is not proof of a paid booking, event dates, local availability, or production fulfillment |
| **Player and content** | [Quest Player](https://github.com/ZQM-Labs/quest-player) · [Quest Packs](https://github.com/ZQM-Labs/quest-packs) | Public source, content, and tests; verify current release evidence before treating integrations as deployed |
| **Authoring and validation** | [Quest Authoring](https://github.com/ZQM-Labs/quest-authoring) | Authoring format and validation tooling; check repository documentation and tests for supported behavior |
| **Host operations** | [Organizer Toolkit](https://github.com/ZQM-Labs/organizer-toolkit) | Host-facing workflows; does not itself establish hosting availability, checkout, or customer delivery |
| **Quality and accessibility** | [Playtests](https://github.com/ZQM-Labs/playtests) | Test practices and findings; not proof that every device, location, or accessibility need has been field-validated |

Wisp’s Lost Lanterns uses a one-phone-per-team browser quest with six lantern stops and four selectable scare levels. The free demo plays the complete six-stop trail without a paid kit or access code. It is a software demo, not a field-tested organizer kit: paid-kit checkout is currently paused, and demo availability does not confirm event dates, supported language coverage, a paid booking, or production readiness. Confirm any future kit, date, route, venue, and fulfillment arrangements before announcing an event.

## How the project pieces fit together

| Stage | Repository | Role |
| --- | --- | --- |
| Player experience | [quest-player](https://github.com/ZQM-Labs/quest-player) | Browser quest-player experience and client behavior |
| Quest content | [quest-packs](https://github.com/ZQM-Labs/quest-packs) | Structured quest-pack content and examples |
| Authoring and validation | [quest-authoring](https://github.com/ZQM-Labs/quest-authoring) | Content format, authoring guidance, and pack validation |
| Organizer operations | [organizer-toolkit](https://github.com/ZQM-Labs/organizer-toolkit) | Setup, print, event-day, and troubleshooting workflows |
| Playtesting | [playtests](https://github.com/ZQM-Labs/playtests) | Playtest protocols, findings, and evidence |
| Public website | [zqmlabs-site](https://github.com/ZQM-Labs/zqmlabs-site) | Source for the public studio website |

Conceptual flow: **author content → validate packs → deliver the player experience → operate the event → playtest and improve**. This is a workflow map, not a claim that every stage is automated or integrated end to end.

## Cookbooks and practical examples

The Labs cookbook collection documents focused patterns for game engines, level design, assets, audio, browser testing, backend services, payments, and location-based play.

See the [ZQM Labs Cookbook Catalog](https://github.com/ZQM-Labs/.github/blob/main/profile/COOKBOOKS.md) for the inventory, scope, evidence expectations, and known validation gaps. The presence of a cookbook is not evidence that every recipe is complete, tested against every target application, or production-ready.

- **Game engines and level design:** [Godot](https://github.com/ZQM-Labs/godot-cookbook), [Phaser](https://github.com/ZQM-Labs/phaser-cookbook), [Tiled](https://github.com/ZQM-Labs/tiled-cookbook), and [LDtk](https://github.com/ZQM-Labs/ldtk-cookbook).
- **Location-based design:** [Location Games Cookbook](https://github.com/ZQM-Labs/location-games-cookbook) — location-aware game design, real-world safety, stale-location handling, accessibility alternatives, and checkpoint-verification limits.
- **Art and audio:** [Blender](https://github.com/ZQM-Labs/blender-cookbook), [Krita](https://github.com/ZQM-Labs/krita-cookbook), and [Audacity](https://github.com/ZQM-Labs/audacity-cookbook).
- **Testing and services:** [Playwright](https://github.com/ZQM-Labs/playwright-cookbook), [PocketBase](https://github.com/ZQM-Labs/pocketbase-cookbook), and [Stripe](https://github.com/ZQM-Labs/stripe-cookbook).

## Release, safety, and validation principles

- A passing unit or structural test is not proof of target-editor compatibility or production readiness.
- Offline behavior requires tests for installation, reload, update, and recovery—not just the presence of a service worker.
- Accessibility and physical checkpoint safety require their own review and field evidence.
- Payment completion must be distinguished from successful, idempotent fulfillment.
- GPS and QR checkpoints are game mechanics, not proof of identity or secure authorization.
- Do not claim a paid event, booking, entitlement, or successful delivery without a verified checkout-to-fulfillment trace.
- Do not imply that GPS/QR verification establishes personal identity, security clearance, or safe access to a real-world location.
- Test mobile navigation, offline recovery, age-appropriate content, physical checkpoint safety, language support, and accessibility on their own evidence.
- Keep hosted-game administration separate from unrelated archived location pilots.
- Treat passing GitHub checks as source-level evidence for a specific commit, not confirmation that a live website or service was deployed.

## Contribute

- Read the [contribution guidelines](https://github.com/ZQM-Labs/.github/blob/main/CONTRIBUTING.md) and the [support guide](../SUPPORT.md).
- Review the [security policy](https://github.com/ZQM-Labs/.github/blob/main/SECURITY.md) before reporting vulnerabilities.
- Follow the [Code of Conduct](https://github.com/ZQM-Labs/.github/blob/main/CODE_OF_CONDUCT.md).
- For defects, include reproduction steps, environment details, expected behavior, and observed behavior. Label assumptions separately from verified findings.
- Check each repository’s README, license, and current CI before relying on its instructions or claims.

ZQM Labs is maintained by a solo maintainer. Project maturity and review capacity vary by repository; consult each project for its current status.

## Related project

[**ZQM Computing**](https://github.com/ZQM-Computing) develops open-source geospatial tools, technical patterns, cookbooks, and infrastructure. Selected methods may support Labs experiences, but not every Computing project is part of a game or deployed in a player-facing product.

[Read the ZQM Computing profile](https://github.com/ZQM-Computing) · [Browse ZQM Computing repositories](https://github.com/ZQM-Computing?tab=repositories) · [Geospatial Cookbook Index](https://github.com/ZQM-Computing/geospatial-cookbooks)

---

*Play more. Plan less.*
