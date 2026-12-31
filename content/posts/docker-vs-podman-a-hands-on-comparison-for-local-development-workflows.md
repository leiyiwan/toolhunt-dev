---
title: "Docker vs Podman: A Hands-On Comparison for Local Development Workflows"
date: 2026-12-31T18:02:47+08:00
draft: false
tags:

---

# Docker vs Podman: A Hands-On Comparison for Local Development Workflows

A typical developer laptop today runs dozens of containers a week: a Postgres instance for the API you're building, a Redis cache, maybe a Mailhog or MinIO sidecar, and a handful of throwaway images you spin up to test a dependency upgrade. For most of the past decade, Docker Desktop has been the default tool for that job. But Podman has matured quickly, and in 2024 Red Hat's rootless container engine is a genuine alternative on macOS, Linux, and Windows.

The two tools are similar enough that a `docker run` command usually works verbatim with `podman run`. The differences show up in architecture, networking, volume permissions, and the day-to-day ergonomics of a local dev loop. This article walks through those differences with concrete commands and measured trade-offs, not marketing claims.

## The Architectural Difference That Explains Everything Else

Docker's local stack is client-server. The `docker` CLI talks to a long-running daemon (`dockerd`) over a Unix socket, and that daemon—running as root by default—does the actual work of pulling images, creating namespaces, and managing the container lifecycle. Docker Desktop on macOS and Windows wraps this in a lightweight Linux VM.

Podman is daemonless. Each `podman` invocation forks a process that sets up the container directly, using the same kernel primitives (namespaces, cgroups, seccomp) that Docker relies on. Podman was designed from the start to run rootless, so a regular user can create containers without a privileged background service. It also ships with `podman generate systemd` (and the newer Quadlet format) for running containers as systemd units, which is why it's popular on servers.

This single design choice cascades into most of the practical differences below.

## CLI Compatibility and Drop-In Behavior

The command-line surface is deliberately close. `podman build`, `podman run`, `podman ps`, `podman logs`, and `podman exec` accept the same flags as their Docker counterparts, and Podman reads Dockerfiles and `docker-compose.yml` files (via `podman-compose` or the newer `podman compose` wrapper that delegates to Docker Compose itself).

In practice, the friction is small but real:

- **Image naming.** Docker assumes `docker.io/library/` for short names; Podman requires fully qualified names in some configurations. You can set `short-name-mode="permissive"` in `containers.conf` to restore Docker-like behavior.
- **Compose support.** `podman-compose` is a Python reimplementation and lags behind Docker Compose on newer features like `depends_on` health conditions and profiles. The `podman compose` command, which shells out to the real Docker Compose binary, closes most of that gap.
- **BuildKit.** Docker's default builder is BuildKit, which supports cache mounts, multi-stage optimizations, and `--secret`. Podman's Buildah-based builder supports most of these, but edge cases in cache mount semantics and heredoc syntax have historically differed. Test your Dockerfile before assuming parity.

For a simple `docker run -p 5432:5432 -e POSTGRES_PASSWORD=dev postgres:16`, the two are interchangeable. For a 400-line Compose file with health checks and build secrets, budget an afternoon to verify.

## Networking on macOS and Windows: The Real Pain Point

On Linux, both tools use the host kernel's networking stack, and performance is essentially identical. On macOS and Windows, both run containers inside a Linux VM, and that VM boundary is where the experience diverges.

Docker Desktop ships a tightly integrated VM (based on Apple's Virtualization framework on Apple Silicon) with automatic port forwarding, a built-in DNS resolver for container names, and host-to-container file sharing via VirtioFS. It works out of the box, and `localhost:5432` from your Mac reaches the Postgres container without configuration.

Podman Desktop on macOS uses a Podman Machine—a Fedora CoreOS VM managed by `podman machine init` and `podman machine start`. Port forwarding works, but you'll occasionally hit issues with:

- **Rootless port binding.** Ports below 1024 require extra configuration (`net.ipv4.ip_unprivileged_port_start` or `podman machine set --rootful`).
- **Container-to-container DNS.** Podman's default network uses a different DNS setup than Docker's bridge; custom networks generally work, but name resolution across Compose services needs testing.
- **Host networking.** `--network host` behaves differently inside the VM; it refers to the VM's network, not your Mac's.

None of these are blockers, but they're the kind of thing that turns a five-minute setup into a thirty-minute debugging session.

## Volume Mounts and File Permissions

Bind mounts are where rootless containers show their teeth. On Linux, a rootless Podman container maps your UID to a subordinate UID inside the container. If the image runs as root (UID 0), files it writes to a bind-mounted directory may end up owned by a high-numbered UID on the host, which can break subsequent builds or git operations.

Docker avoids this on Linux because the daemon runs as root and writes files as root—which is arguably worse for security but less surprising for permissions. Podman's recommended fix is `--userns=keep-id`, which maps your host UID to the same UID inside the container. For images that expect root, you can use `podman unshare chown` to adjust ownership, or run the container with `--uidmap` flags.

On macOS, both tools run through a VM and use VirtioFS or 9p for file sharing, so permission issues are less common—but file I/O performance is noticeably slower than native Linux for both. Docker Desktop's VirtioFS implementation has generally been faster in benchmarks, though the gap has narrowed with recent Podman releases.

## Resource Usage and Startup Time

Because Podman has no daemon, idle memory overhead is lower. On a Linux workstation, `dockerd` typically sits at 80–150 MB RSS even with no containers running; Podman uses nothing when idle. On macOS, both require a VM, so the baseline is dominated by the VM (roughly 1–2 GB depending on configuration), and the daemon difference matters less.

Container startup is comparable—both are measured in hundreds of milliseconds for a small image. Where Podman wins is cold start after a reboot: there's no daemon to wait for, and `podman run` works immediately.

## Security Posture

Rootless containers are Podman's headline feature. Running as a non-root user means a container escape doesn't hand an attacker root on the host. Docker can also run rootless (`dockerd-rootless-setuptool.sh`), but it's an opt-in configuration rather than the default, and some features—like binding privileged ports—require extra setup.

For local development, this matters less than on production hosts, but it's a meaningful difference if you're running untrusted images or working on a shared machine. Docker Desktop also requires a commercial license for larger organizations (more than 250 employees or $10M in annual revenue), while Podman is Apache 2.0 licensed with no such restriction—a factor that has pushed several teams toward Podman in recent years.

## Which One Should You Use?

The honest answer depends on your platform and your team:

- **Linux developers** get the most from Podman. Rootless by default, no daemon, systemd integration, and no licensing concerns. The CLI is close enough that muscle memory transfers.
- **macOS and Windows developers** will find Docker Desktop more polished. The VM integration, file sharing, and Compose support are more mature, and troubleshooting documentation is abundant. Podman Desktop is a solid alternative, especially if licensing is a concern, but expect occasional rough edges.
- **Teams with existing Docker investment**—CI pipelines, Compose files, custom builders—should weigh migration cost carefully. The tools are compatible enough that a gradual transition is feasible, but "compatible enough" is not "identical."

A reasonable approach for many teams: standardize on Docker-compatible Compose files and Dockerfiles, keep the CLI surface portable, and let individual developers choose their runtime. If your workflow depends on BuildKit-specific features or complex Compose orchestration, Docker remains the safer default. If you value rootless execution, daemonless operation, and open licensing, Podman is ready for daily use—with the caveat that you should test your specific stack before committing.

The gap between the two has narrowed to the point where the choice is less about capability and more about ecosystem maturity and platform. Try both on a real project for a week; the friction points will tell you more than any feature matrix.