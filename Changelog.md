# Changes to SUSE 15 CIS

## CIS Benchmark 2.0.1

## December 2026 - QA fixes

- audit vars exported from live variables, all suse15cis_ overrides reach the audit (addresses https://github.com/ansible-lockdown/SUSE15-CIS/issues/56) - Thank you @PascalKont
- audit_only without run_audit renders the audit vars file
- shared audit tasks synced from Common
- fetch_audit_output collects only the audits that ran
- audit_system_type Workstation passed to the audit
- tag goss_template renamed to syver_template
- suse15cis_package_facts_no_log added, default false (addresses https://github.com/ansible-lockdown/RHEL10-CIS/issues/140) - Thank you @PascalKont
- suse15cis_sugroup_members added, accounts kept in the su group (addresses https://github.com/ansible-lockdown/RHEL10-CIS/issues/137) - Thank you @skullbringer
- 1.8.4 system-db line uses suse15cis_dconf_db_name, other databases kept
- 5.2.2, 5.2.3 other options on a sudo Defaults line kept
- 5.2.4 NOPASSWD removed with an empty exclude list, every tag on a line
- 5.2.6 compliant lower timestamp_timeout kept
- 5.2.7 pam_wheel also set in /etc/pam.d/su-l
- 5.4.1.6 only accounts with a password hash expired
- 5.4.2.6, 5.4.3.3 weak umask tightened in place, stricter umask kept
- 5.4.3.3 weak umask fixed in bashrc, bash.bashrc and default/login
- 6.3.1.2, 6.3.1.3 no leading space in an empty GRUB_CMDLINE_LINUX
- 7.1.5-7.1.8 group shadow (addresses https://github.com/ansible-lockdown/UBUNTU22-CIS/issues/361) - Thank you @dderemiah
- 7.1.11, 7.1.12 docker storage skipped
- 7.1.12 owner and group fixed separately, subuid and subgid ranges skipped
- 1.8.4-1.8.9, compliance facts: stricter file modes kept
- audit binary syver v0.22.0
- audit binary syver v0.25.0, includes the 0.23.0 security fix (GHSA-xmvc-vh2g-7q28)
- optional syver release signature check (audit_bin_verify_signature)
- ppc64le and s390x audit binary checksums
- audit not run in check mode; audit run failures surface
- PR pipelines merged into lockdown_workflow.yml on pull_request
- actions.lock and Dependabot added
- README rendered from the shared template
- GNOME discovery restored; 1.8.x GDM controls run on desktop hosts
- suse15cis_desktop_required defaults to suse15cis_gui, GUI hosts keep gdm
- 1.8.1 removes gdm on GUI hosts when suse15cis_desktop_required is false
- suse15cis_exclude_unowned_search_path now -path X -o -path Y form
- journald SystemKeepFree 500M, RuntimeKeepFree 50M
- 1.1.1.x module unload tolerates in-use and builtin modules, in-use flags a reboot
- 1.1.1.9 fs_with_cves.sh reports loaded modules, exact lsmod match, exit 99 on review
- 1.1.1.9 warning only on review result
- 1.1.2.1.2-1.1.2.1.4 tmpfs /tmp in fstab gets mount options
- 1.2.1.1 GPG key discovery errors no longer hidden
- 1.2.1.3 level2 tags
- 1.2.2.1 package metadata refreshed before update
- 1.4.2 grub.cfg permissions set only when the file exists
- 1.5.2 hard core values above 0 commented out
- 1.6.5 NO-WEAKMAC disables MACs up to 128 bits (mac = -*-128*)
- 1.6.x crypto policy set again when its module files changed
- Set Crypto Policy no longer skipped when the policy name is unchanged
- 1.6.x, 5.1.4-5.1.6 crypto policy changes not reported every run in FIPS mode
- 1.7.5, 1.7.6 issue file permissions set only when the file exists
- 1.8.2 gdm dconf db directory created, banner text trimmed
- 1.8.10 Enable=true commented out in the xdmcp section only
- 2.1.7 ldap packages openldap2, openldap2_5
- 2.1.7-2.1.9 server packages removed using SUSE package names
- 2.1.9 cyrus-imapd package name corrected
- 2.1.8, 2.1.15 duplicate automation tag removed
- 2.1.21 X server kept on desktop hosts
- 3.1.2 wireless drivers set install /bin/false, reboot flagged
- 3.2.x network protocol modules unloaded, in-use flags a reboot
- 3.2.1-3.2.3 blacklist.conf owner and group set
- 4.2.3 loopback rich rules written permanent only, firewalld reloaded
- 5.1.x sshd settings set on unindented global lines, inserted before the first Include or Match
- 5.2.2 Defaults !use_pty replaced in sudoers and sudoers.d
- 5.2.6 timestamp_timeout replace matches negative and spaced values
- 5.3.2.3.3 pam_pwhistory use_authtok handles bracket controls
- 5.4.1.1 no_log on shadow reads
- 5.4.1.1, 5.4.1.2 user module no longer recreates missing homes
- 5.4.1.5 inactive lock awk matches hashed passwords
- 5.4.2.1 other UID 0 accounts locked with the user module and warned
- 5.4.2.2 GID 0 members moved to their own group, not deleted
- 5.4.2.2 UID 0 and / or /root home accounts warned, not regrouped
- 5.4.2.2, 5.4.2.3 account names matched exactly
- 5.4.2.5 root PATH read without sudo; empty and . entries skipped
- 5.4.2.5 title case matches the benchmark
- 5.4.2.6 weaker root umask commented out in .bash_profile and .bashrc
- 5.4.2.7 system accounts selected by UID
- 5.4.2.7 accounts set to nologin dropped from the interactive user list
- 5.4.2.8 root and playbook user matched exactly
- 5.4.3.1 nologin lines in /etc/shells commented out
- 5.4.3.3 UMASK set with lineinfile; comments no longer rewritten
- 6.2.1.3 journald rotation comment-out no longer fails when journald.conf exists
- 6.2.4.1 log file find follows symlinks
- 6.3.4.2 owner execute bit removed
- 6.3.4.2-6.3.4.4 every file in the audit log directory, hidden files included
- 6.3.4.8-6.3.4.10 autrace added to the audit tools
- 7.1.11 findmnt discovery with benchmark exclusions; sticky bit set per directory
- 7.1.11 world-writable file fix no longer touches files
- 7.1.12 unowned file discovery per mount with prune exclusions
- 7.1.11, 7.1.12 mount filters match the benchmark
- 7.1.11 files removed during the run tolerated
- 7.2.4-7.2.6 pwck pipe removed from duplicate checks
- 7.2.7 duplicate group names read from the group database
- 7.2.8 missing homes created for interactive users only
- 7.2.8 ACL and mode tasks skip homes that do not exist
- 7.2.9 dot file search skipped with no interactive homes
- 7.2.9 .forward and .rhosts rename named PATCH, paths quoted
- discovery errors no longer hidden in 5.4.x, 6.3.4 and 7.x
- check mode skips tasks and handlers whose package is not yet installed
- prelim interactive user exclusions anchored to the account name
- prelim UID_MIN discovered before the pre-remediation audit
- prelim mount facts keep the fstab source, type, options, dump and passno
- prelim mount debug output fixed
- mount option handlers keep fstab dump and passno
- remount_tmp only a busy /tmp is tolerated, tmp.mount errors surface
- grub update handler failures no longer hidden
- auditd immutable state read from the kernel
- auditd rules reload no longer skipped on first run
- auditd privileged command rules skipped when discovery did not run
- post initrd rebuilt when its sysctl files differ
- min_int_uid and suse15cis_pass_inactive_lock_days bridged to the audit
- 2.1.11 masked unit name ypserv.service
- meta: community.crypto removed
- prelim cron install tagged for 2.4.1.x and 6.1.2
- collections: community.crypto removed from requirements
- ci: aws-actions/configure-aws-credentials 6.3.3
- ci: add-to-project action pinned to v2.0.1
- crypto policy handler keeps FIPS on FIPS hosts
- 1.6.x crypto-policies-scripts installed before the policy is read
- 1.6.4-1.6.7 run on FIPS hosts
- 5.1.4-5.1.6 run on FIPS hosts
- 5.1.6 umac-128-etm added to the weak MAC list
- 1.1.2.1.x masked tmp.mount no longer read as managing /tmp
- 1.2.2.1 package and patch update retried once
- 4.2.x NIST800-53R5_CA-9 tag
- 5.4.1.1-5.4.1.3 stricter login.defs values kept
- 5.4.1.5 stricter useradd INACTIVE value kept
- 6.2.4.1 log file owner and group set per file class
- 6.3.2.4 warning when space_left_action is email and no sendmail is present
- 7.1.x file state registers named per control
- auditd: vendor task,never rule commented out
- restart and reload handlers skip stopped services
- audit_only in check mode ends the host
- pre-audit and post-audit skipped in check mode
- fetch_audit_output copy mode fixed, failures raised as warnings
- sshd weak cipher, kex and MAC lists passed to the audit
- 4.2.x skipped when suse15cis_firewall_package is not firewalld

## November 2026 - backlog fixes

- 3.3.x IPv6 settings skipped when the kernel has no IPv6 (addresses https://github.com/ansible-lockdown/SUSE15-CIS/issues/50) - Thank you @mjkgard
- 1.5.x and 3.3.x sysctl set only the managed key, ignoreerrors removed
- 3.1.1 and 60-disable_ipv6.conf skipped when the kernel has no IPv6
- sysctl.d templates use v2 rule IDs, POST gate uses SUSE package procps
- 1.6.x crypto policy discovered once, modules rebuilt from rule toggles
- 1.6.3 comments out CRYPTO_POLICY in /etc/sysconfig/ssh
- 5.1.4-5.1.6 sshd settings applied when the crypto module is already set
- crypto module assert checks every additional module
- 2.1.19 handles apache2 and nginx separately
- 2.3.3.1 chrony OPTIONS -u chrony matched at line start
- 3.1.2 wireless discovery in shell, built-in drivers skipped
- 5.3.2.2.4 pam-config honours suse15cis_passwd_complex_option
- 5.3.2.4.2 pam_unix remember removed from the pam-config backup too
- 5.3.2.4.4 use_authtok added to files missing it, bracket controls matched
- 5.4.2.5 root PATH checks in Jinja with a warning
- 5.4.2.7, 5.4.2.8 and 7.2.2 no longer create missing home directories
- 7.2.2 loop flattened
- 6.2.1.4 no longer stops systemd-journald when syslog is rsyslog
- 6.2.3.x imported before 6.2.3.1.x, rsyslog installed first
- 6.2.3.4 ForwardToSyslog set in a journald.conf.d drop-in
- 6.2.4.1 log file classes matched on the file name
- 6.2.4.1 klog.service UMask drop-in for /var/log/boot.msg
- prelim UID range always tagged, login.defs fallback to defaults
- 1.2.1.3 and 7.1.13 named PATCH, duplicate patch and scored tags removed
- 1.1.1.9 discovery script runs in check mode
- label-only loop_control removed
- audit_run_heavy_tests added
- suse15cis_ipv4_required, web_server_pkgs and web_server_services removed
- update_audit_template no longer shadowed in vars/main.yml
- suse15cis_system_is_log_server and suse15cis_rsyslog_ansiblemanaged bridged to the audit

## November 2026 - QA fixes

- prelim playbook user shadow lookup matches the exact user
- prelim local account asserts skip suse15cis_sudoers_exclude_nopasswd_list users
- prelim interactive users exclude shells ending in nologin or false
- ansible_local replaced with ansible_facts['local']
- suse15cis_tmp_svc defaults to auto, /tmp method discovered in prelim
- remount_tmp.yml aligned with RHEL10, tmp.mount enabled, busy warning fixed
- 1.1.1.1-1.1.1.5 install lines in 60-blacklist_fs-<module>.conf mask the vendor files
- 1.1.2.x.1 partition warnings now fire
- 1.1.2.3.1-1.1.2.7.1 tagged level2
- 5.3.2.3.3 use_authtok set by pam-config and reapplied after pam-config --update
- 5.4.1.2 existing users get password_expire_min
- 5.4.2.1 UID 0 discovery awk fixed
- auditd immutable check reads audit.rules, reload and reboot handlers fixed
- route flush handlers use sysctl -w
- 98_auditd_exception rules exclude only the listed users
- force_user_maxdays, force_user_mindays, force_user_warnage passed to the audit
- automated/manual tags added from the benchmark
- check_mode: false on read-only discovery tasks
- unused variables removed
- README tracking tags and indentation fixed

# Based on CIS v2.0.1

## September 2026

- 5.2.4 sudoers_exclude_nopasswd_list passed to the audit
- 2.3.1.1 masking task moved from service to systemd module
- container discovery guarded against undefined virtualization_type
- gitleaks pre-commit rev v8.30.1 -> v8.30.0
- 1.2.1.3 repo_gpgcheck set under [main] in zypp.conf via ini_file
- 1.2.1.1 openSUSE os_gpg_key_pubkey_name now a list
- 6.3.4.4 writes log_group to auditd.conf and applies suse15cis_auditd_log_group to the log files
- 6.3.4.4 dead discovery task removed; the variable was previously unreachable
- 1.3.1.2, 6.3.1.2, 6.3.1.3 GRUB_CMDLINE_LINUX edited in place; duplicate lines no longer corrupt /etc/default/grub
- 1.2.1.1 gpg keys tidy up and logic
- zypp cache moved from tasks/prelim to pre_checks.yml
- 4.2.x.yml remved always tag not needed
- add suse15_zypp_timeout_value to enable override set to 60
- update vars with company_title: 'MindPoint Group - A Quantum Sky Company'

# 2026 August - QA pass fixes

- tasks/remount_tmp.yml rewritten
- defaults split into defaults/main/main.yml and defaults/main/audit.yml
- CONTRIBUTING.rst replaced with the canonical CONTRIBUTING.md, README Contributing
- README emoji stripped

Defects found by the 2026-08-27 QA pass, several proven on a real openSUSE Leap 15.6 host.

- 5.3.2.2.1: pam-config -a -cracklib used a single dash, which exits 1 and aborted the
  playbook on any host where cracklib was not already configured
- 7.1.13: find -perm \( -02000 or -04000 \) made find treat the paren as its mode
  argument, so the SUID/SGID review returned nothing and passed vacuously on every host
- 5.4.3.3: single-quoted '#\\1' is not a backreference, so every umask line in
  /etc/profile.d/*.sh was overwritten with the literal text
- 3.2.1: the dccp control wrote "blacklist cramfs"
- 1.7.4: failed_when rejected state "file", so the control failed wherever /etc/motd exists
- 1.2.1.1: stray quotes around the shell body made it exit 127, so the GPG key check
  never ran
- 4.1.1: the module hardcoded nftables while looping three services, so ufw and iptables
  were never masked
- 6.2.1.2: failed_when [0, 257] is unreachable above 255 and rejected the compliant case,
  where a pipefail grep with no match exits 1
- 6.2.1.3: targeted /etc/systemd/journal.conf, and read .rc from a lineinfile result
- 6.3.1.1: a when-condition was sitting in the tags list
- 1.2.1.2/1.2.1.3: the shared repo discovery task had no tags, so any tagged run skipped it
  and both controls failed on an undefined variable
- 5.3.2.2.1 stripped dictcheck unconditionally with no path to write it back; added the
  missing not-pam-config template task and suse15cis_passwd_dictcheck_file
- 7.2.6 referenced discovered_user_username_check; the register is discovered_username_check
- 3.1.x/3.2.x: single-quoted (\\s|$) is a literal backslash-s, so the regexp never matched
  the line it wrote and a duplicate was appended on every run
- remount_tmp set a fact named after a handler, so the required reboot never happened
- 1.4.1: the grub file carrying the password hash was world-readable
- ansible_facts dot notation converted to bracket notation
- Section 1.8 was gated on the Debian package name gdm3, so none of the GNOME Display
  Manager controls ever ran on SLES; the section heading also read DNOME
- 5.3.2.2.x: item != <var> compared a find result dict to a string in six controls, so
  each one stripped its own setting; the 5.3.2.2.x comment block was a position out
  against the benchmark
- Stale section comments corrected and STIG galaxy tags removed from a CIS role

# 2026 August - Alignment with CIS v2.0.1

- Task titles resynced to the v2.0.1 benchmark (13 files): 1.1.1.8, 1.1.2.3.1,
  1.1.2.4.1, 1.1.2.5.1, 1.1.2.6.1, 1.1.2.7.1, 1.6.2, 2.4.1.2-2.4.1.7, 5.1.1,
  5.1.2, 5.1.3, 5.1.18, 5.4.2.4, 6.2.3.1.2, 6.2.3.7, 6.2.4.1
- tasks/section_6/cis_6.3.4.x.yml: rule tags rule_6.3_4_3 and rule_6.3_4_4 used
  underscores instead of dots, so the audit-log discovery task was not selected by
  --tags rule_6.3.4.3 or rule_6.3.4.4 and the loop those controls depend on had no
  files to act on
- Level tags corrected against the v2.0.1 Profile Applicability on 8 controls:
  1.8.8, 1.8.9, 2.2.2, 5.1.11, 5.3.2.1.3, 5.4.1.2, 6.2.2.2, 6.3.3.15

# 2026 July — QA pass: goss, handler, lint fixes

- handlers/main.yml: remount_tmp handler changed to import_tasks (was include_tasks)
- vars/audit.yml: goss binary URL updated goss-org -> krameff
- vars/audit.yml: goss version updated v0.4.8 -> v0.5.0 with new checksums
- vars/audit.yml: ansible_facts dot notation converted to bracket notation
- tasks/section_7/cis_7.1.x.yml: typo permissionss -> permissions (7.1.4 tag)
- tasks/section_7/cis_7.1.x.yml: task key order fixed on 7.1.10 (loop before failed_when/register)
- .github/workflows: actions/checkout updated v6.0.2 -> v7.0.0
- .gitignore: added qa_report.md and AL_QA_Report* patterns
- README.md: goss URL updated goss-org -> krameff, size 12MB -> 16MB

# 2026 July
- added new vars for 1.1.1.9
  - suse15is_remove_kernel_discovery_script: false
  - suse15cis_temp_exec_location: /var
- removed var not used
- linting
- vars moved to subtask in block
- molecule: force `fetch_audit_output: true` and `audit_output_destination` via `set_fact` in the
  default `converge.yml` pre_tasks so the audit JSONs fetch to the controller `_temp_fetched_audits/`.
  `vars/audit.yml` is loaded via `include_vars` (precedence 17) and otherwise clobbers those host_vars;
  removed the now-dead host_vars from `molecule/default/molecule.yml` and updated the QuickStart.
- defaults/main.yml: added `# pragma: allowlist secret` to `suse15cis_passwd_complex_option` and
  `suse15cis_passwd_quality_enforce_root_value` to clear detect-secrets false positives

# 2026 June — Molecule container testing

- Rewrote `vars/is_container.yml` with valid rule toggles from `defaults/main.yml` (195 container exclusions; removed stale pre-2.0.1 toggle names)
- Container vars: `create_benchmark_facts: false`, `suse15cis_gui: false`, `suse15cis_firewall_package: "none"`
- `molecule/default/converge.yml` simplified — only `system_is_container: true` and role include; all control skips in `is_container.yml`
- `molecule/default/Dockerfile.j2` — added CLI utilities (`gawk`, `grep`, `findutils`, `procps`, `util-linux`, `shadow`, `cron`, etc.)
- Added `tasks/verify.yml` for Molecule verify playbook
- `molecule test -s default` passes (converge, idempotence, verify) on `opensuse/leap:15.6`
- workflow tidy up
- removed unused goss variables
- 2.1.x service and pkgs logic vars now in vars/main.yml enabled a more agnostic OS approach going forward

# 2026 May QA Pass
- Added set -o pipefail to 45 ansible.builtin.shell tasks missing it (both block and inline format);
- Added args: executable: "{{ suse15cis_shell_executable }}"
- Synced LE_audit_setup.yml, post_remediation_audit.yml, pre_remediation_audit.yml from Common (preserving git-core package name)
- Synced GitHub workflows; removed export_badges_public.yml; added add_repo_issue_to_gh_project.yml
- Added update_audit_template: false and default_shell: /bin/bash to vars/main.yml
- Added missing defaults: suse15cis_passwd_complex_option, suse15cis_passwd_quality_enforce_root_value
- Fixed copy-paste errors for tags
- Consistent var naming
- Fixed prelim.yml: added failed_when: false to awk exit-count tasks and login.defs grep tasks
- Added missing prelim_journald_conf_files find task (referenced by 6.2.2.x but not defined)
- Standards around symbolic mode entries
- Removed duplicate Changelog.md
- Added listen to handlers
- Added handlers/main.yml: new Reload sysctl handler running sysctl --system
- Removed rules not required
- Task titles aligned
- Style issues
- Removed upcoming deprecation warning for ansible core modules - Use `ansible_facts["fact_name"]` (no `ansible_` prefix) instead.
- Many Improvements for logic and conditionals
- Moved many prelim tasks next to the control
- Issues with PAM not holding use_authtok in pw-history changed control 5.3.2.3.3 to make more reliable and idempotent

# 2026 Feb Updates
- prelim tags updates
- update vars with company_title: 'MindPoint Group - A Tyto Athene Company'
- Update GH workflow: rollback schedule on export_badges_priv
- QA Fixes for 1.5.x and 1.3.x

# 2026 Jan Update
- ansible-lint config updated (removed deprecated parseable option)
- molecule files updated (renamed variable to current_role_name to avoid read-only variable warning)
- spelling corrections across multiple files (CONTRIBUTING.rst, vars/is_container.yml, tasks/section_6/cis_6.2.3.1.x.yml, defaults/main.yml, templates/ansible_vars_goss.yml.j2)

# 2025 Oct update
audit processes updated and max-concurrent option added
auditd template update
benchmark_version used audit template
workflow updates
Readme updated

thanks to @MaWahli
#11
#12
#13
6.2.1.2 - improved testing logic and alerting if issues found

# 2025 June
pre-commit updates
audit alignment
workflow linting
7.2.7 and 7.2.9 updates and improvements
typos updated

# Initial 2.0.1
