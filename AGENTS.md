# swiss-cheese: book guide for agents and contributors

This repository is the source of a Burmese-language book on how people and teams prevent
mistakes, from the first idea to a production incident: large companies, startups, and
one-person teams working with code agents. Read `README.md`, `SUMMARY.md` and `00-ROADMAP.md`
before editing.

## Core message

No single layer catches every mistake. Human review, tests, staged rollout and monitoring each
have holes; safety comes from stacking layers whose holes sit in different places (James Reason's
Swiss cheese model). The book neither blames people for slipping nor treats any tool, process or
AI as a complete guard.

## Voice and style

- Follow the style of the author's earlier book (`kyizinlatt/vibe-code`): warm, conversational
  Burmese, as if talking to the reader. Avoid lecturing, marketing language and buzzword piles.
- Open each chapter with a short scene or everyday moment in a blockquote, then explain.
- Explain each concept with a concrete scenario (everyday life first, then software and code
  agents), a table, a checklist or a question, not a bare definition.
- Keep English technical terms where they are the clearer word; explain each in Burmese the
  first time it appears.
- Every chapter connects the idea to three scales: a large company, a startup, and a one-person
  team working with AI agents.

## Content rules

- Facts, numbers and studies need a named public source in the chapter's *Sources* section.
  Verify against the source, not memory. Flag contested stories as contested.
- Do not give definitive security, legal or medical advice; describe the risk and who to ask.
- Do not compare against the author's own rule files (global AGENTS.md, NoLa) before Part G of
  the roadmap. Never include NoLa internals: code, architecture, schema, providers, credentials,
  endpoints or customer data.

## Repository layout

- `chapters/` is the source of truth. One Markdown file per chapter, named `NN-slug.md`, where
  `NN` is the roadmap topic number.
- `SUMMARY.md` is the GitBook navigation. Add each chapter there when it is written, under its
  roadmap part.
- `00-ROADMAP.md` is the topic list. Mark a topic as written when its chapter lands.
- `templates/chapter-template.md` is the chapter skeleton.
- Book text is Burmese. Commit messages and this file are English.

## Editing workflow

- One chapter per change. Discuss the topic with the author, draft the chapter, and let the author
  review it before it is committed.
- Before committing: `git diff --check`, and confirm every relative link and `SUMMARY.md` entry
  resolves to a file.
- Commit, push or merge only when the author asks.
