---
name: imake
description: Write, edit and drive imake.yml task-runner configs (imake — the k9s-style task runner / Makefile TUI). Use when the user asks to create, update, or debug an imake.yml/imake.yaml, wire up dev tasks, or run, check, restart or read logs of the project's services. Also use before starting any dev server, harness or check in a project that has an imake.yml.
---

# imake: one group, one running session

imake runs a group of tasks concurrently, each in its own pty, in a TUI
the owner watches and controls. The config is `imake.yml` at the project
root. The point is that **everything the project runs lives in one place
the owner can see**. Do not build a second way to run things.

## Design rule: ONE group

Start with one group named for the project (or `dev`) that holds
everything needed to work: harness, services, browser, checks, ops. Use
`section:` for structure, never more groups.

- Add another group only for a genuinely separate, mutually exclusive
  mode (the same services against a different backend) and say why in a
  comment above it.
- Never duplicate a task across groups.
- No manual task "just in case". Each task must be something the team
  actually runs. If unsure, leave it out; it is easy to add later.
- Long-running services are auto. Checks and ops are `manual: true`.
- e2e/checks run **against the running services**, not by starting a
  second stack. Gate them with `depends_on` or `imake ctl wait`.

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/gshireesh/imake_public/main/imake.schema.json
shop:                                  # the whole workflow, one group
  db:
    command: docker compose up postgres
    section: harness
  migrate:
    command: make migrate
    depends_on: [db]
    section: harness
  api:
    command: go run ./cmd/api
    depends_on: [migrate]
    restart_policy: on-failure
    section: services
  web: {command: pnpm dev, dir: web, section: services}
  e2e:
    command: pnpm test:e2e            # hits the running api/web
    dir: web
    manual: true
    section: checks
  lint: {command: make lint, manual: true, section: checks}
  reset-db:
    command: make db-reset
    manual: true
    prompt: DROPS the local database
    section: ops
```

## Operating rule for agents

1. Before starting anything, run `imake ctl ls` then `imake ctl status`.
2. No session for this project? Start it: `imake -s <group>` (a service,
   no terminal needed, survives closed terminals), and tell the user.
   The user can `imake <group>` any time to watch it.
3. **Never launch servers or harnesses by hand** on the lane's ports, in
   worktrees or elsewhere. That causes port clashes and the owner cannot
   see or control it. Everything goes through the session.
4. Gates and checks: `imake ctl start <check>` then
   `imake ctl wait <check> --timeout 120s || imake ctl logs <check> -n 80`.
5. After changing code: `imake ctl restart <task>`, then `wait` (settles)
   or `sleep 2 && imake ctl logs <task> -n 40` (servers that never settle).
6. After editing `imake.yml`: `imake validate`, then `imake ctl reload`.
7. Only throwaway unit tests that need no server run outside imake.
8. Never run `imake` / `imake <group>` yourself in a project whose
   session is open; it takes the terminal from the person watching.

## imake ctl

Finds the session by working directory. Add `--json` for structured output.

```
imake ctl ls                  running sessions (attached, service, background)
imake ctl status              every task: state, phase, pid, ports (--json: log path)
imake ctl logs <task> -n 200  output, ANSI stripped; -f follows
imake ctl start|stop|restart <task>   (-f streams the new run; exit 1 if it failed)
imake ctl wait <task>         block until it settles; exit 1 if it failed
imake ctl reload              re-read imake.yml
imake ctl service on|off      keep tasks alive without a terminal
imake ctl quit                stop every task, end the session
```

- Address `<task>`, or `<group>:<task>` on a name clash.
- `status` empty means the user has not entered the group in the TUI.
- A `prompt:` task will not start from `ctl`; it asks the person at the
  keyboard. Tell them to confirm.
- `restart` clears scrollback: read logs after it, not before.

## Task fields

Top level keys are group names; a task is a command string or an object.

```yaml
backend:
  command: go run ./cmd/main.go   # a LIST runs as one && chain
  dir: backend                    # cwd, relative to this file (prefer over cd x &&)
  env: {PORT: "8080"}
  before: echo starting           # also after, on_success | on_error | on_timeout
  timeout: 10s                    # 10s, 500ms, 2m, or bare ms
  restart_policy: on-failure      # always | on-failure | never (default)
  manual: true                    # start with r / ctl start
  prompt: drops the db!           # are-you-sure; true or a message
  depends_on: [db]                # start after these finish OK
  section: services               # sidebar heading; a/b nests (display only)
  keep_shell: true                # drop into $SHELL when done
  passthrough: true               # task hosts a TUI needing esc and /
  exports_env: true               # its KEY=value output is the group's env
```

- Chain inline with `&&`, never `&`. Each task runs in its own shell.
- `depends_on` targets must be in the same group; cycles are load errors.
- An env task (`exports_env: true`, e.g. `direnv exec . env`) runs before
  every task; add one only if the project really loads env that way.
- `settings: {logs: .imake/logs, history: false}` writes full per-task
  logs to `<logs>/<group>/<task>.log`; add only when asked, and gitignore it.
- `include:` adds other projects' groups, `merge:` folds them into yours
  (`merge: {dev: [{path: ./x, group: dev}]}`); write their commands as if
  local to that project. `macros:` exist for 3+ identical task shapes;
  do not introduce them unprompted.
- After hand-editing run `imake validate [group]`; `imake migrate --check`
  tests the canonical format, `imake migrate` fixes it.

## CLI

```
imake                groups table          imake <group>   open a group
imake -s <group>     background service    imake -m <group> all manual
imake -p <group>     plain output, no TUI (CI); -a adds manual tasks
imake -n [group]     new-task form         imake .         browse Makefile targets
imake validate       check config          imake ctl <cmd> drive a running session
```
