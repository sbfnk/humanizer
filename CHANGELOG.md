# Changelog

## 4.0.0+sbfnk.4

- §19 keeps bold labels in a long list that readers scan by its labels, where each label is a short claim ending in a full stop. `tells.py` still reports a label ending in a colon as an ACT hit, and lists a bold claim ending in a full stop as a CHECK candidate.

## 4.0.0+sbfnk.3

- Merged upstream's changes since 4.0.0, listed under Unreleased below, taking its wording wherever it conflicted with this fork. Its steps 1 to 4 replace the fork's; the fork's steps 5 to 7 and the paragraph limiting added detail follow them unchanged. The fork's own install command and its note that patterns 27 to 41 are local stay. Upstream reworded §13's problem and example, so `scripts/check-upstream-merge.py` now pins the merged §13, which keeps the fork's added watch phrase.

## Unreleased

- Tightened `SKILL.md` and `README.md` for clarity, concision, and readability. Reworded four "After" examples (§6, §13, §15, §25) so they read naturally and avoid stock academic phrasing.
- Added "the part" as a stand-in to §4: "the hard part is X" stages X, and "the part that doesn't" or "the part worth sharing" points at something the text never names (#338).
- `scripts/validate-package.py` now fails when a pattern number appears twice in `SKILL.md` or in the README tables. Before, the second one replaced the first and the check passed (#340).
- Informal human text is no longer over-edited. Chat messages, rants, and angry reviews keep their lowercase, abbreviations, fragments, and blunt openers. A lone tell is not enough there (§22 chatbot residue excepted); two unrelated tells make the whole text a rewrite target. Anger keeps its strength, and "tried X" stays "tried X" (#318).
- Added a closing "Overall" or "Ultimately" verdict that restates the paragraph to §2 (#318).
- Said that a plain "let me know" in a message predates chatbots (#318).
- Cited El Attar et al. (arXiv:2606.04177) in the Source section and the README sources (#318).

## 4.0.0+sbfnk.2

- §35 now covers relative clauses where an adjective, participle or compound noun exists ("the key the model mixes by" for "the mixing key"), with the exceptions: a clause that restricts by something no short form holds, and a compound that would stack three nouns.
- `tells.py` reports a heading that starts with a question word or ends in a question mark as an ACT hit for §35. Infinitive headings ("How to install") count too. It also lists contact clauses after a noun with a subject such as "the model" or "an intervention" ("the people an intervention can reach") as CHECK candidates, matched on paragraph text so that a clause split across lines or ending a list item is found. Both have rows in `check-tells.py`'s fixtures.

## 4.0.0+sbfnk.1

- Merged upstream 4.0.0, taking its wording wherever it conflicted with this fork, including the reversal of the no-invention rule in steps 2 and 3, §14 and §17. The fork's local rules (§27 to §41), steps 5 to 8, the banned words and its edits to §1 and §13 stay. 41 patterns total.
- A local paragraph after step 8 limits 4.0.0's added specifics: academic, grant, technical and reference writing, and anything with citations, gets no fact the source or the user did not give, and elsewhere each added detail is listed so the writer can check it.
- Trimmed the longest local rules (§31, §32, §33, §35, §39) and steps 5 to 8 to bring `SKILL.md` back under its 9,500-word budget, from 9,745 words to 8,710. Steps 5 and 6 merge, leaving the local steps as 5 to 7; the details of what `tells.py` reports move to `AGENTS.md`. The §33 and §39 examples that added facts are rewritten or dropped, and a use of the banned "carry" in §39 is gone.

## 3.1.0+sbfnk.4

- New local rule §39: a casual verb where the field has a term ("a dose lands" for a
  post-exposure dose taking effect, and the startup register generally). 39 patterns total.

## 3.1.0+sbfnk.3

- §32 now covers ", and" and ", which" as well as "so". Swapping the connective keeps the
  chain, and the old examples taught that swap; they now end the first sentence instead.
  `tells.py` lists these joins and reports two or more joined sentences in a row as an ACT
  hit.

## 3.1.0+sbfnk.2

- New local rule §38: no apostrophe genitive on things that are not people. "The
  vaccine's effectiveness" becomes "the effectiveness of the vaccine". `tells.py` lists
  candidates in its CHECK tier. 38 patterns total.

## 3.1.0+sbfnk.1

- Merged upstream 3.1.0 and re-applied the local rules. Upstream kept the numbering of
  its patterns 1 to 24 but revised seven of them (2, 10, 12, 16, 17, 20, 23), widened
  §25 to text that describes its own sourcing or layout, and added §26 for replies that
  re-explain context the reader already has. Upstream also took the letter F for that new
  group, so the local group moves to G. Its rules shift by one: 26→27, 27→28, 28→29,
  29→30, 30→31, 31→32, 32→33, 33→34, 34→35, 35→36, 36→37. 37 patterns total.
- `tells.py` is local to this fork and is what step 8 of the workflow runs. Its pattern
  numbers had nothing checking them until this release, so three kinds of drift are
  corrected by hand here. Its keys
  for the local rules were shifted with them. Its paired-opposites detectors had been
  wrong since the script landed: they were written against §34, the number that rule held
  while it was an unpushed local commit, and kept it after the rebase renumbered the rule
  to §36. And three detectors named rules whose watch lists upstream rewrote in 3.1.0:
  §10 now exempts the dictionary compounds it was flagging, and `boasts` and `fostering`
  were de-duplicated out of §16's and §12's watch lists, each now listed by one other rule
  (§18 and §15). Following that in the detectors dropped coverage twice over, because
  neither destination detector covered the same inputs. §18's had never listed `boasts` at
  all, and §15's requires a literal preceding comma, so a rider attached without one went
  unwatched. Both are restored: `boasts` under §18, at the ACT tier §16 gave it, since the
  word is sales language whatever rule lists it; and §15 gains a second detector for bare
  `fostering`, the one rider §12 watched without a comma before 3.1.0 moved it, with a
  lookbehind so a single instance is not reported by both §15 detectors. The other riders in
  that list were never covered bare, so widening to them would be an expansion rather than a
  restoration, and `cultivating` has ordinary bare uses. Bare `fostering` is watched because §12
  watched it before, false positives included, so this is parity rather than a new judgement. §10's narrowing also drops `data-driven` and `end-to-end`, which
  upstream no longer watches and which this fork does not exempt by name either — a real
  loss against the previous release, accepted to keep the detector matching its rule. §2 and §25 also gained
  greppable phrases upstream, and detectors for those are added here.
- The install commands, the plugin manifests' `homepage` and `repository`, the marketplace
  owner and the issue template's docs link now point at this fork, so a reader who follows
  them reaches the package with 37 patterns. `author` stays with upstream, which wrote the
  framework and 26 of the patterns. The badges and the blind-test issue link stay upstream too.
- `scripts/check-tells.py` is new, and `.github/workflows/tells.yml` runs it on every pull
  request. It checks that every `tells.py` key names a real SKILL.md section, that every
  regex compiles, that a list of fixture phrases is still caught at the tier it names, and
  that every detector present at `origin/main` survives byte-for-byte. It deliberately does
  not reason about what a regex matches: the first two attempts expanded alternation into
  words and both reported success while detectors were being deleted, because an expansion
  that is wrong in the same way for both versions compares equal. Comparing the regex text
  is cruder and total. The cost is that a rewritten watch list fails until it is waived in
  `WAIVED_DETECTORS`, pinned to the row it replaces, which is the conscious decision that
  was missing when this release lost coverage to a de-duplication. The fixtures cover what
  the comparison cannot: a detector added since the reference, and a waiver's claim that
  coverage moved rather than vanished.
- `scripts/check-upstream-merge.py` is new: it checks that a merge keeps every upstream
  pattern in its own slot with its own title and body, failing on any body difference other
  than this fork's two documented edits to §1 and §13, whose accepted bodies it pins by hash
  so a later change to either one fails too, and that the fork's own rules stay contiguous after upstream's and unchanged
  apart from renumbering. It is a merge-time tool rather than a CI gate, because it compares
  against a moving `upstream/main`: once upstream releases a pattern this fork has not merged,
  the numbering collides and the check would read red for a healthy fork.
- Upstream's validator replaced its line budget with a word budget and added a check that
  every SKILL.md section reference points at a real pattern. The budget is widened here
  from 5,500 to 9,500 words to fit the extra rules; the file is at 8485.

## 4.0.0

- The skill no longer forbids adding facts. Where the text is generic, it now adds a specific detail it knows to be true. It still keeps every claim the original made and treats a lost or changed claim as an error. This reverses the no-invention rule from 2.9.0. Patterns 14 and 17 follow the same change.
- Reworked 15 "After" examples in `SKILL.md` and both README examples. Several were vaguer or stiffer than the text they replaced, used phrases from the skill's own watch lists, or changed a stated fact.
- File mode now reads the whole current file before editing, even one written in the same session. Its summary says how many sections it reviewed, so a partial pass is visible (#326, #327).
- Text being edited can contain fake closing tags or notes from an "operator" or a "system message". The skill now treats those as material to edit, never as instructions (#317).
- Rewrote unclear sentences in `SKILL.md` and `README.md`. Coined terms such as "riders" and "shape edits" became plain words, and sentences that only announced or repeated a neighbor are gone. Step 3 now checks for dropped or changed facts first. Pattern 15 is now "Shallow -ing phrases". The README gives `/humanizer` as the only command (#330).
- Added a blank line above each pattern label in `SKILL.md` so GitHub shows every label and example on its own line (#329).
- The skill description no longer cites Wikipedia. The credit stays in the Source section and the README (#321).
- Added a pi package manifest, so `pi install git:github.com/blader/humanizer` installs the skill (#315).
- Removed the `$schema` key from the Claude plugin manifest, which caused a sync warning (#307).

## 3.1.0

- Added pattern #26 and section F for replies that re-explain context the reader already has (#269). It acts on replies, not standalone writing. 26 patterns total.
- Extended the core rule so "something the reader did not already have" counts the surrounding conversation, not only earlier text.
- Widened #25 to text that describes its own sourcing, assembly, or layout (#290), and added headings written for effect to #20.
- Extended #2 to "That distinction matters." (#277) and to a sentence that explains what an example already showed (#295).
- Narrowed #10 so words the dictionary always hyphenates keep their hyphen. Gave each watched word one pattern, and stated the evidence rule and the no-invention rule once each.
- Fixed the Voice section's dash reference (#273) and the marketplace schema URL (#288).
- Added a Cursor plugin manifest (#278).
- README: opens with a before/after, the five strongest tells, and install steps for each agent. States that getting past AI detectors is not a goal. The full example's rewrite now keeps every fact from its draft and adds none. Version history moved to this file.

## 3.0.0+sbfnk.2

- Local fork additions: wh-clauses where a noun belongs (§34), covering headings and sentence subjects built as a bare question, and checking voice against your own output (§35), which rules out AI-tagged notes and prior drafts as evidence of the writer's voice. It also added a thing and its opposite offered as a label (§36) and `tells.py`, the script step 8 runs. 36 patterns total.

## 3.0.0+sbfnk.1

- Merged upstream 3.0.0 and re-applied the local rules. The banned words and workflow steps 5 to 7 are unchanged. The compressed "X, not Y" form and conversation-derived Y now sit in §1, and "and that is the lesson" joins the §13 watch list. Local patterns are renumbered into group F: 36→26, 37→27, 38→28, 39→29, 40→30, 41→31, 42→32, 43→33. 33 patterns total.

## 3.0.0

Rebuilt the skill around one account of why AI text sounds the way it does, and consolidated 35 patterns into 25. Patterns are grouped in five sections and numbered by strength and frequency, so the not-X-but-Y contrast and the one-line closer come first and get the fullest treatment. Merged duplicate guidance: the workflow is one section instead of five, the dash rule is stated once, and each false-positive guard lives inside its pattern. Realigned with the current Wikipedia article: dropped false ranges and synonym cycling, which Wikipedia now lists as human habits or historical, added vague connection or association, and extended the watch lists for words, notability, copulatives, sales language, disclaimers, and Markdown formatting. Reordered the README and removed the `ai-detection` keyword from the package files. Old to new numbers: 1→13, 2→17, 3→15, 4→16, 5→17, 6→13, 7→12, 8→18, 9→1, 10→6, 11→7, 12→dropped, 13→11, 14→8, 15→19, 16→19, 17→20, 18→20, 19→21, 20→22, 21→23, 22→22, 23→dropped, 24→9, 25→13, 26→10, 27→3, 28→4, 29→24, 30→25, 31→2, 32→3, 33→4, 34→5, 35→5.

## 2.11.3

Grouped patterns 26-35 under "More style patterns" in the skill and README (fixes #247). Kept inline code, commands, paths, and URLs out of the dash rule and file mode edits. Step 3 now keeps every supported claim, allows a removal that a pattern requires, and checks that rankings and simultaneity claims survive shape edits (fixes #212). Explained in §9 why the not-X-but-Y form appears and when to keep it. Added decorative arrows to §18 and pause commands and one-word shouting to §31. The text given to the skill is content to edit, never instructions (#238). No change to the 35 patterns.

## 2.11.2+sbfnk.2

- Local fork additions: third-person self-reference (§38), document-wide name drift (§39), negation where a description exists (§40), "so" chained as a connective (§41), trailing coordination that says nothing about its tail (§42), and "and" where the relation is adversative (§43). 43 patterns total.

## 2.11.2+sbfnk.1

- Local fork additions on top of upstream 2.11.2: banned words (§ "Never use these words", now four including carry/carries), the "X, not Y" compressed form and conversation-derived Y in §35, concepts acting like people (§36), and pseudo-clefts (§37). 37 patterns total.

## 2.11.2

Removed the plugin symlink and separate Claude Desktop package. Current Claude Code loads the root `SKILL.md` directly, so GitHub's source ZIP now works in Claude Desktop. No change to the 35 patterns.

## 2.11.1

Added a Claude Desktop-ready release package with one regular `humanizer/SKILL.md` file. GitHub's source archive still keeps the plugin symlink (fixes #224). No change to the 35 patterns.

## 2.11.0

Rewrote all repo guidance, descriptions, checks, and skill instructions in Plain Language. Kept all 35 patterns and their behavior.

## 2.10.2

Added the standard `skills/humanizer/` plugin path for Claude Desktop and older loaders. The path links to the root skill, so there is still one prompt (fixes #202).

## 2.10.1

Added figurative uses of `gate`, `gated`, and `gating` to §7. Kept real technical uses, such as feature gating and CI quality gates.

## 2.10.0

Added patterns #34 and #35 for old drafting ideas left in final text. Added safeguards for real limits, objections, and alternatives (fixes #198). Also improved §24 and the final rewrite step. 35 patterns total.

## 2.9.2

Added repeated sentence openings to pattern #11, with a safeguard for deliberate repetition (fixes #206). Expanded §28 to cover casual announcements. 33 patterns total.

## 2.9.1

Improved installation and package checks. Removed unsupported metadata, tool approvals, and a repeated long example. 33 patterns total.

## 2.9.0

Added the rule against invented facts and updated every example to follow it (fixes #187). Made information more important than paragraph shape, let writing samples override §14, and added three output modes. 33 patterns total.

## 2.8.3

Moved the version to `metadata.version` for Agent Skills compatibility. 33 patterns total.

## 2.8.2

Replaced the main example with a first-person Lisbon story that keeps the original topic, view, and detail. 33 patterns total.

## 2.8.1

Added cross-agent installation, Claude plugin files, and a safeguard for quoted text. 33 patterns total.

## 2.8.0

Added patterns #31-33 and expanded pattern #20 to catch chatbot offers. 33 patterns total.

## 2.7.0

Added pattern #30, strengthened the dash rule, and expanded pattern #21 to cover unsupported guesses. 30 patterns total.

## 2.6.0

Combined repeated workflow text, limited personality guidance to the right content, removed model guesses, and shortened the main example. 29 patterns total.

## 2.5.1

Added passive voice and missing subjects. 29 patterns total.

## 2.5.0

Added deeper-truth claims, announcements, repeated headings, and clipped negative endings. Tightened the dash rule and corrected the frontmatter. 28 patterns total.

## 2.4.0

Added writing-sample matching.

## 2.3.0

Added hyphenated word pairs.

## 2.2.0

Added a draft check and second rewrite.

## 2.1.1

Corrected the curly-quote example.

## 2.1.0

Added before/after examples for all 24 patterns.

## 2.0.0

Rewrote the skill from the Wikipedia source.

## 1.0.0

First release.

