---
name: odoo-19.0
description: "Odoo 19.0 module development: ORM, views, actions, security, tests, porting from 17.0. Use when __manifest__.py version starts with 19.0."
license: Apache-2.0
metadata:
  author: "AlessandroRLM"
  version: "1.0"
---

# Odoo 19.0

Use this skill only for modules whose `__manifest__.py` version starts with
`19.0`. A `17.0.x` module installed on 19 is being ported: follow "Porting a
17.0 Module" in `AGENTS.md` before anything else.

1. Read `AGENTS.md` first. It holds the cross-cutting rules, the marker
   legend, which source wins when OCA and Odoo disagree, and the table that
   maps each task to its guide in `skills/`.
2. Load every guide the task touches before writing code in its area.
3. Run the linters described in `AGENTS.md` (Lint) and fix what they report;
   the guides do not restate lint rules.
4. Finish with the checklist in `AGENTS.md` (Before Handing Over).

The guides state what the Odoo 19 source does, with file and line. When a
guide and the code in front of you disagree, check the source before
following either.
