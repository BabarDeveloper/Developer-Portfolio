# Project memory

## Product intent & audience

- Single-page, award-winning developer portfolio for a Full-Stack Software Engineer (scalable web apps + AI automation) targeting recruiters, clients, and collaborators.
- Stack: Next.js App Router, TypeScript, Tailwind CSS, Framer Motion, Lucide React.
- Sections: floating navbar, split hero, asymmetric Bento "About/Capabilities", featured projects with filters, vertical experience timeline, high-conversion contact/footer.
- A reference portfolio image was attached for composition/layout inspiration only (oversized typography, editorial spacing, section labels, project numbering) — not for its palette, portrait, or web-designer wording.

## Brand personality & voice

- Confident, engineering-focused, modern; crisp problem–solution copy with measurable impact metrics.
- Distinctive and interactive, but readable and conversion-oriented over flashy.

## Visual design & UX direction

- Dark-mode-first "Neo-Brutalist meets Spatial Glass": obsidian bg `#09090B`, elevated cards `#121215` with `#27272A` hairline borders, off-white `#FAFAFA` text, zinc `#A1A1AA` secondary, emerald `#10B981` / cyan `#06B6D4` accents.
- Editorial layout cues from reference: oversized kinetic typography, strong section labels, numbered projects, structured content blocks.
- Cursor-tracking radial spotlight + faint architectural grid background overlay.
- Glassmorphism sticky pill navbar: monogram, pulsing "Available for work" badge, anchor links (Work/Stack/About/Contact), "Let's Talk" CTA, ⌘K command-menu trigger.
- Hero: asymmetric split — copy + "Explore Projects" / "Copy Email" (click-to-copy toast) on left; interactive floating 3D-tilt terminal/system-activity widget with simulated logs/metrics on right (no stock avatar).
- Bento grid (4-col): 2x2 philosophy card, 2x1 tech marquee pills (Next.js, React, Node.js, TypeScript, Tailwind, PostgreSQL, Docker, n8n/AI), 1x1 live local-time clock, 1x1 GitHub/activity metric. Hover border-glow + spotlight tracking.
- Projects: 3–4 flagship cards, staggered/large format, custom preview mockups, tech tags, hover-reveal Live Demo + Source Code links; category filter pills (All / Full-Stack / AI & Automation / Frontend) with Framer Motion `layoutId` transitions.
- Motion: `whileInView` staggered scroll reveals (`viewport: { once: true }`), magnetic/spring buttons; responsive across mobile/tablet/desktop; accessible labels, keyboard-friendly, smooth anchor scrolling.
- Modular component structure under `/components/...`; strictly typed, no placeholders or TODOs.

## Decisions, constraints & rationale

- Adopt the prompt's emerald/cyan palette rather than the reference image's warm black-and-gold; keep the reference only for editorial layout structure (assistant recommendation, pending user confirmation).
- Replace the reference's portrait imagery with an interactive terminal/metrics widget to keep focus on software engineering.
- Contact submissions must be persisted for later review — store securely (e.g., server-side/secure storage), never hardcode credentials or secrets in code; submission UI needs sending/success/error states.
- Content structure should allow real projects/roles to be swapped in later without redesign.
- Build must deliver complete folder structure plus full production-ready code (`app/page.tsx`, `app/layout.tsx`, `tailwind.config.ts`, all components).

## Open questions & assumptions

- Waiting on user's real name, email, social links, project links, and work history — placeholders/structural content assumed until provided.
- Palette choice (prompt emerald/cyan vs. reference gold) recommended but unconfirmed.
- ⌘K trigger: real quick-navigation/command panel vs. visual-only shortcut — unresolved; leaning toward functional panel.
- Contact form backend/persistence mechanism not yet chosen; assume a simple secure server-side storage endpoint.