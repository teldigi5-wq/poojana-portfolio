<div align="center">

# Poojana Kaveesh — Engineering with intent

**A portrait-led, cinematic engineering portfolio that stays fast, accessible and usable without JavaScript**

[![Portfolio CI](https://github.com/teldigi5-wq/poojana-portfolio/actions/workflows/portfolio-ci.yml/badge.svg)](https://github.com/teldigi5-wq/poojana-portfolio/actions/workflows/portfolio-ci.yml)
![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=111827)
![Tailwind](https://img.shields.io/badge/Tailwind-shadcn_structure-06B6D4?logo=tailwindcss&logoColor=white)
![GSAP](https://img.shields.io/badge/motion-GSAP_%2B_Lenis-88CE02?logo=greensock&logoColor=111827)
![Vercel](https://img.shields.io/badge/deployed_on-Vercel-000000?logo=vercel&logoColor=white)

**[View the portfolio](https://poojana-portfolio.vercel.app/)** · [Architecture](#architecture) · [Getting started](#getting-started) · [Challenges](#engineering-challenges-and-how-we-solved-them) · [Roadmap](#roadmap)

</div>

---

## Overview

A static portfolio for **Poojana Kaveesh Sellahewa**, a backend and platform engineer. It presents the flagship projects (BoundaryLab, Aetheris and Wayfarer) with **explicit maturity labels**, an engineering log ("built, broke, fixed") tied to public pull requests, and an evidence explorer covering 88 repository-backed technologies.

**Highlights**
- An Old Masters preloader (React, SVG and Canvas) that closes on its own, with a 3.5-second watchdog fallback
- An interactive 3D portrait lanyard in the About section
- Liquid-glass navigation (WebGL, with a CSS fallback) and a command menu (`Ctrl`/`⌘` + `K`)
- A technology evidence explorer with category filters and project-aware search
- A cinematic contact section with a free contact form and direct links
- The page still works with **no React, no WebGL and no animation**

## Architecture

```mermaid
flowchart LR
    subgraph Source["Source (React · TypeScript · Tailwind)"]
        PC[source/portfolio-copper<br/>navbar · portfolio · lanyard · toolkit]
        CS[contact-src<br/>contact experience]
        TB[source/trace-belt]
    end

    subgraph Build["Reviewed build"]
        PN[pnpm build → dist/assets]
        CP[Copy reviewed bundles<br/>+ legal notices → assets/]
    end

    subgraph Site["Static site (root)"]
        HTML[index.html<br/>native anchors before React mounts]
        ISL[Experience islands<br/>one shared React/GSAP runtime]
        CSS[design-tokens.css · clarity.css · …]
    end

    CI[GitHub Actions<br/>byte-for-byte bundle rebuild · CSP parity · budgets]
    V[Vercel · self-hosted assets · CSP headers]

    PC & CS & TB --> PN --> CP --> ISL
    HTML --> ISL
    CSS --> HTML
    CI -.verifies.-> CP
    Site --> V
```

**Progressive enhancement by design**
- Native anchor links exist before React mounts.
- OS reduced-motion preferences, or `?motion=off`, disable non-essential movement.
- Content stays visible if GSAP, ScrollTrigger or JavaScript fails.
- The intro dialog is closed by default without JavaScript. Deep links, history restoration and static views skip it.

## Tech stack

| Area | Technology |
|---|---|
| UI source | React, TypeScript, Tailwind CSS (shadcn-compatible `components/ui`, `@/` aliases) |
| Motion | GSAP + ScrollTrigger, Lenis, WAAPI, Canvas and WebGL (all optional) |
| Hosting | Vercel (with matching `staticwebapp.config.json` for Azure Static Web Apps) |
| Quality | Node `--test` suites, GitHub Actions quality gate, pinned actions |
| Assets | Fully self-hosted images, fonts, scripts and styles. No analytics or paid APIs. |

## Getting started

The site is static, so serve the repository root:

```sh
python3 -m http.server 8080   # or any static file server
```

To rebuild the React islands:

```sh
cd source/portfolio-copper
pnpm install --frozen-lockfile
pnpm run check
pnpm run build        # writes to source/portfolio-copper/dist/assets
```

Copy the generated navbar, portfolio and lanyard bundles, **including their legal notices**, into the root `assets/` folder after review. CI rebuilds all six JS and CSS bundles and compares them byte for byte.

Run the tests:

```sh
node --test tests/*.test.mjs
node scripts/quality-gate.mjs
```

## Engineering challenges and how we solved them

| # | Challenge | How we solved it |
|---|---|---|
| 1 | **Returning visitors saw stale styles and scripts** until a hard refresh | Assets are versioned and covered by `asset-versions.test.mjs`. Cached styles are invalidated when the native cursor is restored. |
| 2 | **Heavy cinematic effects versus accessibility** | Every effect is optional. Reduced-motion and `?motion=off` paths, 44 px touch targets, a 12 px minimum label size, and an unreliable animated cursor follower that was removed in favour of the native cursor. |
| 3 | **A failed bundle could trap visitors behind the intro** | A native `<dialog>` that is closed by default, plus a 3.5-second watchdog that releases it if React or an asset fails. Deep links bypass the intro. |
| 4 | **Mobile layout breakages:** nav overlap, section jumps, clipped hero labels, a scene vanishing mid-scroll | Targeted fixes (#32, #39, #44, #46, #78), with an iframe sponsor widget replaced by a native card. |
| 5 | **Animations stalling** (the toolkit ribbon) | Moved to a JavaScript-driven loop. Interaction scripts load once and guard against motion-preference changes. |
| 6 | **Proving the shipped bundles match the source** | CI rebuilds from source and fails on any byte difference. |
| 7 | **Security headers drifting between hosts** | A CSP is enforced in `vercel.json` and checked for **parity** with `staticwebapp.config.json`. CI runs on patched Node LTS with pinned actions. |
| 8 | **A redesign that did not land** | An editorial release was cleanly reverted (#15) to the previous known-good version. |

## Branches and development workflow

| Prefix | Purpose |
|---|---|
| `main` | Production on Vercel |
| `feat/*`, `feature/*` | New sections and interactions |
| `fix/*`, `polish/*`, `refine/*`, `perf/*` | Fixes and refinement passes |
| `preview/*`, `review/*`, `stage6-cinematic`, `wip` | Preview builds reviewed before promotion |
| `security/*`, `docs/*`, `revert/*` | Security, documentation and rollbacks |

## Roadmap

- [x] Cinematic portfolio with preloader, liquid navigation, lanyard and contact section
- [x] Engineering log tied to public PRs
- [x] Evidence explorer for 88 technologies
- [ ] Promote the 8 November lanyard and 9 November toolkit previews to production
- [ ] Measured Core Web Vitals budgets on real devices
- [ ] A full accessibility audit with assistive-technology testing

## Release notes and design docs

[DESIGN](DESIGN.md) · [PRODUCT](PRODUCT.md) · [PRELOADER](PRELOADER-RELEASE.md) · [CONTACT](CONTACT-RELEASE.md) · [CINEMATIC](CINEMATIC-RELEASE.md) · [TEXT-ROLL](TEXT-ROLL-RELEASE.md) · [NAVIGATION and FOOTER](NAVIGATION-FOOTER-RELEASE.md) · [LANYARD preview](LANYARD-PREVIEW.md) · [REVIEW-REFINEMENTS](REVIEW-REFINEMENTS.md) · [EVIDENCE-EXPLORER](EVIDENCE-EXPLORER-RELEASE.md) · [TECH-STACK-INVENTORY](TECH-STACK-INVENTORY.md)

Verification limits are documented in `source/portfolio-copper/VERIFICATION.md`. Browser checks cover layout and interaction only. They do not certify physical devices, Core Web Vitals or full accessibility conformance.

## Attribution

- Liquid navigation adapted from the Nimbus UI "Waterline" component by https://guglielmogiannattasio.it. Attribution is kept in the source.
- GSAP and ScrollTrigger license banners are preserved ([license](https://gsap.com/standard-license/)).
- Nimbus Sans font license: `assets/FONT-LICENSE.txt`. Lenis (MIT): `assets/LENIS-LICENSE.txt`.
- The Osmo React/GSAP/Lenis example informed the cinematic component. Its demo images and logo are not used.
- The Wild Hunt Footer source provides the canvas raster/dither and SVG flourish implementation.
- Character text roll adapts Motion Primitives by ibelick (MIT). The license is kept in `components/ui/text-roll.tsx`.
- The Old Masters Preloader and its four embedded WebP images come from the supplied component, with photo credits kept in the source.

---

[LinkedIn](https://www.linkedin.com/in/poojana-kaveesh-sellahewa-3048b8387/) · [GitHub](https://github.com/teldigi5-wq)
