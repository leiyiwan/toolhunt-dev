---
title: "JetBrains Fleet vs VS Code: A Real-World Review After Six Months"
date: 2026-12-19T10:03:51+08:00
draft: false
tags:

---

# JetBrains Fleet vs. VS Code: A Real-World Review After Six Months

When JetBrains announced Fleet in late 2021, the pitch was hard to ignore: a lightweight editor with the intelligence of IntelliJ, built from scratch, with a distributed architecture that promised to blur the line between local and remote development. VS Code, meanwhile, had spent years becoming the default editor for a generation of developers.

Six months ago, I moved a real production codebase onto Fleet as my daily driver. Not a toy project—a mid-sized TypeScript and Go monorepo with a shared backend, a React frontend, and a CI pipeline that runs on every pull request. My goal wasn't to crown a winner. It was to find out whether Fleet could hold up under the mundane, repetitive stress of actual work. Here's what I found.

## Why I Moved, and What I Expected

I've used VS Code for roughly seven years. My setup was heavily customized: a dozen extensions, custom keybindings, a tuned settings.json, and a few workspace-specific tweaks. It worked, but it had grown brittle. Extension conflicts, occasional memory spikes, and the constant friction of managing a configuration that felt increasingly like a side project.

Fleet appealed to me for three reasons. First, JetBrains' code intelligence has historically been excellent, and I wanted to see whether a lightweight editor could carry that without the weight of a full IDE. Second, Fleet's architecture treats local and remote development as first-class, not bolted on. Third, I was curious whether a fresh codebase could avoid the accumulated cruft of a decade-old extension ecosystem.

I set a simple rule: use Fleet for everything, and only fall back to VS Code when Fleet genuinely blocked me. That rule turned out to be the most useful part of the experiment.

## The First Two Weeks: Fast, Then Friction

Fleet starts fast. On my machine, cold launch was noticeably quicker than a fully loaded VS Code, and the interface felt clean without being sparse. The default theme and layout are sensible, and the editor doesn't overwhelm you with panels on first open.

The friction arrived quickly, though. Fleet's extension ecosystem is still thin compared to VS Code's marketplace, which lists tens of thousands of extensions. In my first week, I hit three gaps: no mature ESLint integration that matched my workflow, no equivalent to VS Code's Remote-SSH extension that felt equally polished, and a Git history view that was functional but less informative than the extensions I was used to.

None of these were dealbreakers. But they added up. The first two weeks were a constant negotiation between what Fleet did well and what I had to work around.

## Code Intelligence: Where Fleet Shines

This is Fleet's strongest ground. JetBrains has been building language intelligence for over two decades, and it shows. Go-to-definition, find-usages, refactoring, and inline diagnostics all felt more accurate than my VS Code setup, particularly in TypeScript, where type-aware navigation can get messy in large codebases.

Refactoring was the clearest win. Renaming a symbol across a monorepo, extracting a function, or moving a class between files felt safer in Fleet. VS Code's TypeScript language server is good, but it occasionally missed references in complex generics or across workspace boundaries. Fleet caught those cases more consistently.

That accuracy has a cost, though. Fleet's indexing on a large repo took longer than VS Code's initial language server startup, and the first few minutes after opening a project could feel sluggish while the index built. Once indexed, performance was solid, but the cold-start experience is noticeably heavier.

## The Extension Gap: Real but Narrowing

The extension gap is the most cited reason developers hesitate to switch, and it's real. VS Code's marketplace is its moat. For common tasks—linting, formatting, debugging, container tooling—Fleet has adequate built-in support or first-party plugins. For niche workflows, it doesn't.

In my case, the gaps were specific: a particular database client extension, a Markdown preview plugin I relied on for documentation, and a few keyboard-driven utilities. I replaced some with built-in features and worked around others. Over six months, the gap narrowed, partly because JetBrains shipped updates and partly because I adapted my workflow.

But here's the honest takeaway: if your workflow depends on a long tail of community extensions, Fleet will feel incomplete. If your workflow is mostly language intelligence, refactoring, and debugging, Fleet covers the essentials well.

## Remote Development: The Architecture Pays Off

Fleet's distributed architecture is its most distinctive feature, and it delivered. Running the editor locally while the backend runs on a remote machine felt seamless in a way that VS Code's Remote-SSH extension, good as it is, doesn't quite match. Latency was lower, and the experience of editing a remote codebase felt closer to local development.

For teams working with cloud development environments or beefy remote build machines, this is a genuine advantage. It's also where Fleet's design feels most forward-looking. VS Code has invested heavily in remote development too, but Fleet's architecture was built for it from the start rather than added on.

That said, remote development is still a smaller slice of most developers' daily work. The architecture advantage matters most if you live in remote environments; for purely local work, it's less relevant.

## Performance and Resource Use

Fleet is lighter than a full JetBrains IDE, but "lighter than IntelliJ" isn't the same as "lighter than VS Code." In my measurements, Fleet used more memory than a lean VS Code setup but less than a heavily extended one. Startup was faster than a loaded VS Code but slower than a minimal one.

The practical result: performance was a wash. Neither editor felt meaningfully faster in daily use once projects were indexed. VS Code's advantage is that you can keep it lean; Fleet's advantage is that it's more consistent out of the box.

## Six Months Later: What Stuck

After six months, I'm still using Fleet for most of my work, but I haven't uninstalled VS Code. That's the honest outcome. Fleet won on code intelligence, refactoring, and remote development. VS Code won on extension breadth and the comfort of a familiar, deeply customized setup.

The decision came down to what I valued more: a cleaner, more accurate core experience, or a broader ecosystem I could shape to my exact needs. For my current projects, Fleet's core strengths outweighed its gaps. For developers whose workflows depend on specific extensions, the calculus may flip.

## The Bottom Line

Fleet is no longer an experiment—it's a credible daily driver for developers who prioritize code intelligence and remote development over extension breadth. VS Code remains the safer default for most teams, largely because of its ecosystem and the sheer number of workflows it already supports.

The gap is narrowing, but it hasn't closed. If you're considering a switch, give it a real project and a real month. The friction you hit in week one will tell you more than any feature comparison.