# The claude-workbench dev container

WB-D24, issue #393. The container is `.devcontainer/`, from the 603-Identity/devcontainers
template. A session in it is meant to reach GitHub only as the dev App, and is expected to when
the container is entered through the driver launcher (`wow-driver.ps1`, below), never a hand
`devcontainer up`. The launcher recreates the container and then `docker exec`s into the container it reports; the maintainer's live run after merge is to confirm that, and until
then it is unconfirmed; the other hazards below remain regardless. VS Code attach is
unsupported (#720, `WB-D33`): even with the host setting
`dev.containers.gitCredentialHelperConfigLocation` at `none`, an attach opens an IPC channel
that serves the host's git credential (see Hazards that remain).

## How it gets its token

- The host broker (`scripts/identity/broker.ps1`) keeps `~/.config/glunk-identity/tokens/glunk-works/claude-workbench/dev-token`
  current: the token on line 1, its `expires_at` on line 2. The broker's scheduled task starts pwsh through
  `conhost.exe --headless`, so it opens no window; re-running `register-broker-task.ps1` brings an older registration up to date (see step 4 of *Adding a repo to this host* for the checks around a reinstall). Endpoint security software and public detection rules for headless conhost may flag that launch as a living-off-the-land pattern, and an alert on this task is expected; the flagged command line should show `conhost.exe` from the system directory starting pwsh on the installed copy of `bin\broker.ps1` under `WOW_HOME`, though a match shows only that the launch has this task's shape, not that the task or the installed script is unmodified.
- `devcontainer.json` bind-mounts that **directory**, read-only, once, at `/run/wow`. A
  single-file mount would keep showing the file the broker replaced by atomic rename. Nothing else
  under the host's `glunk-identity` directory is mounted. The mount source names the GitHub repo
  (`glunk-works/claude-workbench`, owner-qualified, as the shared template requires and matched
  case-sensitively against `github.repository`), not the checkout folder, so a clone folder with
  another name still mounts the right directory; it must exist, which `install-host-tools.ps1`
  ensures for each repo in `broker.json`. The broker writes the dev token only to
  `tokens/<owner>/<repo>/dev-token` (`WB-D42`, `#1276`, `#1340`); a bare `tokens/<repo>` directory is a
  leftover the maintainer removes. The
  `dev-token` script reads the `dev-token` file there, and the plugin's SessionStart banner still checks `/run/wow/admin-token`,
  the fixed path it looks at, as a tripwire for a stray or pre-`#1608` leftover; `wow-admin <owner/name>` writes the admin token to
  the home's `admin/<owner>/<repo>/admin-token`, which no container mounts (`#1608`, `WB-D53`), and nowhere else. The change
  takes effect when the driver launcher's start-of-day path recreates the container.
- The reader, the wrapper and the credential helper are the base image flavour's
  (603-Identity/devcontainers, `FROM` in `.devcontainer/Dockerfile`), at the paths named here;
  this repo no longer carries a copy of them for the container. `/usr/local/libexec/dev-token` reads the file **on every call** and refuses
  unless it holds a live installation token; its margin and exit codes are the flavour's, in
  603-Identity/devcontainers `images/devapp/files/dev-token`. The review image's own copy
  (`scripts/identity/review/dev-token`, tested by `tests/dev-token.test.sh`) refuses under 5 minutes left.
- `/usr/local/bin/gh` is a shim that sets `GH_TOKEN` from it for that one call and runs the real
  `gh` (`/usr/local/libexec/gh-real`). git's system credential helper is the same
  reader. The token is never exported into a long-lived environment variable. When the token is
  refused, the helper answers `quit=1`, so git stops instead of trying another helper; the
  image sets `GIT_TERMINAL_PROMPT=0` as `ENV`, and `devcontainer.json` carries no VS Code settings.
  For the host side, `dev.containers.gitCredentialHelperConfigLocation`
  set to `none` keeps Dev Containers' helper out of git's config. It does not stop the channel
  behind that helper from answering once VS Code attaches (#720), so the container is not
  attached to.
- The container holds no `gh` login. The template's GitHub VS Code extensions are left out, as
  they sign in with the human's account.

## Opening it

- Open a **full clone** that is not the one `install-host-tools.ps1` installs from, runs git in,
  or runs host-side reviews in (a host session still runs git in its review clone, under a map
  too), and not a worktree of any of those (a worktree shares that clone's `.git`, hooks and
  config, and its `.git` file points at a host path git cannot follow in the container). A
  container-writable source clone is host code execution beside the App keys.
- **Enter it with the driver launcher** (#728), from `pwsh` 7.2+ on the host (not Git Bash), as the installed copy, never from a checkout:
  ```powershell
  pwsh -File $env:WOW_HOME\bin\wow-driver.ps1 -Clone <clone> -Reference <other clone>
  ```
  Once a start of day with explicit paths has written a five-field record for the repository, the
  same launcher takes `-Repo <owner/name>` in place of both paths:
  ```powershell
  pwsh -File $env:WOW_HOME\bin\wow-driver.ps1 -Repo <owner/name>
  ```
  `-Repo` reads the clone and Reference paths from the one record whose `origin` is that repository
  and runs them through the same checks as given ones. Nothing a container can write supplies them,
  since `driver\` is never mounted. The first start of day for a repository takes `-Clone` and
  `-Reference`; `-Repo` refuses (exit 1, before any docker call) when no record or more than one
  names the repository, when the match has no `reference` (an older record), when a file in
  `driver\` does not read, or when `driver\` is a link or reparse point, and exits 2 combined with `-Clone` or `-Reference`.
  The path is `$env:WOW_HOME\bin`, or `$HOME\.config\glunk-identity\bin` when `WOW_HOME` is unset.
  Each launcher takes its identity home from the folder it is installed in (the parent of its `bin`), not from `WOW_HOME`; for these two launchers `WOW_HOME` only spells the script path in the commands shown.
  Set `WOW_HOME` once as a user-level environment variable (not only in one shell's profile),
  written as a drive letter, a colon, then forward slashes throughout, with no backslash and no
  trailing slash; pwsh and Git Bash both accept that form:
  ```powershell
  [Environment]::SetEnvironmentVariable('WOW_HOME', '<path>', 'User')
  ```
  A shell opened before the change does not see it. `<path>` is the identity directory already in
  use, the default `.config/glunk-identity` directory under the user profile: the dev container's
  token mount reads the repo's `tokens/` subdirectory under that default directory, and nothing
  else, whatever `WOW_HOME` says. If the bin directory goes on Git Bash's `PATH`, add it in the
  form `cygpath -u` prints, because `PATH` splits at the drive colon.
  If a given `-WowHome` value is in MSYS form (`/c/...`), both launchers convert it with
  `cygpath -w` through the first `sh` on PowerShell's `PATH`, as the register scripts and `broker.ps1`
  do; with no `sh` there they convert only the drive form and refuse any other `/`-leading form. A
  failed conversion is refused and says to give the Windows form. A forward-slash UNC `WowHome`
  (`//server/share/...`) is unsupported and both launchers refuse it on Windows. The script path in the `pwsh -File
  $env:WOW_HOME\bin\...` commands is not converted: either set the user-level variable in the form
  above or spell the script path in that form. `install-host-tools.ps1` refuses an MSYS-form `WowHome`.
  `yq` must be on PowerShell's `PATH`, v4.54.1 or newer; both launchers refuse an older or unidentifiable `yq`
  before any docker call. The driver launcher also needs `gh` on PowerShell's `PATH`, on both paths, and for a
  start of day a `gh` login that can read the origin repository.

  To see what the host lacks, run `pwsh -File scripts/identity/check-host.ps1` from the clone `install-host-tools.ps1` installs from (unlike the
  launchers, it runs from that clone, not the installed copy), with `-WowHome` naming the home to check in Windows form, once per home. It reports
  `pwsh`, `yq` and `gh` on PowerShell's `PATH`, whether the home's installed `bin` is on the base and how far behind, and whether the home's broker
  task is registered and enabled; it never fixes anything.

  The driver launcher runs the checks below in the safe order, so that order is
  the only one it offers.
  - **`-Clone`** is the clone the container opens (an absolute directory, not a link, whose leaf
    follows Docker's volume-name rule and whose whole path holds only letters, digits, space, `.`,
    `_` and `-`: `devcontainer.cmd` re-parses `&`, `|`, `^`, `%` and `"` through `cmd.exe`).
    **`-Reference`** is a different full clone that no container opens, with a different folder name from the clone (the two would share the `<leaf>-tmp` volume), for example the one
    `install-host-tools.ps1` installs from (its `.git` a directory, not a worktree's file); git runs
    there and never in the clone, whose `.git` config and hooks a container can write. **`-WowHome`**
    defaults to the home the launcher is installed in, and a given value must name that home or the launcher refuses with the installed-copy refusal (exit 1). After its argument checks the driver launcher starts every
    process from it, never from the directory it was started in, and refuses (exit 2) a `-WowHome` that is or
    sits inside `-Reference`, so no process it starts has the clone or the Reference as its working directory.
    `-Remote` (default `origin`) and `-Base` (default `main`)
    name the ref in the Reference whose commit and model are read; `-Base` is also the branch the compare
    checks on the origin.
  - **Which path.** The clone's containers are those on its `<leaf>-tmp` volume plus those whose
    `devcontainer.local_folder` label names it (`docker ps -a`, both listings, every state). None, or
    one stopped, is **start of day**. Exactly one, running, is **attach**. Anything else refuses and
    names each id: `docker stop` the running one, `docker rm` a leftover (such as one VS Code made),
    then rerun. A container started by hand with a bind of the clone but neither the label nor the
    `-tmp` volume is invisible to both listings. A container on the Reference's volume or labelled
    with the Reference refuses on both paths.
  - **Start of day** compares the clone's `.devcontainer/` with the committed copy (same files, same
    bytes, no link anywhere; a CRLF checkout is refused as intended). The Reference names the commit at
    `<Remote>/<Base>`, but the copy is read through the API with the host `gh`, and only after the compare
    API reports that commit `identical` with or `behind` the origin's `<Base>`, so a commit that exists only
    in the Reference or in a fork of that origin refuses. The committed tree must hold `.devcontainer/devcontainer.json`.
    An older commit on `<Base>` still passes (a downgrade), and the binding is only as strong as `<Base>`'s
    protection against the dev App. The binding is to the Reference clone's configured origin: nothing checks
    that origin against the repository the clone is for, so a Reference whose origin is a fork binds to the
    fork's base branch, and `-Repo` picks a record by the origin recorded from that same configured url, so
    it adds no such check. It then recreates the container with `devcontainer up --skip-post-attach
    --remove-existing-container`, checks that exactly the container `up` reported is running, writes
    the record, and enters it. Before the fetch it reads the Reference's `<Remote>` repository (one
    github.com url, kept as lowercase `owner/name`) and refuses when the record names this clone and
    a different origin: a Reference of another repository was given. The limit: a start of day with no
    readable record with an origin for the clone checks nothing and records whatever origin the Reference
    has, so the check catches a Reference that differs from the first one recorded, not a wrong first one. A clone behind `main` after a `.devcontainer/` merge is brought forward
    without running git on the host: `docker start <id>`, then `docker exec -u app -e
    GIT_TERMINAL_PROMPT=0 -w /workspace <id> git pull --ff-only`, then `docker stop <id>`, then rerun.
  - **The record** is `<WowHome>\driver\<leaf>.json`: `id` (the container, 64 hex digits), `commit`
    (the commit compared against, 40), `clone` (the canonical clone path), `origin` (the Reference's
    repository as lowercase `owner/name`, never a raw url) and `reference` (the canonical Reference path).
    A three- or four-field record from an older launcher still reads, with the missing fields null, and is
    replaced at the next start of day. Unlike
    the token directory the dev container mounts, it is never mounted into a container. It is written only after the re-list passes, to a
    temp file in the same directory and then renamed.
  - **Why recreate, then `docker exec`.** `WB-D33` requires the compare before every `up` and every
    `devcontainer exec`, because `exec` re-reads `.devcontainer/devcontainer.json` from the host, and
    a running container can rewrite `/workspace/.devcontainer/devcontainer.json`. `docker exec` reads
    no host copy; it reproduces what that file sets for entry (`remoteUser` `app`) as a literal, and `tests/identity-launchers.test.sh` holds it equal; the
    `-e GIT_TERMINAL_PROMPT=0` literal matches the image's own `ENV`.
    `up` on an existing container would reuse the mounts and run arguments it was created with, and
    the compare covers only the files; recreating while nothing runs makes the container's
    configuration come from the file just compared. The session is
    `/usr/local/bin/claude --model <models.architect> --effort medium` in `/workspace`, by absolute
    path so a `claude` earlier on the container's `PATH` is not the one launched. The session gets
    the first message `Driver for <owner>/<name>.`, the Reference's origin repository, on a start of
    day and on attach. It names no command, and any first message gives the session one turn before
    the human types, in which the repo's CLAUDE.md may lead it to run resume. The model is read
    from `.ai/project.yml` at the Reference's `<Remote>/<Base>` and matched to `sonnet`, `opus`,
    `haiku` or `fable`; effort has no config key, so `medium` is fixed in the script.
  - **Attach** is for a driver restart while lanes run in the same container: when the one running
    container is the one the record names, the launcher enters it with `docker exec`, with no compare,
    no `up` and no recreate, so the lanes and spec sessions are undisturbed. It refuses a record with no
    origin (written by an older launcher: stop the container once no lane runs, then rerun at start of day)
    and one whose origin differs from the Reference's. **Why it is sound, and what it trusts.**
    Only a container the start-of-day path created and recorded can reach it. Its mounts and run
    arguments were fixed at creation from the compared file, and `docker exec` reads no host file; an
    in-container edit to `.devcontainer/` matters only at the next `up`, which the start-of-day path
    compares first. Attach trusts everything that has happened to that container since creation. A
    VS Code Reopen or attach keeps the container's id and starts the host credential relay inside it,
    which is neither a mount nor a run argument, so **after any VS Code attach the container must be
    stopped** (`WB-D33`), and the next run takes the start-of-day path. As an accident guard, not a
    boundary, attach first runs a **relay probe** (`docker exec -u root`, a fixed script): it lists
    `/tmp/vscode-remote-containers-*` and greps every `/proc/<pid>/cmdline` for the relay processes;
    any output, or a nonzero exit, refuses.
  - **Attach's residuals.** The container runs the configuration of the commit it was created from,
    and keeps the image built then (the `claude` pin, the coreutils links, the `pwsh` pin), even if `main`'s
    `.devcontainer/` has moved since; the launcher prints that commit and warns when `.devcontainer/`
    has changed since, and the container should then be recreated at start of day once the lanes are
    done. Attach still fetches the Reference for the model, so an offline driver restart refuses.
  - **A live-run check for the maintainer, after the first start of day and after every start of day
    that follows a `FROM` bump:** `docker inspect` of the recreated container
    shows only the workspace mount and the `mounts` entries `devcontainer.json` declares, since the pinned base image might
    declare a `VOLUME`. The same check witnesses the controls the `FROM` image provides, each once per
    recreate:
    - The container's environment, from PowerShell on the host (not cmd, which does not treat single
      quotes as quoting): `docker inspect -f '{{json .Config.Env}}' <containerId>` lists
      `GIT_TERMINAL_PROMPT=0`, `DISABLE_UPDATES=1` and `DISABLE_AUTOUPDATER=1`. It reads the container's
      configuration, not a `docker exec` shell, whose `-e GIT_TERMINAL_PROMPT=0` would mask a missing image `ENV`.
    - From the `docker exec` shell as `app` in `/workspace` (the *By hand* command),
      `git config --get commit.gpgsign` and `git config --get tag.gpgsign` each print `false`.
    - In the same `docker exec` shell, `stat -c '%U %a' /etc/claude-code/managed-settings.json` prints `root 444` (root-owned, not
      writable by `app`). `jq` on that file shows `.env.DISABLE_UPDATES` and `.env.DISABLE_AUTOUPDATER`
      are both the string `"1"`, and `.requiredMinimumVersion` and `.requiredMaximumVersion` both equal
      the leading version number `/usr/local/bin/claude --version` prints (by absolute path, so a
      `claude` earlier on `PATH` is not the one compared).
    - In the same shell, `command -v timeout` prints `/usr/local/bin/timeout`, the GNU coreutils link; the fuller check
      is under *GNU coreutils, not uutils*.

    This is a check for the human, not launcher code.
- **By hand.** The driver launcher is the only way a container is created: no hand `devcontainer up`,
  no host VS Code Dev Containers, and no host git in a checkout a container mounts. To get a shell in the
  recorded running container, from PowerShell or cmd on the host (not Git Bash):
  ```sh
  docker exec -it -u app -e GIT_TERMINAL_PROMPT=0 -w /workspace <containerId> bash -l
  ```
  `<containerId>` is the id the launcher prints as `started <id>` or `attaching to <id>`. Run
  `/usr/local/bin/claude` instead of `bash -l` to start Claude Code directly. Run the channel check below
  after the first start of day.
- **Do not attach VS Code** (Reopen in Container, Rebuild, Attach to Running Container) (#720, `WB-D33`).
  Attach is what opens the host credential channel. There is no VS Code window inside the
  container: edit files from the container shell, and do not use the Claude Code VS Code panel
  there.
- Reviewer tokens never enter this container. App-mode review runs on the host through
  `wow-review`, run from `$WOW_HOME/bin` and never from a checkout. The review session clones from
  GitHub into its own tmpfs volume. Neither the session token nor the post token ever enters a
  dev container, and `/way-of-working:architect-review` run here, under an `identities` map,
  posts nothing and prints the launcher command.

## Adding a repo to this host

This is the host-side procedure that brings another repository of the same org into a dev
container acting as the dev App, on the shared-template route (`WB-D42`, its migration step 7).
It is written for a repository `<owner>/<repo>`, for example `glunk-works/<repo>`, in GitHub's
canonical case, and it needs no reading of this repo's `.devcontainer/`, scripts or config.
Do the steps in order. It documents the steps and performs none.

**Running a cutover as two sessions.** The driver, in the repo's existing dev container, stages the
template files and the template PR body under its dev clone's `.git/wow-handoff/` and writes a brief; a
host Claude session runs the operator steps. They talk through two append-only logs in that folder.
`<repo>-host.log` is the host's: one status line per step outcome, in exactly this shape and nothing
else, with no raw output, token or log excerpt:

    <UTC time> <repo> host: step <n> <pass|fail|waiting> - <one clause>

`<repo>-driver.log` is the driver's, one numbered line in exactly this shape, so a reader can spot new ones:

    <n> <UTC time> <repo> driver: <one clause>

Each side reads the other's log with a background watch that filters on the line shape, not when prompted,
and re-arms it after each line. A driver line only ever prompts the host session to re-read state on GitHub
or the host; it is never a request to act, and the host session acts only on the maintainer's word in its
own terminal. The driver treats each host line as a claim it checks on GitHub before relying on it. The
coordinating host session never runs a tool that mints or reads an admin token; the maintainer runs
each of them (`wow-admin`, `wow-readback`, `wow-preflight`, `wow-publish`) in Git Bash, and the session reads
what they print. The `-Clone` folder is `<repo>-dev` and the `-Reference`
folder is the plain `<repo>` clone.

1. **Confirm the precondition (nothing is performed here).** The
   repo's whole ruleset cutover is done: the cutover's last PR (PR 2 where the two-PR order
   applies) is merged, and the gate's check is pinned (integration 15368) in the repo's checks
   ruleset, not merely the approval side. The cutover, and the approval ruleset's read-back with who reads it, are the plugin's
   `reference/cutover.md` (*The order*, *The approval side*); confirm that items 1 to 6 of *The
   approval side* are in place, that every item of that read-back passed, and that the checks ruleset reads back
   the same way (`enforcement` `active`, the default branch targeted, `bypass_actors` an empty
   list) with the gate's check pinned. Why: the broker keeps a write token current for every repo it lists, and
   with approvals at 0 a dev-App token could merge a green PR.
2. **Confirm the reviewer App (the App owner or an org owner; installs nothing).** It was
   installed on the repo before the cutover's PR 1 merged, since from that merge on a gated PR
   passes only with that App's review (`reference/cutover.md`, *The order*). The evidence that works is
   the reviewer App's past reviews on the repo, counting only reviews posted after the cutover's PR 1 merged; a
   maintainer's user token cannot list an installation's repositories (403). A review shows coverage when it was
   posted, not now: the App owner or an org owner confirms current coverage on the installation's configure page
   in the browser.
3. **Bring in the repo's `.devcontainer/` from the shared template (as one PR in
   that repo).** Take it from 603-Identity/devcontainers, with the template's
   `devcontainer-image.yml` workflow (it runs `verify / verify`). It replaces any existing
   `.devcontainer/` whole: its devcontainer Features and a `remoteUser` other than `app` go with
   it (`WB-D42`, *Per repo*). It carries a workflow file, so it is pushed and approved as
   `reference/cutover.md` (*The approval side*) requires for a workflow PR, never pushed by the
   dev App. The driver stages the template files, any deletes and the PR body under the handoff
   folder with a manifest (the lanes skill's manifest, plus the keys below, `expect` `new`), and the maintainer runs
   `wow-publish` on the host, which checks the staged files against the template at that tag before the mint and
   opens the PR as the admin App. It merges under the repo's own gate before the repo's first start of day, since the
   driver launcher compares the clone's `.devcontainer/` with the committed copy. The per-repo
   values, as the template's header lists them, are:
   - the token mount source `tokens/<owner>/<repo>` under the default identity directory (which
     `WOW_HOME` must be, per *Opening it*), equal to the repo's `github.repository` in GitHub's
     canonical case;
   - the `FROM` line: the dev-App flavour, or its tofu variant for a tofu repo, by tag and digest,
     and any root-run extras before the final `USER` line;
   - an optional loopback-only `appPort`, added in a later PR after the template PR merges.

   Nothing else differs from the template. That applies to the template PR: a repo needing an `appPort`, rules beyond the
   template's `.gitattributes`, a `.devcontainer/` file the template does not ship, or extras that `COPY` such a file adds
   them in a later PR, after the template PR merges.

   The manifest for `wow-publish` adds these to the lanes skill's manifest:
   - paths: `.devcontainer/` and `.gitattributes`, besides `.github/`;
   - delete entries: `path`, `msg`, `old` (the blob sha to remove) and `delete` `true`, with no `src`;
   - `template`: `ref`, a tag of the template repository that is on its default branch (a branch name or a commit sha never
     resolves); it is required when any path is outside `.github/`;
   - `pr`: `title`, `body` (a file in the handoff folder) and `sha256` of it; the PR goes from the branch into the manifest's
     `base`, and `pr` needs `expect` `new`.

   The check allows two per-repo values: the `FROM` line and the extras in the Dockerfile (they go after the template's own lines that follow its `FROM` line and before the final `USER` line, where the template's "Repo-specific extras go here" comment puts them), and the token mount's
   `OWNER/REPO` in `devcontainer.json`; every other byte equals the template's, the template's lines after its `FROM` line included. A consumer-edited `.github/` file the template ships (a workflow
   with consumer regions) is refused in the same manifest, so it goes in a separate manifest of `.github/` entries without `template`.
   A failed or part-done run, one whose PR open or response check failed included, is started again, never finished by
   hand: the maintainer closes any PR open on the branch and deletes the branch in the browser, then the driver starts
   again on a new branch with `expect` `new` and the same `pr` block, re-reading each `old` when the base moved.

   After it merges, make `verify / verify` a required check: in the repo's checks ruleset first, pinned
   to the Actions integration like the other checks, then in the project file, both the checks entry's
   `required_checks` in `rulesets` and the legacy `ruleset.required_checks`, kept in step (`reference/cutover.md`,
   *The order*), by PR. Set the merge methods the project file's `repo_settings.merge_methods` declares
   (`reference/project-schema.md`, `repo_settings`); when it does not declare them, leave the repo's merge
   methods as they are, with squash allowed, since ship arms squash merges and nothing else judges them. These are admin
   changes made by the maintainer, and the read-back in `reference/cutover.md` covers that window.
4. **Add the repo to the broker (the operator, on the host), only after step 1.** Add it, or replace any
   bare entry for it, as an `owner/name` entry, in GitHub's canonical case, to the identity home's `broker.json` and
   `review-poll.json`, never a bare name: the broker and a `wow-admin` mint refuse a bare entry, and only an `owner/name` entry makes the broker write
   `tokens/<owner>/<repo>`, the directory the template mounts at `/run/wow`. Then rerun
   `install-host-tools.ps1` through `register-broker-task.ps1`, from a claude-workbench clone no
   container opens, at origin's `main` (it stops the broker task around the swap). That creates
   `tokens/<owner>/<repo>`. Its cross-check must print no warning (except the warning for a review-only repo, one in
   `review-poll.json` and not in `broker.json`, which is expected, and, in the default home, the line naming
   the owner directory of a second org's home that holds a valid `tokens-root` file and a readable `broker.json` naming that owner but is not beside the default home
   (beside: in the same parent folder, not a link), see *A second org's home*), and
   `broker.log` must show no `config:` line after the edit (a `broker.json` the broker refuses
   stops every repo's mint, not only the new one). From a plain pwsh prompt `register-broker-task.ps1`
   can report no POSIX sh; pass `-Sh` with the path the existing task recorded (Git's `sh.exe`). A
   `broker.json` edit takes effect in the running broker before the reinstall.
   After the reinstall, the first `broker started, installed from commit`
   line in `broker.log` timestamped after the `installed` time on line 2 of `bin\MANIFEST` names the commit on line 1 of
   that file (the commit the next paragraph checks), and in the three minutes after that line `broker.log` shows no run of
   `another broker holds broker.lock; exiting` lines about 60 seconds apart by their timestamps, which are UTC: one per
   tick of the task's every-minute trigger means `conhost.exe` returned early and `IgnoreNew` is not suppressing the ticks; two such lines are a fail,
   callable as soon as the second shows.

   Check the install clone around the reinstall. In that clone (one no container opens, never the driver's
   `-Clone`), with `main` checked out, run `git pull --ff-only` first: a launcher's fetch there moves
   `origin/main` but not the local `main`. Before the install, the clone's HEAD must equal origin's `main` (`git rev-parse HEAD`
   and `git rev-parse origin/main` print the same commit). After the install, line 1 of each reinstalled home's
   `bin\MANIFEST` reads `commit` followed by that same commit; a different commit means the install is run again
   from the corrected clone. The install accepts any commit already merged to origin's `main`, so a stale clone
   reinstalls, or rolls back to, an older commit without a warning.

   One identity home serves one org: a repo of
   another org needs its own home, set up as *A second org's home*, right after this section, says.
5. **Install the dev App and the loop App on the repo (whoever owns the installation, in the
   browser).** Add the repo to each App's existing installation. A pending permission request on
   an installation is not accepted in this procedure.
6. **Prove it with one read-only mint (the operator, on the host from Git Bash).** Run the
   installed `mint.sh` under the home's `bin`, with the `dev` entry of `apps.json` (`client_id`,
   `installation_id`, and the key file named there), and:
   - `--repos` the bare name half of the `owner/name` entry, because `mint.sh` refuses a slash;
   - `--perms contents=read` and `--strict`;
   - `--out` a file in a fresh directory no container mounts, removed afterwards without
     printing it.

   Exit 0 proves the dev installation covers the repo. One limit: removing the file does not
   revoke the token, which stays live until it expires. Then confirm, without printing line 1,
   that `tokens/<owner>/<repo>/dev-token` exists and that its second line, `expires_at`, is in the
   future; the broker writes it on its next pass.
7. **Enter the container (the operator, on the host).** The clone the container opens and the
   `-Reference` clone follow the `-Clone` and `-Reference` rules in *Opening it*, and the
   launcher prerequisites listed there apply, among them a host `gh` login that can read the
   repo and the `.ai/project.yml` the launcher reads at `-Base`, which names `models.architect`.
   Both folder names are unique among the checkouts on this host, since volumes and the driver
   record are keyed by folder name. One limit for a repo that had a container before: the
   Reference is a fresh second clone no container has ever opened, and the earlier container is
   removed and its per-folder volumes reset first, with the `docker volume rm` command under *The
   `claude` binary*, since the old home volume can hold a PAT login. An old folder cannot be told from a
   fresh Reference, so rename the old clone aside and clone fresh. Check the old clone and any VS Code
   clone-in-volume for local-only work only as *Removing a repo from this host* step 3 says (throwaway
   containers, the image the folder's container ran, before step 4's `docker rm`), never with host git in that
   folder. For a host-folder clone, a read-only bind mount of that one folder is the only exception, and
   every other rule of that step 3 holds. Then run:
   ```powershell
   pwsh -File $env:WOW_HOME\bin\wow-driver.ps1 -Clone <clone> -Reference <second clone>
   ```
   This first start of day for the repo takes `-Clone` and `-Reference`, and records both. Later ones, and the
   repo's spec and lane commands, can use `-Repo <owner/name>` instead of the two paths. End of day is
   `wow-lane.ps1 -Repo <owner/name> -EndDay`.
   After the first start of day, run the checks this file already gives: in the new container,
   from a `docker exec` shell, the channel check under *Hazards that remain* and the
   agent-socket check under *What it still carries from the template*; and the live-run check
   under *Opening it*, whose `docker inspect` steps run on the host and whose other steps run in
   that `docker exec` shell. The new home volume needs a one-time `claude /login`, expected once per
   checkout (*Claude login*).
8. **Confirm a review poller covers the repo (the operator, on the host).** When the repo sets `review.ci_gate`,
   its home's poller task is registered (`glunk-wow-review-poll` for the default home, the home's own name for a
   second org's home, step 5 of *A second org's home*) and its `review-poll.json` lists the repo; the entry step 4
   added is picked up on the next tick, with no re-registration. Confirm it on the repo's first gated PR: the home's
   `review-poll.log` names the PR, and its review posts. A PR with a red gate check and no review usually means no
   poller covers its home, or another required check on the head is failing, which the poller skips with the
   reason in `review-poll.log`. The poller's first gated review counts only if nobody runs `wow-review` on
   that PR by hand.

After step 7 (a dev-App PR needs the container and its token), one dev-App PR bumps the plugin pin to the
current release (*Bumping a pinned plugin* in `reference/conventions.md`), declares `lanes` and declares
`identities.dev_app.commit_route: api`. It must be merged before the repo's first spec, lane or end of day,
because `wow-lane.ps1` reads `lanes` from `-Base` in the Reference (default `main`) and refuses every mode
without it, `-EndDay` and `-SpecSweep` included; on a repo whose default branch is not `main`, pass `-Base` with
that branch. Without `commit_route: api`, ship takes the git route and lane commits go out
under the container's git identity, unsigned.

Per identity home, the host side is then:

- [ ] its broker task is registered (`glunk-wow-broker`, or `glunk-wow-broker-<suffix>` for a second org's home);
- [ ] `broker.json` and `review-poll.json` list each of its repos as `owner/name`;
- [ ] its review poller task is registered under a name of its own, from a current clone (step 4 of *Adding a repo to this host*), `-WhatIf` first;
- [ ] its `review-poll.log` shows `poll start`, and the first gated PR's review has posted.

To retire a repo from this host, see *Removing a repo from this host*, right after *A second org's home*.

## A second org's home

The shared template mounts `tokens/<owner>/<repo>` under the default identity home
(`~/.config/glunk-identity`) for every repo, in every org, while only the broker writes under its own
home's `tokens/`, and `wow-admin` writes the home's own `admin/`. A second org's home therefore carries a `tokens-root` file (#1568) that moves its `tokens/` to the
default home's `tokens/`; the two orgs' directories then sit side by side, owner-qualified, and the template needs no
change. Steps, on the host:

1. Make a second home directory on the same volume as the default home. The broker's publish moves a staged file
   from the home into the root, which is one atomic rename only within one volume. Give it that org's own
   `apps.json` and keys, and a `broker.json` naming only that org's `owner/name` entries. Each owner there must not equal,
   ignoring case, the name half of any entry in the default home's `broker.json`, and the default home's
   `broker.json` must name no entry whose owner is that org, ignoring case (its owner is an unchecked label, so such an entry
   would write the default org's token into that org's mounted directory).
   Name its tasks after a short suffix for the home, used in both task names below: `glunk-wow-broker-<suffix>` and
   `glunk-wow-review-poll-<suffix>` (for 603-Identity's home, `603id`).
2. Write the `tokens-root` file in the second home, a regular file holding exactly `default-home` (one LF or CRLF may
   follow). Any other content, an empty file, a symbolic link, a directory, an empty `HOME`, or the file in the default
   home itself (including the default home reached through a link, or its path written in another letter case) is refused by every command that reads it (a `setup:` line in `broker.log` and exit 2 for the broker), except the
   install, which warns and creates no token directory; it is never read as the home's own `tokens/`. Run the sh commands from a
   copy installed at this release or later (the second home's install copies them), because an older copy ignores `tokens-root`.
3. Run `register-broker-task.ps1` with `-WowHome` naming the second home and `-TaskName glunk-wow-broker-<suffix>`
   (the default `-TaskName` is the default home's `glunk-wow-broker`, and the script refuses to replace a task registered
   for another home, naming both homes, unless `-ReplaceOtherHome` is passed; `-WhatIf` reports the refusal too). The
   broker reads the file once at start, so re-run the register script after any change to it (see step 4 of *Adding a repo to this host* for the checks around a reinstall). The second home's install
   creates the default home and its `tokens/` when absent, so a host working only in another org needs nothing else for the
   template's mount source. Git Bash's `HOME` must be the user profile directory: the template's mount source
   is built from `USERPROFILE`, pwsh's `$HOME` is that directory, and a user-set Git Bash `HOME` would make the sh
   commands look elsewhere.
4. Run `wow-admin`, `wow-preflight` and `wow-readback` for that org's repos with `WOW_HOME` set to the second home for
   that command only; the user-level `WOW_HOME` stays the default home. A copy of the driver or lane launcher in that home's `bin` takes the home from its own path, with no `WOW_HOME` and no `-WowHome`. A launcher keeps its driver records in the home it runs from, so every launch for one repo (its first start of day and its `-Repo` spec and lane commands) uses one home's copy. The sh tools this step names still take `WOW_HOME` for each command.
5. **Register that home's review poller, before the first gated PR is opened.** A repo whose `.ai/project.yml`
   sets `review.ci_gate` gets a red gate check on every PR head until that home's reviewer App posts a review, and
   only a poller, or a hand run, launches one. Each home's poller polls only the repos in its own
   `review-poll.json`, so the default home's poller never covers this home's repos. (603-Identity/devcontainers ran
   without one: its first reviews were hand runs, which read as automatic, and five PRs then sat on a red gate.)
   1. **Prove the home once by hand.** The live run in `REVIEW-LIVE-RUN.md` is done once per host, for its
      Docker daemon and review image. A second home needs one hand run of its own installed `wow-review` (with
      `WOW_HOME` set to it, as *A second home's poller* there says) that posts a review on a gated PR; that is what
      proves its reviewer App credential and its state directory.
   2. **Write `review-poll.json`** in the home, shaped `{"repos": ["owner/name"]}`, every entry in GitHub's
      canonical case.
   3. **Pick the source clone.** The register script installs `bin` from the HEAD of the clone it runs from, so a
      stale clone rolls back the home's installed scripts. Use a claude-workbench clone no container opens (the
      driver's `-Reference` clone qualifies), and run the checks of step 4 of *Adding a repo to this host* around the install.
   4. **Dry run, then register,** from a PowerShell 7.2+ prompt, with the same command twice, `-WhatIf` the first time:
      ```powershell
      & '<clone>\scripts\identity\register-review-poll-task.ps1' `
        -WowHome '<the second home>' `
        -SourceRepo '<clone>' `
        -TaskName 'glunk-wow-review-poll-<suffix>' `
        -IntervalMinutes 2 `
        -Sh 'C:\Program Files\Git\bin\sh.exe' `
        -WhatIf
      ```
      `-TaskName` is the one argument that must not be left off: the default is the default home's
      `glunk-wow-review-poll`, and the script refuses to replace a task registered for another home, naming both
      homes, unless `-ReplaceOtherHome` is passed. `-WhatIf` shows the task name and the home it would carry;
      check both before the real run. Pass `-Sh` explicitly, as Git for Windows' `bin\sh.exe`, never
      `usr\bin\sh.exe`.
   5. **Verify it.** The home's `review-poll.log` shows `poll start`, then a line for each gated PR (`qualifies`
      or a `skip` with its reason), and the first qualifying PR's review posts, which turns its gate check green. A
      review takes several minutes, and at most `WOW_REVIEW_MAX` (2 when unset) run at once.

   A later repo of the same home is one more `review-poll.json` entry: the poller reads the file on every tick, so
   nothing is re-registered.

In a home with the file the broker checks each entry's owner against the dev installation's account before every mint,
and `wow-admin` makes its per-name lock in the default home, so both homes' runs for one repo name share it, and
writes the admin token to each home's own `admin/`, never to the shared root. Its other-owner scan of `admin/` runs in every
home; it skips the scan of the shared root's other owners' legacy copies and the pre-#1340 leftover (a revoke acts, in the home it runs from, on the owner its argument names). The
default home's install cross-check does not print its line for the owner directory of a home beside the default home (in the same parent folder, not a link) that holds a valid `tokens-root` file and a readable `broker.json` naming that owner (readable here is the install's rule: its `repos`, in that letter case, is a list), unless that owner equals, ignoring case, the name half of an entry in the default home's `broker.json`, which step 1 forbids.
A `repos` given as a single string, or the key spelled in another letter case such as `Repos`, which the broker accepts and delivers from, is not readable to this check, so the owner directory that file names still draws the warning.
The default home's own `wow-admin` still scans that shared directory for a same-named repo's legacy copy, and its
refusal names a revoke, which is then run from the second home.

To retire a repo of this home, or the home itself, see *Removing a repo from this host*.

## Removing a repo from this host

This is the host-side reverse of *Adding a repo to this host*: it retires what a repository `<owner>/<repo>`, in GitHub's canonical case, left on this host when it moves to the shared template under a new clone, leaves an org, or a clone is dropped. Do the steps in order. It documents the steps and performs none. Each step names who does it and where; the operator, on the host, unless a step says otherwise. Steps 1 to 6 retire one checkout folder and are repeated for each folder being dropped. Steps 7 and 8 run only when the repo leaves this home: when it stays under a new clone, its `broker.json` and `review-poll.json` entries and `tokens/<owner>/<repo>` stay, since the new clone's container mounts that directory and a container whose mount source is missing fails to start.

1. **No lane or spec session runs in the folder's container.** This applies only when one container for the folder is running; when none is, nothing runs in one and step 2 follows. In the driver session, `/way-of-working:lanes` status lists no lane (each closed with `done` or `drop`): it prints `none`, or the `no-lanes` stop, and any other stop word does not pass. Then, on the host (not from a `docker exec` shell), run `wow-lane.ps1` with `-SpecSweep`, which lists no spec session (it kills nothing itself), then end of day with `-EndDay`, which stops the recorded container only when no lane or spec session runs in it. When the launcher refuses (it needs exactly one running container for the clone, recorded in a driver record with an origin), the operator confirms in the driver session that `/way-of-working:lanes` status lists no lane, then, once the driver session has exited, from a `docker exec` shell that no `claude` process runs, then runs `docker stop`. When the refusal is the relay probe (a VS Code attach), or the running container is not the recorded one, the operator runs `docker stop` on it with no session started in it, and step 3 exports any lane or spec leaf left on its `-tmp` volume.
2. **List what the folder left.** The containers by the `devcontainer.local_folder` label and on the folder's `-tmp` volume (`docker ps -a`, every state: the two listings *Opening it* gives under *Which path*), and the volumes named for the folder: the four *The `claude` binary* names, `<checkout folder>-home`, `-tmp`, `-venv` and `-node_modules`, and any older setup's per-folder volumes such as `-gh-config` or `-claude-config`. A VS Code clone-in-volume setup is found by its container's `vsch.local.repository.volume` label, which names the volume holding the clone.
3. **Check and export before any `docker volume rm`.** Deleting a volume deletes the only copy of what is only on it. Check every volume that holds a clone for uncommitted changes, unpushed commits and branches, and stashes, and export what it holds to the host first: `git diff HEAD --binary`, the untracked files, the base commit, a bundle of every ref (`git bundle create` with `--all`) and each stash entry as `git stash show -p --binary --include-untracked` (git 2.32 or newer) for every entry `git stash list` names. A lane or spec worktree under the lanes directory on the `-tmp` volume is not a clone: its `.git` file points into the bind-mounted checkout, whose `.git` holds its commits, branches and stashes, so git cannot run in it from the `-tmp` volume alone, and only its uncommitted and untracked files are lost with that volume; export each leftover leaf there whole, as a tar to stdout. Run the check in throwaway containers, because a session can write the clone's `.git` (*The `claude` binary*, *What this does not close*) and git honours files there that run commands. Each container uses the image the folder's container ran (`docker inspect` of that container names it), `--rm`, `--network none` and `--read-only`, mounts the volume read-only and adds no host bind mount (except for a clone in a host folder, which has no volume: mount that one folder read-only). First, in a container that runs no git, record by file presence only and never printing a file which logins each volume holds: a `gh` login (`.config/gh/hosts.yml`), a git credential store (`.git-credentials`) and a Claude login (`.claude/.credentials.json`), under the volume's root, and `hosts.yml` or `.credentials.json` directly at the root of a volume that was mounted as a config directory itself. Then, in a second container with a `--tmpfs` large enough for the clone, run git only in a fresh repository, never in the clone's own `.git`: stop unless the clone's `.git` is a directory, make the repository with `git init` in the tmpfs (with `--object-format` and `--ref-format` set to the clone's `extensions.objectformat` and `extensions.refstorage`, read as text, when set; stop on any value but `sha1` or `sha256`, and `files` or `reftable`), and copy into it, as the container's user, keeping symbolic links as links and checking that every copy succeeds, only data: the clone's `objects` without `objects/info/alternates`, its refs (`refs`, `packed-refs`, or `reftable`), `logs`, `shallow`, `HEAD`, `index` and any `sharedindex.*` files, and the working tree without any `.git` entry at any depth. Run every git command there with `GIT_CONFIG_NOSYSTEM=1 GIT_CONFIG_GLOBAL=/dev/null`, `--ignore-submodules=all` on every diff and status, and `--no-ext-diff --no-textconv` on every diff, and export untracked files without following symbolic links. A bundle that fails (a clone that borrowed objects through `objects/info/alternates`, for example) is a stop, never a sign that there is nothing to export. The outputs leave only as one stream on stdout (a tar of them), redirected to a host file. A login kept in a container's own writable layer (a clone-in-volume container with no home volume, for example) goes with step 4's `docker rm`, so read `docker diff` of each container, which lists the files its layer added by name only, for the same files before step 4.
4. **Remove the containers, then the volumes.** `docker rm` the containers, then `docker volume rm` the volumes. `docker volume rm` refuses a volume a container still uses, which is the safety net if step 2 misread a name. Removing a `-tmp` volume also deletes every lane and spec worktree under the lanes directory (as *The `claude` binary* says).
5. **Revoke each login step 3 recorded.** Deleting the file does not revoke a token or an OAuth grant. A PAT and the GitHub CLI's OAuth grant are revoked in the GitHub account's settings on github.com, a Claude login in the Claude account. Step 7 of *Adding a repo to this host* gives the same warning that an old home volume can hold a PAT login.
6. **Delete the driver record,** `<WowHome>\driver\<leaf>.json`, for the folder when it had one, in the home whose launcher recorded it.
7. **Only when the repo leaves this home: its broker and poller entries and token directory.** When it is the home's last repo, skip this step and follow the closing paragraph. Otherwise remove the repo's entries from that home's `broker.json` and `review-poll.json`; the broker re-reads `broker.json` on every pass, so it stops writing the repo's token on its next pass. Then rerun `install-host-tools.ps1` through `register-broker-task.ps1` from a current clone, for its cross-check, with the checks of step 4 of *Adding a repo to this host* around it. The install creates token directories and never removes one: remove `tokens/<owner>/<repo>` by hand under that home's tokens root (the default home's `tokens/` for a home with a `tokens-root` file), and `tokens/<owner>` too when it is then empty, since an owner directory no `broker.json` entry names draws a cross-check warning. Deleting the token file there does not revoke the installation token in it; it expires on its own.
8. **When the repo leaves for good, remove it from the Apps' installations.** Remove it from the dev App's, the loop App's and the reviewer App's installations (whoever owns each installation, in the browser).

When the repo was the last one a home served, that home's broker task and review poller task are removed with `register-broker-task.ps1` and `register-review-poll-task.ps1`, each run with `-Unregister` and that task's own `-TaskName`, instead of step 7's reinstall (a broker left running on a `broker.json` that names no repos logs a `config:` line on every retry); its token directories are then removed as step 7 says.

**Images and build cache.** With no start of day and no review running, `docker image prune` (untagged images only, never `-a`) and `docker builder prune` free what the retired setup left. `wow-review` tags its image `wow-review:` followed by the first 12 characters of the installed commit it reads from the home's `bin\MANIFEST`, and builds a new image when that tag is missing (`scripts/identity/wow-review`, its *image* step), so each reinstall of the host tools makes a new tag. Since #1590, once the host tools are reinstalled, every review run removes the older `wow-review:` tags itself with a plain `docker rmi`, keeping a tag whose commit a known home's installed `bin\MANIFEST` names or that a container names; a refused removal is only logged (its header's *Stale image tags* paragraph names the known homes and the limits). Nothing is left to remove by hand in the usual case. A tag kept for a reason that no longer holds can still be removed with `docker rmi` (no `-f`), and the next review rebuilds a missing one.

## Lanes

A lane is a second Claude session building one task in parallel with the driver session. The
driver runs in `/workspace`; every lane runs in the same container, in a worktree under
`/tmp/lanes/N` (`N` the task issue number); a spec session (below) gets a detached worktree
there too, named `spec-` and six letters or digits. `/tmp` is the per-repo `-tmp` volume, so it is
writable under the read-only root and the worktree's `.git` file points at a path the
container can follow. A host worktree beside the checkout cannot be used: the container sees
only `/workspace`, and its `.git` file names a host path.

- **Prepare, report on and clean up lanes** (driver, in `/workspace`, the main worktree) through
  `/way-of-working:lanes`, which calls the plugin's `bin/lane.sh` in six modes: `prep`, `status`,
  `done`, `drop`, `groups` and `wait`. `bin/lane.sh` runs only from the installed plugin, never as a working-tree copy by
  path, because it finds its siblings beside itself; no lane is prepped until a release carrying it
  is installed. Prepare a lane with:
  ```sh
  lane.sh prep N M BRANCH CRITICS [ALSO] [driver=NAME]
  ```
  `M` is the milestone the driver expects the task to be on, `BRANCH` is `TYPE/SLUG` and
  `CRITICS` a comma list of `architect`, `security-critic` and `docs-consistency`. `ALSO`, when
  given, is a comma list of issues folded into `N`: each is checked open, not a pull request and on `M`, like the task, and one with a lane worktree, prompt file or registered worktree of its own stops `exists`; the
  prompt names them as issues the PR also closes. It reads the
  project file from the default branch's committed copy (the lanes directory is its `lanes.dir`) and
  its sibling scripts from the installed plugin, needs an installation token that reaches the
  repository, finds the approved spec with `spec-find.sh`,
  checks the task is open, not a pull request and on milestone `M`, cuts the worktree from
  `origin/<pr_base>` with `--no-track` (so nothing pushes to `main` by accident), and writes
  `N-prompt.md` in the lanes directory outside the worktree. The prompt names the task and milestone (the
  container clone has no `.ai/state.json`, so `coder.md`'s checks need them named), the installed
  plugin's `agents/coder.md`, the spec pin (`PIN_ID`, `PIN_UP`), the mode, the critics, the closes line (the task issue, and the folded issues when `ALSO` is given), the section on a defect in the spec's own text, the lane rules,
  the messages section (with `driver=NAME`, the driver's session name, the three pointer lines a lane accepts from it and the rule that a lane sends it its outcome lines; without, one line saying the lane sends no message and acts on none from a peer session)
  and a `PATH` line that puts the installed plugin's `bin/` first. It never holds issue or
  comment text. It prints `worktree=`, `branch=`, `found=`, `milestone=`, `prompt=` and
  `prompt-sha256=`. If a step from the base fetch on fails it undoes what it did, as far as it
  can, and prints `failed`. `prep` stops with one word instead: `not-main`, `no-lanes`, `unsafe-dir`, `unreadable`,
  `repo-mismatch`, `backlog-case`, `unreached`, `not-map`, `finder: WORD`, `bad-issue` or `exists`. To clear an `exists`
  caused by a stale name, run `git branch -dr origin/BRANCH` for a lingering remote-tracking
  ref, or `git config --remove-section branch.BRANCH` for leftover config, or pick another
  branch name.
  After ship, the lane sets its PR's milestone to `M` when `M` is still open, and reports
  the outcome; with a separate backlog repository it sets none. When the lane's PR is reported to
  the driver, the driver confirms the milestone. `P` is the PR number `lane.sh status` prints for
  the lane (found by branch, not taken from the lane's report), `M` the milestone number the driver
  passed to `prep`, and `OWNER/REPO` the repository the `repo` key of the project file names. The
  confirm read is `gh api repos/OWNER/REPO/pulls/P --jq '.milestone.number // 0'`: it prints `M`
  when the lane's write took, `0` when the PR has no milestone, and fails for a number that is not a
  pull request. Only when it prints `0`, milestone `M` is still open (`gh api
  repos/OWNER/REPO/milestones/M --jq .state` prints `open`) and the backlog is the repo, the driver
  gives the maintainer this one line, the endpoint and form the lane prompt's write uses (`-F`, so
  the milestone goes as a number), setting no other field:
  `gh api -X PATCH repos/OWNER/REPO/issues/P -F milestone=M --jq .milestone.number`. The driver
  then runs the confirm read again; the write took only when it prints `M`. With a separate backlog
  repository no milestone is set.
  The `PATH` line is written by the script and its text is checked by the fixture. A Bash tool
  call does not keep exports, so the lane prefixes the line, and checks that `command -v
  spec-find.sh` finds the installed plugin's copy, on every call that runs a plugin script. No lane
  has run it that way yet.
- **Report on the lanes**: `lane.sh status` prints one tab-separated row per lane, ordered by issue:
  the repository, `<backlog repo>#N`, the branch, the PR (`#P STATE`, `-` for none, `ambiguous`), a display-only
  checks word and the spec (`found` or the finder's word), or `none`. It removes and edits nothing, but fetches the default branch, as every mode does. Two code
  repositories sharing a backlog can each hold a lane `N`, which is why the repository and the
  backlog number are both printed. `/way-of-working:pr-checks` stays the merge verdict.
- **Another repo on the same host.** The same installed `wow-lane.ps1` starts a lane for another
  repository, given that repository's `-Clone` and `-Reference`, or its `-Repo`. The command carries the hash that
  `prep` printed in that repository's container, that repository's issue, and the model from that
  repository's `models.coder`. A lane belongs to its container, so `prep`, `status`, `done` and `groups` run in
  the container of the repository the lane is for.
- **Start the lane** (#762) from the host, in its own terminal, from `pwsh` 7.2+, as the installed
  copy beside the driver launcher:
  ```powershell
  pwsh -File $env:WOW_HOME\bin\wow-lane.ps1 -Clone <clone> -Reference <other clone> -Issue N -Hash HASH
  pwsh -File $env:WOW_HOME\bin\wow-lane.ps1 -Repo <owner/name> -Issue N -Hash HASH
  ```
  The second form reads both paths from the driver record (see *Opening it*). `HASH` is the `prompt-sha256` that `prep` printed, and
  stays in the short form, since it binds the prompt file. It takes `wow-driver.ps1`'s `-Clone`,
  `-Reference`, `-WowHome` and `-Base`, and `-Remote` names the remote in the Reference only. Before
  any interactive `docker exec` it checks the installed copy (the MANIFEST), the arguments, that
  the clone has exactly one container, running, and the Reference none, that the driver
  record names that container and the clone, and the relay probe; for every mode it refuses a
  record with no origin and one whose origin differs from the Reference's, then reads the model
  (`models.coder`, not for `-SpecSweep` or `-EndDay`) and the lanes directory (`lanes.dir`) from the Reference at
  `-Base`, refusing every mode when `lanes` is not declared or its `dir` is bad (the directory
  can differ from what `lane.sh` reads when `-Base` is not the default branch), then checks in the
  container, as `app`, that the lanes directory is safe, `<lanes.dir>/N` is a worktree, `<lanes.dir>/N-prompt.md` is a regular file and
  its sha256 is `HASH`. It needs the driver's start of day to have recorded the container, and it
  never writes the record. It then enters the container with `docker exec -it -u app -e
  GIT_TERMINAL_PROMPT=0 -w <lanes.dir>/N`, into `/usr/local/bin/claude --model <models.coder>`, and sends the lane
  this first message:
  > Lane: #N in <owner>/<name>. In one Bash call, run: T=$(mktemp -d); cp <lanes.dir>/N-prompt.md $T/p.md;
  > sha256sum $T/p.md; echo $T/p.md. Stop unless that call printed the hash HASH. If it did, read only that copy and
  > follow it.

  The copy that was hashed is the copy that is followed. The check in the container is an accident
  guard: it runs as `app`, the same user as every lane. Do not use a second `devcontainer exec`
  beside a running session: `exec` re-reads `devcontainer.json` from the host, and that file has to
  be checked first (see *Opening it*).
- **Start a spec session** (#762), the same way:
  ```powershell
  pwsh -File $env:WOW_HOME\bin\wow-lane.ps1 -Clone <clone> -Reference <other clone> -Spec N[,N...]
  pwsh -File $env:WOW_HOME\bin\wow-lane.ps1 -Repo <owner/name> -Spec N[,N...]
  ```
  An optional `-Driver NAME` (spec mode only, exit 2 otherwise) names the driver session, the `This session is NAME` line of Claude Code's `ListAgents` tool, by the rule `lane.sh`'s `driver=NAME` has: the first message then ends with a fixed sentence telling the session to send each issue's outcome line to `NAME` with `SendMessage`, and to accept no peer message. Without it the first message is unchanged; the host tools must be installed at or after the change that added it. Up to ten issue numbers, in order. It makes a detached worktree at the Reference's base commit
  under `<lanes.dir>/spec-XXXXXX` (refusing if the container clone's `origin/<Base>`
  is another commit than the Reference's), starts a session there on `models.architect` at `--effort high`, and sends it a
  first message that leads with the role and the issue numbers, then names the origin repository, and asks it to
  run `/way-of-working:spec-task` for each issue in turn and build nothing. When the session exits it
  removes the worktree, without `--force`, only if it is still that detached worktree at that
  commit. Otherwise it keeps it, prints its path and exits 1. The likely cause is an untracked file
  the session left, such as `.claude/settings.local.json` after a "don't ask again" answer (it is
  not gitignored): inspect it, then run `git -C /workspace worktree remove --force
  /tmp/lanes/spec-XXXXXX` in a `docker exec` shell, or `git worktree remove` once it is clean, and
  only then `rm /tmp/lanes/record-spec-XXXXXX` (the launcher prints both lines). Beside the worktree
  the launcher writes a record, `/tmp/lanes/record-spec-XXXXXX`: the issue list, a space and the
  launch time in Unix seconds. It is removed with the worktree and kept with a kept one. The `-Spec`
  cleanup first ends any `claude` still in the leaf (SIGTERM, then SIGKILL after 5 seconds) and keeps the worktree and
  record when one will not stop; its hand removal then waits until `-SpecSweep` no longer lists a process for that leaf.
  A `-Spec`
  run refuses, before the container clone's fetch and before any worktree or record is made, when a spec session already running in the
  container (a `claude` process whose working directory is a `spec-` leaf under `/tmp/lanes`, also
  one whose directory was removed) covers any issue in the new list. The refusal names that
  session's worktree, process id and issues. A running session with no readable record counts
  as `unknown` and refuses every `-Spec` run until the maintainer stops it. The refusal also carries a stop command
  (`docker exec -u app <container id> kill <process id>`) for a leftover, to be run only when no open window still runs
  that session and `-SpecSweep` still lists that process. The remaining limit: when the launcher ends before its cleanup
  runs (as when its window is closed), the in-container `claude` keeps running with its record, counts for its own issues
  only, and the refusal names its stop command. This is an accident
  guard: two runs started close together can both pass it. `lane.sh done` neither sees nor
  removes a spec worktree.
- **List spec sessions** (#891):
  ```powershell
  pwsh -File $env:WOW_HOME\bin\wow-lane.ps1 -Clone <clone> -Reference <other clone> -SpecSweep
  pwsh -File $env:WOW_HOME\bin\wow-lane.ps1 -Repo <owner/name> -SpecSweep
  ```
  It lists every spec worktree directory, spec record and running spec-session process under
  the lanes directory, one line per running session and per leaf with none, with the issues and the launch time from the record (`unknown`
  without a readable one) and the process id (`no process` for a kept directory or an orphan
  record; a directory that is gone is marked so). It kills and removes nothing and starts no session, but it fetches in the Reference, as the other
  modes do: stopping a stray session, and removing its worktree and then its record, are done by hand.
  It runs the same origin check as the lane and spec modes, so it refuses a driver record with no
  origin or another repository's, and needs the Reference to fetch. The sweep refuses, listing
  nothing, when the lanes directory in the container is a link, not a directory, or
  not owned by the container user, as the lane and spec modes do; a missing lanes directory is not refused.
- **End of day** (#1381):
  ```powershell
  pwsh -File $env:WOW_HOME\bin\wow-lane.ps1 -Repo <owner/name> -EndDay
  ```
  Stops the repo's recorded container (`docker stop`) unless a lane or spec session is still running in it.
  It runs the same checks as the sweep, the relay probe included, without the model read, then one
  non-interactive `docker exec -u app` asks whether any `claude` process the container user owns has a
  working directory under the lanes directory (a lane's `<lanes.dir>/N` or a spec session's `spec-` leaf,
  also one whose directory was removed). If one does, it refuses and runs no `docker stop`; if the walk of
  `/proc` finds no such process and saw its own process id, it stops the container, prints `stopped <id>` and
  exits 0; any other answer refuses, so a walk that sees nothing never reads as idle. The walk also runs when the lanes directory itself was removed, so a session left running in it still refuses the stop. It does nothing else: no handoff check and no cleanup. The
  driver session running in `/workspace` does not count as busy, so the stop also ends that driver session.
  It is exclusive with `-Issue`, `-Hash`, `-Spec` and `-SpecSweep` (exit 2). A session started between the
  check and the stop is not caught.
- **Driver handoff points** (#729). The driver runs `/way-of-working:handoff` after each lane PR
  merges and its `lane.sh done N` has run, after each batch of spec sessions, and whenever the
  status line shows `handoff` (60% or more of context used), rather than only when the context runs low.
- **Context controls** (#729). The project `.claude/settings.json` sets a status line that shows
  `ctx NN%`, the integer part of the session's context use (`ctx --` before the first message). The
  plugin's `PreCompact` and `PostCompact` hooks fire on an automatic compaction only (matcher `auto`):
  the first adds instructions to the summary to keep the next action, any open gate and every in-flight
  lane, and the second shows a line telling the driver to run handoff before new work. Both stay silent
  in a lane or spec worktree and outside a main worktree, never block a compaction, and a manual
  `/compact` runs neither. At 60% or more of context used the line reads `ctx NN% handoff` (#792). Lane state
  reads `lanes: { dir: /tmp/lanes }` in `.ai/project.yml` (#793; kept by the maintainer or driver), and
  `bin/lane-state.sh` lets handoff record the live lanes and
  resume report them, and `lane.sh status` reads it with `lane-state.sh` too.
- **Identity.** Every session, driver or lane, acts as the dev App through the container's `gh`
  shim and git credential helper. Do not prefix commands with `GH_TOKEN`. Suites run natively
  (no WSL), and commits are unsigned (`WB-D25`), so no `timeout 90` around signing.
- **Runtime of `tests/identity-review.test.sh` (#755).** Run alone on the container as built
  (GNU `timeout`), it takes 26 s on 28 cores (`nproc`), its sections running at once (#955); it took
  92 s before that. With the uutils `timeout` first on `PATH` the run with the sections one after
  another took 775 s, measured before #935, which overruns even the Bash tool's 600 s maximum (its default is 120 s). The cause is
  the `timeout` build: a run makes about 7,500 `timeout` calls across the launcher's wrapped
  docker and gh calls. An isolated `timeout 5 true` measured 62.2 ms with uutils against 0.8 ms
  with GNU, a 61.4 ms difference; that varies with load, and the suite's effective overhead is
  higher, about 90 ms per call. The other uutils tools' share was not measured. Run the suite
  alone, in its own Bash call, with the tool timeout at least 52 s (twice the 26 s). On a container whose
  `timeout --version` names uutils, the bound is about 1550 s: run the suite in the background, or
  stop and ask the maintainer. `scripts/test-all.sh` starts this suite with its pool; run it in one
  Bash call at the tool's 600 s maximum and stop and report if that call times out. If `command -v timeout` prints `/usr/bin/timeout`, the container
  predates #741 and the maintainer recreates it, on the host: after every lane, every spec session and the driver
  session have exited, `docker stop` the container, then run the driver launcher (start of day), and run *The check after a rebuild* in
  *GNU coreutils, not uutils*, which is also how to tell such a container. If it prints another
  path, a uutils copy in `~/.local/bin` shadows the links: the maintainer removes that copy (it
  survives a recreate, so recreating does not fix it).
  A lane never recreates the container.
- **Reviews** still run on the host through `wow-review`; in the container
  `/way-of-working:architect-review` prints the launcher command.
- **Lane rules that still apply:**
  - Lanes never run `/way-of-working:resume`, `/way-of-working:handoff`,
    `/way-of-working:plan-sprint` or `/way-of-working:archive-sprint`, and never write the `.ai/` cursor (another `.ai/` path only when the
    spec's *Files touched* lists it).
  - A lane never merges, approves or force-pushes. It works in its own worktree and does not
    edit `/workspace`'s working tree (the worktree's `.git` lives under `/workspace/.git`, so its
    commits and refs land there).
  - A session that drafted a spec, or read an issue's body, never builds that issue.
  - Every PR needs a code-owner approval; approving one with auto-merge armed merges it.
- **Cleanup** after the lane's PR merges (driver, in `/workspace`, and only after the lane
  session has exited): `lane.sh done N`, through `/way-of-working:lanes`. It removes the worktree, deletes the branch
  and removes the prompt file, but only if a same-repository PR from that branch merged into
  the base and `prune-verdict.sh` reads `delete`; the branch is deleted with `git update-ref -d`
  against the judged tip, never `git branch -D`.
  - On `kept X skip-ahead` or `kept X skip-unfetchable`, the worktree stays. Inspect it, then
    you may run `git worktree remove` and keep the branch.
  - On `missing`, run `git worktree prune --dry-run -v` first, since `git worktree prune`
    prunes every stale entry, other lanes' and kept spec worktrees included.
  - After its success lines `done` prints `next` lines: the groups `lane-groups.sh` computes for the
    task's milestone, less the issues of live lanes and issues whose `shared` field names one, or
    `next none` or `next unreadable`. A live lane is a lane worktree `lane-state.sh` lists (not a
    directory), and stays live until its own `done` or `drop`, merged or not. It is checked for path overlap
    whatever its issue's milestone, but only when `lane-groups.sh` could read its spec paths. A
    `lane-state.sh list` that fails or prints `unreadable` makes the result `next unreadable`. A live
    lane whose spec paths `lane-groups.sh` could not read is named on a `next caution:` line after the
    `next` lines, rather than left out silently. The lines never change its exit status.
  - `not-main`, `no-lanes`, `unsafe-dir`, `unreadable`, `repo-mismatch`, `backlog-case`, `not-map`, `no-lane`,
    `not-merged`, `ambiguous` and `kept X unreadable` remove nothing, and so does
    `kept X checked-out` unless the second checkout appears just before the worktree is removed.
    `dirty` leaves the worktree and branch. An `unreadable` after the worktree was removed (the
    re-read of the worktree list failed) leaves the branch, its config and the prompt file: finish
    by hand. `kept X moved` (the branch holds a commit the lane
    made after the verdict) and that late `kept X checked-out` leave the branch and the prompt
    file for you to look at; the worktree is already gone.
  - `failed` means the config probe or removal, or the prompt file removal, failed after the
    branch was deleted; finish by hand with `git config --remove-section branch.X` and `rm` of
    the prompt file.
- **Drop** a lane that will not merge (driver, in `/workspace`, and only after the maintainer says the
  lane session has exited or was never started): `lane.sh drop N [discard]`, through `/way-of-working:lanes`. It removes the worktree,
  deletes the branch with `git update-ref -d` against the tip it counted, and removes the branch
  config and the prompt file, with the success lines `done` prints. It refuses with `pushed` when
  the branch exists on origin, `has-commits` when the branch holds a commit not on the base, and
  `dirty` for an unclean worktree unless `discard` is given, which discards uncommitted changes
  only; a pushed or committed lane is removed by hand, or merged and cleaned up with `done`.
- **Fallback**, untried: if lanes in one container stop working, use one full clone and one
  container per lane, as *Opening it* describes. Each clone gets its own home volume, so the
  Claude login and the plugin install happen once per clone.

**Trial record.** The first container lane (#707) was built by the hand steps this section then described, and the proposed shape
worked as written: it launched with no changes, read its spec through the finder, built, ran
the gate natively, ran `critic-gate`, and shipped as the dev App with auto-merge armed. Nothing
in the procedure changed. The trial filed follow-ups #727, #728 and #729.

### Shell shortcuts

Three shortcuts in the host PowerShell profile are the short form of the `-Repo` commands this doc lists: the
`wow-driver.ps1 -Repo` form in *Opening it*, and the `wow-lane.ps1 -Repo` forms in the *Lanes* bullets *Start the lane*,
*Start a spec session*, *List spec sessions* and *End of day*.

- `wowd <owner/name> [more arguments]` runs `pwsh -NoProfile -File <home>\bin\wow-driver.ps1 -Repo <owner/name>` followed by the further arguments.
- `wowl <owner/name> [switches]` runs the same with `wow-lane.ps1`, passing every further argument on (`-Spec`, `-Issue`/`-Hash`, `-SpecSweep`
  and the rest). A list after `-Spec`, as in `-Spec 7,8`, goes on as one comma-joined argument. It is the short form of the
  `wow-lane.ps1 -Repo` commands `/way-of-working:lanes` prints, on a host where the install wrote the block; the `pwsh -File` form is the
  fallback, run from the `bin` of the home that repository's first start of day ran from (step 4 of *A second org's home*: a launcher keeps
  its driver records in the home it runs from). A shortcut reaches a repository's driver record only when that first start of day ran from the home
  whose `broker.json` names the repository's owner.
- `wowend <owner/name> [more arguments]` is `wowl <owner/name> -EndDay` followed by the further arguments.

`install-host-tools.ps1` writes and updates them, in the block of `$PROFILE.CurrentUserAllHosts` between the lines
`# >>> way-of-working launchers >>>` and `# <<< way-of-working launchers <<<`, touching only the text between the markers. A second run
leaves the profile unchanged, and each run prints one line saying the block was added, updated or unchanged (`-ProfilePath` names another
profile file). The block is written through the existing profile file, so the file keeps its mode and every hard-linked name of it gets the new bytes; a read-only profile is reported not written. The limit: a write that fails or is cut off part way can leave the profile partial, so a not-written line can mean a partial file. A first argument the launchers' `-Repo` rule would refuse (owner/name, each half letters, digits, `.`, `_`, `-`) throws the usage line. A hand-installed block whose end line is not the install's end marker is reported and left alone until fixed by hand.
A new shell picks the block up; an open one dot-sources `$PROFILE.CurrentUserAllHosts` or is reopened.

`$WowHomes` in the block maps each owner to its identity home. The install derives it from the default home and the homes beside it (same
parent folder, not a link) that hold a `broker.json` and a valid `tokens-root` file, naming the owners of each home's `broker.json`
entries, so a new org gets its entry by naming its owner in that home's `broker.json` and re-running the install. An owner is looked up
ignoring letter case, and an unknown owner throws. The limit: only a second home in the same parent folder as the default home is mapped
(*A second org's home* asks only for the same volume), and every install rewrites the block without any other home. An owner two homes
name is left out, with a line saying so.

With `WOW_PROFILE_ECHO=1` a shortcut prints the command (`pwsh -NoProfile -File <script> -Repo <owner/name> ...`) instead of running it.
A repository's first start of day still runs `wow-driver.ps1` directly with `-Clone` and `-Reference`.

## Hazards that remain

- **`/workspace` is read-write**, so a session can edit `.devcontainer/` (an `initializeCommand`,
  wider mounts) and the host runs it at the next `devcontainer up`, Reopen or Rebuild. The launcher
  compares `.devcontainer/` with the committed copy it reads through the API (at a commit the compare API
  places on the origin's base branch, not from a clone a container can reach) before every `up`, and offers
  no `devcontainer exec`. Its start-of-day order is: it lists the clone's containers and refuses to start
  a day while one runs (it attaches instead only to the one recorded, running container), compares,
  recreates and enters with `docker exec`. The compare only holds while no
  container that mounts the clone is running, since any of them can write the file, so a running session could
  change it between the compare and the CLI's read; that also means no second `devcontainer exec`
  shell beside a running session, since `devcontainer exec` re-reads the host file. A `docker exec`
  into the recorded running container, which is what attach, lanes and spec sessions do, reads no host file and is
  allowed. The reasons: the CLI runs `initializeCommand` on the host on each `up`, even
  against a container that already exists, and `exec` re-reads `.devcontainer/devcontainer.json`
  from the host each call (its `remoteUser`, with any `${localEnv:*}` it names resolved from the
  host's environment), so a session's edit could copy a host environment variable into the
  container. A container created before this change keeps its old lifecycle commands until it is
  recreated, so it has no backstop.
- **VS Code's forwarded git credential channel (#720, `WB-D33`).** A VS Code attach opens it, and
  the fix is not to attach. Tested on 2026-10-17 with the VS Code user setting
  `dev.containers.gitCredentialHelperConfigLocation` at `none`: every attach still creates the
  helper client (`/tmp/vscode-remote-containers-<uuid>.js`), its socket and
  `REMOTE_CONTAINERS_IPC`, and calling the client directly returned the host's GitHub credential,
  so a process in the container could act on GitHub as the human. Keep the setting at `none`
  anyway, in every VS Code profile that keeps its own settings, as defense in depth for an
  accidental attach. The container's `postStartCommand` removes only the helper client,
  `/tmp/vscode-remote-containers-*.js`, at every start, and its `postAttachCommand` only warns that
  the repo is opened through the launcher, as the template's do (`WB-D33`, amended by `#1226`):
  a backstop only. The relay VS Code starts keeps running inside the container after its socket
  path is removed, and VS Code may recreate the files at a later attach or reconnect, so an
  accidental attach is narrowed, not closed. **One limit follows from the narrowed removal:** after
  an attach, a file of that prefix that is not a `.js` file (the IPC socket) stays on the `-tmp`
  volume, which survives a recreate, so the launchers' relay probe (attach and every lane run, not
  start of day) keeps refusing after the start-of-day recreate until the leftover files are
  removed in the container start of day created: `docker exec -u app ID /bin/sh -c "/bin/rm -f
  /tmp/vscode-remote-containers-*"`, with `ID` the id the start-of-day run printed as `started ID`
  (the shell expands the glob; `docker exec` alone would pass it literally and remove nothing),
  then the same `docker exec -u app ID /bin/sh -c` form running `/bin/ls -d
  /tmp/vscode-remote-containers-*` lists no file. Removing the `-tmp` volume instead would also
  delete every lane and spec worktree under `/tmp/lanes`. The check, from a `docker exec` shell, starts with the no-channel
  test: `echo "${REMOTE_CONTAINERS_IPC:-unset}"` prints `unset`,
  `ls /tmp/vscode-remote-containers-* 2>/dev/null` prints nothing, and
  `grep -la '[v]scode-remote-containers-server\|[v]scode-server' /proc/[0-9]*/cmdline 2>/dev/null`
  prints nothing. Anything but `unset` from the first, or any output from the second or third,
  fails the check. The first cannot see a live channel at all (the variable exists only in VS Code's own
  processes), and the second cannot see a relay left running after its socket path is gone;
  the third can, within this container.
  After an accidental attach, close the VS Code window (or it will offer to reconnect) and stop
  the container at once (`docker stop`), which ends the relay, so that the next driver launcher run takes
  the start-of-day path;
  the exposure runs from the attach until that stop. A running Claude session, or code from a PR it
  builds, counts as untrusted, so in normal use treat every credential the host's git helpers can
  return (each GitHub account, each host) as exposed and rotate it, and sign out of the GitHub account in VS Code and revoke its OAuth grant on github.com, since the git askpass channel an attach opens answers with that sign-in. The start-time removal also
  loses a race against a process already watching `/tmp`, which can read the new client and
  connect before the removal runs.
  On the CLI path the test is the second and third checks plus the launcher's container listing. Do not
  run the masked credential test below there: when the `ls` check printed nothing no client file
  exists, so it has nothing to call and its lack of a `password=`
  line proves nothing. It is the diagnostic that established #720, kept for a maintainer
  investigating an attach, run from the VS Code-attached terminal of that attach (the client finds
  its socket through `REMOTE_CONTAINERS_IPC`, set only there), only while a client file is still
  there (when the `ls` check printed one), and only if the maintainer chooses to delay the stop:
  running it pulls the host credential into the container. It hides any secret it gets on screen.
  A pass is a well-formed helper reply with no `password=` line and no sign-in prompt on the host;
  an error or empty output is not a pass:
  ```sh
  N=$(ls -d ~/.vscode-server/bin/*/node | head -n 1)
  H=$(ls /tmp/vscode-remote-containers-[0-9a-f]*.js | head -n 1)
  printf 'protocol=https\nhost=github.com\n\n' | timeout 30 "$N" "$H" git-credential-helper get 2>&1 \
    | sed -E 's/^(password|oauth_refresh_token)=.*/\1=<present, hidden>/'
  ```
- **A forwarded host ssh-agent** is not blocked: git's SSH remotes are rewritten to https, but
  `ssh git@github.com` would authenticate with a GitHub key loaded in the host agent. Keep no
  GitHub key in the agent that VS Code forwards, and no key that is registered on GitHub as a
  signing key: `git -c gpg.format=ssh -c user.signingkey=... commit -S` (or `tag -s`) would sign as the human through
  it, and the commit would show Verified.
- **A forwarded GPG agent socket** was not found by the live check on 2026-10-17, which ran from
  a VS Code-attached terminal and says nothing yet about the CLI path; run the check in "What it
  still carries from the template" after the first `up`, and again after a Dev Containers CLI update
  (`WB-D25`, #574).
- **A reused home volume** can hold a human `gh auth login` PAT from an earlier container; the
  shim overrides it, but `/usr/local/libexec/gh-real` does not. `docker volume rm <checkout folder>-home`
  before first use.

## What it still carries from the template

The host's `~/.gitconfig.d` is mounted read-only, and `git-identity.sh` copies the author name
and email from it, so commits carry the human's author identity and are pushed by the App.

It carries **no commit signing** (`WB-D25`, #574). Container commits and tags are unsigned:
the flavour image removes `gpg`, `gpg-agent`, `gpgconf`, `gpg-connect-agent` and `gpgsm` and
writes its unsigned marker, which keeps `commit.gpgsign` and `tag.gpgsign` off, not `containerEnv`, which `devcontainer.json` no longer carries (a repo-local
`gpgsign = true` wins, and the commit then fails for want of gpg); the
template's `gpg-check.sh` does not run at start.
`main` stays signed because every merge is a squash merge, which GitHub signs.

Deleting the tools does not by itself prove VS Code stops forwarding the agent socket, and if an
agent is still forwarded, any process in the container can sign as the human by talking to the
socket directly. The live check came back empty on 2026-10-17, during the #397 cutover attempt,
from a VS Code-attached terminal: that says nothing yet about the CLI path.
Run it from a `docker exec` shell:

```sh
find /home/app /tmp /run /var/tmp /dev/shm -type s -name 'S.gpg-agent*'
```

Those are the writable mounts where an agent socket can land, which `find -xdev` from `/`
would skip. Output means a socket is forwarded; no output is the pass. A "Permission denied"
line is not a pass: rerun it with `docker exec -u root`.
A socket file that predates the container's start and refuses a connection is a dead file left on the
home volume by an earlier container, not a forwarded socket (python `socket.connect` shows `ConnectionRefusedError`);
`docker volume rm <checkout folder>-home` clears it.

## Claude login

`claude /login` once inside the container, from a `docker exec` shell. The credential lives in the per-checkout home volume
`<checkout folder>-home`, and `docker volume rm <checkout folder>-home`
removes it. The login lives on the volume; the binary does not.

## The `claude` binary

- **Where it comes from.** The `FROM` image's flavour (603-Identity/devcontainers):
  `/usr/local/bin/claude`, root-owned, at a pinned version checked at build time against its
  SHA-256. Auto-update is off through `DISABLE_UPDATES` and `DISABLE_AUTOUPDATER` as image `ENV`
  and through the root-owned `/etc/claude-code/managed-settings.json`, which a settings file cannot
  override, sets both in `env` and pins the version with `requiredMinimumVersion` and
  `requiredMaximumVersion`; its content comes with the `FROM` digest. The build checks the base
  image's `claude` against the Dockerfile's `CLAUDE_VERSION` and fails on any other version. The read-only root filesystem
  keeps the binary from being replaced, but not an updater writing a newer copy to `~/.local` on
  the home volume, so those settings are the control. `DISABLE_UPDATES` blocks a manual
  `claude update` as well. After a rebuild,
  `stat -c '%U %a' /etc/claude-code/managed-settings.json` prints `root 444`. Per Claude Code's
  managed-settings documentation ("How Claude Code combines managed sources"), `env` merges per
  variable across managed sources, so server-managed settings, if this account ever receives them,
  override this pin only if they set `DISABLE_AUTOUPDATER` themselves.
- **How to bump it.** A bump of this container's `claude` comes with a `FROM` bump (a new digest
  from the flavour's "Build images" run, which `verify / verify` checks), and is one PR that changes
  the `FROM` digest, the three `CLAUDE_VERSION` lines (`.devcontainer/`, `scripts/identity/review/`
  and `scripts/loop/` Dockerfiles) and the two `CLAUDE_SHA256` values (the review and loop
  Dockerfiles'). Take the sha256 from that version's release `manifest.json` (the `linux-x64`
  entry). When Dependabot opens the `FROM` bump, the version edits go into that same PR. Dependabot
  does not track the pins, and `tests/review-image.test.sh` fails while the three versions differ.
  The weekly `claude-pin-check` workflow opens a notice issue when the release feed's latest version
  is newer than the pin, and opens no second one for the same latest version while one is open. When
  it files one for a newer version it also closes its own older open notices. The dev container's
  own check runs only when its image is built, and no PR check builds it (`verify / verify` is not a
  required check), so before approving any `.devcontainer` `FROM` bump, and only once
  `verify / verify` is green on the PR head or the `gh attestation verify` command in
  `.devcontainer/Dockerfile`'s header has passed for the new digest, the maintainer builds the image
  on the host (`docker build` of `.devcontainer`), which fails while `CLAUDE_VERSION` differs from
  the new base image's `claude`. A `FROM` bump needs the container recreated too; after it merges,
  recreate it: after every lane, every spec session and the driver session have exited,
  `docker stop` it, then run the driver launcher (start of day), then run the live-run check under
  *Opening it*. Then re-run the review container's managed-settings probes on the new version, per
  *After a Claude Code bump* in `docs/identity/REVIEW-LIVE-RUN.md`.
- **Clearing a stopgap install.** A copy from the native installer lives on the home volume, and
  `~/.local/bin` leads `PATH`, so it shadows the image's. Remove `~/.local/bin/claude` and
  `~/.local/share/claude`, then check with `command -v claude` (should print
  `/usr/local/bin/claude`) and `claude --version` (should print the pinned version).
- **What this does not close.** The binary cannot be modified, but which `claude` runs can be:
  anything earlier on `PATH` shadows it (`type -a claude` lists every match). Hooks in
  `~/.claude/settings.json` and startup code in `~/.bashrc` are still on the writable home volume, as are, for
  example, `~/.profile`, `~/.claude.json` and `~/.local/bin`, so a session can still persist code
  that runs in the next one. The VS Code extension's own `claude` is outside the pin too (VS Code
  attach is unsupported here). `docker volume rm <checkout folder>-home <checkout folder>-tmp <checkout folder>-venv <checkout folder>-node_modules`
  (after removing the containers that use them; removing `-tmp` also deletes every lane and spec worktree under `/tmp/lanes`) resets the container's own state, not the `/workspace` checkout, whose `.claude/` and
  `.git/hooks` or `.git/config` a session can also write and which must be checked separately.

## GNU coreutils, not uutils

- **Why.** The base image is Ubuntu 26.04, where the plain coreutils names (`timeout`, `date`,
  `tail` and the rest) are the Rust uutils build. Its `timeout` adds about 100 ms to every call,
  which `scripts/identity/wow-review`, `tests/identity-review.test.sh` and other suites and plugin
  scripts pay, and some uutils tools give wrong results: `date +%s%3N` ignores the width and prints
  nanoseconds. CI and Git Bash run GNU, so the container was the odd one out (#741).
- **Where it comes from.** The `FROM` image's flavour links the GNU tools under their plain names
  in `/usr/local/bin`, which comes before `/usr/bin` on `PATH`; how it does so is reviewed in
  603-Identity/devcontainers, and this repo's Dockerfile builds none of it.
- **What it covers.** Parity with CI for coreutils only. The container's `awk` (mawk) and `sh`
  (dash) are unchanged. `tests/dev-token.test.sh` assumes GNU `date`.
- **What it does not cover.** Callers that bypass `PATH` still get uutils: absolute `/usr/bin/...`
  or `/bin/...` paths (`/bin` is the usrmerge link to `/usr/bin`), a `PATH` reset to
  `/usr/bin:/bin`, and `env -i` with no `PATH` (libc's default is `/bin:/usr/bin`). A
  `#!/usr/bin/env` shebang runs only `env` itself from uutils; the script's own calls go through
  `PATH` and get GNU. Anything earlier on `PATH` wins, and `~/.local/bin` leads it. The
  uutils-only extras (for example `hashsum`) and `/usr/sbin/gnuchroot` are not linked. The review
  image and the loop image are separate (#760).
- **The check after a rebuild**, which comes after every lane, every spec session and the driver session have exited, `docker stop` of the
  container, and the driver launcher (start of day):
  `command -v timeout` prints `/usr/local/bin/timeout`, `timeout --version` names GNU coreutils on
  its first line, `date +%s%3N` prints 13 digits, and `ls ~/.local/bin` lists no coreutils name (a
  copy there, on the home volume, would shadow the links).

## PowerShell

- **Where it comes from.** The image (#893): the `linux-x64` tarball of the version in
  `PWSH_VERSION` in `.devcontainer/Dockerfile` (this repo's two extras on top of the flavour are that tarball and the
  `CLAUDE_VERSION` build argument with its build-time check that the base image's `claude` reports it), the tarball's
  SHA-256 (`PWSH_SHA256`) checked at build time
  with `sha256sum -c`, extracted root-owned and without group or other write under `/opt/microsoft/powershell/7` and linked from
  `/usr/local/bin/pwsh`. A build-time assertion fails the build if `pwsh` does not run or reports
  another version. This is what lets `tests/identity-launchers.test.sh` and
  `tests/identity-broker.test.sh` run in lanes instead of printing `SKIP - pwsh not on PATH`.
- **Why invariant globalization.** `pwsh` runs with `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1`, so it
  needs no `libicu`. The base image ships no apt lists, and a build-time package fetch the `FROM` digest does not pin is
  refused here. Telemetry is off
  (`POWERSHELL_TELEMETRY_OPTOUT=1`). Both are set by one `ENV` line in the Dockerfile, which `docker exec`
  also sees.
- **How to bump it.** Edit both `ARG` lines. Dependabot does not track a pin inside a `RUN`. Take the
  hash from the release's `hashes.sha256` list (the `linux-x64.tar.gz` entry) and confirm it by
  downloading the file and running `sha256sum` on it. Then recreate the container by the
  procedure in *The `claude` binary*.
- **What it does not cover.** Only this image: the review and loop images are unchanged. A `pwsh`
  earlier on `PATH` shadows it. Under invariant globalization culture-aware string comparisons run
  ordinal, so a sort or comparison result can differ from CI and the host.
- **The check after a rebuild**: `command -v pwsh` prints `/usr/local/bin/pwsh`, `pwsh --version`
  names the pinned version, and `sh tests/identity-launchers.test.sh` and
  `sh tests/identity-broker.test.sh` no longer print their pwsh SKIP line (the broker suite's Task
  Scheduler case skips off Windows and runs in CI's `tests-windows` job).

## Adopted from the template, and not

The template's `devcontainer-image.yml` (`verify / verify`) and `secret-scan.yml` (`secrets / scan`)
are adopted, unchanged, and are not required checks: making either one required is a ruleset
decision for the maintainer, so a red result blocks no merge. The template's
`architect-review-gate.yml` is not adopted: this repo keeps its own gate workflow of that name
(#458, `WB-D37`). The attestation command to check the pinned digest by hand is in
`.devcontainer/Dockerfile`'s header (this repo's copy of the command names `devcontainer-devapp`, the image its `FROM` line uses, where the template's names the tofu variant).
