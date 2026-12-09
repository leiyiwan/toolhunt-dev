---
title: "Biome vs ESLint and Prettier: Is the All-in-One Toolchain Worth Switching To?"
date: 2026-12-09T10:02:10+08:00
draft: false
tags:

---

# Biome vs ESLint and Prettier: Is the All-in-One Toolchain Worth Switching To?

A large React codebase can easily spend 40 to 90 seconds linting and formatting on every CI run. That number rarely shows up in sprint planning, but it compounds: slow pre-commit hooks, sluggish editor feedback, and a config file stack that new hires are afraid to touch. Biome, the Rust-based toolchain from the team behind Rome, promises to collapse ESLint and Prettier into a single fast binary. Two years after its first stable release, the question is no longer whether Biome is interesting—it's whether switching makes sense for your team.

## What Biome Actually Is

Biome is a single tool that handles formatting and linting for JavaScript, TypeScript, JSX, JSON, and CSS, with partial support for GraphQL. It ships as one binary with one config file (`biome.json`) and one command surface (`biome check`). Under the hood it's written in Rust, which is where most of the performance story comes from.

The project began as Rome, an ambitious all-in-one toolchain that was abandoned in 2023. The core team forked the codebase and relaunched it as Biome. That history matters for evaluation: Biome inherited Rome's parser and formatter architecture, which is why its formatter reached near-parity with Prettier quickly, while its lint rule coverage has grown more gradually.

## The Case for Switching

**Speed is the headline, and it holds up.** Biome's own benchmarks show formatting roughly 25 times faster than Prettier on large files, and linting significantly faster than ESLint. Independent tests have generally confirmed a large gap, though exact multipliers vary by codebase and hardware. In practice, teams report that a full-repo check that took a minute with ESLint and Prettier finishes in a few seconds with Biome. For anyone who has watched a pre-commit hook crawl, that's a real quality-of-life change.

**One tool, one config.** The classic ESLint + Prettier setup requires `eslint.config.js`, `.prettierrc`, `.prettierignore`, `eslint-config-prettier` (to disable formatting rules), and often `eslint-plugin-prettier`. Biome replaces all of it with a single `biome.json`. Fewer moving parts means fewer version conflicts and less onboarding friction.

**Sensible defaults and built-in migrations.** Biome ships with recommended rules enabled out of the box, and `biome migrate eslint` and `biome migrate prettier` commands convert existing configs automatically. The migration isn't perfect, but it gets you most of the way there.

**Formatter compatibility.** Biome's formatter is intentionally Prettier-compatible in style. In many codebases, running Biome's formatter over Prettier-formatted code produces minimal diffs—often none at all. That lowers the cost of trying it.

## Where ESLint and Prettier Still Win

**Plugin ecosystem.** This is the big one. ESLint's plugin ecosystem is enormous: `eslint-plugin-react-hooks`, `eslint-plugin-jsx-a11y`, `eslint-plugin-import`, `@typescript-eslint`, testing-library rules, and dozens of framework-specific plugins. Biome has reimplemented many popular rules natively—including a substantial port of the `jsx-a11y` rules and the core React hooks rules—but it does not run ESLint plugins. If your lint setup depends on a plugin Biome hasn't ported, you either lose those rules or keep ESLint around for them.

**Type-aware linting.** ESLint's `@typescript-eslint` type-aware rules (like `no-floating-promises` or `no-misused-promises`) use the TypeScript type checker to catch bugs that syntax-only analysis can't. Biome's type inference is improving but remains limited compared to full TypeScript integration. Teams that rely heavily on type-aware rules have a genuine reason to stay put.

**Maturity and edge cases.** Prettier has years of battle-testing across every syntax quirk imaginable. Biome is stable and widely used, but it's younger, and you may occasionally hit formatting edge cases or missing rules that Prettier and ESLint already handle.

**Custom rules.** If your organization maintains its own ESLint rules—common at larger companies—Biome can't run them. Rewriting them as Biome plugins (written in Rust via GritQL) is possible but non-trivial.

## A Realistic Migration Path

The pragmatic approach most teams take is incremental:

1. **Start with the formatter.** Swap Prettier for `biome format` first. The risk is low, the speed gain is immediate, and the diff is usually small. Keep ESLint running alongside.
2. **Migrate lint rules gradually.** Run `biome migrate eslint`, compare rule coverage, and enable Biome's linting for files where coverage is complete. Many teams run Biome and ESLint in parallel for a while, with Biome handling formatting and fast syntax rules and ESLint handling type-aware and plugin-based rules.
3. **Drop ESLint where possible.** Once you've confirmed no needed rules are missing, remove ESLint entirely and simplify CI.

This staged approach avoids the all-or-nothing trap. You get the speed benefits early and only pay the migration cost for linting when it's clearly worth it.

## Performance in Context

It's worth being honest about what speed buys you. If your CI pipeline takes 10 minutes total and linting accounts for 60 seconds, cutting that to 3 seconds saves under a minute per run—nice, but not transformative. The bigger wins show up in developer experience: near-instant editor feedback, pre-commit hooks that don't interrupt flow, and watch modes that keep up with large repos. Teams with very large monorepos, where ESLint runs can stretch into minutes, see the most dramatic improvement.

## The Verdict

Biome is a genuinely good tool, not a novelty. For new projects, it's a reasonable default: one dependency, one config, fast feedback, and formatting that matches Prettier closely enough that most developers won't notice the difference. For teams with simple lint setups—no custom plugins, light reliance on type-aware rules—switching is likely to be a clear win.

For teams deep in the ESLint plugin ecosystem or dependent on type-aware rules, a full switch isn't advisable yet. The hybrid approach—Biome for formatting and fast linting, ESLint for the rules Biome can't replicate—captures most of the benefit with little risk.

The honest takeaway: Biome's all-in-one model is the direction the ecosystem is heading, and the speed advantage is real. But "all-in-one" only works when the "all" covers what your team actually uses. Audit your current ESLint config first—if it's mostly core rules and formatting, Biome is worth trying this quarter. If it's a thicket of plugins and type-aware rules, adopt the formatter now and revisit the linter as Biome's coverage grows.