# Portfolio project instructions

## Project context

- This portfolio presents the user's web development, photography, and related skills.
- The current phase is Figma design cleanup. Do not start implementation or write final portfolio copy until the user approves the design and content phase.
- Preserve the editorial/newspaper direction in the existing Figma design.
- Do not invent biography, skills, project results, client details, or contact information.

## Selected stack

- React and Vite with React Router 7 Framework Mode using SPA or static rendering.
- JavaScript, Tailwind CSS, and regular CSS.
- Lenis with GSAP and ScrollTrigger, using `@gsap/react`, for smooth scrolling and scroll-driven animation.
- Use optimized static image assets. Add Three.js and React Three Fiber only for an approved interactive 3D feature.
- Keep the first release backend-free.

## Shared project record

Read the [Notion Agent Hub](https://app.notion.com/p/43c7632d072f8165a12bf1a43b2d6125) and the Obsidian vault's `00 Start Here.md` and `Current Handoff.md` before substantial work. Read other notes only when the task needs them. The user's current request takes priority over project notes.

## Git and agent workflow

- Keep `main` stable. Use one short-lived `codex/<task>` branch for each coherent change.
- The main Codex agent owns branch management, commits, and pushes.
- Subagents report results to the main agent. Do not let multiple agents edit the same files at once.
- For review tasks, return evidence and file references. Do not edit unless the main task explicitly assigns implementation.
- Preserve reduced-motion behavior and check mobile performance when implementing motion or media.
