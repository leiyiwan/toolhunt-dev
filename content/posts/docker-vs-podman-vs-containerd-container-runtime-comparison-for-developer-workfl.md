---
title: "Docker vs Podman vs containerd: Container Runtime Comparison for Developer Workflows"
date: 2026-12-21T14:05:18+08:00
draft: false
tags:

---

# Docker vs Podman vs containerd: Container Runtime Comparison for Developer Workflows

A developer laptop running Docker Desktop, a CI runner pulling images with Podman, and a Kubernetes node quietly executing containers through containerd—these three tools sit at the center of modern container workflows, yet they behave very differently under the hood. The distinction matters more than ever. In 2023, Red Hat dropped Docker from RHEL 8's default package set in favor of Podman, and Docker's licensing changes have pushed many organizations to re-evaluate what actually runs their containers. Picking the right runtime—or understanding which one you're already using—can save hours of debugging and thousands in licensing.

## What Each Tool Actually Is

The confusion starts with terminology. Docker, Podman, and containerd are often lumped together as "container runtimes," but they occupy different layers of the stack.

**Docker** is a full platform: a CLI, a daemon (`dockerd`), an API, image building via BuildKit, and orchestration with Compose and Swarm. Since Docker 1.11 in 2016, dockerd has delegated the actual container execution to containerd, meaning Docker is effectively a management layer on top of a lower-level runtime.

**containerd** is that lower-level runtime. Originally extracted from Docker and donated to the Cloud Native Computing Foundation (CNCF) in 2017, it's now a graduated CNCF project. containerd handles image transfer, storage, and container lifecycle, and it's the default runtime for Kubernetes—a role cemented when Kubernetes deprecated its built-in Docker shim in version 1.24 (2022).

**Podman** is a daemonless container engine from Red Hat, designed as a Docker-compatible alternative. It uses the same OCI image and runtime standards, offers a `docker`-compatible CLI, and adds a key feature: running containers as non-root users without elevated privileges.

## Architecture: Daemon vs. Daemonless

The architectural difference is the most consequential for daily workflows.

Docker runs a persistent background daemon that owns the container lifecycle. Every `docker` command talks to that daemon over a socket. This design enables conveniences—shared image caches, the Docker API, remote management—but introduces a single point of failure and a security consideration: the daemon typically runs as root, so anyone with access to the Docker socket effectively has root-equivalent power on the host.

Podman flips this model. Each `podman` command forks a process that directly manages containers, with no central daemon. Containers run as children of the invoking user's session. The benefits are concrete:

- **Rootless by default.** On modern Linux systems, Podman can run containers entirely as an unprivileged user, using user namespaces. This significantly reduces the blast radius of a container breakout.
- **systemd integration.** Podman integrates with systemd to manage container lifecycles, so containers can start at boot and restart on failure—something Docker handles through its own daemon.
- **No socket to secure.** There's no root-owned daemon socket for an attacker to target.

The tradeoff: without a daemon, Podman doesn't have a persistent API server, and some workflows that rely on the Docker API (certain CI tools, IDE integrations) need adjustment. Podman does provide a Docker-compatible REST API via `podman system service`, and `podman-docker` lets you alias `docker` to `podman`, which eases migration.

## Developer Experience and Everyday Workflows

For most developers, the question is less about architecture and more about whether the tool gets out of the way.

**Docker** remains the smoothest experience for local development. Docker Desktop bundles the engine with a GUI, Kubernetes integration, and volume performance optimizations on macOS and Windows. Its ecosystem is enormous: Compose files, dev containers, and virtually every tutorial assume Docker. The catch is licensing—Docker Desktop requires a paid subscription for larger companies (generally organizations with more than 250 employees or more than $10 million in annual revenue), which has driven many teams toward alternatives.

**Podman Desktop** is the direct answer to that licensing pressure. It offers a GUI comparable to Docker Desktop, supports Compose files through `podman compose`, and can run on macOS and Windows via a lightweight Linux VM. For Linux developers, Podman's rootless mode is often a better fit than Docker's daemon model. On macOS and Windows, though, Podman still needs a VM, so the "daemonless" advantage is mostly theoretical on those platforms.

