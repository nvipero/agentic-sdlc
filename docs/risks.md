# Known risks and accepted limitations

Accepted unless a backlog issue is linked. A security review does not report these as findings.

## Project risks

- **Building the factory becomes the project.** Mitigation: changes start from the [backlog](https://github.com/users/nvipero/projects/2), and real projects decide what is worth building.
- **Subscription limits.** Agent runs share the Team plan quota with the owner's other work ([#26](https://github.com/nvipero/agentic-sdlc/issues/26)).
- **Agent loops.** Mitigation: turn limits and dispute rules.
- **Specs approved without reading.** Mitigation: questions, choices and assumptions are surfaced separately ([#22](https://github.com/nvipero/agentic-sdlc/issues/22)).
- **Copied templates drift** from the factory as it evolves ([#39](https://github.com/nvipero/agentic-sdlc/issues/39)).
- **Interaction limit expires** after six months. Mitigation: `up.sh` checks it on every run.

## Security limitations

### Assist plugin

- **No sandbox.** `/assist:task` runs on the host with the owner's permissions: no container, network allowlist, guards, CI gates or enforced approval. Quality rests on the role separation, the orchestrator's own test run, the reviewer, and the owner reading the diff. It pushes the task branch without asking (owner decision, 2026-11-12) and opens its pull request without asking (owner decision, 2026-11-20); merging stays the owner's. After the merge it removes the task's worktrees and deletes the task branch, only once it has checked that the pull request is merged and contained everything on the branch (owner decision, 2026-12-04). That it never pushes the default branch rests on the instruction and on the repository's branch protection, where it has one. This is an accepted exception to principles 4 and 5 (`docs/principles.md`), limited to repositories where the owner runs it.
- **Unattended runs.** With `--unattended`, the owner does not approve the plan: the plan reviewer's approval replaces it, and the orchestrator takes its own recommendation wherever it would ask, fixes criteria after a measurement itself, and keeps a base that moved before it created the task branch (owner decision, 2026-12-09). Later, it merges a moved base branch in when the merge would conflict or touches what it measured, and records each conflict resolution that was a choice as `auto`. The pull request, listing those decisions at the top, is the remaining human gate. A misread task shows only there, as a wasted run and a longer review; the plan reviewer blocks a criterion that reads more into the task than its text supports, which catches some of it.
- **The owner's MCP servers.** The orchestrator has every MCP server of the owner's session; the implementer and the reviewer have none, as their tool lists name no MCP tools. The claude.ai connectors are left out by the start command in `docs/setup.md`, which the owner types, and the command reports a session that still has them. Servers the runs use, such as the tracker, stay: a prompt injection in the task or the repository could write there in the owner's name (accepted). This narrows what the session can do in other services, not what it can send out: Bash and the network remain open.
- **Copied secrets.** With `--worktree`, ignored files such as `.env` that the repository's `.worktreeinclude` or the owner's `~/.assist/<repo>/worktreeinclude` lists are copied into the worktree under `~/.assist/`, outside the repository. They stay there until the task's clean-up removes the worktree after the merge, or, for a task that is never merged or a worktree the clean-up leaves, until the owner removes it.
- **Client repositories.** Web searches are limited by instruction to libraries, versions and error messages. Evidence from runs in client repositories goes into this repository only as a redacted summary.

### Factory

- **After the owner approves, the App could technically merge.** Only the deny rule in managed settings prevents it; the owner's approval is the decision that matters. Until 2026-10-30 ([history](history.md)) the agents acted as the owner and could merge without approval; agent commits from then carry the noreply address of an unrelated GitHub account (`factory-agent`) as author and are not rewritten.
- **Roles share the App.** Only commit trailers and the guards tell the roles apart; separate identities per role need separate sandboxes ([#49](https://github.com/nvipero/agentic-sdlc/issues/49), [#48](https://github.com/nvipero/agentic-sdlc/issues/48)).
- **Instruction files in role paths.** The guards protect only the root `CLAUDE.md` ([#20](https://github.com/nvipero/agentic-sdlc/issues/20)).
- **The mount table shows the host path.** `findmnt` inside the container shows the read-only overlays' source as the host path of the project clone, which includes the macOS user name. No host file outside the overlaid paths is readable. This is metadata, not access.
- **The workspace clone's `main` is not updated automatically.** The overlays follow the host clone's `main`, which the owner pulls, but the clone in the volume keeps the `main` it was created with. Agents fetch before branching. After a checkout between commits that differ in factory paths, git warns that it cannot unlink files in the read-only overlays; this is harmless, and `git status` stays clean.
- **Residual network risks:**
  - DNS tunnelling through the allowed resolver.
  - Shared CDN IPs behind allowlisted names.
  - **Allowlisted names are resolved only at firewall start.** If a CDN rotates its addresses during a session (for example npm, or Anthropic's API), connections to the new addresses are rejected until the next `up.sh` run. This is inherited from the reference script.
  - All of GitHub is reachable. The repo-scoped token limits writes.
  - Rejected connections are counted, not logged ([#29](https://github.com/nvipero/agentic-sdlc/issues/29)).
- **Migration check is a heuristic.** `migration-check.sh` matches destructive and authorisation-weakening statements in the SQL text, so SQL built at run time (`execute format(...)` in a `do` block or a function) is not seen, and a comment that names a `drop` costs a label; the code reviewer's database checklist is the second line.
- **Supabase local stack (components on host `supabase`):**
  - It is the CLI's experimental stack (`SUPABASE_EXPERIMENTAL_STACK`): a CLI update may change its commands or output (3.x already renamed `status -o env` to `status --env`). The CLI and the lock are pinned and updated together, deliberately ([#68](https://github.com/nvipero/agentic-sdlc/issues/68)).
  - The container runs it on the native runtime and the `acceptance` gate on Docker: a difference between the two fails the gate for code that passed in the container. That costs a round; it never lets something wrong through.
  - Every Edge Function request starts a new worker ([supabase/cli#7274](https://github.com/supabase/cli/issues/7274)), measured at 0.4–0.6 s per first call.
  - Neither runtime is the hosted platform: platform differences show only after deployment.
  - The acceptance stack has seed data only: a migration that passes it can fail on production's data (duplicates, locks, size). The deploy stops before the frontend; recovery is by hand ([setup](setup.md#supabase-projects)).
- **Supabase production deploy:**
  - No rollback: Supabase has no down migrations, and the free plan has no backups. The owner exports data before a risky migration.
  - `db push` with the token alone connects through Supabase's shared pooler with a temporary login role, because GitHub's runners have no IPv6. If that path breaks, the fallback is the database password as a second secret (`--password`).
  - The function secret check reads only literal names (`Deno.env.get("NAME")`): a computed name is not seen, and a name read with a default must still be set.
  - A long migration holds locks while production serves.
- **Supabase staging (previews):**
  - Open PRs share it: an older PR's preview talks to the backend of the last one deployed. A closed PR's schema and functions stay, callable with staging's secrets, until the next preview.
  - Every push wipes it, including test sign-ups.
  - `db reset` with the token alone takes the same pooler path, and has no `--password`: the fallback is `--remote=<pooler URL with the password>`, a second staging secret.
  - A free project pauses after a week without database activity; the next preview then fails before any change, and the owner restores it in the dashboard (owner, 2026-11-13: no automatic wake-up or ping).
  - A PR behind `main` gets a preview whose frontend has `main`'s changes and whose staging has only the PR's migrations: a warning, not a failure.
  - The image grows by about 1 GB for every project, including those without Supabase.
- **Cloudflare target (frontend `host: cloudflare`):**
  - Workers Previews are an open beta in Wrangler.
  - A deleted Preview has been seen serving for hours on a static-assets Worker ([cloudflare/developer-platform#73](https://github.com/cloudflare/developer-platform/issues/73)). `preview-cleanup` warns when it happens; Access keeps it from the public meanwhile.
  - Every production version also has its own public address, `<version>-<repo>.<subdomain>.workers.dev` (not indexed): Workers Previews need the same setting. Production is public anyway; an old version stays reachable after a rollback or a new deploy.
  - `workers.dev` is a public suffix, so `<subdomain>.workers.dev` is one site: Previews and production of the same account share cookies set on that domain. On Vercel each project is its own site. A production custom domain would separate them.
- **One unauthenticated GitHub API call per container start.** The firewall fetches `https://api.github.com/meta` before the token exists in the container. GitHub allows 60 unauthenticated API requests per hour per IP. Dozens of starts within an hour, or other unauthenticated GitHub traffic from the same IP, can use that up. The firewall then fails, and the network stays closed until the limit resets.
