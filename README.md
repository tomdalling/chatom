# Chatom

Chatom is a constructed human language, designed by a software engineer to be
completely regular and unambiguous. Every valid sentence has exactly one
grammatical structure, and words are spelled the way they sound. Its vocabulary
is loosely inspired by Jamaican Patois, other English-based creoles and
Australian English.

```
mi  tek   naif   kot  bared.
I   take  knife  cut  bread
```
"I cut the bread with a knife."

**Status:** complete, v1.0, not maintained.

## The language

- [`chatom.md`](chatom.md) is the complete specification: sounds, spelling,
  grammar and every function word. It is the source of truth for the language,
  and it is written for readers with only a passing interest in linguistics.
- `dictionary.sqlite` is the dictionary, a SQLite database that holds every
  Chatom word. Words built with a prefix, such as `diniam` ("eating"), are not
  listed, because their meaning always follows from the root.

## Tools

The scripts need Python 3. `bin/setup` also needs Git, and the diffs it sets up
need the `sqlite3` command.

Look up words or whole sentences, including prefixed words:

```sh
bin/lookup dag niam
bin/lookup "dag niam fish."
bin/lookup --json diniam   # machine-readable
```

Check that the dictionary follows the specification:

```sh
bin/validate
```

If you plan to change the dictionary, run this once per checkout. It makes
`git diff` show `dictionary.sqlite` as SQL, and installs a pre-commit hook that
runs `bin/validate` (replacing any existing pre-commit hook):

```sh
bin/setup
```

Build the website (a homepage in Chatom and English, the dictionary and the full
specification) from `site/`, `chatom.md` and `dictionary.sqlite`:

```sh
bin/build-site                # writes to build/chatom/
bin/build-site --output DIR   # writes somewhere else
```

The build fails if the homepage's Chatom uses a word that isn't in the
dictionary.

## Working with AI

Chatom was developed with the help of [Claude Code](https://claude.com/claude-code).
[`AGENTS.md`](AGENTS.md) tells any AI agent to read the whole specification, and
sets the ground rules: the specification always wins, and the AI must never
change the language or fill a gap in it without asking.

The [Agent Skills](https://agentskills.io) in `.agents/skills/` cover the common
tasks. `.claude/skills/` has symlinks to them, for Claude Code.

- `dictionary` looks up, proposes and changes words.
- `english-to-chatom` translates into Chatom, asking about each choice.
- `chatom-to-english` translates into English, explaining what it inferred.

## Licence

Copyright © 2026 Tom Dalling.

- The language is licensed under [CC BY 4.0](LICENSE-CC-BY-4.0.txt): the
  specification (`chatom.md`), the dictionary (`dictionary.sqlite`) and this
  README. You may share and adapt them, even commercially, if you give credit.
- The code in `bin/` and `site/`, `AGENTS.md` and the three skills listed above
  are licensed under the [MIT License](LICENSE-MIT.txt).
- The fonts in `site/fonts/`, Literata and Noto Serif, keep their own
  [SIL Open Font License](site/fonts/OFL.txt).
