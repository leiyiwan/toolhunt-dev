---
title: "Biome vs ESLint and Prettier: Can One Tool Really Replace Your Entire JS Linting Stack"
date: 2026-12-09T14:02:21+08:00
draft: false
tags:

---

# Biome vs ESLint and Prettier: Can One Tool Really Replace Your Entire JS Linting Stack?

A few years ago, a typical JavaScript project needed at least three tools to keep code clean: ESLint to catch bugs, Prettier to format, and a handful of plugins to stop the two from fighting each other. That stack came with real overhead—`eslint-config-prettier`, `eslint-plugin-prettier`, dozens of transitive dependencies, and CI jobs that took longer than anyone wanted to admit.

Biome entered the scene promising to collapse all of that into a single binary. Written in Rust, it bundles a linter and a formatter in one tool, aims for near drop-in compatibility with existing configs, and claims dramatic speed gains. The natural question follows: does it actually work as a full replacement, or is that pitch overselling what it delivers today?

## What Biome actually is

Biome started as a fork of Rome Tools after that project stalled, and it has since grown into one of the most active projects in the JavaScript tooling space. It ships as a single binary with no Node.js runtime requirement, which is the root of most of its performance story.

The architecture matters here. ESLint and Prettier are both JavaScript programs, so analyzing a large codebase means parsing and traversing files through the JS engine itself. Biome parses source code with a Rust-based parser and runs its rules natively. On large repositories, the difference is not subtle—benchmarks published by the Biome team have shown linting and formatting finishing in a fraction of the time ESLint and Prettier take, and independent users have reported similar orders of magnitude on big monorepos.

Biome handles two jobs in one pass: `biome check` runs the linter and formatter together, so a single command both flags problems and rewrites files. That consolidation is the core of the "one tool" pitch.

## Where the replacement claim holds up

For a large share of everyday projects, Biome covers the ground that matters.

**Formatting is the strongest case.** Biome's formatter deliberately mimics Prettier's output. In most codebases, switching means running `biome format --write` and finding very few diffs. Teams that adopted Prettier mainly for consistency, not for its plugin ecosystem, will barely notice the change—except in speed.

**Core linting is solid.** Biome implements a broad set of rules across correctness, suspicious patterns, style, and complexity, with recommended defaults that catch real bugs. The rules are organized in groups and can be configured per-directory, which is more ergonomic than ESLint's flat config for many teams. It also understands TypeScript, JSX, and modern syntax out of the box.

**The dependency footprint shrinks dramatically.** A typical ESLint + Prettier setup pulls in hundreds of packages. Biome is one binary. For teams that have spent time debugging plugin version conflicts or `peerDependencies` mismatches, that simplification alone can justify a look.

**Editor and CI integration is mature enough.** Official extensions exist for VS Code and other editors, and the CLI plays well with lint-staged, pre-commit hooks, and CI pipelines. Running `biome check --write` in a pre-commit hook is fast enough that developers stop noticing it.

## Where it falls short

The honest answer to "can it replace everything" is: not yet, and possibly not ever for some teams.

**The plugin ecosystem is the big gap.** ESLint's strength is not its built-in rules—it is the thousands of plugins built on top of it. Rules from `eslint-plugin-react-hooks`, `eslint-plugin-jsx-a11y`, `eslint-plugin-import`, `typescript-eslint`, and framework-specific plugins like `eslint-plugin-vue` or `eslint-plugin-svelte` encode years of domain knowledge. Biome has been steadily adding equivalents—React hooks rules exist, and accessibility rules are in progress—but coverage is uneven, and some plugins have no direct counterpart. If your config depends heavily on a niche plugin, migration means losing those checks or keeping ESLint around for them.

**Type-aware linting is limited.** Rules that require full TypeScript type information—the kind `typescript-eslint` provides through the TypeScript compiler—are a major reason many teams adopted ESLint in the first place. Biome's type-aware analysis has been improving, but it does not yet match the depth of the compiler-backed approach. Projects that rely on rules like `no-floating-promises` or `no-misused-promises` need to check current support carefully before committing.

**Custom rules require a different path.** ESLint lets teams write their own rules in JavaScript, which is how many organizations encode internal conventions. Biome's plugin system is newer and more constrained; writing custom rules is possible but less flexible than ESLint's mature API. Teams with a library of homegrown rules face real migration work.

**Formatting edge cases exist.** Biome's formatter aims for Prettier compatibility, but "aims for" is doing some work in that sentence. Most code formats identically; a minority of edge cases—certain comment placements, unusual JSX, some template literal scenarios—can differ. The practical fix is to reformat the whole codebase once during migration so the diff is contained to a single commit.

## A realistic migration path

The good news is that you do not have to choose all-or-nothing on day one.

1. **Start with formatting.** Replace Prettier with `biome format`, run it across the repo in one commit, and confirm the diff is acceptable. This is low-risk and immediately removes a dependency.
2. **Move the linter incrementally.** Biome can run alongside ESLint during a transition. Enable Biome's recommended rules, then disable the ESLint rules they duplicate—the same pattern teams used when migrating from TSLint to ESLint.
3. **Audit plugin dependencies first.** List every ESLint plugin in your config and check Biome's rule coverage for each. The plugins with no equivalent are your decision points.
4. **Keep ESLint if you need it.** A hybrid setup—Biome for formatting and fast baseline linting, ESLint for type-aware and plugin-specific rules—is a legitimate end state, not a failure. It still cuts most of the toolchain complexity.

## The bottom line

Biome is not marketing hype. For many projects—especially those with conventional configs, no heavy plugin reliance, and a preference for speed—it can genuinely replace both ESLint and Prettier with a single, dramatically faster tool. The formatting story is close to seamless, and the built-in lint rules cover the majority of everyday needs.

But "replace your entire stack" overstates what it does today. ESLint's plugin ecosystem and type-aware linting remain unmatched, and teams that depend on them will find a full switch means giving up checks they care about. The practical answer is a hybrid: adopt Biome where it wins, keep ESLint where it still earns its place, and revisit the balance as Biome's coverage grows. That is less exciting than a one-tool future, but it is the choice that keeps your codebase both fast and well-checked.