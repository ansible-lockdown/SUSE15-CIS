# Molecule Quick Start - SUSE15-CIS

> Audience: anyone new to molecule testing with this Ansible Lockdown role. Read top-to-bottom the first time; come back to the reference tables later.

## Three scenarios live here: `default/`, `localhost/`, `wsl/`

This `molecule/` directory ships three scenarios. Pick the right one before running:

| | `molecule/default/` (canonical) | `molecule/localhost/` | `molecule/wsl/` |
|---|---|---|---|
| **Driver** | docker | delegated (local connection) | delegated (local connection) |
| **When to use** | Every QA cycle, before merging/pushing. This is the **gating scenario**. | Apply the role directly to the machine you're on (a real openSUSE/SLE 15 host or VM). | Same as localhost, for a SLE/openSUSE 15 install running under WSL. |
| **Target** | Throwaway `geerlingguy/docker-opensuseleap15-ansible` container named `suse15-cis-qa` | `localhost` (your actual host, via `become`) | `localhost` under WSL |
| **`suse15cis_disruption_high`** | `true` (exercises full code path; safe in a throwaway container) | `false` (avoids disruptive changes to a real host) | `false` (same) |
| **Audit** | `setup_audit`/`run_audit` enabled; goss pulled from `SUSE15-CIS-Audit` | not wired by default | not wired by default |

**Rule of thumb:** if you don't know which to use, use `default/`. The `localhost`/`wsl` scenarios run the role against the real machine you're on - only use them on a host you intend to harden. The rest of this document focuses on the `default/` scenario.

## What the default scenario does

Molecule spins up a throwaway openSUSE Leap 15 Docker container, applies the **whole** Ansible Lockdown SUSE 15 CIS role against it, then runs the paired goss audit (from the `SUSE15-CIS-Audit` repo) to see how many controls passed and how many still fail. It's the gating test you run before merging or pushing benchmark changes.

End-to-end you get:
1. A clean container booted into systemd (the `geerlingguy/docker-opensuseleap15-ansible` image ships systemd-as-init, so no custom Dockerfile is needed).
2. `prepare.yml` installs the CIS supporting packages the minimal image lacks.
3. Pre-remediation audit (baseline): records which controls are already failing before the role runs.
4. Role converge #1: applies all the CIS remediations.
5. Role converge #2: re-runs to confirm idempotency (zero changed tasks the second time).
6. Post-remediation audit, with pre/post audit JSON summaries automatically copied out to `_temp_fetched_audits/` beside the role.

If steps 4 and 5 both report `failed=0` and step 6 shows the post-audit failure count substantially lower than the pre-audit count, the role is shippable.

## Prerequisites

| Need | Why | How to check |
|---|---|---|
| Docker (Desktop or Engine), running | Molecule uses Docker to create the test container | `docker info` returns without error |
| Python 3.10+ | Ansible / Molecule are Python tools | `python3 --version` |
| Ansible venv with `ansible-core >= 2.19`, `molecule`, `molecule-plugins[docker]`, `docker`, `passlib` | Runtime deps for the test | `pip list \| grep -E 'ansible\|molecule'` |
| `git` on the controller | Audit content is cloned from `SUSE15-CIS-Audit` | `git --version` |
| Network access (or a local clone of `SUSE15-CIS-Audit`) | The role pulls audit goss content from the audit repo during converge | - |

> **Apple Silicon (M-series):** the `geerlingguy/docker-opensuseleap15-ansible` image is multi-arch and pulls a native `arm64` manifest, so it runs without emulation. See `tools/ALD_Molecule_Setup/` in the working directory for the helper that sets up Docker + the venv on Apple Silicon.

One-time venv setup (skip if you already have one):

```bash
python3 -m venv <path-to-your-ansible-venv>
source <path-to-your-ansible-venv>/bin/activate
pip install 'ansible-core>=2.19' 'molecule>=24' 'molecule-plugins[docker]' docker passlib
```

## Quick start

```bash
# Every time
source <path-to-your-ansible-venv>/bin/activate
cd <path-to>/Private-SUSE15-CIS/molecule/default

# Full gating pair
molecule destroy && molecule converge && molecule converge && molecule verify

# QA against an unpublished SUSE15-CIS-Audit branch (see "Overriding the audit branch" below)
molecule destroy && molecule converge -- --extra-vars 'audit_git_version=<your-qa-branch>' && molecule converge && molecule verify
```

Network is needed (clone of audit content + zypper installs) for the first run; subsequent runs reuse the cached Docker image.

## What each command does

| Command | What happens |
|---|---|
| `molecule destroy` | Removes any leftover container from a previous run. Safe to run on a clean system. |
| `molecule converge` (first) | (a) pulls / starts the `geerlingguy/docker-opensuseleap15-ansible` container, (b) runs `prepare.yml` to install supporting packages, (c) clones the audit content from `SUSE15-CIS-Audit`, (d) runs the pre-remediation audit, (e) applies the full role, (f) runs the post-remediation audit, (g) fetches both audit JSONs to your local `_temp_fetched_audits/` folder. |
| `molecule converge` (second) | Re-runs the role against the already-remediated container. The Ansible `PLAY RECAP` should show `changed=0` (or a small handful of acceptable re-renders) - that's the **idempotency check**. |
| `molecule verify` | Final assertions defined in the scenario (light by default for this role; the real validation is in the audit JSONs). |

## How to read `PLAY RECAP`

After each converge, Ansible prints a one-line summary like:

```
PLAY RECAP ********************************************************
suse15-cis-qa : ok=... changed=... unreachable=0 failed=0 skipped=... rescued=0 ignored=0
```

