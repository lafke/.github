# AGENTS.md

Instructions for AI coding agents working in this repository. If a user's request
disagrees with this file, the user wins.

## Project

The `lafke/.github` repository: the organization profile and the default community health
files that GitHub applies to every `lafke` repository without its own copy. It holds no
code, only Markdown. This repository is public.

## Layout

- `profile/README.md`: the profile shown on https://github.com/lafke.
- `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`: defaults.
- `README.md`: what this repository is. `AGENTS.md`: this file.

## Rules

- Everything here is public. Never mention private repositories, internal tooling, secrets
  or account details.
- Keep the profile and the defaults consistent with `lafke/lafke` (`README.md`,
  `CONTRIBUTING.md`, `SECURITY.md`). Verify a claim there before writing it here.
- The name is written `Lafke`, with a capital L and the rest lowercase, in prose. Use
  lowercase `lafke` only for code, commands, package names and URLs.
- Keep the written voice plain and direct English, with no marketing superlatives.
- Prefer short sections and tables. Keep commands copy-pasteable.
- Code, comments, commit messages, and everything published to GitHub are in English.
- Every commit message follows Conventional Commits, is all lowercase, and is 30 to 55
  characters long, counting the whole subject line (e.g. `docs: add a support page for help requests`). A commit has a
  subject line only: no body. Check the length before committing: `printf '%s' "<subject>" | wc -c`
  must print 30 to 55.

## Development scripts

Use Go and prefer its standard library for new development, build, test, evaluation,
audit and release tools. Keep complex logic in Go. Run gofmt, go vet and go test.
Use POSIX sh for public installers and bootstrap steps before Go is available.
Limit Bash to host-specific operations or features POSIX sh cannot provide.
Keep shell launchers thin. Do not add Python scripts, or Python inside shell scripts and workflows.
Avoid other languages for development tools.
Reserve Rust for the engine, reasoning and Rust-specific verification. Product code,
its tests and runtime-specific probes keep their native language. Document the
reason and scope of any exception. Keep existing release and security checks intact.
