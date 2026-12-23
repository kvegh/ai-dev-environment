# Design decisions history

Newest entries first. Times are Europe/Vienna.

## CMDB key ccng_codex_login (0.6.0) — 2026-12-23 CET

User decision (2026-12-23): the CMDB key `codex_login` is renamed to
`ccng_codex_login` (CCNG's Codex pool slot on a TRA), next to
`assistant_team_codex_login`. Setup Codex agent and the slot assignment read
and write the new key. Pairs with AutoDeploy runtime 2.9.0 (`01025da`, VM entry
check) and private CaC (renamed keys in `cmdb_state.yml`). Not run live.

## CaC Vault password file for the TRA account (0.5.0) — 2026-12-23 10:55 CET

User decision (2026-12-23, verbatim): "the CCNG and the assistant team linux
users both have to have the ssh key to access github, and they have to have
the vault password files in ~/vpfs in chmod 400". This also selects the
Vault credential source for TRA accounts: the vault password file in
`~/vpfs` on the TRA.

Change: "Setup Claude agent" reads `vaulted_cac_vault_password` from
`credentials/all_creds.yml` of the AutoDeploy CaC (already downloaded and
decrypted with the attached CaC vault credential) and writes it to
`~/vpfs/cac` (directory `0700`, file `0400`, owner the TRA account), with the
`autodeploy_no_log` switch. The file is named after the vault ID. The Git key
part was already in place (shared TRA Git identity). The functional test
checks the file mode and owner. New variable `tra_vpfs_dir` in
`playbooks/vars/tra-common.yml`.

Why: one source. The AutoDeploy CaC value is the password of every project
`-secrets` repository (vault ID `cac`); checked locally by decryption, values
not printed. No new credential and no second copy in a repository. The
assistant-team account gets the same files by a copy on the VM
(assistant-team 2.15.0), so "Deploy TRA" must run before "Deploy Assistant
Team". Removal: "Retire TRA" removes the VM with the file.
- Design suggested by the coordinator; implemented as proposed.

Verification: syntax check of the setup playbook and the functional test;
local check that the CaC value equals the password of the CaC repositories.
Not run on AAP at commit time.
Implementation commit: `7d38e5e47cde8fe694052158268c71db65c20f45`.

## Codex slot assignment counts the assistant-team key (0.4.0) — 2026-12-23 CET

User decision (2026-12-23, assistant-team chat): all three slots of
"AutoDeploy - Codex login pool" are freely assignable; the AutoDeploy CMDB
records who uses which. CCNG on a TRA keeps `codex_login`; the assistant team
on the same VM gets `assistant_team_codex_login`. Change:
`playbooks/tasks/codex-login-assign.yml` treats a slot as used when any VM
carries it under either key, and the duplicate check covers both keys
together, so CCNG and the team never share a login (shared rotating refresh
tokens would invalidate each other). README step 3 of "Deploy TRA VM"
updated. MINOR version per the workspace rule (minor feature or bugfix).
Verification: YAML parse, syntax check and a local evaluation of the
expressions with a sample CMDB. Not run: live job.
Implementation commit: `5e5e0d140d30826044f5321a91e159639a5054ad`.

## Deploy TRA becomes a workflow with parallel setup jobs — 2026-12-23 02:50 CET

User decision (2026-12-23, relayed by the coordinator): "Deploy TRA" becomes
an AAP workflow. "Setup Claude agent" and "Setup Codex agent" run as
parallel nodes. The workflow keeps the name "Deploy TRA", the survey
`tra_flavour` (`dev`|`aiops`) and the label `tra`. Version 0.3.0.

- New job template "Deploy TRA VM" (`playbooks/deploy-tra-vm.yml`, renamed
  from `deploy-tra.yml`) runs the preparation part: VM through the Base
  jobs and the Codex login assignment. It no longer launches the setup jobs.
  It publishes `tra_vm_name` and `codex_login_slot` with
  `ansible.builtin.set_stats` (`per_host: false`).
- Artifact passing: AAP adds parent-node artifacts and the workflow extra
  vars to the extra vars of child job templates without checking their
  `ask_variables_on_launch`. Survey defaults have lower precedence than
  these runtime values. So no template needs "prompt on launch" for
  variables. Evidence: upstream AWX source (`WorkflowJobNode.get_job_kwargs`,
  `SurveyJobTemplateMixin._update_unified_job_kwargs`). The installed
  AAP 2.7 code and the online docs were not readable from this session;
  the live test must confirm it.
- Both setup jobs now include the shared account tasks
  (`playbooks/tasks/tra-account.yml`: acl, account, lingering), because they
  run at the same time and each must also work alone. Setup Codex agent no
  longer needs Setup Claude agent first.
- Parallel runs need two guards whose cause (the parallel nodes) is the
  user decision: dnf tasks wait for the package lock (`lock_timeout`,
  `tra_dnf_lock_timeout: 900`), and the account creation retries three
  times if the other job creates the account at the same moment.
- Agent choice: the name "Deploy TRA VM" for the preparation job template.
- Agent choice: Setup Codex agent keeps reading the Codex slot from the
  AutoDeploy CMDB (single source of truth, works alone);
  `codex_login_slot` is published for visibility in the workflow run only.
- Agent choice: shared account tasks in both setup jobs plus the two
  guards, instead of moving the account into the preparation job (that
  job's inventory does not yet contain a new VM).

Verification: YAML parse and `ansible-playbook --syntax-check` of all
playbooks. ansible-lint is not installed. No live run.
Implementation commit `0f389f12af90e03f88fec094c87fb1c495fa59f0`; private CaC `08f04a308bc056f4837d3d4aec85c23a9c882bb0`; AIOps `98483a4f71f292c8e3538551236990e5a7c41279`.

## Claude trusts the system CA bundle — 2026-12-22 CET

User decision (2026-12-22, assistant-team chat; approved and assigned to the
assistant-team session): `NODE_EXTRA_CA_CERTS` of Claude points to the system
bundle `/etc/pki/tls/certs/ca-bundle.crt` instead of the single AutoDeploy CA
file. Reason: Claude reads extra CAs only from that variable, Codex uses the
system trust store; assistant-team adds its self-signed MCP certificate as a
system trust anchor, which Claude would otherwise refuse. The bundle contains
every anchor after `update-ca-trust extract`, including the AutoDeploy CA;
the existing handler flush before the first MCP handshake keeps it current.
New variable `tra_node_ca_bundle` in `playbooks/vars/tra-common.yml`; used in
the Claude settings `env` and the Claude CLI environment. Tradeoff: Claude
trusts all system anchors, the same set Codex already trusts. Verification:
`--syntax-check`; no live run. Version 0.2.0.
Implementation commit `52b4c8e`.

## Existing VMs as they are; MCP entries converge per entry — 2026-12-22 CET

User decisions (2026-12-22, assistant-team chat), recorded here because they
govern this repository:
- An existing TRA VM is taken as it is. Deploy TRA must not compare the VM's
  size with the flavour or a saved profile. Reason: assistant-team grows a TRA
  VM with the AutoDeploy job "Resize VM (cold)" (AutoDeploy 1.66.0); a size
  check would then refuse the same VM.
- The setup jobs must not compare hashes of the MCP client files. They check
  whether their own entries are present and correct, converge them and leave
  other entries alone, so that another deployment (assistant-team) can add
  its own MCP entry to the same files.

Finding (source review of 0.1.0, `42ded79`): both already hold. Deploy TRA
runs "Define new VM" only for a missing VM and has no size check; Setup Codex
agent writes one marked `blockinfile` block, Setup Claude agent adds and
removes only its `aap-mcp*` entries with `claude mcp`. Documentation only;
no code change. Version 0.1.1.

## One Git identity for all TRA flavours — 2026-12-22 CET

User decision (2026-12-22, relayed by the coordinator): "we move all TRAs
into one place". There is one logical TRA installation; `dev` and `aiops`
are its flavours. The keypair rule of 2026-12-10 (one persistent pair per
logical installation) is unchanged and gives one keypair for the TRA.
Version 0.1.0.
Implementation commit `7cb0765c8309590ef2cf2230b6d0486577d64748`; private CaC `c58eb646cdea07dbd4f65e39476a6ab90a8afce1`; Setup `d243c916874793077778cd31d393492e08650055`.

- Setup Claude agent installs the one key from the credential
  "TRA Git identity" (`tra_git_private_key`) on every TRA. The per-flavour
  key lookup and the skip for flavours without a key are removed (dead code).
- The functional test always checks GitHub SSH authentication.
- Supersedes the agent choice "Git identity per logical installation
  `tra-<flavour>`" in the entry below.

Verification: YAML parse and `--syntax-check`. No live run.

## Modular TRA use case — 2026-12-22 CET

Version 0.0.1, first release of this repository. Source only; no AAP job
has run. Implementation commit `35dd63d762f3bb20217e7c5a7d0fd811c5e70635` (public runtime); private CaC commit `e27f528aedcb9b433ebe523edfb0d2e09f183ebe`. Both verified on `main` with `git ls-remote`.

### Origin

The TRA code came from three places. The user decided on 2026-12-22 (exact
times unavailable) to move it into one TRA use case in this repository and
its private CaC `ai-dev-environment-secrets`:

- AutoDeploy (`aap-autodeploy-configascode` 1.63.1): the `tra-dev` path
  (`tra-dev-deploy.yml`, `tra-dev-retire.yml`, `tasks/tra-dev-*.yml`,
  `tasks/tra-retire-*.yml`). It ran the Setup repository as a nested
  `ansible-playbook` and was special to one VM name, `tra-dev`.
- Setup-Agentic-Dev-Environment (0.14.3): the guest bootstrap
  (`bootstrap-development.yml`, `tasks/tra-common.yml`, `tra-dev-gh.yml`,
  `tra-dev-handoff.yml`, `tra-aap-peers.yml`) and the handoff skill. The user
  said these "should not have been in Setup in the first place".
- AIOps (`aiops-selfhealing-demo` 2.17.0): the Vertex AI settings and the
  Codex MCP registration in `playbooks/claude-mcp.yml` (blockinfile with
  `http_headers`).

The earlier same-day design "Consolidate the TRA deployment in AutoDeploy
Base" (Setup and AutoDeploy histories) is superseded by this use-case design.

### What changed

- One use case for all flavours. Deploying it to AAP creates only AAP
  objects (stage `aap-content/`); no VM, no external prerequisites.
- Four job templates with fixed names: "Deploy TRA", "Setup Claude agent",
  "Setup Codex agent", "Retire TRA". Label `tra`.
- Deploy TRA derives `v<NN>` from the Gateway, names the VM
  `tra-<flavour>-v<NN>`, uses the hypervisor of the deploying AAP, launches the
  Base VM jobs, assigns a Codex login slot in the AutoDeploy CMDB and launches
  both setup jobs. It does not start CCNG.
- One fixed account on every TRA; `CODEX_HOME` is `~/ccng-wd/codex`, Claude
  settings are in `~/ccng-wd/claude`.
- Setup Codex agent is the only Codex installation (pin from the CCNG
  installer, `@openai/codex@0.167.0`). The login is written with
  `force: false`.
- Retire TRA retires the CCNG publication, the VM and its Git definition.
- The TRA Git keypairs moved to the private CaC (Vault ID `cac`).

### Why

Two TRA paths installed the same agents differently. One use case with
generic Base jobs removes the special cases and makes every TRA the same.

### Agent choices (no explicit user decision)

- Agent choice: the setup jobs read the AAP MCP tokens from the AutoDeploy
  CaC (`credentials/<aap>-creds.yml`) for the deploying AAP and its peers,
  instead of the inherited AAP API token. One source for all connections.
  The setup jobs then need no AAP API credential.
- Agent choice: the deploying AAP is found from the VM name version, not
  from a Gateway login, so the setup jobs can run alone.
- Agent choice: removed the large guard layer of the old bootstrap
  (checksum lists, link checks, conflict refusals). The new tasks compare and
  write. Reason: the complexity-creep rule.
- Agent choice: dropped the personal administrator, laptop key and wheel
  sudo tasks of `tra-common.yml`. "Deploy defined VMs" already creates the
  personal accounts (`host_users`) on every guest.
- Agent choice: dropped the RHEL-repository fallback for GitHub CLI; RHEL
  has no `gh` package.
- Agent choice: the handoff skill is now overwritten with the shipped copy
  (managed file) and installed in `~/ccng-wd/claude/skills`, the skill
  directory of the selected `CLAUDE_CONFIG_DIR`, instead of `~/.claude/skills`.
- Agent choice: `~/ccng-wd/AGENTS.md` is seeded from the
  Setup-Agentic-Dev-Environment checkout on the TRA, so this public
  repository keeps no copy of the private shared instructions.
- Agent choice: the Git identity is per logical installation
  `tra-<flavour>`. A flavour without a key gets no Git identity, checkouts
  or AGENTS.md seed. Superseded the same day for `aiops`: user decision to
  give every TRA Git access; a `tra-aiops` keypair now exists in the private
  CaC (its public key needs registration on GitHub).
- Agent choice: the two new TRA repositories are added to the checkout list
  next to the five former TRA-dev repositories.
- Agent choice: the Codex install checks the installed version, so a pin
  change installs again (the CCNG installer used `creates:`).
- Agent choice: all AAP MCP connections are in one managed block of
  `config.toml`, so a retired AAP disappears on the next run.

### Rejected alternatives

- Keep the TRA in AutoDeploy Base or in Setup (earlier proposals).
- A use-case dependency mechanism: not built; the deploy order is
  documented instead.

### Verification

YAML parse of all files passed. `ansible-playbook --syntax-check` passed for
all four playbooks and the test (ansible-core 2.14). `ansible.controller` is
not installed locally, so the included `tasks/launch-job.yml` was not
module-checked. An offline run with sample data checked the MCP connection,
slot selection and `config.toml` expressions. ansible-lint is not installed.
No live run, no functional test run.
