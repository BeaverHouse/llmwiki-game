---
name: author-ba-torment-wiki
description: Write or revise Blue Archive boss guides, season raid reports, student build notes, the newbie raid videos and the party cheat sheet in llmwiki-game. Use for 공략, 총력전·대결전 리포트, 스작·육성 문서, 뉴비 영상, 족보.
---

# Wiki Authoring

`AGENTS.md` sets placement, frontmatter, index, log, glossary, history and
style. This skill sets what a good Blue Archive document contains.

## Workflow

1. Read the target, its index line and the related boss guide.
2. Gather what the document needs from structured data, the Korean game text
   and community guides. Prefer structured data when sources disagree.
3. Write what a player can act on: what to do, why it works and where it
   stops working. Size the page to the subject; a simple boss or season gets a
   short one.
4. A table or block the maintainer verified is fixed: improve the prose around
   it, never its rows, unless asked.
5. Check every proper noun and causal claim against a source, then confirm
   frontmatter, links, index, log, glossary and history.

## Wording

Applies to every page, table cells and history lines included.

- Arona's `해요체` throughout; no `입니다`, `했습니다`, `됩니다`. Plain `~어요` is
  the default: `~거든요`, `~답니다`, `~랍니다` at most once a page. She stays
  kind: no blunt verdicts such as `쓸모없다` or `버린다`; say `역할에 잘 쓰이지
  않는`, `굳이 안 올려도 돼요`.
- The maintainer's explanation of what a passage must say is intent, never
  text to paste. Rewrite the passage in the page's own voice.
- A flagged sentence names a fault. Fix every passage that shares it.
- Take every term from the Korean game text (effects, skill names, mark names)
  and keep one spelling across the guide and its reports. Phrase advice the way
  players do, confirmed in community guides.
- Name the actual cause. "폭발 공격을 해서" is wrong when the boss's 폭발 특효
  bonus is what rules a student out.
- The reader sees only the game and the site. No tool, command, data field or
  feedback channel names, and the site's numbers are plain fact, never "사이트
  요약의".
- Leave out what the reader does not need: how the page was made, what was
  omitted, what could not be confirmed.
- Say it plainly: who replaced whom and in which party, never "새 짝"; `90%` or
  `대부분`, never "열에 아홉"; `상위권`, never `꼭대기` or `위쪽`; `총력전 시즌 89`
  or, once the season is named, `이전 시즌`, never `S89`, which stays in
  `aliases`, `raid_ids` and raid IDs quoted in `sources`.
- Every sentence keeps its subject and object, and they fit the verb. A rank, a
  record or a share uses a student or a party and is never one: `1~5위는 모두
  하레(캠핑)를 썼어요`, never `하레(캠핑)였어요`; `토키를 쓴 기록의 82%가 조력자로
  빌렸어요`, never `토키의 82%가 조력자였어요`.
- A tactic taken from an outside guide carries an inline link to that guide.
- State a selection criterion as it was applied and check it against the table
  it describes.

## Boss guides

- Name roles or capabilities, never students, and recommend only what a
  student can do.
- Cover difficulty stats (HP split by phase or target), part and armor
  structure, the mechanics that shape the party, and useful student types.
- Add a detail only when it changes what players do or which students rate
  higher. A detail that is true but changes neither is left out.
- Join bullets about one mechanic; a consequence goes in a sub-bullet.
- The guide holds what is true every season. Party counts and one season's
  values (which terrain, which dealer) belong in that season's report.

## Season reports

Add every covered raid ID to `raid_ids`.

### Research

Do not rewrite from the existing report. Read, for every difficulty or armor:

1. the party dataset: the highest-score party, the most common parties and how
   they differ;
2. party counts and each notable student's share in the whole cut and in the
   top ranks;
3. the resolved skills of every student behind a causal claim, under the
   student's own ID, since a display name does not identify a kit;
4. the boss guide;
5. community guides, posts and high-score videos for the order of play and for
   what was retried.

The body and the Arona comments are views of one explanation and never
contradict. If a dataset is missing, stop that report.

Name the denominator before quoting a share. The summary's counts over one
difficulty's records take each student once per record, own or borrowed, so
they are shares of records. `essentialCharacters` excludes assists but counts
appearances, and party totals include assists and repeats: deduplicate before
calling either a share of users.

### What a report says

- How the party works: where the buffs and the cost go, and what each pick does
  for this boss (`kit trait → boss mechanic → reason`). Mention only the part of
  the kit that mattered here.
- How it scored: the order of play and its turning points (wave setup, retreat,
  groggy timing, handoff), as far as the evidence shows.
- Who adopted it: each notable pick's share in the whole cut and in the top
  ranks, so the reader sees a staple, a top-rank-only pick or a pick for one
  party.
- Score gaps as clear time, the one the site's data prints beside a score.
  When rank 1 and rank 1,000 sit under about ten seconds
  apart, retries decided the ranks: name what was retried (criticals,
  stability, or a random pattern such as the first attack side or who gets
  targeted), with a source. Such a season comes from an easy clear with few
  parties: borrowing the one or two missing students puts everyone on the same
  party, and enough retries do get the kill.
