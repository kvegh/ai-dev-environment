# ai-dev-environment

Version: 0.2.0

Runtime playbooks of the **TRA** use case. A TRA is a RHEL 9 VM with the
coding agents Claude Code and Codex, prepared for Command Center NG (CCNG).
One use case covers all TRA flavours, for example `dev` and `aiops`.

This public repository holds generic code only. The AAP configuration as
code (CaC), flavour sizes, account name and secrets are in the private
repository `ai-dev-environment-secrets` (`aap-content/` and
`env_variables.yml`). The AutoDeploy use-case deployer
("Deploy AAP UseCases") applies that CaC to a target AAP. Deploying the use
case creates AAP objects only. It creates no VM.

Status: source only. No job of this repository has run on AAP yet. Nothing
is live-verified.

## Jobs

| Job template | Playbook | Purpose |
| --- | --- | --- |
| Deploy TRA | `playbooks/deploy-tra.yml` | Create or reuse `tra-<flavour>-v<NN>`, assign a Codex login, run both setup jobs |
| Setup Claude agent | `playbooks/setup-claude-agent.yml` | Account, CA trust, pinned Claude, Vertex AI, AAP MCP, GitHub CLI, handoff skill, Git identity and checkouts |
| Setup Codex agent | `playbooks/setup-codex-agent.yml` | Pinned Codex CLI, Codex login from the assigned slot, AAP MCP in `config.toml` |
| Retire TRA | `playbooks/retire-tra.yml` | Remove the CCNG publication, the VM and its Git definition |

All jobs carry the AAP label `tra`.

### Deploy TRA

1. Reads the Gateway name of this AAP (`aap<NN>.v<NN>.<zone>`). It derives the
   version `v<NN>`, the VM name `tra-<flavour>-v<NN>` and the hypervisor of the
   deploying AAP from the AutoDeploy inventory.
2. Launches the AutoDeploy Base jobs "Define new VM" (only when the VM is not
   in the inventory), "Deploy defined VMs" and "Configure RHEL OS". Base
   creates the personal administrator accounts on the guest.
3. Assigns a Codex login slot in the AutoDeploy CMDB (`cmdb_state.yml`, key
   `codex_login`). The VM keeps an existing slot. Otherwise it gets the first
   slot of `codex_login_slots` that no VM uses. Two VMs with one slot fail the
   job. The write uses the file's blob SHA, so a concurrent change fails.
4. Launches "Setup Claude agent", then "Setup Codex agent".

Deploy TRA does not install CCNG. The CCNG use case does that
("Deploy and publish Command Center NG").

Job launches are not idempotent by purpose. Every launched job is safe to
repeat: an existing VM is reused and the setup jobs change nothing on a repeat.

An existing VM is taken as it is: Deploy TRA does not compare its size with
the flavour (a cold resize, for example for assistant-team, may have grown
it). The setup jobs converge only their own MCP entries (Codex: one marked
`blockinfile` block; Claude: `claude mcp add-json --scope user` per entry)
and leave other entries alone; they do not compare file hashes (user
decisions 2026-12-22).

### Setup Claude agent

Runs on the TRA VM (AutoDeploy inventory). Every step compares, then writes.

- Installs `acl`, `git` and `podman`. Creates the TRA account and enables
  lingering.
- Installs the AutoDeploy CA (`autodeploy_ca_cert` from the AutoDeploy
  inventory) as a system trust anchor.
- Claude uses the whole system CA bundle (`NODE_EXTRA_CA_CERTS=/etc/pki/tls/certs/ca-bundle.crt`),
  so every system trust anchor on the TRA reaches Claude as well as Codex,
  for example the assistant-team MCP certificate.
- Installs the pinned Claude binary (`playbooks/vars/tra-common.yml`) in
  `/usr/local/bin/claude`.
- Writes the Vertex AI credentials and merges only the provider `env` into
  `~/ccng-wd/claude/settings.json`. Other settings stay.
- Adds the AAP MCP connections at Claude user scope: `aap-mcp` for the AAP
  of the TRA version and `aap-mcp-v<NN>` for every other deployed AAP on the
  same hypervisor. Stale `aap-mcp*` entries are removed.
- Installs GitHub CLI from GitHub's signed RPM repository and the handoff
  skill (`skills/handoff`) for Codex (`~/.agents/skills`) and Claude
  (`~/ccng-wd/claude/skills`).
- Installs the shared Git identity (credential "TRA Git identity", one key
  for every TRA) and the GitHub host key, checks out
  missing repositories into `~/ccng-wd/projects` (existing checkouts stay
  unchanged) and seeds `~/ccng-wd/AGENTS.md` once from the
  Setup-Agentic-Dev-Environment checkout.

### Setup Codex agent

- Installs Node.js 22 and the pinned Codex CLI (`@openai/codex@0.167.0`, the
  same pin as the CCNG installer) under `~/.local`. This is the only Codex
  installation on a TRA.
- Writes `~/ccng-wd/codex/auth.json` from the slot assigned in the CMDB, only
  when no login exists. Codex refreshes its tokens in place.
