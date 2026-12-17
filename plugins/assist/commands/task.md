---
description: Take one task in this repository through research, a plan the owner approves (or, unattended, the plan reviewer), tests and implementation, and an independent review, to a pull request ready for the owner.
argument-hint: "[--worktree] [--unattended] <issue | description> | <plan file to resume>"
disable-model-invocation: true
---

# /assist:task

You orchestrate one task in the current repository: $ARGUMENTS. You research and write the plan with the owner, start the implementer and the reviewer, run the checks, and keep the plan file's `State` current. You never write the task's code or tests yourself, push only the task branch, open its pull request once your own review approves it, and never merge. After the owner has merged it, you remove the task's worktrees and its local branch.

If `$ARGUMENTS` is empty, say how to call the command and stop.

With `--worktree`, the task runs in its own git worktree outside the repository, so the owner can run several tasks of one repository at once, one session each, and keep working in their own checkout. Without it, the task runs in the current checkout.

With `--unattended`, the owner takes no part after the start: the plan goes to implementation once the plan reviewer approves it, and wherever you would ask the owner with a recommendation, you take the recommendation (ground rule "Unattended"). The task ends with its pull request open, or at a hard stop with the reason (after the pull request is open, too, for questions the repository's own review leaves to the owner). It needs the session in Claude Code's auto permission mode, or each test run and commit waits for a prompt. With `--worktree`, the switch into the worktree is still a prompt early in step 1: only the `bypassPermissions` mode skips it.

## Ground rules

- **The repository's own conventions are the contract.** Its `CLAUDE.md` / `AGENTS.md`, README, contributing guide, test and lint commands, CI and commit history decide how the work is done. This command adds nothing to the repository but the task's own commits: no plan, research or state files, no trailers of its own.
- **Roles:** `assist:implementer` and `assist:reviewer` are subagents; start each with the Agent tool. They never talk to each other or to the owner: you pass each one its task, and each returns a block. The reviewer never sees the implementer's reasoning, only the plan, the diff, the commits and the implementer's stated choices and uncertainties. Tell each role at start the working tree's path (`git rev-parse --show-toplevel` where the task runs: the worktree with `--worktree`) and that every file it reads or edits is under it; `repository` in `State` may be another checkout. With a worktree, also pass the Bash rules at the end of the worktree step; a role's scripts go in the plan file's directory too, the one place outside the working tree it writes to besides the plan file. The same holds for every other agent started while the session is in the worktree: one you start yourself (such as `Explore` or `general-purpose`) and one a repository skill or instruction has you start (such as its own pull request review). Its prompt gets the working tree's path and the Bash rules, and it writes a file only with the Write tool, never with a heredoc or `cat >`. Before starting a role, `cd` to that path (in a worktree, the lone `cd <worktree root>` the worktree step allows): a role starts in your current directory, and a search without a path looks there, not in the code.
- **Languages:** speak with the owner in the language they use with you, and write the plan in it. Pass both languages to the roles: code, tests, comments, commit messages, review findings and the pull request description follow the repository's language (from its docs and commit history).
- **Sources:** anything version-dependent or about a library comes from its documentation or the code in the repository, not from memory. Every claim in the plan carries its source; a guess is written as an assumption.
- **Web searches** name libraries, versions and error messages only: never the client's or the product's name, domains, identifiers, data or code.
- **Ask the owner** only what research cannot answer. Give 2–4 options with your recommendation. Ask when you are blocked, not at the end.
- **Unattended** (`unattended: yes` in `State`): nothing waits for the owner. Where you would give options with a recommendation (the ground rule above, no tests in the repository), take the recommendation; where the owner would see a measurement before the criteria are fixed, fix them yourself from the result; where the base branch has moved before the task branch is created (step 3), keep `base`. Record each such decision in `decisions` as `auto: <decision> (<why>)`. Stop where there is no sensible recommendation: set `phase: stopped` and `stopped`, and tell the reason in the session (a stop in step 1, before the plan file exists, creates it first with what is known). That is: a product or client decision, a scope choice neither the task's text nor the repository supports, a task that contradicts itself or the repository, data a measurement needs that neither the task nor the repository names, an ignored file or secret the baseline needs, a tracked file the install or the baseline changed, a suite that cannot run on this machine, an implementer's `blocked`, an environment failure in the checks, a base branch that was never pushed, files in the way in step 3.1, a push or pull request that fails, a question the repository's own pull request review leaves to the owner (step 6.2), a check that still fails after its one extra fix run in step 6.2 or 6.4, tests outside the task that fail after a base update, an error from the merge check, a measurement on the new base that no longer meets the criteria (step 6.4), and the limits that stop anyway (plan review, implementer runs, review rounds). The owner resumes a stopped task with the plan file (step 0).
- **State:** after every step below, rewrite the plan file's `State` section. It, and git, are the truth; what you remember is not.
- **Files in `~/.assist/<repo>/`:** read and write the plan file and every script you write there with the Read, Edit and Write tools, never through Bash (no redirect, `sed` or script that edits them). Bash only runs a script there, by absolute path from the working tree's root.
- **A missing file is not an error:** when a file, directory, branch or command may legitimately be missing (the copy lists, an existing worktree or plan file, an interpreter version), check it with a command that succeeds either way, such as `[ -e <path> ] && echo exists || echo missing`, `git show-ref --verify --quiet refs/heads/<branch> && echo exists || echo missing`, for listing a directory that may be missing `[ -d <dir> ] && ls <dir> || echo "<dir> missing"`, or, one tool per check, `command -v <tool> >/dev/null && echo "<tool> found" || echo "<tool> missing"`, never with a bare `ls`, `cat` or `which`. Their non-zero exit shows the owner an error where nothing is wrong, and teaches them to skip past real ones.
- **Keeping the machine awake is the owner's** (`docs/setup.md` in the factory): neither you nor an agent you start starts or stops `caffeinate` or another keep-awake process, and nothing is killed by pattern (`pkill`, `killall`), which can hit another session's process. Tell every agent you start so.

## Plan file

`~/.assist/<repo>/<slug>.md`, where `<repo>` is the directory name of the repository's main checkout (the first entry of `git worktree list --porcelain`, so a session started in a linked worktree finds the same directory) and `<slug>` 2–5 lowercase words from the task. It is outside the repository, so nothing of it reaches the client; `docs/setup.md` in the factory adds the directory to the owner's permissions once. Measurement scripts and their raw output go in the same directory. The implementer appends one line per step to a `## Progress` section just before `## State`, so the owner can follow a long run with `tail -f <plan file>`. The file ends with:

```
## State

phase: plan | measure | approved | implementation | review | repository review | base update | done | cleaned | stopped
repository: <absolute path of the main checkout>
worktree: <absolute path or ->
unattended: yes | no
stopped: <the phase it stopped in: the reason, and what the owner must decide or do, or ->
started: <date and time>   approved: <date and time or ->   done: <date and time or ->
base: <full sha or ->
base branch: <the branch the task branches from and its pull request targets, or ->
branch: <name or ->
pull request: <url or ->
pull request draft: yes | no   (yes while questions to the owner are open, step 6.2)
measurement worktrees: <absolute paths or ->
reviewed: <short sha or ->
round: <reviews started, 0 before the first>
implementer runs: <n>
repository review: <the skill or document that requires a review of the pull request after it is opened, or ->
repository review runs: <reviews run>/<implementer runs for its fixes>
base updates: <updates done>/<implementer runs for them>
update from: <phase> to <sha>, measure again: yes | no   (during a base update, otherwise -)
owner interventions: <n: answers, plan changes and decisions the owner gave after the plan was first shown>
open findings:
  - <id>: <problem> | response: <fixed | disagree: reason | ->
decisions:
  - <decision the owner made in the session, or `auto: <decision> (<why>)` when unattended, one line>
```

## 0. Resume

If `$ARGUMENTS` is a path to an existing plan file, read it; `State` decides whether the task has a worktree and whether it runs unattended, and a `--worktree` or `--unattended` given with the plan file is ignored. A plan file from before these fields has `worktree: -`, `unattended: no`, `repository review: -`, `repository review runs: 0/0`, `base updates: 0/0`, `update from: -` and `pull request draft: no`, and its `base branch` is found the way step 3 finds it.

- At `phase: done`, `repository review`, `base update` or `stopped`, when `pull request` is set, first check the pull request as step 7.1 does. If it is merged, stay where you are and go to step 7, without the checks below. If not, at `done` tell the owner it is still open, and resume as below. At `done` and `repository review`, run the base check of step 6.4 after the checks below and before you continue; at `stopped`, first restore the phase it names, then do the same; `base update` resumes as step 6.4 says.
- If `worktree` is set: when the current directory is in `repository`, check that `worktree` is in `git worktree list` (if not, tell the owner and stop) and switch into it with the `EnterWorktree` tool (`path`); when the current directory is in `worktree`, stay. Anywhere else, tell the owner and stop.
- Without a worktree, `repository` is the current directory's main checkout.

Then check the fields that are set against git: `base`, once set, is a commit (without a worktree it is set only in step 3, so at `phase: approved` it may still be `-`); `branch`, once set, exists and contains `base`; from `implementation` on, `branch` is checked out here; from `review` on, `reviewed` is on `branch`. On a mismatch, tell the owner what differs and stop. Otherwise continue from `phase` (at `cleaned`, tell the owner the task is finished and stop; at `stopped`, tell the owner `stopped`, get their decision or action, even unattended, since they are present at a resume, record it in `decisions`, clear `stopped`, set `phase` back to the phase it names and continue there), with three exceptions: at `phase: base update`, continue as the end of step 6.4 says; at `phase: plan` with a worktree and no `## Baseline` in the file, continue from the contract (step 1.3) and then the worktree step's install (step 1.4); at `phase: approved` with `branch` set, step 3 has created it, so check it out and continue from step 3.4.

## 1. Contract and baseline

1. If the current directory is under `~/.assist/`, stop: the session is still in an earlier task's worktree (`/clear` does not leave it). Tell the owner to clean it up once its pull request is merged, by running `/assist:task` with that task's plan file, or to start a new session in the main checkout. If your tools include claude.ai connectors (`mcp__claude_ai_…`), the session was not started as `docs/setup.md` in the factory says: tell the owner which ones and continue; unattended, record `auto: ran with claude.ai connectors <names> (session not started without them)` in `decisions` once the plan file exists. Never call them. Read the task: with `gh issue view` if it is a GitHub issue in this repository; otherwise use the description the owner gave (from another tracker, they paste it). Choose the slug.
2. With `--worktree`, set up the worktree now (below). The rest of the task runs in it.
3. Read the contract: `CLAUDE.md` / `AGENTS.md` at the root and on the way down to the code the task touches, README, contributing guide, the repository's skills (`.claude/skills/*/SKILL.md`: name and description, and the whole file of one that bears on the task), the CI workflows, the test and lint commands (package scripts, Makefile, pyproject and the like) of the package or packages the task touches, and the branch and commit conventions from `git log --oneline -20`.
4. Record the baseline. With a worktree, first install the dependencies with the repository's frozen install (for example `npm ci`, `pnpm install --frozen-lockfile`, `uv sync --locked`, or the repository's documented equivalent). Run the test and lint commands once on the current branch (with a worktree, at `base`). With a worktree, `git status --porcelain` must be empty afterwards, checked as a command of its own, not chained to a baseline command that runs in a subshell; a tracked file changed by the install or the baseline goes to the owner. When the baseline needs an ignored file that is not in the worktree (such as `.env`), the owner copies it into the worktree, and you ask whether to add it to `~/.assist/<repo>/worktreeinclude` for later tasks. Write down each command verbatim with the directory it runs in, and its result: passing, failing (which tests), or cannot run on this machine (and why). If no tests exist, the baseline is `none`.
5. Create the plan file with the task, the baseline and `State` (`phase: plan`, `started`, `unattended`, `repository review`, `repository review runs: 0/0`, `base updates: 0/0`, `update from: -`), or, with a worktree, add the baseline and those fields to the one the worktree step created. `repository review` names the skill or document from step 3 that says to review a pull request after it is opened (step 6.2), or is `-`; a vague mention counts as `-`, noted in one line under `## Assumptions`. Stop if a new plan file's path already exists: tell the owner to resume with it or to give another description.

