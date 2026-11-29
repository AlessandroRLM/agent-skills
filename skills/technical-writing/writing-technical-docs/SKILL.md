---
name: writing-technical-docs
description: "Trigger: README, CONTRIBUTING, guide, runbook, wiki or Notion page, architecture or design doc, research comparing alternatives, doc voice review. Write docs for people in plain, reasoned prose."
license: Apache-2.0
metadata:
  author: "AlessandroRLM"
  version: "1.1"
---

## Activation Contract

Load when writing or reviewing documentation a person reads: README, CONTRIBUTING, guides, runbooks, wiki pages, and architecture, design or research documents. It sets the voice of every document and the form of the long ones. Not for files an agent reads as instructions (AGENTS.md, skills, prompts): those stay terse and imperative.

## Hard Rules

- State each rule together with its reason or its consequence, joined in one sentence or in the next one with a connector ("because", "so", "therefore"). A rule alone reads as an order; the reason is what the reader keeps.
- Write connected sentences. Never stack short fragments ("Do not skip them." "Run once per clone."). If three sentences in a row have fewer than eight words, join them.
- Name the tool or what it does (the hook, CI, the tests, the linter). Never use team shorthand or an internal label as if it were common vocabulary ("gate", "the guard").
- Keep technical vocabulary in its original language: platform and interface terms (re-run, dispatch, dry-run), names of tools, commands and objects, and names of patterns (polling, outbox). Never coin a term for something the literature already names.
- Say what concretely happens when the rule is not followed, instead of only forbidding it.
- State costs and limits plainly, without softening or selling them. Give a guarantee its scope, never an absolute ("cannot be lost", "the only option that").
- Write as settled only what was decided, and cite as precedent only what is deployed and in use.
- Use the voice the project already uses. In Spanish default to impersonal ("Los hooks se instalan una vez por clon"), neutral and professional, without regional forms.
- A table holds parallel data and a list holds a real enumeration in full sentences. Do not turn an explanation into either, and never add a sentence that only announces a table ("The table lists...").
- Do not write maxims or slogans ("X is the source of truth"), dramatic contrasts ("it is not X, it is Y"), rhetorical questions, announcements of what comes next, or em dashes.
- Do not give a document the surface of a slide deck: status or callout banners, bullets or paragraphs that open with a bold label, bold for emphasis, teaser headings, reading-time notes.
- A contributing guide is short: a welcome line, the steps to send a change, and links to where the system is explained. It does not explain how the system works.

## Decision Gates

| Document | Voice and form |
|---|---|
| Architecture or system page | Impersonal, present tense. Each paragraph: the rule, then why, then what follows from it |
| Design or research document over two screens, or comparing alternatives | Sectioned prose with annexes, per `references/long-documents.md` |
| Contributing guide | Impersonal. Steps in the order they are done, each with what it prevents |
| Runbook | Numbered steps with the exact command, then how to read the result and what to do for each outcome |
| README of a component | What it is, how it is used, and the limits a user will hit |

## Execution Steps

1. Read two or three existing pages of the project and match their person, tense and vocabulary.
2. For a long document, outline sections and annexes per `references/long-documents.md` before drafting.
3. Draft each paragraph as rule, reason, consequence.
4. Replace every internal label and every translated or coined term with the tool name, the established term or a plain description.
5. Read the draft aloud. Rewrite any sentence a colleague would not say when explaining it to a new teammate.
6. Check the draft against `references/examples.md`.

## Output Contract

Writing: the final text. Reviewing: a list of `passage | rule broken | proposed text`; say "no findings" when there are none.

## References

- `references/long-documents.md`: long documents, annexes, comparing alternatives.
- `references/examples.md`: before and after pairs.
- `references/sources.md`: sources and how their material is used.
