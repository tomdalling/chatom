# Chatom

`chatom.md` is the canonical specification of the Chatom language and the single
source of truth for it. Consider it at all times, for every change to this
repository.

**Read all of `chatom.md` before doing anything else**, unless its full text is
already in your context. Some agents load it automatically from this line:

@chatom.md

## Rules

1. **The spec is authoritative.** Everything in this repository (README,
   dictionary, scripts, skills, examples, and anything added later) must conform
   to `chatom.md`.
2. **The spec wins conflicts.** If code, docs or a request conflicts with
   `chatom.md`, fix the non-spec side, or stop and ask the user. Never change the
   spec to fit code.
3. **The language changes only by explicit decision.** Edit the rules of the
   language in `chatom.md` only when the user explicitly asks for that change.
4. **Never invent answers to gaps.** If `chatom.md` does not answer a question
   about the language, do not guess. Flag it and ask the user.

## Dictionary

`dictionary.sqlite` holds every Chatom word. Before reading or changing it, load
the `dictionary` skill (`.agents/skills/dictionary/SKILL.md`). Never write to
it without the user's explicit approval. Commit each approved change straight away,
without being asked (see the skill's "Committing" section).

## Skills

The skills live in `.agents/skills/`. The entries in `.claude/skills/` are
symlinks to them, for Claude Code. Edit only the files in `.agents/skills/`, and
add a symlink for any new skill. Keep the skills usable by any agent: don't
depend on the tools of one product.

## Editing `chatom.md`

After any edit to the spec, check every item:

1. **Appendix A** (words defined in the spec) and **Appendix C** (grammar
   summary) still agree with the body text.
2. Every `§` reference still points to the right section, especially after
   renumbering.
3. Every new word (in examples or vocabulary) obeys the word-shape rules (§3)
   and the reserved beginnings (§3.2), and is not spelled like an
   existing function word (§6.3.2).
4. Every new example uses the three-line format (§1.2) and parses under
   Appendix C.
5. The change preserves both founding principles: every sentence has exactly
   one parse, and spelling is fully phonetic.

Keep the spec compact:

- Write cross-references as plain `§n.n`, never as anchor links.
- State each rule in exactly one place. Anywhere else that needs it points
  there with a `§` reference instead of restating it.

Match the spec's existing style: plain English for a reader with only a passing
interest in linguistics, technical terms explained on first use, "must" and
"may" as defined in §1.1, and short numbered rules.
