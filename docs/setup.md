# Setup

How to start a project with the factory or onboard an existing repository, keep its factory definitions current and renew its protections.

Run the commands from the factory repository's root.

## Starting a new project

**Requirements on the host:**
- A Docker engine with the `docker` CLI. Tested on Rancher Desktop with dockerd (moby), not its containerd option. Another runtime, such as Docker Desktop, OrbStack or Colima, should work but must first pass `scripts/exit-check.sh`: the firewall needs iptables and ipset inside the container, and the token mount relies on how the runtime shares host files (the container's user must read the owner's 0600 token file, read-only, and see a renamed file within a second).
- the devcontainer CLI
- `gh`, logged in as the repository owner, with the `project` scope
- the 1Password CLI `op`
- `git`, `jq`, `openssl` and `curl`

1. **Create the repository:** create an empty public repository on GitHub and clone it next to this one.
2. **Install the GitHub App on it:** in the App's settings (**Install App**), add the repository to the installation. The App is created once, for all projects: Contents, Issues and Pull requests read and write, Metadata read, nothing else, webhook off, installable only on your account; its private key is the 1Password document `nvipero-factory-orchestrator-key` in the vault `Agent Factory`.
3. **Copy the template and push the first commit:**
   ```sh
   rsync -a templates/project/ ../<repo-name>/
   rsync -a --delete --exclude README.md --exclude config.yaml skills agents commands templates/project/.factory/ ../<repo-name>/.factory/
   cd ../<repo-name> && git add -A && git commit -m "chore: initialize project from factory template" && git push -u origin main
   ```
   Before that commit, set `components` in the new repository's `.factory/config.yaml` ([components](architecture.md#components)): the frontend's `host` is the deployment target below. **A project with a Supabase backend:** also uncomment the `db` and `functions` components, and in the new repository run `supabase init` with the image's CLI version and copy in the image's lock:
   ```sh
   npx -y "supabase@$(sed -nE 's/^ARG SUPABASE_VERSION=//p' .devcontainer/Dockerfile)" init
   cp .devcontainer/supabase.lock supabase/supabase.lock
   ```
   `supabase init` writes `supabase/config.toml`, which the implementer may then change, and `supabase/.gitignore`, which stays yours. `supabase/supabase.lock` pins the local stack's service versions for the acceptance tests ([gates](gates.md)) and is yours too: the image holds exactly those services, and the exit check fails when it differs from `.devcontainer/supabase.lock`.
