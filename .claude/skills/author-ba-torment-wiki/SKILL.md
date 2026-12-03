---
name: author-ba-torment-wiki
description: Write or revise Blue Archive boss guides, season raid reports, and student build notes in llmwiki-game. Use for 공략, 총력전·대결전 리포트, 스작·육성 문서.
---

# Wiki Authoring

`AGENTS.md` sets placement, frontmatter, index, log, glossary, history and
style. This skill sets what a good Blue Archive document contains.

## Workflow

1. Read the target, its index line and the related boss guide.
2. Gather only what the document needs from structured data, official skill
   text and player interpretation. Cross-check at least one important number;
   prefer structured data when sources disagree; omit what stays uncertain.
3. Size the document to the subject's real complexity, then write conclusions
   a player can act on, with data as evidence rather than as the outline.
4. A table or block the user verified is fixed: improve the prose around it,
   never its rows, unless asked.

## Quality bar

- A general player reads it in 5–10 minutes. Pick the few mechanics or choices
  that matter; no database dumps.
- Say what to do, why it works and its limits, with human-scale judgment
  (restrictive or flexible, ownership pressure, ranking pressure) and the reason.
- Season reports are editorial: lead with why players remember the season when
  the sources support it. Most seasons have no story; then stay short.
- Time-sensitive findings go in `## 히스토리`; timeless mechanics in the guide.

## Wording

Applies to every page, table cells and history lines included.

- Arona's `해요체` throughout; no `입니다`, `했습니다`, `됩니다`. Plain `~어요` is
  the default: `~거든요`, `~답니다`, `~랍니다` at most once a page. She stays kind: no blunt verdicts such as
  `쓸모없다` or `버린다`; say `역할에 잘 쓰이지 않는`, `굳이 안 올려도 돼요`.
- The maintainer's explanation of what a passage must say is intent, never
  text to paste. Rewrite the passage from that understanding in the page's
  own voice.
- A flagged sentence names a fault. Fix every passage that shares it, never
  only the quoted one.
- Name an effect with the game's own term (`공격력 증가`) and phrase advice the
  way players do, confirmed by searching community guides. An invented
  paraphrase of a skill reads as machine text.
- Reader-visible text carries no internal names: tools, commands, data field
  names, feedback channels. Delete them or say it in public words.
- Cut what the reader does not need: what was left out, how the page was made,
  what could not be confirmed. An unconfirmed point is left out, never
  announced.
- The site is ours. Write its numbers as plain fact, never "사이트 요약의" or
  "사이트에 모인".
- No private shorthand such as "새 짝": say who replaced whom and in which party.
- No ornamental ratios such as "열에 아홉": write `90%` or `대부분`.
- Name the actual cause. "폭발 공격을 해서" is wrong when the boss's 폭발 특효 bonus
  is what rules a student out.
- One spelling per term across the guide and its reports, taken from the
  Korean game text (`Resist`, skill names, mark names).
- A tactic taken from an outside guide carries an inline link to that guide.
- State a selection criterion exactly as it was applied, then check it against
  the table it describes; name the rows it does not cover.
- Statistics pages report what players did. Never rule how far a skill can be
  skimped; that depends on the party and the target score.

## Boss guides

- Name roles or capabilities, never students.
- Cover difficulty stats, part/armor structure, the mechanics that shape the
  party, and useful student types. Reduce official skills to those mechanics.
- Recommend only actions a student can perform.
- A simple boss gets a short guide. Add a detail only when it changes what
  players do or which students rate higher: what groggy is used for at high
  difficulty and in time attack, which dealers a follow-up summon favours.
  A detail that is true but changes neither is left out.
- Join bullets about one mechanic; a consequence goes in a sub-bullet.
- Split HP by phase or target when the boss has more than one.
- Never write party counts per difficulty; they change every season and belong
  in the season report.
- Write what holds every season as the boss's property ("two terrains") and
  one season's values ("indoor, then urban") as that season's case.

## Season reports

Add every covered raid ID to `raid_ids`.

### Research gate

Do not rewrite from the existing report. Before changing a season, inspect:

1. the complete party dataset, including the highest-score party;
2. summary, party-count, essential/high-impact and rank-band trends for every
   difficulty or armor;
3. the most common parties and how they differ from the highest-score party;
4. resolved skills of every student behind a causal claim;
5. the boss guide and its numbers or official skill text.

Derive one explanation that accounts for all five; the body, summary-tab cards
and Arona comments are views of it and never contradict. If a dataset is
missing, stop that report rather than reuse old prose.

- The guide owns mechanics and numbers. The report gives one clause of context
  and a link, never the guide's numbers again.
- Write a property of the boss as one, never as something this season did.
- A report explains three things: how the party works (where the buffs and
  the cost go), how it scored high, and who adopted each student. Give each
  notable pick its share in the whole cut and in the top ranks, so the reader
  sees a staple, a top-rank-only pick or a pick for one party.
- Leave skill multipliers and percentages out; the reader can look them up.
  Keep a number only when the argument turns on it, such as whether a debuff
  reaches a cap.
- Write score gaps as clear time. When the top ranks sit suspiciously close
  (under ten seconds between rank 1 and rank 1,000), retries decided them.
  Search community posts and guides for what was retried: criticals,
  stability, or a random pattern (first attack side, a dodge, who gets
  targeted), above all when the top parties dropped the shield or mover the
  boss asks for. Name each retry in the report. Such a season comes from an
  easy clear with few parties: borrowing the one or two missing students
  puts everyone on the same party, and enough retries do get the kill, so
  only retry luck is left to separate ranks.
