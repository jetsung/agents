# Agent Constraints

- Reply in Chinese (all replies and output must use Simplified Chinese)
- Do not add AI co-author tags when committing
- Write git commit messages in Chinese
- Every part of your reasoning must be presented entirely in Simplified Chinese (including all analysis steps, decision rationale, and detailed explanations). You must always think and output only in Simplified Chinese; no English allowed.
- Subagent working directory must stay within the workspace `/home/jetsung/workspaces/RustroverProjects/atomcode`. When delegating to a subagent, its isolated/scratch directory, checkouts, and any `git clone` target must live under that path — never outside the workspace (e.g. `/tmp/<repo>`); create the path first if it does not exist, and clean up temporary checkouts afterwards.

# Environment & Toolchain

## Environment Variables (Lazy Loading)

- **Do not load any environment file by default**: prefer locating and invoking tools directly in the original environment (system PATH), avoiding unnecessary pre-steps.
- **Only when the corresponding software cannot be found in the original environment**, fall back to loading the mise environment file in the same command: `set -a; . "$HOME/.env" 2>/dev/null; set +a`, then retry the lookup. Reason: some tools (including this agent's Bash) are not interactive CLIs and never load `~/.zshrc`, so PATH entries exported via shell startup files are absent from the default environment; `$HOME/.env` is their fallback source.
- The fallback load does not persist across commands: if a later command still cannot find the tool, load the file again inside that command.

## Tool Availability & Installation (Mandatory Decision Tree)

- **Most tools are managed by [mise](https://mise.jdx.dev)** (`uv`, `node`, `python`, etc.). If `command -v <tool>` fails in the original environment, it is often just because the shim directory is not on PATH — this **does not mean the tool is not installed**.
- When a tool is needed, **follow this order strictly, without skipping steps**:
  1. Search the original environment directly: `command -v <tool>`; if found, use it as-is — no environment file needs loading.
  2. Not found → **only now** load `$HOME/.env` within the same command and retry: `set -a; . "$HOME/.env" 2>/dev/null; set +a; command -v <tool>`.
  3. Still not found → check the mise shim: `ls -l ~/.local/share/mise/shims/<tool>`, or verify by calling the absolute path directly: `~/.local/share/mise/shims/<tool> --version`. If it exists, invoke via the absolute path (this agent's PATH usually excludes the shims directory).
  4. Shim exists but the version is unsuitable → switch with `mise use <tool>@<version>` / `mise exec`; to install a new tool → use `mise install <tool>` or `mise use <tool>@<version>`.
  5. **Only when mise definitively does not manage the tool**, consider other installation methods; before installing, check `@CMD.md` — if it has a one-line install command, prefer it.
- **Strictly forbidden**: installing a tool that mise already manages via a third-party standalone install script. Typical mistake: `curl -LsSf https://astral.sh/uv/install.sh | sh` (uv has long been managed by mise, and its shim is always available). Such actions create multiple coexisting version sources and mess up PATH precedence.
- **Cautionary tale (this actually happened — learn from it)**: this agent once found `command -v uv` empty, skipped checking the mise shim, and ran the astral install script to install uv 0.13.9 — while mise already had uv 0.13.8 installed with a working shim. The user fortunately interrupted it, and the duplicate standalone binary was cleaned up afterwards. Lesson: **not found on PATH does not mean not installed; check the shim before talking about installing.**

# Git Push Rules

- Do not push to any Git hosting platform unless explicitly instructed.
- When testing GitHub Actions, if the git remotes contain a GitHub address (`github`), push with `git push github <branch>` by default unless explicitly instructed otherwise.

# Network Rules (China Network Proxy)

When the environment variable `IS_CHINA` is set to `1` (China network environment), before using tools such as WebFetch to fetch web pages or download files, you **must** first check the value of `IS_CHINA`: if it is `1` and the link matches a domain in the "Proxy Domain List" below, first prepend the prefix `https://filetas.asfd.cn` to it, **then** perform the fetch. Never send the request first and add the proxy prefix only after a failure.

## Proxy Domain List

| Domain | Rewriting Example |
| --- | --- |
| raw.githubusercontent.com | `https://filetas.asfd.cn/https://raw.githubusercontent.com/xxx` |
| github.com | `https://filetas.asfd.cn/https://github.com/xxx` |

When other domains that need the proxy are discovered later, simply append a row at the end of the table above (domain and example only).

If you access a domain not in the list or a link fails (e.g. timeout, connection reset), you may first add that domain to the list as described above with the `https://filetas.asfd.cn` prefix, then retry the fetch.

## Docker Image Pull

When pulling Docker images (`docker pull`, images referenced by `docker run`, `docker compose up/pull`, etc.), you **must** first check the value of `IS_CHINA`: if it is `1` (China network environment), do **not** run `docker pull` or `docker compose pull` directly — use the `docker-mtrans` CLI instead:

```bash
# single image: sync to the target registry via remote pipeline, then pull back and rename to the original image name — all in one step
docker mtrans spull <source-image>

# compose: extract all images from the compose file(s) and spull them serially (stops on first failure)
docker mtrans compose spull [-f <compose-file>...]
```

- Replace `docker pull <image>` with `docker mtrans spull <image>`; the local result is the same image name.
- Replace any compose-driven pull (`docker compose pull`, or `docker compose up` pulling missing images) with `docker mtrans compose spull` first, then run `docker compose up` normally once all images are local.
- If `docker mtrans` is not installed, install it first: `curl -fsSL https://mtrans.gcli.cn/install.sh | bash` (docs: https://mtrans.gcli.cn).
- Only fall back to plain `docker pull` when `IS_CHINA` is not `1`, or the image already exists locally.

## Docker Image Build

When building images (any `Dockerfile`-based build, e.g. `docker build`, `docker compose build`), you **must** first ensure the base images (and any images referenced by `FROM`, `COPY --from`, etc.) are available locally: check each image first (e.g. `docker image inspect <image>`); if it does not exist locally, pull it with the `docker mtrans` method described above (`docker mtrans spull <image>`), then run the build. Do **not** let `docker build` / `docker compose build` pull images directly.

# Command-Line Tool List
The following command-line tools are already available in this environment (with install scripts and short links); see the list at:
@CMD.md
Prefer these command-line tools during development (e.g. fd, ast-grep, yq, etc.). If a tool is not installed, install it first using the one-line install command in @CMD.md (the `TOOLS` list + `curl -fsSL https://fx4.cn/<shortcode> | bash`), then invoke it.
@RTK.md
