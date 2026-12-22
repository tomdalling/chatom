# Finishing Chatom

## Phase 1: Finish the language

- [x] **Decide ordinal numbers** ("first", "second").
- [x] **Decide fractions** ("half", "two thirds").
- [x] **Decide decimals** ("2.5"). This includes how a `.` inside a number is told apart from the end of a sentence (§5.2.5).
- [x] **Decide on fixed phrases.** Either list more (thank you, sorry, please-equivalent, yes-please) or declare the §21 table complete.
- [x] **Decide how adapted foreign names are pronounced** (§20.6.5).
- [x] Write each decision into `chatom.md`, with three-line examples.
- [x] Remove every **⚠ Not yet specified** marker.
- [x] Remove §22 and every reference to it, including the one in the introduction.
- [x] Remove the "Status: draft" note, or replace it with "Version 1.0".
- [x] Run the full post-edit checklist from `CLAUDE.md`: Appendix A, Appendix C, § references after renumbering, word shapes, example parses, and the two founding principles.
- [x] **Decide how to say "please".** §21.2 says politeness uses fixed phrases or a modal such as `shud`, but no phrase in §21.1 means "please". Either add one, or make §21.2 say plainly that there isn't one.
- [x] Do a final read-through of the whole spec for consistency and tone.
- [x] Search the repo for any leftover "TODO", "draft", "not yet" or "open" wording.

## Phase 2: Dictionary

- [x] Add any words the new rules need, such as ordinal or fraction words and fixed-phrase words.
- [x] Check that every example word in the spec is in the dictionary, or covered by Appendix B.
- [x] Settle whether `liv` ("live, reside") can also mean "be alive". Its dictionary note says this is "left open".
- [x] Fix the definition of `gib`: it translates `dei` as "him", but §1.3.1 calls for "them".
- [x] Run `bin/validate` and get it passing cleanly.

## Phase 3: Repo cleanup

- [x] Remove the mentions of a parser and tests from `CLAUDE.md` (rule 1) and anywhere else.
- [x] Make the skills agree on committing new words: `english-to-chatom` (step 6) says "Don't commit", but `dictionary` (rule 8) says to commit every approved change straight away.
- [ ] Rewrite `README.md`. Drop "Ash v2" and add:
  - [x] what Chatom is, in two or three sentences
  - [x] status: "complete, v1.0, not maintained"
  - [x] how to use `bin/setup`, `bin/lookup` and `bin/validate`
  - [x] a note on the AI-assisted workflow (`CLAUDE.md`, skills)
  - [ ] links to the website, videos and blog post (fill these in later)
- [x] Add a licence, for the spec, the dictionary and the code.
- [ ] Decide what to do with your website scratchpad file: delete it, or move it out of the repo once the site is built.
- [x] Decide whether `.claude/` stays in the public repo. It stays, because the translation skills in it are important.
- [x] Make the GitHub repo public, and set its description and topics.
- [ ] Set the GitHub repo's website URL once the site is live.

## Phase 4: Website (three pages, at tomdalling.com/chatom/)

- [x] Decide where it lives. `bin/build-site` generates it here, and the built files are copied into `input/static/chatom/` in the tomdalling.com repo.
- [x] Write the generator, with three pages: a homepage, the dictionary and the full spec.
- [ ] Decide what the homepage says: what Chatom is, who made it, why, and where the spec and dictionary are.
- [ ] Write the homepage text in Chatom, replacing the placeholder in `site/home.html`.
- [ ] Add any missing words to the dictionary, with your approval for each one.
- [ ] Check every sentence against the spec, including the grammar rules in Appendix C.
- [ ] Translate the page back with `chatom-to-english` to confirm it says what you meant.
- [ ] Finish the styling, and add links to the videos and blog.
- [ ] Make sure the homepage has no English, including its `<title>` and any meta description.
- [ ] Publish it through the tomdalling.com repo and check the live URL.

## Phase 5: Videos (about 5)

- [ ] Pick the final list. My suggested five:
  1. **Why make an unambiguous language?** The two founding principles, and what "exactly one parse" forces: no commas, no embedded clauses, linking words between clauses.
  2. **Phonetics: choosing 23 sounds.** Why there's no /h/, /j/, /ʒ/ or /dʒ/, the Australian `r`, why no word ends in `r` or `w`, glides, and the strict syllable shape.
  3. **Orthography: ASCII, digraphs and capital letters.** Why `sh`, `ch` and `nh` can't be misread (`h` never appears alone), lowercase everywhere, uppercase meaning a foreign name, and code spans so Markdown stays valid Chatom.
  4. **Pronouns.** Only three, no gender, `dem` for plural, one "we", `sef` for both reflexive and "each other", and `dei` doubling as the possessive link ("dog its egg").
  5. **Life without prepositions.** Serial verbs (`tek naif kot bared`), core verbs standing in for "with", "to" and "at", and comparison with `pas`.
  - Alternates: **counting** (`dem` means "anything but exactly one", no mass nouns, "a water"); **designing a language with AI** (the spec as the source of truth, skills, the dictionary database); **word-making** (the three prefixes and the reserved beginnings `di`, `me`, `lai`).
- [ ] For each video:
  - [ ] outline it: the problem, the options considered, the decision, the example sentences
  - [ ] pull the glossed examples from the spec
  - [ ] record
  - [ ] edit, caption and make a thumbnail
  - [ ] upload
- [ ] Put them in a playlist.
- [ ] Add the playlist link to the README and the website.

## Phase 6: Blog post (last)

- [ ] Outline it with `blog-beats`.
- [ ] Write it: what Chatom is, why you made it, what you learned, what it was like working with AI, and links to everything.
- [ ] Publish it on tomdalling.com.
- [ ] Add the blog link to the README and the website.

## Phase 7: Close out

- [ ] Do a final check of every link in the README, website, videos and blog.
- [ ] Announce it wherever you want to.
- [ ] Archive the GitHub repo, or mark it complete.
