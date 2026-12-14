# HANDOFF: devvm

Updated: 2026-12-14 from `main` at `02902fbbae31a1b2a0ab9414138095bb44195117`. Facts below were read from the repo and GitHub on that date; anything not found is marked unknown.

## Purpose
- OCI Agentic Dev OS — multi-developer remote workspace with durable agents, MultiLLM gateway, WireGuard VPN
- Repo: adibirzu/devvm (public); default branch `main`.

## Done
- Latest commit on `main`: 2026-11-07 Merge pull request #14 from adibirzu/feat/openship-deployment
- Recent history:
  - 02902fb 2026-11-07 Merge pull request #14 from adibirzu/feat/openship-deployment
  - 093d1f8 2026-10-19 Merge pull request #12 from adibirzu/fix/11-adi-git-identity
  - ece3061 2026-10-20 fix(ansible_vars): set adi's github_user to adibirzu and test the identity
  - ad2600d 2026-10-20 fix(ansible_vars): set adi's per-user git identity to Adrian Birzu noreply
  - 90233b8 2026-09-12 feat(devport): add opt-in per-worktree preview-port broker (#10)

## Next
1. unknown: no NEXT.md or open PR found. Read `oci-remote-dev/.memory-palace/OPEN-THREADS.md` first (it says to read it on reconnect and lists a next candidate) and `oci-remote-dev/.memory-palace/SESSION-LOG.md`; the owner must confirm the listed candidate is still current.

## Branch and PR
- Base: `main` at `02902fbbae31a1b2a0ab9414138095bb44195117`.
- Open PRs:
  - none
- Open issues (up to 10):
  - #13 oci-remote-dev: APT repos hardcode arch=arm64 (breaks Helm/HashiCorp on x86_64) https://github.com/adibirzu/devvm/issues/13

## Resume
```sh
git clone https://github.com/adibirzu/devvm.git && cd devvm/oci-remote-dev
python3 -m pip install -r requirements-test.txt    # pytest, black, ruff, pyyaml
make check    # lint, shellcheck, security gate, ansible syntax check, tests (see oci-remote-dev/Makefile)
```
- `make check` also needs `shellcheck` and `ansible-playbook` on the PATH; they are not in the requirements files, so install them separately.
- Project README: `oci-remote-dev/README.md`. The Makefile is in `oci-remote-dev/`, not at the clone root.
- CI workflows: none found.

## Do not repeat
- unknown: no record of failed attempts or already-green checks was found in the repo.

## Model or lane
- Follow fleet policy: the author and the reviewer come from different model families; Adi decides merges and deploys.
- Repo-specific model rules: see `AGENTS.md` and `CLAUDE.md`.

## Pointers
- Status owner: unknown.
- Other state files present: `AGENTS.md`, `CLAUDE.md`.
- Re-check with `python3 -I <path to harness-library>/tools/hl-handoff-audit.py --check --repo <path to this checkout>`.
