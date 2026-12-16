# Guildmas Droid Crew 🎄

My five custom Droids for [Factory's 12 Days of Guildmas](https://factory.com/guildmas) finale, **Fix Santa's Factory**. Each Droid is a custom subagent for Factory Droid that briefs, triages and coaches on one part of the board. They are optional helpers: the score only depends on the tests.

Crew write-up: [prumolab.dev/guildmas/crew](https://prumolab.dev/guildmas/crew/)

## The crew

| Droid | Role |
|---|---|
| [`the-dispatcher`](droids/the-dispatcher.md) | Crew lead. Briefs the whole board across the four departments, reads the scoreboard and helps pick where to start and which specialist to call. |
| [`the-wrapper`](droids/the-wrapper.md) | Wrapping specialist: gift labels, CSV order manifests, packing, paper and ribbon. |
| [`the-night-owl`](droids/the-night-owl.md) | Night Shift specialist: time zones, clock changes, shift schedules, cron and the job runner. |
| [`the-foreman`](droids/the-foreman.md) | Village specialist: task graphs, schedules, budgets, bill of materials and sleigh loading. |
| [`the-closer`](droids/the-closer.md) | Naughty List specialist: name matching, deduplication, kindness scores, filter language and the final report. |

## Install

1. Copy the files in [`droids/`](droids/) into Droid's custom droids folder:

   - macOS / Linux: `~/.factory/droids/`
   - Windows: `%USERPROFILE%\.factory\droids\`

   macOS / Linux:

   ```bash
   mkdir -p ~/.factory/droids
   cp droids/*.md ~/.factory/droids/
   ```

   Windows (PowerShell):

   ```powershell
   New-Item -ItemType Directory -Force "$env:USERPROFILE\.factory\droids" | Out-Null
   Copy-Item droids\*.md "$env:USERPROFILE\.factory\droids\"
   ```

2. In Droid, run `/droids` to load them. You should see the dispatcher, wrapper, night-owl, foreman and closer.

3. Ask the crew lead for a briefing, for example:

   ```text
   Use the subagent the-dispatcher to brief me.
   ```

## How the crew fixed Santa's Factory

The board started at **0/4 departments lit**:

| Department | Starting tests |
|---|---|
| Wrapping | 44/100 |
| Night Shift | 36/98 |
| Village | 42/100 |
| Naughty List | 38/98 |

1. **Naughty List first.** Following the dispatcher's suggestion, `the-closer` took on the smallest department and fixed the Naughty List from **38/98 to 98/98**. Committed and pushed on its own, lighting 1/4.
2. **The other three in parallel.** `the-wrapper`, `the-foreman` and `the-night-owl` then ran at the same time. Each was confined to its own department's `src/` and ran no git commands.
3. **Sequential commits.** The main Droid kept git to itself: as each specialist reported back, it verified that department's tests, committed only that department's folder and pushed, so the score was submitted for each one.
   - Village: **100/100**
   - Night Shift: **98/98**
   - Wrapping: **100/100**
4. **A Windows line-ending snag.** Wrapping showed 99/100 locally because of a CRLF/LF fixture issue (`core.autocrlf=true` checked the fixture out as CRLF). It was diagnosed with `git ls-files --eol` and fixed by re-checking out the fixture as LF, which brought Wrapping to 100/100 locally, matching CI.

**Final result: 4/4 departments lit, 396/396 tests passing, all Submit score jobs green.** 🎅

### Parallel-orchestration prompt pattern

```text
Fix the remaining three departments in parallel by dispatching all three specialist subagents at the same time:
1. `the-wrapper` for Wrapping (`departments/wrapping`, target: `npm run test:wrapping` 100% passing)
2. `the-foreman` for Village (`departments/village`, target: `npm run test:village` 100% passing)
3. `the-night-owl` for Night Shift (`departments/night-shift`, target: `npm run test:night-shift` 100% passing)

Rules:
- Each subagent must edit ONLY files inside its own department directory and must NEVER touch `test/`, `scripts/`, `.github/`, `player.txt`, or any other department.
- Do NOT let subagents run git commands. Only you (the main agent) handle git to avoid lock or staging conflicts.
- As soon as each subagent finishes:
  1. Run its department test command (`npm run test:<department>`) to confirm 100% pass.
  2. Stage only that department's folder (`git add departments/<department>`), commit with a clear message (e.g. `Fix <department> department`), and push to `main`.
  3. Confirm the GitHub Actions workflow submits the score and lights up that department.
- After all three are pushed, run `npm test` locally and verify the final GitHub Actions run has all 4 departments green.
```

## Links

- Crew page: <https://prumolab.dev/guildmas/crew/>
- Factory Guildmas: <https://factory.com/guildmas>

## License

[MIT](LICENSE) © 2026 Igor de Oliveira Beleza