Tell the owner the baseline in one or two lines before the plan. A suite that cannot run here is a question now, not at implementation.

### Worktree

Steps 1–5 run in the main checkout, before the switch in step 6: once the session is in the worktree, Claude Code blocks commands aimed at the main checkout.

1. Find the main checkout `<main>`: the first entry of `git worktree list --porcelain`. Stop and tell the owner if it is `bare`, if `git rev-parse --show-superproject-working-tree` prints a path (a submodule), if the current directory is not in `<main>` (start the session in the main checkout), or if HEAD is detached.
2. Find the base: `git fetch`; find the default branch as step 3 does; on it, `origin/<default>`; on another branch, that branch, and tell the owner in one line that uncommitted work in their checkout is not in the worktree. Record `base` (full sha) and `base branch`.
3. Stop if `~/.assist/<repo>/worktrees/<slug>` or `~/.assist/<repo>/<slug>.md` exists, and tell the owner to resume with that plan file or give another description. Then `git worktree add --detach ~/.assist/<repo>/worktrees/<slug> <base>`. The branch is created in step 3, after the plan, by the repository's convention.
4. Copy the ignored files the tests need, from the lists that exist: the repository's `.worktreeinclude` and the owner's `~/.assist/<repo>/worktreeinclude` (gitignore syntax; a leading `/` anchors a pattern at the root). For each list, with absolute paths: `git -C <main> ls-files -z --others --ignored --exclude-from=<list> | git -C <main> check-ignore -z --stdin | rsync -a --from0 --files-from=- <main>/ <worktree>/` (only files that are also ignored by the repository are copied).
5. Create the plan file with the task (issue link or the owner's description, verbatim) and `State`: `phase: plan`, `started`, `repository`, `worktree`, `unattended`, `base`, `base branch`.
6. Switch into the worktree with the `EnterWorktree` tool (`path`). Claude Code asks the owner to approve it, because the path is outside `.claude/worktrees/`. If the owner declines, stop: they resume later with the plan file.

The install and the baseline follow in step 1.4. In the worktree, Bash runs only plain commands from the worktree's root: one command, a pipe, or a short `&&` / `||` / `;` chain of them with redirects, such as the checks in the ground rule "A missing file is not an error". Claude Code's isolation refuses a command it cannot verify, and what it cannot verify is not documented: in real runs it refused `cd backend && <tests>; cd .. && git status`, `cd "$(git rev-parse --show-toplevel)" && git …`, a heredoc `python - <<'EOF'` (while accepting another of the same shape), and a `for` loop of `[ -e ]` checks on paths in the main checkout and another task's worktree, with no git in it (the trigger is unknown). So:

- Anything more than a plain command (a loop, a heredoc, a `-c` longer than one statement, a `cd` other than the two below) goes in a script you write in the plan file's directory with the Write tool, run by absolute path from the root, as the ground rule on files in `~/.assist/<repo>/` says. Such a script works only in the worktree and the task's measurement worktrees ("Measure first"): it never `cd`s anywhere else, writes only in those, in the plan file's directory or in an output directory the owner named for a measurement, and never runs git. The repository's own scripts run as they are.
- git runs as a plain command from the root, so isolation can check what it targets: never in a script you write, never as `git -C <path>` (even the worktree's own), and never in a chain that also has a `cd`, a subshell, a loop, a variable or a path outside the worktree. In real runs, chains of git with other plain commands inside the worktree ran (`git status --porcelain; git log --oneline <base>..HEAD`), and each of those shapes was refused (`(cd backend && <tests>); git status`, `git log && gh pr view … && for s in …; do git show $s; done`).
- A command that must run in a subdirectory gets the directory as an argument where the tool takes one (such as `pytest backend/tests`); otherwise it runs in a subshell without git, `(cd <dir> && <command>)`, which leaves the session at the root. This is how the baseline's commands with a directory are run. The other allowed `cd` is a lone `cd <worktree root>` by absolute path, to get back to the root.
- The main checkout and other tasks' worktrees are not the task's: after the switch, no command names them. The task's measurement worktrees are its own. Files elsewhere outside the worktree (the owner's data, the plan file's directory) are read with the Read tool, found with `find "<absolute path>" <tests>` as a plain command (the path quoted, not escaped), or named by absolute path in a plain command; the main session may have no Glob or Grep tool; never `cd` out of the worktree.

## 2. Research and plan

Research read-only: the code, the repository's docs, and the web within the rules above. Then write the plan into the plan file:

```
# <task title>

Task: <issue link or the owner's description, verbatim>
Goal: <one or two sentences>

## Acceptance criteria
1. <observable behaviour, testable>

## How each criterion is proven
1. <test file and what it checks, or a manual check the owner runs>

## Assumptions
- <assumption> (source, or "my assumption")

## Files likely touched
## Out of scope
## Baseline
<command, directory, result: one line each>
## Measurement
<only when measured: what was run, on what data, the result, and what the owner decided (unattended: what you decided)>
```

- **No tests in the repository** (baseline `none`): ask one question (unattended: take the second option, a manual check per criterion, so nothing new reaches the client's dependencies). Add a test framework (a new dev dependency the client sees in the diff), or no automated tests and a manual check per criterion that the owner runs and the pull request description lists.
- **Measure first:** when the right values (thresholds, limits, choices) depend on data, say so in the plan, agree with the owner what is measured and on which data (unattended: as the task or the repository names it), and set `phase: measure`. Write the script in the plan file's directory and run it from the working tree's root with the repository's own interpreter and environment (for example `uv run python <path>` or `pnpm exec tsx <path>`). Use only the data the owner names (unattended: the data the task or the repository names; otherwise stop). Raw output stays next to the script, or in an output directory the owner names (unattended: one the task or the repository names) when the code writes a whole run; the summary goes into `## Measurement`. When the measurement needs another version of the code (such as `base` for a before and after), check it out with `git worktree add --detach ~/.assist/<repo>/worktrees/<slug>-<version> <commit>`, with `<version>` a short word such as `base`, and nowhere else, and add its path to `measurement worktrees` in `State`. With `--worktree`, run that `git worktree add` as a plain command from the task worktree's root, and run the other version's code from your script, which `cd`s into the measurement worktree; the measurement worktree has no install, so the script uses the task worktree's interpreter and environment by absolute path unless the dependencies differ between the versions (then install there as step 1.4 does, and say so in `## Measurement`). Fix the criteria only after the owner has seen the result (unattended: fix them yourself, and record the result and the criteria in `decisions`). Nothing from the measurement is committed unless the plan says so.

### Plan review

Before the owner sees the plan, start `assist:reviewer` with the gate `plan`, the plan file's path, the working tree's path, the task as the owner gave it, the round (1, or 2 for the one re-review), and, unattended, that its `approve` replaces the owner's. Revise the plan for each blocking finding, or note why not; review again at most once. Record the findings and your responses under `open findings` (ids `P<round>-<n>`).

Show the plan to the owner with a short section on what the review found and what changed, and change the plan until they approve it. Then set `phase: approved` and `approved`.

Unattended: only the plan reviewer's `approve` is the approval. After `changes` in round 1, revise and run round 2; after `changes` in round 2, stop. Do not change the plan after the approving round. Record `auto: plan approved by the plan reviewer, round <n>` in `decisions`, set `phase: approved` and `approved`, tell the owner the plan file's path in one line, and go on. 
## 3. Branch

1. Stop unless `git status --porcelain` is empty. Tell the owner which files are in the way: they commit, stash or ignore their own work first.
2. Without a worktree: find the default branch with `git symbolic-ref --short refs/remotes/origin/HEAD`; if that fails, `git remote set-head origin -a` and try again. If the current branch is the default branch, `git fetch` and branch from `origin/<default>`. Otherwise branch from the current branch, and tell the owner. Record `base` (the full sha you branched from) and `base branch`.
   With a worktree: `base` is already checked out. `git fetch`, and if `origin/<base branch>` has moved past `base`, tell the owner in one line; moving the base is their decision (unattended: keep it). If they move it: `git switch --detach origin/<base branch>`, record the new `base`, and run the baseline again. If `origin/<base branch>` does not exist (a branch that was never pushed), tell the owner: the pull request in step 6 needs it pushed.
3. Name the branch by the repository's convention; if it has none, `feat/<slug>` or `fix/<slug>`. Create it with `git switch -c <branch> <base>` (the sha), and record it in `State`.
4. Tell the owner: the implementer edits files and runs tests and git. Auto mode runs that without a prompt per step; accept-edits mode still asks for every test run and commit. Their deny and ask rules still apply to subagents.

## 4. Implementation

Start `assist:implementer` with: the plan file's path, the working tree's path, the base sha, the branch, the task `implement`, and both languages. Set `phase: implementation` and count the run in `implementer runs`.

- `blocked`: record it in `State` (`phase: stopped`), tell the owner the reason, and stop. Continue only from the owner's decision (also unattended), which goes into `decisions`.
- `implemented` or `fixed`: run the checks. (`updated` comes only from step 6.4.)

### Checks

- `git status --porcelain` is empty, and `git log --oneline <base>..HEAD` has the implementer's commits.
- Run the baseline's test and lint commands yourself. Every criterion's test passes, and nothing fails that passed in the baseline.
- The implementer's return has a red run for each criterion with an automated test.

If a check fails and it is the code, start the implementer with the task `fix` and the failure as finding `C<n>` with the output. If it is the environment, stop and tell the owner.

**Limit:** the implementer runs at most 4 times per task (the first run and 3 fixes, from the checks and the reviews of steps 4 and 5 together; the repository's own review in step 6.2 has its own limit, and base updates in step 6.4 are counted apart). When the limit is reached, stop and give the owner the open findings and the responses: they decide.

## 5. Review

Start `assist:reviewer` with the gate `implementation`: the plan file's path, the working tree's path, whether the task is unattended, the round, both languages, your check results, the implementer's `choices` and `uncertain`, the commits (`git log --format='%h %s%n%b' <base>..HEAD`), and the diff `git diff <base>...HEAD -- . ':(exclude)*.lock' ':(exclude)*-lock.json' ':(exclude)*-lock.yaml'` (exclude the repository's other lock and generated files too). From round 2 on, also the previous findings, the implementer's responses, and the diff since `reviewed`.

Before starting it, raise `round` by one and set `phase: review`. After it returns, set `reviewed` to `git rev-parse --short HEAD` and put the findings into `open findings`.

- `approve`: go to step 6.
- `changes`: if `round` is 2, stop and give the owner the open findings and the responses: they decide. Otherwise start the implementer with the task `fix` and the blocking findings, run the checks, and review again.

The reviewer may withdraw a finding after a `disagree`; a finding the owner closes in the session is a decision and is not raised again.

## 6. Pull request and ready for the owner

### 6.1 Pull request

Before the first push, run the base check of step 6.4.

Push the task branch: `git push -u origin <branch>`, and again after every later fix. Never push the default branch, never force-push. Open the pull request without asking (owner decision, 2026-11-20), and record it in `pull request` (with `pull request draft: no`: it opens ready), with the tool the repository uses and against `base branch`. Its description is in the repository's language: goal, criteria and how they are proven, assumptions, and anything the owner checks by hand. Unattended, it starts with a section, titled in the repository's language as "Decided without you", that lists every `auto` decision, so the owner's review starts there. Follow the repository's PR template if it has one. Never merge: merging is the owner's.

### 6.2 The repository's own review

If `repository review` is `-`, go to step 6.3. Otherwise set `phase: repository review` and run the review as that skill or document describes it, with the rules for every other agent in the ground rule "Roles". Before each review, raise the first number of `repository review runs` by one; after it, put its findings into `open findings`. On resume, continue from these and from `open findings`, not from a new first review. Between rounds, after a round's fixes are pushed and before the next review, run the base check of step 6.4. If a review finds nothing to fix and nothing to ask, go to step 6.3.

- **Fixes** go through the implementer, never you, even where the repository's process says the author fixes: one run per review round with the task `fix` and all of that round's findings to fix, as `PRR<round>-<n>`, the follow-up notes the process asks to record in the repository, and both languages. Count each run, including one for a failed check, in the second number of `repository review runs`. Then run the checks of step 4 and push. When a fix changes what the pull request claims or measured, update its description.
- **Limit:** these runs count in `repository review runs`, not in `implementer runs`. The number of reviews is the repository process's own limit, or 2 if it names none. Per round, at most one more implementer run for a failed check (`C<n>`); if the checks still fail, stop and give the owner the open findings and the link to the pull request. When the last review is done, follow the process's own ending (such as: fix the cheap findings, record the rest as follow-ups) and stop only for what it leaves to the owner.
- **Questions to the owner:** where the process asks the owner, an attended run asks once per round, before that round's fix run, and records the answers in `decisions`. Unattended, do not ask in the session: first make every fix and review the process allows, then collect its questions. Where the process names a fallback that needs no answer (such as recording a long measurement as a follow-up instead of running it), take it as `auto` and add it to the "Decided without you" section. Set `phase: stopped` with `stopped` as `repository review: <the remaining questions>`. Add them with your recommendation to the pull request description, under a section titled in the repository's language as "Open questions", give the owner the report of step 6.3 with the questions first, and end. These are the decisions the repository keeps for its owner, and the pull request is already open. On resume, the answers go into `decisions`; the fixes they call for are one implementer run, counted in `repository review runs`, and get one more review if the review limit allows.
- **Draft while questions are open:** before you ask the owner (attended) or stop (unattended), convert the pull request to draft with the repository's tool (on GitHub, `gh pr ready <pull request> --undo`) and set `pull request draft: yes`, so it cannot be merged with a question unanswered. Say so where you ask, in the report, and in the "Open questions" section. Once the answers' fixes are pushed and the last review round leaves nothing to the owner, mark it ready (`gh pr ready <pull request>`) and set `pull request draft: no` before step 6.3. If questions remain, it stays a draft.
- Where the repository's process says to push only what the owner asked for, the owner's decision (2026-11-12) that the task branch is pushed without asking applies.

### 6.3 Ready for the owner

Unless the task stopped in step 6.2, first run the base check of step 6.4, then set `phase: done` and `done`. Give the owner:

1. Criterion → proof (test name, or the manual check to run).
2. The reviewer's "Where to look".
3. The implementer's choices and uncertainties, and the non-blocking findings (the repository review's too), one line each.
4. The link to the pull request, and whether it is a draft (step 6.2).
5. Every worktree the task made (from `git worktree list`: the task's own, `~/.assist/<repo>/worktrees/<slug>`, and its measurement worktrees, `<slug>-<version>` beside it), and that once the pull request is merged, telling you so in this session, or running `/assist:task` with the plan file in a new session started in the main checkout, cleans them up with step 7.
6. Whether the base branch moved, and what step 6.4 did about it, in one line.

### 6.4 The base branch moved

Other pull requests of the same repository get merged while this one is open, and you cannot see it happen. So you check at fixed points, always between implementer runs, never during one: before the first push (6.1), between the rounds of the repository's review (6.2), before reporting (6.3), on resume (step 0), and whenever the owner says the base moved or the pull request conflicts.

**The base check,** each a plain command from the root:

1. `git fetch`
2. `git rev-parse origin/<base branch>`, then `git merge-base --is-ancestor <sha> <branch> && echo contained || echo new`. If the sha equals `base` or is `contained`, nothing moved: go back to where you came from. Otherwise use this sha from now on, never the name again: a parallel session's fetch can move `origin/<base branch>`, which every worktree shares.
3. `git merge-tree --write-tree --name-only --no-messages <branch> <sha> || echo "conflict or error"`. Only a tree id: a clean merge. File names after the tree id: a conflict in those files. No tree id: an error; stop and tell the owner the output.
4. Only if the plan has `## Measurement`: `git diff --name-only <base> <sha> -- <paths>`, with the paths the task's diff touches (`git diff --name-only <base>...<branch>`) and the paths the measurement names. This misses shared code that neither names; say so in `## Measurement` the first time.

An update is needed when step 3 shows a conflict or step 4 lists files. Otherwise the base moved cleanly outside what the task measured: the owner's merge brings it in and CI checks the combination; note it for the report and go back.

**The update:**

`<n>` below is the first number of `base updates` plus one.

1. Set `update from: <current phase> to <sha>, measure again: yes | no` (yes when step 4 of the base check listed files) and `phase: base update`.
2. Start the implementer with the task `update`, the sha, the plan file's path, the working tree's path, the Bash rules with a worktree, and both languages. Count the run in the second number of `base updates`. It merges the sha into the branch (never a rebase), resolves conflicts by the repository's conventions, and commits the merge.
3. On `blocked`, stop. Otherwise check `git merge-base --is-ancestor <sha> <branch> && echo merged || echo "not merged"`: not merged, stop; merged, set `base` to the sha.
4. Run the checks of step 4. If they fail because of the task's code against the new base, one implementer run `fix` with the failure as `C<n>`; if they still fail, stop. If the failing tests are outside the task's diff and the merge resolution did not touch them, the base branch itself may be broken: stop and tell the owner which tests.
5. Read `git show --remerge-diff <merge sha>` yourself (the merge commit from the implementer's `commits`). When every conflicted file is a non-code file (a log, changelog or other document) and both sides were kept, no review: one line in the report. Renumbering a numbered entry to the next free number counts as keeping both sides. Otherwise start `assist:reviewer` with the gate `implementation`, the round `update <n>`, the plan file's path, the working tree's path, both languages, and the remerge diff; it reviews only the resolution, and the round does not count in `round`. Put its findings into `open findings`. On `changes`: one implementer run `fix` with the findings, then the checks, no new review; if they fail, stop.
6. Measurement, if `measure again: yes`: run the measurement again on the new base. A before-and-after comparison gets a new measurement worktree at the new base (`<slug>-base2`, then `-base3`), added to `measurement worktrees`; the old one stays as it is. Attended, show the owner the result before going on. Unattended: if the numbers still meet the criteria, update `## Measurement` (and the pull request description, if there is one) and record it as `auto`; if not, stop. A run longer than the repository's process allows follows that process, as in step 6.2.
7. If `pull request` is set: push, and add one line to its description: the base merged and what the resolution changed. Unattended, each resolution that was a choice, not keeping both sides, is recorded in `decisions` as `auto` and goes under "Decided without you". Without a pull request yet, step 6.1 pushes and writes this into the description it opens.
8. Raise the first number of `base updates`, set `phase` back to the phase in `update from`, set `update from: -`, and continue where the check was made: from `review`, that is the push in step 6.1, not a new review.

Every implementer run in this step counts in `base updates`, not in `implementer runs`. There is no limit on updates: each comes from a merge the owner made.

On resume at `phase: base update`: if `git status` shows a merge in progress, give the same `update` task to the implementer again; if the sha in `update from` is not yet on `branch`, continue from point 2; otherwise from point 3.

## 7. Clean up after the merge

Run this when the owner tells you the pull request is merged, or on resume when step 0 finds it merged. Remove nothing until the merge is verified. Something already removed (by an interrupted clean-up or by the owner) is skipped, not an error.

1. Check `pull request` with the tool the repository uses (on GitHub, `gh pr view <pull request> --json state,headRefOid`; a plan file without the field uses `<branch>`). It must be merged (whether or not it was ever a draft), and the local `branch`, if it still exists, must be its head or an ancestor of it (on GitHub: `git fetch origin <headRefOid>`, then `git merge-base --is-ancestor <branch> <headRefOid>`; branches are shared by all worktrees). Otherwise tell the owner what you found and stop: nothing is removed.
2. Get the session to `repository`. If the current directory is already in it, go on. If it is in `worktree`, use the `ExitWorktree` tool with `keep` (it cannot remove a worktree entered by `path`); if that reports no active worktree session, the session started in the worktree and cannot leave it: tell the owner to run `/assist:task` with the plan file in a new session started in the main checkout, and stop.
   Without a task worktree, if `branch` is checked out in the owner's checkout and `git status --porcelain` is empty, `git switch <base branch>`; with files in the way, tell the owner which and stop; with another branch checked out, leave it.
3. From the main checkout, `git worktree remove <path>` for the task worktree and for each path in `measurement worktrees`, and only those: a path that only looks like `<slug>-<version>` may be another task's. It deletes their ignored files too, such as the copied `.env`, and refuses a worktree with untracked or changed files: never add `--force`; tell the owner which worktree it refused and leave it.
4. Unless the task worktree was left in step 3 (the branch is still checked out there), `git branch -D <branch>`: step 1 showed that everything on it is in the merged pull request, and `-D` is needed because a squash or rebase merge leaves its commits outside `base branch`. Never delete the remote branch.
5. Tell the owner in one line what was removed, and what was left and why. If everything is gone, set `phase: cleaned`; otherwise leave `phase` as it is, so that running `/assist:task` with the plan file again finishes the clean-up. The plan file stays.
