---
name: impeccable
version: 4.12.1
user-invocable: true
description: "Design, refine, critique, audit, and polish web interfaces using the Impeccable design vocabulary. Use when users request frontend visual improvements, an audit, accessibility or responsive refinement, or removal of generic AI-generated design patterns."
---

# Impeccable for this project

Use this project-local Copilot skill when working on web UI. The source project and canonical installation instructions are [pbakaus/impeccable](https://github.com/pbakaus/impeccable).

## Project context

- This repository contains a Spanish-language real-estate and building-management site for Santa Josefina SpA.
- Preserve the existing brand identity, functional behavior, and all user-provided copy unless the user explicitly asks for copy changes.
- The current marketing palette is navy and terracotta; keep it grounded in the brand rather than replacing it with a generic purple/blue scheme.
- Treat the marketing landing page as a Persuade surface and internal CRM/admin pages as Operate surfaces.

## Design and review guidance

- Make changes to the narrowest relevant surface and inspect the actual HTML, styles, and responsive states before editing.
- Avoid interchangeable patterns: repeated floating cards, cards nested inside larger cards, gratuitous glass/blur, pill-shaped everything, generic system-font-only display typography, and decorative gradients.
- Prefer product-specific hierarchy, intentional type contrast, restrained surfaces, clear focus indicators, responsive layouts, and readable contrast.
- Do not change visible copy while performing a visual refinement. Do not invent business claims or replace factual content.
- For a requested review, distinguish observed source-code evidence from any behavior that has not been tested in a browser.

## Use the upstream tool

The full Impeccable installer, design detector, command playbooks, and hooks are maintained upstream. From a local checkout of this project, install/update them with:

```bash
npx impeccable install --providers=copilot --scope=project
```

Then reload the coding tool and use `/impeccable init` once if project context is needed, followed by a targeted command such as `/impeccable critique <page>` or `/impeccable audit <page>`. Run `npx impeccable detect <path>` to scan source files. Consult the upstream README for the current CLI options and supported providers.

This skill file records project-specific guardrails; it does not vendor the upstream CLI, detector, hook, or playbooks.