| Counter | What it means |
|---|---|
| `ok` | Tasks that ran and finished successfully |
| `changed` | Tasks that modified the system |
| `failed` | Tasks that errored out. **MUST BE 0** for the run to be considered passing. |
| `skipped` | Tasks gated off by `when:` conditions (often because `system_is_container: true` skips container-incompatible work) |

**Idempotency expectation:** the second `converge` should show `changed=0` (or near zero). A high `changed` count on the second run means a task is not idempotent and needs fixing.

## Why some audit failures are expected (even after the role passes)

The post-scan will still show some controls failing. Most fall into buckets that aren't role bugs - they're inherent to containerized testing:

1. **SSH-config controls**: checks against `/etc/ssh/sshd_config` that don't apply when sshd isn't run inside the container (containers use `docker exec`, not sshd).
2. **User-state controls** (password lifetime, dotfile audit): need real interactive users (UID >= 1000) with shadow entries; containers only have system accounts.
3. **Kernel / mount / AppArmor controls**: anything gated by `not system_is_container` is intentionally skipped during remediation (kernel sysctls, mount options, GRUB) because containers share the host kernel. Goss still runs the tests, so they report as failing.

None of these warrant fixing the role - they're the expected delta between a containerized test and a real SUSE 15 host.

## Common gotchas

| Symptom | Likely cause | Fix |
|---|---|---|
| `molecule converge` errors with "container not running" | Stale container from a previous interrupted run | Run `molecule destroy` first, then retry |
| `prepare.yml` fails on a package name | A zypper package name differs on this Leap/SLE point release | Adjust the name in `molecule/default/prepare.yml` (`zypper se <pkg>` inside the container to find it) |
| Converge #2 fails on a task that passed in #1 | Ansible 2.19+ struct-vs-string type-check tripping a `when:` clause | Inspect the offending task's `when:` for quoted-string-as-boolean bugs |
| `verify` step passes trivially | Expected - this role's primary validation is the goss audit JSONs, not molecule's `verifier:` plays | Inspect the audit JSONs instead |

## Reference: what's in the default scenario

| File | Purpose |
|---|---|
| `molecule.yml` | Driver: docker. Image: `geerlingguy/docker-opensuseleap15-ansible:latest` (multi-arch; native on Apple Silicon and amd64), booted with `/usr/lib/systemd/systemd`, `privileged: true`, cgroup mount + `cgroupns_mode: host`, tmpfs on `/run` and `/tmp`. Host vars listed below. |
| `prepare.yml` | Installs the CIS supporting packages a minimal image lacks (`openssh`, `audit`, `aide`, `chrony`, `rsyslog`, `logrotate`, `cron`, `firewalld`, `apparmor-parser`, `apparmor-utils`, `apparmor-profiles`, `libpwquality-tools`, `cracklib`, `acl`, `sudo`, `iproute2`), creates container dirs, enables `cron`/`rsyslog`. systemd, python and ansible come from the image - prepare does NOT install init. |
| `converge.yml` | Sets `system_is_container: true`, forces the audit-fetch vars via `set_fact` (see below), and includes the role. |

## Reference: host vars (in `molecule/default/molecule.yml`)

| Override | Value | Purpose |
|---|---|---|
| `setup_audit` / `run_audit` | `true` | Pull and run the `SUSE15-CIS-Audit` goss content pre- and post-remediation. |
| `system_is_container` | `true` | Gates container-incompatible tasks (kernel sysctls, mount changes, GRUB, etc.). |
| `skip_reboot` | `true` | Suppresses reboot handlers (containers can't reboot). |
| `ansible_become` | `false` | Container runs as root; no privilege escalation needed. |

## Reference: audit-fetch overrides (via `set_fact` in `molecule/default/converge.yml`)

The audit settings live in `defaults/main/audit.yml`, so molecule host/play vars override them normally. The `converge.yml` pre_tasks set `fetch_audit_output` and `audit_output_destination` so the audit JSONs land on the controller:

| Override | Value | Purpose |
|---|---|---|
| `fetch_audit_output` | `true` | Auto-copies audit JSONs out of the container. |
| `audit_output_destination` | `<working_dir>/_temp_fetched_audits/` | Where fetched audit JSONs land - outside the role tree so they don't pollute git. |

Note: `suse15cis_disruption_high` defaults to `true` in `defaults/main/main.yml`, so the default scenario already exercises the high-disruption code paths without an explicit override.

## Overriding the audit branch

The audit clone branch is set in `defaults/main/audit.yml` as `audit_git_version: "benchmark_{{ benchmark_version }}"` (currently `benchmark_v2.0.1` via `benchmark_version` in `defaults/main/main.yml`). Being a role default, it can now be overridden from `converge.yml` or `molecule.yml` `host_vars`.

For normal molecule runs, no override is needed. When QA'ing an unpublished branch on `SUSE15-CIS-Audit`, set `audit_git_version` in `molecule.yml` `host_vars`, or pass `--extra-vars` after the `--` separator:

```bash
# Single converge against a QA audit branch
molecule converge -- --extra-vars 'audit_git_version=<your-qa-branch>'

# Full gating pair (destroy, converge with QA branch, idempotency check, verify)
molecule destroy && molecule converge -- --extra-vars 'audit_git_version=<your-qa-branch>' && molecule converge && molecule verify
```

Replace `<your-qa-branch>` with the git branch or tag on `SUSE15-CIS-Audit` (for example `benchmark_v2.0.1` or a feature branch name). The branch must exist on the remote before converge runs.

## Where to ask for help

- This role's open issues: `github.com/ansible-lockdown/SUSE15-CIS/issues`
- Ansible Lockdown Discord (linked from the role README badge)
- Molecule docs: `molecule.readthedocs.io`
- Goss output format: `github.com/krameff/goss`
