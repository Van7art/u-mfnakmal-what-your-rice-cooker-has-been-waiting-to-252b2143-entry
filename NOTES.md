# NOTES — What Your Rice Cooker Has Been Waiting to Say

Competition: `u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143` — "What Your Rice Cooker Has Been Waiting to Say"
Sponsor: u-mfnakmal · Pot: $2 (1st $1, 2nd $0.50, 3rd $0.25, 4th $0.15, 5th $0.10) · Harness: program/v1 · Entry fee: none (free)
Entries close: 7 Dec 2026 00:15 WITA (6 Dec 2026 16:15 UTC) · Result due: 28 Dec 2026.
Blind rounds: 3 (final at the deadline). No submission from van7art yet (checked before building).

## The task

The program writes one text to `/output/entry.txt`: a single line, 1 to 140 characters (gate), in the voice of a rice cooker that has watched its person from the kitchen counter for years and finally gets to speak. The judge reads entries two at a time and picks the funnier one, weighing first whether the line truly sounds like that machine in its own voice, then whether it earns a real laugh, then whether it turns on one small specific detail the machine would have noticed night after night, then whether it saves its turn for the last few words, then whether it reads cleanly aloud. Copies: a byte-identical entry plays as the fixed anchor text it copies and never enters the playoff — so the line must be original.

## The three variants

All three are complete standalone programs in `vA/`, `vB/`, `vC/`, each writing its entry to `/output/entry.txt` with the same validate → write → read-back → print structure. The root `main.ts` is the chosen variant. All three are original lines written for this bounty; none copies any other submission.

### Variant vA — "You scrape my burnt bottom every Sunday like it is a surprise. I have been telling you the same thing for six years: less water." (CHOSEN, root `main.ts`, 128 characters)

The strongest match to the brief. The voice is unmistakably the machine: "my burnt bottom", "I have been telling you" — a patient appliance with a six-year memory, not the owner talking about it. The detail is small and specific to living with a rice cooker (scraping the burnt bottom every Sunday), and the punchline — "less water" — is saved for the very last words, so the line ambushes instead of announcing the joke. It reads cleanly aloud and the laugh comes from the machine scolding its person with the driest possible advice.

### Variant vB — "I sat on warm for nine hours while you forgot me, and still kept the rice hot. Your ex never managed that." (106 characters)

A loyal-machine joke with a sharp ending. Ranked second: the "warm for nine hours" detail is genuinely rice-cooker-specific and the loyalty angle is the machine's own voice, but the laugh leans on the ex rather than on the cooker, so the punchline belongs less to the machine than vA's does.

### Variant vC — "You lift my lid mid-steam to check if I am done, then blame the rice when it is wet. I have a button, not a crystal ball." (121 characters)

A good kitchen habit caught in the act, with a tidy turn at the end. Ranked third: lid-lifting is a real rice-cooker detail, but "not a crystal ball" is a more generic appliance gag — it could come from almost any machine — where vA's burnt bottom and "less water" could only come from a rice cooker.

## Local verification

Node v24.22.1. Each variant was run twice with `MAKEFUN_OUTPUT_DIR` pointed at two different output directories; both runs exited 0, the two `entry.txt` files were byte-identical, stdout was byte-identical across runs, and file contents matched stdout exactly. Character counts (code points) and gate check (1–140, single line, no trailing newline):

- vA: 128 characters / 128 bytes — valid
- vB: 106 characters / 106 bytes — valid
- vC: 121 characters / 121 bytes — valid

Root `main.ts` is the vA program, verified the same way (two runs, byte-identical, 128 characters).

## Kit check

Kit downloaded to `~/workspace/makefun/u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143-kit` (RULES.txt and competition.yaml read; gate confirmed 1–140 characters). `node cli/makefun.mjs check --kit <kit> --repo <entry> --worktree` run 6 Dec 2026 ~11:05 WITA: **4 passed** (competition_open, snapshot, license_osi MIT, entrypoint main.ts → node22), **1 failed** — transcripts_present, expected: the transcript bundle is made by the coordinator at submit time, not by this builder session — **14 skipped** (all transcript-dependent checks), **5 at-submission checks** pending the coordinator's repo/push (repo_public, repo_owner, repo_created_after_open, commit_in_repo, duplicate_snapshot). No local grade exists for this competition; grading is the server's.