**containerd** is rarely a developer-facing tool. You interact with it through `ctr` or `nerdctl`, the latter being a Docker-compatible CLI that makes containerd approachable. In practice, developers encounter containerd indirectly—when running Kubernetes locally with kind or k3s, or when debugging a cluster node. It's not the tool you reach for to build a quick local app image; it's the engine underneath the orchestration layer.

## Image Building and Compose Support

Image building is where the tools diverge most visibly.

Docker's BuildKit is the most mature builder, with features like multi-platform builds, cache mounts, and parallel build stages. Podman uses Buildah under the hood, which supports the same Dockerfile syntax and adds rootless builds and a scriptable, daemonless approach. For most Dockerfiles, `podman build` produces identical results to `docker build`, though edge cases exist—particularly around build secrets and certain BuildKit-specific syntax.

Compose is another point of friction. Docker Compose is the reference implementation and supports the full Compose specification. Podman supports Compose through `podman compose`, which delegates to either `docker-compose` or a Podman-native provider. Compatibility is good but not perfect; complex Compose files with advanced networking or health checks occasionally need tweaks.

containerd's `nerdctl` supports `nerdctl compose`, but it's a smaller project with a narrower feature set. It's suitable for simple stacks, not for teams that depend heavily on Compose.

## Performance and Resource Footprint

Benchmarks consistently show the three runtimes performing comparably for container startup and runtime execution—the OCI runtime underneath (typically runc, or crun for Podman) does the heavy lifting, and it's often the same component.

The differences appear in overhead and resource use:

- **Docker Desktop** runs a VM on macOS and Windows, consuming noticeable memory and disk space. Startup times can be slow, and the VM is a known source of file-sync performance issues on macOS.
- **Podman** on Linux has no daemon, so idle resource use is minimal. On macOS and Windows, its VM is generally lighter than Docker Desktop's, though performance varies by configuration.
- **containerd** is designed for servers. Its footprint is small and predictable, which is why it dominates in production clusters.

For CI environments, Podman's daemonless model is attractive: no privileged daemon to start, and rootless builds work in environments where Docker-in-Docker is awkward or blocked. Many CI systems, including GitLab and GitHub Actions, now support Podman natively.

## Security Posture

Security is where the architectural differences matter most.

Docker's root daemon means the Docker socket is a high-value target; mounting it into a container is widely recognized as a security risk. Rootless Docker exists but is less mature and less commonly used than rootless Podman.

Podman's rootless default is a genuine advantage. Containers run with the user's privileges, user namespaces map container root to an unprivileged host user, and there's no central daemon to compromise. For regulated environments or shared development machines, this is a meaningful reduction in attack surface.

containerd, running as a system service on Kubernetes nodes, is typically root-owned but is designed with a narrower API surface and tighter integration with Kubernetes' security model—seccomp profiles, AppArmor, and pod security standards.

## Which Should You Use?

There's no universal answer, but the decision tree is reasonably clear:

- **Choose Docker** if you want the most polished local experience, depend on the broadest ecosystem compatibility, or your organization already pays for Docker Desktop and values its tooling.
- **Choose Podman** if licensing costs are a concern, you work primarily on Linux, you need rootless containers, or you're building CI pipelines that shouldn't require a privileged daemon. Podman Desktop softens the transition for macOS and Windows users.
- **Choose containerd** if you're operating Kubernetes clusters, building a container platform, or need a minimal, production-grade runtime. For local development, use it through `nerdctl` only if you have a specific reason.

Many teams run a mix: Podman on developer laptops, containerd in production clusters, and Docker in legacy CI pipelines. Because all three implement OCI standards, images built with one run on the others—so the choice is about workflow and operations, not lock-in.

## The Bottom Line

Docker, Podman, and containerd are not really competitors at the same layer. Docker is a developer platform built on containerd; Podman is a daemonless alternative that prioritizes rootless security and licensing freedom; containerd is the production runtime that quietly powers most Kubernetes clusters. Understanding that hierarchy clarifies most of the debates around them. For developer workflows, the practical choice comes down to Docker's ecosystem maturity versus Podman's security model and cost profile—and for many teams, the answer is to use both where each fits best.