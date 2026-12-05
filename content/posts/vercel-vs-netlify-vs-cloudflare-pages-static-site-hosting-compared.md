---
title: "Vercel vs Netlify vs Cloudflare Pages: Static Site Hosting Compared"
date: 2026-12-05T14:05:18+08:00
draft: false
tags:

---

# Vercel vs Netlify vs Cloudflare Pages: Static Site Hosting Compared

A static site that once lived comfortably on a $5 VPS can now be deployed to a global edge network in under a minute. The catch is choosing which network. Vercel, Netlify, and Cloudflare Pages all promise fast builds, instant rollbacks, and free TLS, yet they diverge sharply on pricing, limits, and what happens when your project stops being purely static.

This comparison focuses on the facts that tend to matter after the honeymoon phase: bandwidth allowances, build minutes, function limits, and the cost of the first traffic spike.

## The Short Version

- **Vercel** is the tightest fit for Next.js and teams that want first-class preview deployments and edge functions, but its free tier is the most restrictive on commercial use.
- **Netlify** offers the most generous free tier for general-purpose frontend work, with a mature forms and identity feature set.
- **Cloudflare Pages** wins on raw bandwidth economics—unlimited requests and bandwidth on the free plan—and pairs naturally with Cloudflare's CDN and Workers platform.

## Build Performance and Developer Experience

All three platforms connect to Git providers, build on push, and issue preview URLs per branch. The differences show up in build infrastructure and framework integration.

Vercel builds are fast and its framework detection is excellent, particularly for Next.js, which it maintains. Features like Incremental Static Regeneration and the App Router's server components work with minimal configuration. Netlify has invested heavily in its build system and supports a broad range of frameworks through adapters; its deploy previews and split testing (A/B deploys) are polished. Cloudflare Pages builds are solid but historically less flexible for complex monorepos, though the platform has improved its build image and now supports a wide range of frameworks via the `wrangler` toolchain.

One practical distinction: Vercel and Netlify include built-in form handling and serverless functions with simple conventions. Cloudflare Pages routes dynamic logic through Pages Functions, which are Workers under the hood—powerful, but you'll write more glue code.

## Bandwidth and Request Limits

This is where the platforms separate most clearly.

**Cloudflare Pages** offers unlimited requests and unlimited bandwidth on both free and paid plans. For a content site with unpredictable traffic—a blog post that hits the front page of Hacker News, for example—this removes an entire category of anxiety.

**Netlify** includes 100 GB of bandwidth per month on its free Starter plan and 1 TB on Pro ($19/user/month at the time of writing). Overage is billed at roughly $55 per 100 GB on Pro, which can add up quickly for media-heavy sites.

**Vercel** includes 100 GB of fast data transfer on its free Hobby plan. The Pro plan starts at $20/user/month and includes 1 TB, with overage billed per GB. Vercel's Hobby tier is explicitly for non-commercial personal projects, a restriction that has caught out more than a few startups.

If your site is mostly text and images served from a CDN, all three will feel free. If you serve video, large downloads, or expect viral traffic, Cloudflare's model is materially cheaper.

## Serverless Functions and Edge Compute

Static hosting rarely stays static. Contact forms, authentication callbacks, and API proxies all need compute.

- **Vercel** offers Serverless Functions (Node.js, Python, Go, Ruby) and Edge Functions. The Hobby plan caps function execution at 10 seconds and limits invocations; Pro raises limits and adds concurrency controls.
- **Netlify** provides Netlify Functions (AWS Lambda-backed) and Edge Functions (Deno-based). The free tier includes 125,000 function invocations per month and 1 million edge function invocations.
- **Cloudflare Pages** uses Pages Functions backed by Workers, with a free tier of 100,000 requests per day and a paid Workers plan starting at $5/month for 10 million requests. Cold starts are minimal, and the global network is the same one behind Cloudflare's CDN.

For teams already comfortable with the Workers model, Cloudflare's compute pricing is the most predictable. For teams that want zero-configuration API routes alongside a Next.js app, Vercel remains the path of least resistance.

## Pricing at a Glance

| | Vercel | Netlify | Cloudflare Pages |
|---|---|---|---|
| Free tier | Hobby (non-commercial) | Starter | Free |
| Entry paid plan | Pro, $20/user/mo | Pro, $19/user/mo | Workers Paid, $5/mo |
| Bandwidth (free) | 100 GB | 100 GB | Unlimited |
| Build minutes (free) | 6,000 | 300 | 500 builds/mo |

Figures reflect published pricing at the time of writing and change frequently—verify before committing.

The pattern is clear: Cloudflare is cheapest at scale, Netlify is the most generous for hobbyists and small teams, and Vercel charges a premium for its framework integration and developer experience.

## When Each Platform Makes Sense

**Choose Vercel** if you're building with Next.js, need tight integration with its rendering modes, or want the smoothest preview workflow for a product team. Budget for the Pro plan if the project is commercial.

**Choose Netlify** if you want a broad framework-agnostic platform with strong built-in forms, identity, and split testing, and you value a free tier that permits commercial projects.

**Choose Cloudflare Pages** if bandwidth cost is a real concern, you're already using Cloudflare for DNS or security, or you want to build on Workers. The trade-off is a steeper learning curve for dynamic features.

## What to Watch

Two trends are reshaping this comparison. First, all three platforms are pushing toward full-stack frameworks, blurring the line between static hosting and application platforms. Second, pricing models are shifting toward usage-based billing, which rewards teams that monitor their traffic patterns.

Before committing, run a small pilot: deploy the same repository to all three, measure build times, and model your monthly bandwidth at 2x and 10x current traffic. The platform that looks cheapest at launch isn't always the one that stays cheapest.

## The Takeaway

There's no universal winner. Cloudflare Pages is the safest bet for cost-sensitive, traffic-heavy sites; Netlify offers the best balance for small teams and side projects; Vercel delivers the best experience for Next.js and commercial product teams willing to pay for it. Pick based on your framework, your traffic profile, and how much you're willing to spend to avoid writing glue code—then revisit the decision when your usage outgrows the free tier.