- Writes one managed block with all AAP MCP connections in
  `~/ccng-wd/codex/config.toml` (`url` and `http_headers`).

### Retire TRA

Removal path of Deploy TRA. Launches "Retire HTTPS reverse proxy" and
"Retire DNS A record" for `ccng-<flavour>.v<NN>` (limit: the hypervisor),
then "Retire VMs" for the VM. Retire VMs drops the CMDB entry, which frees
the Codex login slot. Last, it deletes `inventory/vms/<vm>.yml` from the
AutoDeploy Git repository. A repeat run is safe: missing parts are skipped.

Retire TRA keeps shared objects: the Base jobs and credentials, other VMs,
the AAP objects of the use case and the login slots of other VMs. To remove
the AAP objects of the use case, delete the job templates, project, label and
credential listed in the private CaC.

## Job inputs

| Input | Source |
| --- | --- |
| `tra_flavour` | Survey of Deploy TRA and Retire TRA |
| `tra_flavours` | Private CaC: per flavour `address_range`, `address`, `vcpus`, `memory_gib`, `disk_gib` |
| `tra_vm_name` | Survey of both setup jobs (Deploy TRA passes it) |
| `tra_user`, `tra_repositories` | Private CaC extra vars of the setup jobs |
| `cac_repository`, `cac_repository_ref` | Private CaC, filled by the use-case deployer |
| `counter_git_username`, `counter_git_token` | Credential "AutoDeploy - CaC repository" |
| Gateway and token | Credential "AutoDeploy - AAP API" (Deploy and Retire TRA) |
| AAP MCP tokens | `credentials/<aap>-creds.yml` in the AutoDeploy CaC, decrypted with "aap_autodeploy_configascode-secrets CaC vault cred" |
| `claude_vertex_*` | Credential "AutoDeploy - Claude Vertex AI" |
| `codex_login_pool_<slot>` | Credential "AutoDeploy - Codex login pool" |
| `tra_git_private_key` | Credential "TRA Git identity" (private CaC) |
| `autodeploy_ca_cert`, `vm_hypervisor`, `net_internal`, `cmdb_state_path`, `cmdb_file_comment`, `codex_login_slots` | AutoDeploy inventory |
| `autodeploy_no_log` | Optional; set `true` before production to hide secret-bearing output |

## Flavours

A flavour is one entry in `tra_flavours` in the private CaC. It sets the
VM size and the address in an AutoDeploy address range. The software is the
same for every flavour. All flavours belong to one logical TRA installation
and share its one persistent Git keypair.

## Required deploy order

There is no dependency mechanism between use cases. Deploy in this order:

1. AutoDeploy Base (VM jobs, publication and retire jobs, credentials
   "AutoDeploy - Codex login pool" and "AutoDeploy - Claude Vertex AI").
2. `tra` (this use case).
3. `command_center_ng`.
4. `aiops_selfhealing`.

## Native commands and API calls

These tasks have no suitable module. Each is small and runs only when needed.

- `update-ca-trust extract`: RHEL has no module for the root-store refresh.
  It runs as a handler after the CA file changes.
- `loginctl enable-linger`: no module manages lingering. `creates:` makes it
  idempotent.
- `npm install` of the Codex CLI: no certified or builtin npm module covers a
  user-prefix global install. A version check makes it run only when the pin
  differs.
- `claude mcp remove/add-json --scope user`: the native CLI owns Claude's
  user-scope MCP list. The tasks run only for connections that differ.
- GitHub archive and contents API (`get_url`, `uri`): no module reads a
  private GitHub archive or writes a file with a blob-SHA check. This is the
  same method as the AutoDeploy use-case deployer.

The functional test uses the native CLIs read-only.

## Functional test

`tests/check-deployed-tra.yml` checks a deployed TRA without changes: the
account, the Claude and Codex versions, the Codex login file, a live AAP MCP
handshake from Claude, the Codex MCP registration, GitHub CLI and, when a
GitHub SSH authentication with the shared Git identity. A failed check gives a
non-zero exit code.

Run it after Deploy TRA, with an inventory that reaches the TRA (for
example the AutoDeploy inventory and the "AutoDeploy - Hypervisor SSH"
credential in an AAP job, or a local inventory):

```bash
ansible-playbook -i <inventory> tests/check-deployed-tra.yml \
  -e tra_vm_name=tra-<flavour>-v<NN> -e tra_user=<tra account>
```

Expected result: all tasks `ok`, exit code 0. The test has not run yet.

## Naming

Variables use the prefix `tra_`. Playbooks are named `<action>-<object>.yml`.
Included task files are in `playbooks/tasks/`.

## Repository layout

- `playbooks/`: job playbooks, `tasks/`, `vars/` and `files/`
- `skills/handoff/`: shipped handoff skill (MIT licence, Matt Pocock)
- `tests/`: functional test
- `collections/requirements.yml`: collections for the AAP project sync
- `design_decisions_history.md`: decisions and their reasons
- `TODO.md`: open items