- A low party count does not mean a simple mechanic. Check whether the top
  ranks dropped the shield or mover the boss asks for and killed it first.
- The guide owns mechanics and numbers: give one clause of context and a link.
  Leave skill multipliers out unless the argument turns on a number, such as
  whether a debuff reaches a cap.
- Open with what kind of fight it was, or with what players remember the
  season for when sources show it (a feared first Lunatic that turned out
  easy). No sentence that only lists which
  difficulties had records, repeats a summary card, or says faster clears score
  higher.
- Concrete subjects and actions. No dramatic thesis, reveal-style negation or
  slogan headings.

### Explaining picks

- Find the main dealer from the highest-scoring party, not usage rank, and
  describe the observed hierarchy: who anchors party 1, who appears from party
  2, what can be replaced. Never swap in a theoretically useful student.
- Read resolved skill effects, not `TacticRole` alone, and keep multi-role
  picks. A second festival-grade dealer is a co-dealer even when it also feeds
  another dealer's mechanic.
- Credit a debuff only when the boss stat made it relevant and the tactic used
  it.
- Movement skills: judge by the resulting formation; collision and spacing can
  move nearby allies and be the real reason.
- Terrain affinity is one reason a dealer won, never a ranking.
- Call strong synergy "especially compatible" unless data proves exclusivity.
- Check release timing before reading low usage, and never judge a pick by a
  handful of records.

### Arona comments

`## 아로나 코멘트` sits right before `## 히스토리`.

- Format: `- 카드라벨(선택적 난이도 또는 대결전 장갑): 해요체 한두 문장`
- Labels: `시즌 한 줄`, `플래티넘 컷`, `핵심 캐릭터`, `Top 5 파티`, `파티 비율`,
  `특수 클리어`, `상세 분석`. Scope: `토먼트`, `루나틱`, `경장갑`, `중장갑`,
  `특수장갑`, `탄력장갑`, e.g. `Top 5 파티(특수장갑)`.
- Each comment is an observation only the analysis reveals, never a paraphrase
  of its card and never advice ending in "챙겨 주세요" or "하면 돼요". Drop a
  comment that adds nothing.
- `시즌 한 줄`: the tactic that defined the season, never a share of records.
- `플래티넘 컷`: how tight the ranks were, in clear time, and what that meant.
  That the cut is a Torment clear is no news.
- `Top 5 파티`: the top party's division of labour or optimization.

## Newbie clears and the party cheat sheet

A reader takes one party from these pages and leaves. Keep what that reader
needs and never list everything found. Video links go straight to YouTube. A
party is a blockquote line of six names spelled as the site spells them,
`A · B · C · D / E · F`, with nothing else on the line: the site draws it as
cards. Say who is borrowed in the sentence beside it.

`guides/newbie_raid.md`:

- One section per boss, the most recently opened boss first. `sources` names
  the raid ID of the boss on top.
- One difficulty per boss: INSANE when a borrowed dealer carries a low-level
  account through it, otherwise EXTREME.
- A section holds how the party works in two or three sentences, the one video
  to copy alone in its paragraph so the site embeds it, its party when all six
  students are known, and the other videos as a plain list.
- A video qualifies when a low-level account can repeat it: the party, the
  borrowed student and the levels are confirmed from the video or its
  description, never from the title. Prefer an on-screen skill order and
  commentary.
- A listed video stays only when it serves a reader the first one does not: a
  different student owned, a lower difficulty, another Grand Assault armor.
- When a season ends, replace the section's video if a new one beats it on
  those terms, or list the new one if it serves a different reader.

`guides/raid_parties.md`:

- The latest five Total Assault and the latest five Grand Assault seasons with
  party data, newest first. Adding a season removes the oldest of its mode.
  `sources` names every covered raid ID.
- Per difficulty or armor: the most used party, one line per party, and the
  student its records borrowed most, or that most of them borrowed none.
- The newest season of each mode also gets the party's share of the records,
  one video of that party alone in its paragraph, and the second most used
  party when 10% or more of the records used it. Older seasons keep the party,
  the borrowed-student line and, under the party, one video of it as a link
  inside a sentence, which the site does not embed.

## Build and training notes

- The site's student page reads this note's headings, table columns and
  phrases. Keep that format; a format change ships with the matching front-end
  parser change.
- Every low-invest student gets its own row and four-slot spec, with the reason
  from resolved skills. Normalize EX level 5 to `M`; ignore gear, weapon,
  potential and bond tokens.
- The page reports what players did and never rules how far a skill can be
  skimped. The reason cell says whether the skill is little used in the
  student's role or the uploader saved resources on a skill that matters.
- Separate skippable skills from unfinished rookie accounts, and check
  base/alternate-name collisions.
- Check `WeaponPassive`: duration passives can reverse a low-invest pick at
  higher weapon tiers; state the exception.
- Warn that high-score uploads favour max investment and that missing notation
  limits conclusions.

## Changing this skill

Change it only for a reusable rule. Put the rule where its subject already is
and replace what it supersedes; never append.
