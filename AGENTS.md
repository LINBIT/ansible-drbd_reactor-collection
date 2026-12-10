# AGENTS.md

`linbit.drbd_reactor` installs DRBD Reactor, the OCF resource agents it runs, SCST and NFS-Ganesha.
The `ha_gateway` role, which manages HA iSCSI, NFS and NVMe-oF resources, is in `linbit.linstor`.

## Dependencies

Two `linbit.linstor` roles call these roles:

- `gateway_satellite`: `reactor_install` as a `meta/main.yml` dependency, `scst_install` and `ganesha_install` through `include_role`.
- `ha_database`: `reactor_install` with `reactor_install_resource_agents: none`, then `resource_agents_upstream` for `IPaddr2`.

## Roles

### `resource_agents_upstream`

Read the latest release tag from the github.com `releases/latest` redirect, never the GitHub API, which is rate limited.
`scst_install` resolves its tag the same way.

### `ganesha_install`

- An empty `ganesha_install_sig_version` (the default) picks the newest SIG repository for the node's major release that contains the nfs-ganesha package. The role checks for the package itself, because a SIG repository can publish metadata before its packages.
- Versions below `4` fail the role's assert. Version `6` on EL10 lacks its libntirpc dependency.

## Conventions

- **File naming**: Ansible filenames use dashes (`vars/ubuntu-24.yml`). Underscores only for role names, variable names, and files Ansible requires by name (`tasks/main.yml`, `defaults/main.yml`, `vars/main.yml`, `handlers/main.yml`).
- **Documentation style**: no em dashes. Use `:` between label and description in lists, and `,` or `.` in prose. Write one sentence per line in README prose paragraphs.
- **Admonitions**: READMEs use GitHub alerts (`> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`).
- **Option references**: role argument specs and plugin docs name an option of the same role or plugin as `O(name)`, never `C(name)`. The antsibull-docs CI job fails on `C()` for a role's own option.
- **README examples**: use `hosts: all` as the placeholder.
- **Handlers**: set `listen: snake_case_name` and notify that key. The handler `name:` is prose.
- **Tags**: a single tag stays inline (`tags: linstor`). Multiple tags use a YAML list.
- **Network retry**: package installs, including RPMs from a URL, use `register: <name>`, `until: <name> is succeeded` and `retries: 3`. Fetches (`get_url`, `uri`, `apt: deb: <URL>`, modules that call LINBIT, Galaxy or GitHub) use the same three keys and add `delay: 10`. `retries` and `delay` do nothing without `until`.
- **Firewall zones**: every role that opens ports takes a `<role>_firewalld_zone` (empty uses the default zone). UFW ignores it.
- **Changelog**: each user-visible change gets an [antsibull-changelog](https://github.com/ansible-community/antsibull-changelog) fragment in `changelogs/fragments/`. Commits are merged without squashing, so each commit stands alone and carries its own fragment.

## SPDX headers

Every file starts with `# SPDX-License-Identifier: MIT`, or `{# SPDX-License-Identifier: MIT #}` in a Jinja template.
`changelogs/changelog.yaml` is generated and has no header.
Any `plugins/` folder other than `modules/` and `module_utils/` must be GPL-3.0-or-later, as in `linbit.linstor`.

## Dependency floors

- `requires_ansible: '>=2.16.0'` is a hard floor.
- This collection requires community.general `'>=11.0.0'` in `galaxy.yml`. community.general 11 requires ansible-core 2.16, so do not lower `requires_ansible`.
- Upper bounds belong in a consumer's `requirements.yml`, never in `galaxy.yml`. community.general 12 requires ansible-core 2.17, which drops Python 3.6 managed nodes (RHEL 8 era).
- CI runs `ansible-test sanity` on ansible-core 2.16, 2.20 and 2.22.

## EL 8 managed nodes

If any host in the inventory runs EL 8, use ansible-core 2.16 on the control node.
You can install it in a Python virtual environment, for example:

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install 'ansible-core>=2.16,<2.17'
```

ansible-core 2.17 and later require Python 3.7 or later on managed nodes.
EL 8 runs Ansible modules with Python 3.6, the only Python version there with dnf bindings.
A newer Python interpreter on the node does not work around this requirement.

- Install the `ansible-core` package, not `ansible`. The Ansible 9 package bundles community.general 8, which is below this collection's minimum version.
- Keep community.general below version 12. Version 12 requires ansible-core 2.17.

## SUSE

- Role `meta/main.yml` lists SUSE as `SLES` `"16"`, with a comment that it covers openSUSE Leap 16. ansible-lint `schema[meta]` rejects `opensuse` versions newer than `15.5`.

## Related LINBIT collections

| Collection | Source |
|---|---|
| `linbit.common` | [LINBIT/ansible-common-collection](https://github.com/LINBIT/ansible-common-collection) |
| `linbit.drbd` | [LINBIT/ansible-drbd-collection](https://github.com/LINBIT/ansible-drbd-collection) |
| `linbit.drbd_reactor` | [LINBIT/ansible-drbd_reactor-collection](https://github.com/LINBIT/ansible-drbd_reactor-collection) |
| `linbit.linstor` | [LINBIT/ansible-linstor-collection](https://github.com/LINBIT/ansible-linstor-collection) |

### LINBIT collection dependencies

- `linbit.common`
- `linbit.drbd`
