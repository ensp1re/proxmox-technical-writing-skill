# proxmox-technical-writing

An [Agent Skill](https://code.claude.com/docs/en/skills) that teaches Claude to
write, edit, and review technical documentation in the Proxmox house style.

The style is not Proxmox-specific in practice. It is a tight, opinionated
subset of the Microsoft Writing Style Guide aimed at readers who are mostly
non-native English speakers: active voice, short sentences, second-person
imperative instructions, one term per concept, and no Latin abbreviations.

## What it does

Give Claude a draft and ask it to clean up the docs, and it will:

- rewrite passive sentences so they name the actor
- put instructions in the imperative and descriptions in the third person
- strip "we", padding, jargon, idioms, and `e.g.` / `i.e.` / `etc.`
- break run-on paragraphs into procedures or bullet lists
- fix Oxford commas, comma splices, and hyphenated compound modifiers
- apply title-style capitalization to the top two heading levels and
  sentence-style below
- catch wrong product names such as `ProxMox`, `VMWare`, `webUI`, or a bare
  `Proxmox 3.4`

In review mode it reports findings as quoted original, suggested fix, and a
one-line reason — ordered by how much each problem costs the reader.

## Install

Clone into your skills directory:

```bash
git clone https://github.com/ensp1re/proxmox-technical-writing-skill.git \
  ~/.claude/skills/proxmox-technical-writing
```

For a single project, clone into `.claude/skills/` inside the repo instead.

## Use

The skill triggers on its own when you ask for documentation work. You can also
call it by name:

```
/proxmox-technical-writing review docs/installation.md
```

Prompts that should trigger it:

- "tighten up this README, it reads like marketing copy"
- "review the install guide for passive voice and inconsistent terminology"
- "should this heading be title case or sentence case?"
- "make these steps sound less AI-generated"

## Layout

```
proxmox-technical-writing/
├── SKILL.md                                  # core rules, always loaded
└── references/
    ├── procedures-and-lists.md               # step formatting, lists, transitions
    ├── punctuation-and-capitalization.md     # commas, hyphens, dashes, headings
    └── terminology.md                        # product names, word table, a/an
```

`SKILL.md` holds the rules that apply to almost every sentence. The reference
files load only when the task reaches them, which keeps the common case cheap.

## Attribution

The guidance is adapted from the Proxmox VE wiki page
[Technical Writing Style Guide](https://pve.proxmox.com/wiki/Technical_Writing_Style_Guide),
maintained by Proxmox Server Solutions GmbH. That page is itself adapted from
the [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/),
[Wikiversity's technical writing style](https://en.wikiversity.org/wiki/Technical_writing_style)
page, and [Grammarly's capitalization rules](https://www.grammarly.com/blog/capitalization-rules/).

This repository is an unofficial packaging of that public guidance as an Agent
Skill. It is not affiliated with or endorsed by Proxmox Server Solutions GmbH.
Proxmox is a trademark of Proxmox Server Solutions GmbH.