4. **Apply the GitHub setup from this repo.** Run the ruleset after the first push, because it blocks direct pushes to `main`:
   ```sh
   scripts/setup-github.sh ruleset <owner>/<repo-name>
   scripts/setup-github.sh interaction-limit <owner>/<repo-name>
   scripts/setup-github.sh secret-scanning <owner>/<repo-name>
   scripts/setup-github.sh actions <owner>/<repo-name>
   scripts/setup-github.sh code-scanning <owner>/<repo-name>
   scripts/setup-github.sh labels <owner>/<repo-name>
   scripts/setup-github.sh board <owner>/<repo-name>
   ```
   Then turn on the dependency graph by hand (no API): **Settings → Advanced Security → Dependency graph → Enable**. The dependency review gate needs it, and `up.sh` checks it.
   Then the deployment target, the frontend component's `host` in `.factory/config.yaml`: `vercel` or `cloudflare`. Do these steps yourself, so nobody else sees the secrets, and set only the chosen target's secrets: `exit-check.sh` expects exactly those (plus `SUPABASE_ACCESS_TOKEN` in both for a Supabase project, below). When switching targets, delete the other target's secrets from both environments.

   **`vercel`.** Do not connect Vercel's Git integration, and skip its "Onboard your agent" offer: the pipeline deploys, the agents never touch Vercel.
   ```sh
   mkdir -p /tmp/vercel-link && cd /tmp/vercel-link
   npx vercel@64.3.1 login
   npx vercel@64.3.1 project create <repo-name>
   npx vercel@64.3.1 link --yes --project <repo-name> && cat .vercel/project.json   # orgId, projectId: keep both in 1Password
   # Vercel makes a project's first deployment its production one, even when a preview
   # is asked for. A placeholder holds that place until the first merge deploys main.
   mkdir -p .vercel/output/static && printf '{"version":3}\n' > .vercel/output/config.json
   printf '<!doctype html><meta charset="utf-8"><title>Not deployed yet</title><p>Production appears here after the first merge to main.</p>\n' > .vercel/output/static/index.html
   npx vercel@64.3.1 deploy --prebuilt --prod
   npx vercel@64.3.1 logout && cd / && rm -rf /tmp/vercel-link
   ```
   Name the Vercel project exactly like the repository, in lowercase letters, digits and hyphens: the `vercel` target script (`.github/scripts/deploy/vercel.sh`) derives the production address from the repository's name. Create a token at vercel.com/account/settings/tokens, scoped to that project only, and store it in 1Password. Vercel has no narrower scope, so the same token serves both environments. Then:
   ```sh
   cd <factory>                # this repository's root: setup-github.sh is here
   repo=<owner>/<repo-name>
   for env in preview production; do
     scripts/setup-github.sh $env-env $repo
     gh secret set VERCEL_TOKEN --env $env --repo $repo
     gh secret set VERCEL_ORG_ID --env $env --repo $repo
     gh secret set VERCEL_PROJECT_ID --env $env --repo $repo
   done
   ```

   **`cloudflare`.** Do not connect Cloudflare's Git integration (Workers Builds): the pipeline deploys. The Worker is named exactly like the repository, in lowercase letters, digits and hyphens: the `cloudflare` target script (`.github/scripts/deploy/cloudflare.sh`) derives it from the repository's name. Create the Worker under your own login, because creating one needs more than the pipeline's token may do; its placeholder is production until the first merge:
   ```sh
   repo=<repo-name>   # the Worker's name
   mkdir -p /tmp/cf-worker/public && cd /tmp/cf-worker
   printf '<!doctype html><meta charset="utf-8"><title>Not deployed yet</title><p>Production appears here after the first merge to main.</p>\n' > public/index.html
   printf '{"name":"%s","compatibility_date":"2026-10-01","workers_dev":true,"preview_urls":true,"assets":{"directory":"./public"}}\n' "$repo" > wrangler.jsonc
   npx wrangler@4.152.0 login
   npx wrangler@4.152.0 deploy
   npx wrangler@4.152.0 logout && cd / && rm -rf /tmp/cf-worker
   ```
   Then, in the Cloudflare dashboard:
   - Create an account-owned API token with the **Editor** role on that one Worker ([roles and permissions](https://developers.cloudflare.com/workers/authorization/)), and store it and the account ID in 1Password. The same token serves both environments.
   - Put the Worker's Previews behind Cloudflare Access, allowing only your own email, and leave production public ([workers.dev and Access](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/)). The first time, this sets up a Zero Trust organisation.

   Then:
   ```sh
   cd <factory>                # this repository's root: setup-github.sh is here
   repo=<owner>/<repo-name>
   for env in preview production; do
     scripts/setup-github.sh $env-env $repo
     gh secret set CLOUDFLARE_API_TOKEN --env $env --repo $repo
     gh secret set CLOUDFLARE_ACCOUNT_ID --env $env --repo $repo
   done
   ```
   **A project with a Supabase backend** also needs its production and staging Supabase projects: [Supabase projects](#supabase-projects).
5. **Finish the board in the GitHub UI.** Open the project, then **⋯ → Workflows**. Neither of these steps has an API:
   - **Auto-add to project:** select the repository, set the filter to `is:issue`, and turn it on. The board shows issues only, because a story is an issue and its PR is linked to it. All six saved views also filter on `is:issue`.
   - **Turn off the workflows that change the Status field:** "Item added to project", "Item closed", "Pull request linked to issue", "Pull request merged" and "Auto-close issue". The factory uses labels as status, so a second status that GitHub changes by itself would be misleading.
   - Keep "Auto-add to project" and "Auto-add sub-issues to project" on.
6. **Start the container:** `cd ../<repo-name> && scripts/up.sh`.
   - The first time, log in to Claude Code inside the container with `claude`, then `/login`. The login is stored in the project's Claude volume.
   - To stop the container, run `scripts/up.sh stop`.
   - **The workspace is never deleted automatically.** If `up.sh` stops because the workspace is incomplete or ambiguous (files without `.git`, or a `.git` whose `HEAD` does not resolve), run `scripts/up.sh reset-workspace`. It works in this order:
     1. Shows the workspace content, read-only: current `HEAD`, local branches, commits on no remote branch, stashes, and uncommitted, untracked and ignored files.
     2. Asks you to type the repository name. A wrong name, or no terminal, changes nothing.
     3. Stops the container.
     4. Copies the workspace to an archive volume `<repo>-workspace-archive-<timestamp>`, and checks paths, modes, owners, symlinks and file contents.
     5. Only then replaces the workspace with a fresh clone.

     Nothing is deleted: the archive stays until you remove it with `docker volume rm`. An archive is complete only if it contains the file `.factory-archive-complete`, which is written after the copy has been checked. An interrupted or failed copy removes its own incomplete archive.

**The factory repository itself** gets the same `ruleset`, `interaction-limit`, `secret-scanning` and `actions` setup. The exit check verifies both repositories.

## Onboarding an existing repository

An existing repository goes through the steps of [a new project](#starting-a-new-project) with these differences. Its onboarding is your pull request, because merging it is the repository's first deploy through the pipeline. In its clone, work on a branch such as `chore/onboard-factory`.

1. **Its own instructions and docs, before the copy.** The template replaces `CLAUDE.md` (`.gitignore` is kept, below), and no role may change a document outside its paths (the template's `CLAUDE.md` lists them). In the repository's clone, move its `CLAUDE.md` and its docs that no role owns into `docs/onboarding/`:
   ```sh
   mkdir -p docs/onboarding && git mv CLAUDE.md docs/onboarding/instructions.md   # not CLAUDE.md: Claude Code would load it as instructions
   git mv docs/<name>.md docs/onboarding/   # each document no role owns
   ```
   `docs/onboarding/` is frozen material, never kept current, and it stays: in the first `/factory:context`, point the researcher to it, and the principles and constraints it holds go into `docs/product-context.md` with `(material: docs/onboarding/...)` tags. A backlog document becomes issues on the board. Architecture notes that are not product context stay there as history. `README.md` is not in the template but is yours: remove what the factory replaces (manual deploy steps) and fix its links to the moved docs.
2. **Copy the template, keeping `.gitignore`,** from this repository's root:
   ```sh
   rsync -a --exclude .gitignore --exclude .gitkeep templates/project/ ../<repo-name>/
   rsync -a --delete templates/project/.github/ ../<repo-name>/.github/
   rsync -a --delete --exclude README.md --exclude config.yaml skills agents commands templates/project/.factory/ ../<repo-name>/.factory/
   ```
   Add the template's `.gitignore` lines that the repository's lacks, and keep its own: an `.env` file with real keys must stay ignored. The repository's `.github/` is replaced whole (the exit check fails on any workflow the template lacks), and its old checks are the `tests` gate's now. The guards reject any change to an existing top-level `scripts/` ([gates](gates.md)). Set `components` in `.factory/config.yaml` as for a new project, and declare the public values the frontend reads at build time other than Supabase's, with their repository variables ([build variables](#build-variables)). Remove the repository's other variables: every value is printed in the public `tests` log.
3. **Meet the gates in the same pull request.** `tests` runs its fixed commands from the PR's head ([gates](gates.md#required-checks)): an npm lockfile, the type check (every TypeScript file under `src/` and `tests/unit/` in a project that `tsc -b` checks), Vitest with a unit test, `tests/acceptance/` as its own npm package with a Playwright test, and the build. With an existing `supabase/`, skip `supabase init`, copy `.devcontainer/supabase.lock` to `supabase/supabase.lock`, and make `supabase/config.toml` work with the image's CLI version: the local stack and the deploy both read it. Without a `supabase/.gitignore`, add one that ignores `.temp/`, `.branches/` and `.env*` ([security](security.md)). `supabase/seed.sql` runs in staging on every preview, so it holds no real data.
4. **GitHub setup before you open the PR**, as step 4 of a new project. Turn on the dependency graph by hand: an existing repository has it off, and `dependency-review` errors without it. Secret scanning and CodeQL scan the existing history and code: read their alerts once.
5. **An existing deployment target.**
   - `cloudflare`: if the Worker named like the repository exists, do not create it. Turn off any Workers Builds or Pages Git integration that deploys the repository. If users reach the app at another origin (a Pages domain, a custom domain), move them only after the merge has deployed the app to the Worker and it works there: push subscriptions and OAuth redirect URLs are tied to the origin, so users subscribe again and the provider's redirect URLs change.
   - `vercel`: use the existing project named like the repository, and disconnect its Git integration. Skip `project create` and the placeholder deploy, which would replace production: run only `link` for the two ids, then the token and secrets as for a new project.
6. **Existing Supabase projects.** The pipeline becomes the only thing that deploys them. For each existing project, turn off Supabase's own GitHub integration (its "Deploy to production" applies migrations and functions on merge, and its branching makes a branch per PR) and any other CI or script that deploys to it, then set its token, secret and variables as in [Supabase projects](#supabase-projects).
   - **Production**, before the merge, with the `sb` helper from [Supabase projects](#supabase-projects): `sb migration list --remote="$ref"` matches `supabase/migrations/` (repair the history by hand otherwise, because `db push` applies whatever is missing); `sb functions list --remote="$ref"` matches `supabase/functions/` (the deploy's `--prune` deletes the rest); every function secret the deploy checks is set; and you have a data dump.
   - **Staging** serves only if it can become the factory's staging: every preview wipes it (user schemas dropped, `auth` truncated, functions pruned), and every PR's code runs there before review. Export what you want to keep, replace its function secrets and Vault values with test values, add the preview addresses to its redirect URLs, and make sure nothing else relies on it. Otherwise create a new staging project and leave the old one paused.
   - A project that does not exist yet is created as for a new project.
7. **Merge the onboarding PR with the ruleset bypass.** `guards`, `preview-deploy` and `production-deploy` run `main`'s definitions, which `main` gets only with this merge: `guards` never reports and no preview is made. `dependency-review` may list every dependency as new after a change of package manager. Merge when `tests` has passed, you have read `dependency-review`'s list (a high-severity finding fixed or knowingly accepted), `git status --ignored` shows the `.env` files ignored, and steps 5 and 6 above are done. The merge runs `tests` on `main` and then `production-deploy`: migrations, functions and the frontend reach production without a preview before.
8. **Before the first `up.sh`**, switch the host clone to `main` and pull (`up.sh` starts only from a clean `main` equal to `origin/main`), and remove ignored files from the folders the container mounts (`.factory/`, `.claude/`, `.github/`, `.devcontainer/`), such as a `.claude/settings.local.json` from your own sessions: they are mounted whole, and `up.sh` refuses to start while one is there (a `.DS_Store` is allowed). Then the board and the container as steps 5 and 6 of a new project, and `/factory:context` with `docs/onboarding/` as material.

## Supabase projects

For a project with components on host `supabase`, `production-deploy` deploys them to a production Supabase project, and `preview-deploy` deploys each PR's to a shared staging project, both before the frontend ([gates](gates.md)). The free plan allows two active projects, so these two use them; another Supabase project needs one of them paused or another account. Do these steps yourself before the first merge that has Supabase components on `main`, and before syncing a factory change that adds staging to an existing project: without staging, a Supabase project's previews fail and lose their frontend too.

Do steps 1 to 3 once for production and once for staging (`env=production` and `env=preview` below).

1. In the Supabase dashboard, create the project. Note its reference (the `<ref>` in `https://<ref>.supabase.co`, under **Project Settings → General**) and its publishable key (**Project Settings → API Keys**).
2. Create an access token (**Account → Access Tokens**) scoped to that project only, with these permissions (the CLI's names): `projects_read`, `branching_production_read`, `database_write`, `database_pooling_config_read`, `edge_functions_read`, `edge_functions_write`, `edge_functions_secrets_read`. No database password is needed: the CLI logs in through the token and the shared pooler, because GitHub's runners have no IPv6. Store the token in 1Password.
3. Set the secret and the two variables. The variables are public values that end up in the frontend's bundle; `gh secret set` asks for the token and shows nothing:
   ```sh
   repo=<owner>/<repo-name>
   ref=<project reference>     # from step 1
   key=<publishable key>       # from step 1, sb_publishable_...
   env=production              # or preview, for the staging project
   prefix=VITE_                # or STAGING_, for the staging project
   gh secret set SUPABASE_ACCESS_TOKEN --env "$env" --repo "$repo"
   gh variable set "${prefix}SUPABASE_URL" --repo "$repo" --body "https://$ref.supabase.co"
   gh variable set "${prefix}SUPABASE_PUBLISHABLE_KEY" --repo "$repo" --body "$key"
   ```
4. What the pipeline never sets, before the merge that needs it:
   - **Function secrets** (API keys, OAuth secrets). A deploy fails, naming them, while a secret a function reads by name is missing; for a name the code reads with a default and does not need, set any value. In the project's clone, with your own Supabase login (`login` opens the browser). A command that changes the project needs `--yes` when it cannot ask, for example run through Claude Code's `!`:
     ```sh
     ref=<project reference>     # from step 1
     sb() { npx -y "supabase@$(sed -nE 's/^ARG SUPABASE_VERSION=//p' .devcontainer/Dockerfile)" "$@"; }
     sb login
     sb secrets set --yes --remote="$ref" NAME=value   # one NAME=value per secret the deploy named
     sb secrets list --remote="$ref"
     ```
   - **Vault secrets** that migrations read: in the dashboard's SQL editor, `select vault.create_secret('<value>', '<name>');`.
   - **Auth settings** (site URL, redirect URLs, providers, sign-ups): in the dashboard. `supabase/config.toml` applies only to the local stack. In staging, add the preview addresses as redirect URLs: `https://<owner>-<repo>-pr-*.vercel.app/**` on `vercel`, `https://pr-*-<repo>.<subdomain>.workers.dev/**` on `cloudflare`.
   - **An app that signs in only through an OAuth provider:** a new hosted project accepts email sign-ups, so anyone with the public key can create a user by email, whatever the app shows. In production's and staging's dashboards, either turn off the Email provider (**Authentication → Sign In / Providers**; sign-in through the OAuth provider stays) or turn off **Allow new users to sign up** (Supabase: "only existing users can sign in", so a new user through the provider is turned away too: a product decision). A staging reset does not change these. The acceptance tests need email sign-up only in the local stack, where `supabase/config.toml` keeps it on.
   - **Staging is for test values only.** Previews run every PR's code there before review, so its function secrets are test values, never production's keys, and it holds no real data: every preview wipes it, sign-ups included. Any PR's migrations can read and change its Vault, so whatever you set there is a test value too (whether a reset keeps it is checked in [#60](https://github.com/nvipero/agentic-sdlc/issues/60)'s pilot).
   - A function created by hand in the dashboard is deleted by the next deploy (`--prune`): functions come only from `main`. When `main` has no function left, the CLI deploys and deletes nothing, so the last ones stay until you delete them (`sb functions delete --remote="$ref" <name>`).

**When a Supabase deploy fails**, the job stops before the frontend, and production's frontend (or the PR's preview) stays as it was. For staging, the same cases apply with a re-run of the `preview-deploy` run; a failed reset needs no recovery, because the next preview resets staging again:

- **A check fails** (the build's address, a missing secret): nothing has changed. Set the secret, then **Re-run all jobs** on the `production-deploy` run. For the build's address, fix the variable and re-run all jobs of `main`'s `tests` run instead: the build is made there, and a `production-deploy` re-run would reuse the old one. The same applies to the warning that the build has no Supabase address, once the app uses Supabase.
- **A migration fails:** the migrations before it in the same push are applied; the failed one is rolled back (each file runs in one transaction, except statements PostgreSQL refuses in one, such as `create index concurrently`). Functions are not deployed. A later migration does not get past it, because the failed file runs first again on every deploy. Change the failed file in a PR (it was never applied, so this is safe; the guards ask for `migration-approved`), or add a data fix whose timestamp is between the last applied migration and the failed one. Use `supabase migration repair` only by hand, when the history itself is wrong.
- **Migrations out of order** (a PR merged with an older timestamp than one already applied): `db push` refuses. Rename the file in a PR (`migration-approved`), or push it once by hand with `--include-all`.
- **A function deploy fails:** migrations are applied and some functions may be updated. Re-run the job.
- **The project is paused** (a free project pauses after a week without database activity, staging most likely): the deploy says so before any change. Restore it in the dashboard, then re-run.
- **Data lost to a migration:** there are no down migrations, and the free plan has no backups ([backups](https://supabase.com/docs/guides/platform/backups): daily backups start with Pro). Before a merge with a risky migration, export the data yourself with `sb db dump --remote="$ref" --data-only -f ~/Downloads/$ref-data.sql` (outside the repository); the pipeline does not, because the dump would be personal data in a workflow artifact.

## Build variables

Public values the frontend reads at build time, other than Supabase's address and key, such as an OAuth client ID or a web push public key ([architecture](architecture.md#build-variables)). They end up in the bundle, so never put a secret in one. The step that picks them prints every repository variable's value in the `tests` log, which is public, so the repository holds no other variables; the exit check fails on any other. Before the merge that needs a value:

1. Declare its name in `.factory/config.yaml` (`build: { variables: [VITE_GOOGLE_CLIENT_ID] }`), in your own PR.
2. Set production's and staging's values as repository variables. Staging's name starts with `STAGING_` instead of `VITE_`:
   ```sh
   repo=<owner>/<repo-name>
   gh variable set VITE_GOOGLE_CLIENT_ID --repo "$repo" --body "<production's value>"
   gh variable set STAGING_GOOGLE_CLIENT_ID --repo "$repo" --body "<staging's value>"
   ```

A declared variable that is not set fails `main`'s `tests` run, so production never ships without it: set it, then **Re-run all jobs** on that run. On a PR it only warns. An implementer who needs a new value names it under its uncertainties, and the code reviewer lists an undeclared name in "Where to look".

## Updating a project's factory definitions

A project's `.factory/` is a copy of this repository's `skills/`, `agents/` and `commands/`, plus the template's `.factory/`. After a change here, copy it into the project on a branch, open a PR there, merge it, and pull the project's host clone:

```sh
rsync -a --delete --exclude README.md --exclude config.yaml skills agents commands templates/project/.factory/ ../<repo-name>/.factory/
```

Claude Code loads the plugin when a session starts, so after the PR is merged and the host clone pulled, start a new session (`scripts/up.sh claude`) before the next `/factory:run`.

`README.md` files are left out, because every Markdown file in a plugin's `agents/` or `commands/` loads as an agent or a command. `config.yaml` is left out too: a new project gets it from the template copy, and after that it belongs to the project. Bring template changes to it by hand in the same PR. Changes to `.devcontainer/`, `CLAUDE.md` or `scripts/up.sh` are copied from `templates/project/` the same way. When `.devcontainer/supabase.lock` changes (a new `SUPABASE_VERSION`), a project with Supabase components also copies it to `supabase/supabase.lock` in the same PR, or its stack does not start. `.github/` is copied with `rsync -a --delete templates/project/.github/ ../<repo-name>/.github/`, so a file the template no longer has goes too; `scripts/exit-check.sh` fails on any workflow or script on `main` that the template does not have. A label added to `setup-github.sh labels` reaches the project when you run `scripts/setup-github.sh labels <owner>/<repo-name>` again.

## Using the roles in an existing repository

The `assist` plugin (`plugins/assist/`) brings the roles to a repository that is not a factory project, without the pipeline: `/assist:task [--worktree] [--unattended] <issue, description or plan file>` researches and writes a plan that a reviewer checks before you see it, and after your approval (or only the reviewer's, [unattended](#unattended)) an implementer writes tests first and the code, and a reviewer in its own context checks the diff against the plan. It ends with the task branch pushed and its pull request open for you to read; it never merges. If the repository's own instructions or skills call for a review of a pull request after it is opened, the command runs that review and has the implementer fix its findings before it reports the task done, with its own review limit, counted apart from the implementer's run limit. While that review leaves questions to you, the pull request is a draft, so it is not merged with a question unanswered; it is marked ready once the answers' fixes pass the review. The repository's own `CLAUDE.md`, README, test commands and CI are the contract, and nothing of the factory's is written into it: the approved plan and the run's state live in `~/.assist/<repo>/<slug>.md`, and `/assist:task` with that file resumes an interrupted run.

It runs on the host with your permissions, without the container, guards or gates ([risks](risks.md#assist-plugin)). Use it only in repositories where agent use is agreed.

Start an assist session without your claude.ai connectors (Gmail, calendar, notes and the like), which no role needs and which would let the session act in your name in those services:

```sh
ENABLE_CLAUDEAI_MCP_SERVERS=false claude
```

MCP servers you configured yourself, such as a tracker the runs read and update, stay. `--strict-mcp-config` would remove those too. If the session still has connectors, the command tells you, and an unattended run records it in the pull request.

Install it once at user scope, from the host clone of this repository:

```sh
claude plugin marketplace add ~/Personal/github/agentic-sdlc
claude plugin install assist@agentic-sdlc --scope user
```

Then let sessions in any repository read and write the plan files without a prompt each time (this merges into your user settings and keeps what is there):

```sh
mkdir -p ~/.assist
tmp="$(mktemp)" && jq --arg dir "$HOME/.assist" '.permissions.additionalDirectories = ((.permissions.additionalDirectories // []) + [$dir] | unique)' ~/.claude/settings.json > "$tmp" && mv "$tmp" ~/.claude/settings.json
```

The session pushes and fetches on its own, so git must not stop for a prompt. If your git reaches GitHub over SSH with a key that needs unlocking (such as a 1Password key behind a fingerprint), a run waits on that prompt while you are away. Route git in Claude Code sessions over HTTPS with `gh`'s token instead; your own terminal keeps SSH. This needs `gh auth login` with the `repo` and `workflow` scopes, and the setting takes effect in new sessions:

```sh
gh auth setup-git
tmp="$(mktemp)" && jq '.env = ((.env // {}) + {"GIT_CONFIG_COUNT": "2", "GIT_CONFIG_KEY_0": "url.https://github.com/.insteadOf", "GIT_CONFIG_VALUE_0": "git@github.com:", "GIT_CONFIG_KEY_1": "url.https://github.com/.insteadOf", "GIT_CONFIG_VALUE_1": "ssh://git@github.com/"})' ~/.claude/settings.json > "$tmp" && mv "$tmp" ~/.claude/settings.json
```

The plugin loads in place from the clone, so it is whatever the clone has checked out: a change takes effect at the next session start (or `/reload-plugins`) after you pull, and switching branches in the clone switches the plugin too. The marketplace is registered by absolute path: if the clone moves, run `claude plugin marketplace remove agentic-sdlc` and the two install commands above again.

The implementer edits files and runs tests and git. Auto mode runs that without a prompt per step; accept-edits mode still asks for every test run and commit. Your deny and ask rules still apply to the subagents. In auto mode the session pushes the task branch without asking; the changes reach the default branch only through a pull request you merge. Plugin agents cannot set their own permission mode, hooks or MCP servers.

### Several tasks in parallel

`/assist:task --worktree <issue or description>` runs the task in its own git worktree, `~/.assist/<repo>/worktrees/<slug>`, instead of in your checkout. Start one session per task in the repository's main checkout; your own checkout stays free and its uncommitted work does not matter. The worktree branches from the same place as without the option (`origin/<default>`, or your current branch), and the task branch is created there after the plan is approved.

- Claude Code asks you once per task (and on resume) to approve switching into the worktree, because it is outside the repository. Permission rules cannot silence that prompt.
- A worktree has no ignored files and no installed dependencies. The command runs the repository's frozen install, and copies the ignored files listed in the repository's `.worktreeinclude` or in your own `~/.assist/<repo>/worktreeinclude` (gitignore syntax, for example `.env`). When a baseline needs a file that is not listed, you copy it into the worktree and the command asks whether to add it to your list for later tasks.
- Tasks whose tests use shared resources (fixed ports, a local database, Docker containers) can collide when they run at the same time. The command cannot detect that; run such tasks one after another.
- Tasks that change the same files conflict once one of their pull requests is merged. A session checks whether its base branch has moved before its first push, between review rounds, before it reports, and on resume; it cannot see a merge happen, so after you merge one, tell the other sessions (or resume them with their plan files). When the merge would conflict, or touches what the task measured, it merges the base branch into the task branch (never a rebase or force-push), resolves the conflicts by the repository's conventions, runs the checks again, and in the second case runs the measurement again.
- After you merge, tell the session the pull request is merged (or run `/assist:task` with the plan file in a new session started in the main checkout). It checks the merge on GitHub, returns the session to the main checkout, and removes the task worktree, the measurement worktrees a comparison of code versions added beside it (`<slug>-<version>`, with or without `--worktree`) and the task branch. Without `--worktree` it switches your checkout back to the base branch instead. It removes nothing while the pull request is unmerged, nor a worktree with untracked or changed files: it tells you what it left. A task you abandon, or a worktree it left, is yours to remove from the main checkout: `git worktree remove <path>` and `git branch -D <branch>`.
- `/clear` does not leave the worktree. A new `/assist:task` started there stops; start it in a new session in the main checkout.

### Unattended

`/assist:task --unattended <issue or description>` runs to an open pull request without asking you anything after the start. The plan reviewer's approval replaces yours; wherever the command would offer you options with a recommendation, it takes the recommendation; after a measurement it fixes the criteria itself; and it keeps the base if the base branch moved before it created the task branch (later, it merges the base branch in when it must, [above](#several-tasks-in-parallel)). Each of these decisions is recorded in the plan file's `decisions` as `auto` and listed at the top of the pull request description, so read that section first. It stops, with the reason, where no recommendation makes sense, among them: a product or client decision, a task that contradicts itself, a secret or ignored file the tests need, tests that cannot run on this machine, and the round limits. Questions that the repository's own pull request review leaves to you also stop it, after the pull request is open: they are listed with a recommendation under "Open questions" in the pull request description, and the pull request is a draft until they are answered. Resume a stopped task with its plan file: it tells you why it stopped and continues from your answer. If you merge the pull request of a stopped task instead (a draft must be marked ready first), the resume cleans up as after any merge.

- Run the session in auto mode, or each test run and commit waits for a prompt.
- Keep the Mac awake yourself, because the agents do not: start the session as `ENABLE_CLAUDEAI_MCP_SERVERS=false caffeinate -is claude`. `-i` prevents idle sleep, and `-s` prevents system sleep, but only on AC power. Both hold until the session exits. Closing the lid still sleeps the Mac unless an external display is attached.
- With `--worktree` it still asks once to switch into the worktree, early in the run: approve it, then leave it running.
- Use it for tasks whose acceptance criteria are clear from the task's text. A task it understands wrongly shows only in the pull request ([risks](risks.md#assist-plugin)).

## Renewing protections

The interaction limit expires after six months. `up.sh` warns 14 days before it expires, and refuses to start once it has. To renew it, run `scripts/setup-github.sh interaction-limit <owner>/<repo>`.