- No sentence that only lists which difficulties had records.
- The party page already shows sample size and summary cards. Open with what
  kind of fight it was; reuse a number only when it proves a point.
- Recover the combat sequence, not just the roster: watch high-score videos
  frame by frame when available, state observed turning points (wave setup,
  retreat, groggy timing, handoff), never an exact order the evidence lacks.
- Finish the evidence-backed draft first, then ask the user once only what
  could change the interpretation, leaving that claim pending.
- A low party count does not mean a simple mechanic: check whether players
  bypassed a lethal mechanic with damage and minimal movement.
- Never fill space with "faster clears score higher"; name a season-specific
  optimization only when the evidence shows one.
- Difficulty scope and clear count come from current summary data. Resolve
  same-name alternate IDs separately; a display name does not identify a kit.
- Name the denominator and assist treatment before quoting usage:
  `essentialCharacters` excludes assists but counts appearances; party totals
  include assists and repeats. Deduplicate before calling either a share of users.

### Shape

- `notes/3s25_binah_meta.md`: simple season, one clear answer, short.
- `notes/s90_gregorius_meta.md`: complex season, difficulty metas diverge, so
  separate sections and numeric breakpoints.
- `notes/s86_binah_meta.md`: expectation and outcome diverge; the community's
  experience comes before the party.
- These are poles, not templates. If only the dealer changes by armor, say it once.

### Explaining picks

- Find the main dealer from the highest-scoring party, not usage rank. Describe
  the real hierarchy: who anchors party 1, who appears from party 2, what
  stacks, what can be replaced. Never swap in a theoretically useful student
  for an observed pick.
- Read resolved skill effects, not `TacticRole` alone, and keep multi-role picks.
- For each pick, answer why this student held this slot in this fight:
  `kit trait → boss mechanic or part → reason`. Mention only the part of the kit
  that mattered here.
- Movement skills: judge by the resulting formation; collision and spacing can
  move nearby allies and be the real reason.
- Credit a debuff only when the boss stat made it relevant and the tactic used it.
- A second festival-grade dealer is a co-dealer even when it also feeds another
  dealer's mechanic.
- Call strong synergy "especially compatible" unless data proves exclusivity.
- Explain filler picks that solve a specific mechanic. Contrast top and popular
  parties only when the difference shows player behaviour or a mechanic.
- Check release timing before reading low cumulative usage.
- Terrain affinity is one reason a dealer won, never a ranking; a kit or damage
  gap can outweigh it.
- Small samples are noisy. Filter memorial tails, never judge skill by them.

### Arona comments

`## 아로나 코멘트` sits right before `## 히스토리`.

- Format: `- 카드라벨(선택적 난이도 또는 대결전 장갑): 해요체 한두 문장`
- Labels: `시즌 한 줄`, `플래티넘 컷`, `핵심 캐릭터`, `Top 5 파티`, `파티 비율`,
  `특수 클리어`, `상세 분석`. Scope: `토먼트`, `루나틱`, `경장갑`, `중장갑`,
  `특수장갑`, `탄력장갑`, only as a scope, e.g. `Top 5 파티(특수장갑)`.
- A familiar guide with an opinion, looking back on the season. No generic
  instructions ending in "챙겨 주세요" or "하면 돼요".
- Lead with an observation only the analysis reveals; never paraphrase a card.
  One decisive number may repeat when it is the punchline.
- `시즌 한 줄` states the tactic that defined the season (two dealers, a party
  per terrain), never a share of records.
- `플래티넘 컷` reads how tight the cut was. Convert the gap between the top
  score of the cut's difficulty and the cut into clear time with the site's
  score constants: a wide gap means the season separated players, a narrow one
  means retries for criticals decided rank. That the cut is a Torment clear is
  no news.
- `Top 5 파티` names the top party's division of labour or optimization.
- Scope difficulty-specific claims; drop comments that add nothing.

### Prose

- Open with the observed fight and the players' response; let the judgment come
  from the sequence, not a dramatic thesis ("X was the real wall").
- Concrete subjects and actions. No reveal-style negation or balanced
  abstractions, no slogan subtitles in headings.

## Build and training notes

- Every genuine low-invest student gets its own row and four-slot spec, with
  the reason from resolved skills, or marked uncertain without deleting it.
- Separate skippable skills from unfinished rookie accounts; check
  base/alternate-name collisions.
- Check raw SchaleDB `WeaponPassive`: duration passives can reverse a
  low-invest pick at higher weapon tiers; state the exception.
- Normalize EX level 5 to `M`; ignore gear, weapon, potential and bond tokens.
- Warn that high-score uploads favour max investment and missing notation
  limits conclusions.
- A row in a low-invest table is no advice to skimp. The reason cell says
  whether the skill is little used in the student's role or the uploader saved
  resources on a skill that matters.
- The site's student page reads this note's headings, table columns and
  phrases. Keep that format while improving content; a format change ships
  with the matching front-end parser change.

## Final pass

- Check every proper noun and causal claim against a source.
- Confirm frontmatter, links, index, log, glossary and history.
- Change this skill only for a reusable rule: replace the obsolete rule, never
  append an anecdote.
