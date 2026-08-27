---
name: proxmox-technical-writing
description: Write, edit, or review technical documentation in the Proxmox house style — US English, active voice, second-person imperative instructions, short sentences, Oxford commas, correct heading capitalization, and consistent product names. Use this skill whenever the user asks to write or revise documentation, a wiki page, a README, a how-to, release notes, an admin guide, a man page, UI strings, error messages, or help text, and whenever they ask to make prose "clearer", "less wordy", "more active", "less AI-sounding", or "match our docs style" — even if they never say "Proxmox" or "style guide". Also use it to review someone else's docs for passive voice, jargon, inconsistent terminology, or heading capitalization, and to settle questions like "is this a comma splice", "should this heading be title case", or "do I write web UI or WebUI".
---

# Proxmox Technical Writing Style

Documentation is information delivery, not prose craft. A reader arrives with a
task and leaves as soon as they can do it. Every rule below exists to shorten
that trip.

Most of the audience are non-native English speakers. That single fact drives
more of this guide than any other: short sentences, plain words, no idioms, no
Latin abbreviations, and one term per concept.

## How to use this skill

You will be in one of two modes. Decide which before you start.

**Writing or revising.** Apply the core rules below as you draft. Load a
reference file when you hit the thing it covers — do not read all of them up
front.

**Reviewing.** Read the text once for meaning, then pass over it with the
checklist at the end of this file. Report findings in the review format given
there. Quote the original, give the fix, and stay quiet about anything already
correct.

## Core rules

These apply to nearly every sentence, so keep them in mind rather than looking
them up.

### Use US English

Center, color, behavior, license, analyze. Not centre, colour, behaviour.

### Use active voice

Active voice names the actor, so the reader knows who does what. It is also
shorter. Passive voice hides the actor, sometimes by accident and sometimes to
dodge responsibility.

- Passive: The file is edited by the administrator.
- Active: The administrator edits the file.

Two quick tells: the word "by" after the verb, and a past-participle verb such
as "was eaten" or "is configured". To fix a passive sentence, put the actor
first.

### Match person and mood to the job

Instructions and descriptions need different grammar. Mixing them reads as
noise.

**Second-person imperative for instructions.** Tell the reader to do the thing.
Drop modal verbs — "should", "could", and "might" turn an instruction into a
suggestion.

- Insert the memory card into the card slot.
- To create a container, click Create CT.

"You" is fine and often unavoidable. It is not unprofessional, and it makes
sentences simpler.

**Third-person indicative for descriptions.** Use it to introduce a feature or
explain what happens, without addressing the reader.

- A technician inserts the memory card into the card slot.

Do not use "one" as a pronoun. It is UK English and too formal for this style.

**Avoid first person.** Never write "I" or "me". Avoid "we" — name the product
instead, because "we" blurs the line between the company and the software.

- Bad: We implemented two virtualization technologies.
- Good: Proxmox VE supports two virtualization technologies.

"We recommend" is the one accepted exception, when the alternative gets clumsy.

### Put the important information first

State the purpose before the action, so a reader can skip the step once they
know it does not apply to them.

- Bad: Click Delete if you want to delete the entire document.
- Good: To delete the entire document, click Delete.

- Bad: To enable quick integration with third party tools, Proxmox VE offers a RESTful API.
- Good: Proxmox VE offers a RESTful API to enable quick integration with third party tools.

Note that the two examples pull in opposite directions. The first is an
instruction, where the condition governs whether the reader acts at all. The
second is a description, where the subject is the news. Ask what the reader
needs first, not which template to apply.

### Keep sentences short

Aim for an average of 15 to 20 words. Long sentences cost the reader effort and
cost you accuracy. Vary length and sentence openings so the text does not drone.

A sentence listing three or more items usually works better as a list.

### Cut everything that does not carry meaning

Avoid elaborate prose, padding, pomp, and verbosity. Every word should earn its
place. Prefer the familiar word: "symbol" over "glyph", "about" over
"approximately".

### Skip Latin and lazy abbreviations

Write "for example" instead of "e.g.," and "that is" instead of "i.e.,". If you
had to look the abbreviation up, so will the reader. Avoid "approx." and "etc."
— "etc." after "such as" is redundant, since "such as" already signals an
incomplete list.

### Expand acronyms on first use

Spell the term out and put the acronym in parentheses: Kernel Samepage Merging
(KSM). If the acronym appears only once, do not introduce it at all. Widely
known ones need no expansion: USB, HTML, URL, FAQ.

### Stay consistent

Pick one term per concept and keep it. Switching between synonyms makes the
reader wonder whether you mean something new. Name the alternatives once, on
first use, so search still finds the page.

- A USB flash drive (USB stick) is the recommended way to install Proxmox VE.

### Use gender-neutral pronouns

"They", "them", and "their" beat the verbose "he or she". If a sentence turns
awkward, drop the pronoun or switch to second-person imperative.

### Contractions are fine

"It's", "you're", "don't", and "that's" all read naturally. Do not contract a
verb onto a noun: write "Proxmox is the leading..." not "Proxmox's the
leading...".

### Examples must be correct and tested

An untested example costs the reader more than no example at all, because they
trust it and then debug it. If you cannot verify it, cut it.

## References

Load these as the work calls for them.

- `references/procedures-and-lists.md` — numbered and single-step procedures,
  sub-step numbering, when to break running text into a list, keeping list style
  consistent, and a transition-word table for connecting ideas.
- `references/punctuation-and-capitalization.md` — Oxford commas and the other
  comma rules, when a semicolon replaces a comma, slashes, hyphens, em dashes,
  and the difference between title-style and sentence-style headings.
- `references/terminology.md` — correct product and vendor spellings, the
  approved-word table, when VM, CT, and guest are allowed, "a" versus "an", and
  singular "data".

## Review checklist

Work through these in order. The first four catch the most problems.

1. **Voice** — any passive sentence that could name its actor?
2. **Mood** — instructions in imperative, descriptions in third person, no "I" or "we"?
3. **Length** — any sentence over roughly 25 words, or any paragraph that hides a list?
4. **Order** — does each sentence lead with purpose, not mechanics?
5. **Words** — Latin abbreviations, jargon, idioms, padding, UK spellings?
6. **Terms** — one name per concept, product names spelled correctly, acronyms expanded once?
7. **Punctuation** — Oxford commas, comma splices, hyphenated compound modifiers?
8. **Headings** — title-style at the top two levels, sentence-style below?
9. **Examples** — correct, tested, and actually illustrative?

### Review output format

Report only real problems, ordered by how much they cost the reader. Use this
shape:

```
## <file or section>

**<rule name>** — <line or quoted phrase>
> <original text>
Suggested: <rewritten text>
<one sentence on why, only when the reason is not obvious>
```

Close with a short note on anything you deliberately left alone, such as a
deviation that the surrounding text justifies. Do not pad the report with
compliments or restate rules the text already follows.

## Attribution

Adapted from the Proxmox VE wiki, "Technical Writing Style Guide":
https://pve.proxmox.com/wiki/Technical_Writing_Style_Guide

That guide is itself adapted from the Microsoft Writing Style Guide, Wikiversity's
technical writing style page, and Grammarly's capitalization rules.
