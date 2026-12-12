# Configs

These files are reference templates. They were rebuilt from the upstream Wazuh 4.9.2 single-node Docker stack and from what this repository's own docs describe. They are not exports from the lab that produced the screenshots, so treat every value as a starting point, not as a record of what actually ran.

| File | What it is |
|------|------------|
| `docker-compose.yml` | The upstream `wazuh-docker` v4.9.2 single-node stack (manager, indexer, dashboard), unchanged apart from a header comment. |
| `ossec.conf` | Manager configuration: the 4.9.2 manager defaults, plus the Active Response wiring described in `test-cases/active-response/README.md`. |
| `local_rules.xml` | The local rules file. No active rules, because every detection in the evidence index came from the stock ruleset. |

## Before you commit or run any of this

1. **`docker-compose.yml` is tied to its directory.** It expects to sit in `single-node/` of a `wazuh-docker` checkout at tag `v4.9.2`, because its `./config/...` paths resolve relative to that folder. It will not run from `configs/` as it stands. Keeping it here as documentation is fine; just do not expect `docker compose up` to work from this folder.
2. **The passwords in it are the upstream defaults** (`SecretPassword`, `MyS3cr37P450r.*-`, `kibanaserver`). They are public defaults, not lab secrets, and they are not safe. If you change them, change them in the indexer's `internal_users.yml` and in the dashboard environment at the same time, or the services stop trusting each other.
3. **`ossec.conf` has placeholders.** Resolve every `CHANGE_ME` and `TODO`: the cluster key, the allowlist entries for the management network, and the SMTP block if email notification is ever switched on. Nothing was filled in for those, because the repo does not document the real values.
4. **The Active Response block is intent, not proof.** It targets rule 2502 with a 600 second timeout, which matches the write-up, but `test-cases/README.md` still marks TC-L2 as planned. Confirm both values against the manager you ran before describing a block as demonstrated.
5. **`local_rules.xml` is empty on purpose.** Add a rule only when a detection is not covered by the stock ruleset, and add its evidence to `test-cases/README.md` in the same change.
6. **Agent-side settings are not here.** The Sysmon channel on Windows and the SSH/auth log collection on Ubuntu live in each agent's own `ossec.conf`, which is a different file on a different machine.
