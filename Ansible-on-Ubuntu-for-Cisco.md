Nice — I’ll give you a practical, copy-pastaable walkthrough for setting up Ansible on **Ubuntu 22.04** (control node) optimized for managing **Cisco** network devices. I’ll also explain the recommended Ansible & Python versions and list collections and Python libraries that work well together, with links to authoritative docs so you can verify and pin versions in production.

---

# Short recommendation (TL;DR)

* **Recommended Ansible runtime:** `ansible-core` **2.16.x** (stable for network collections). This version is widely supported by current network collections. ([[docs.ansible.com](https://docs.ansible.com/ansible/latest/roadmap/ROADMAP_2_15.html?utm_source=chatgpt.com)][1])
* **Recommended Python (control node):** **Python 3.10** (Ubuntu 22.04 ships Python 3.10 and it is compatible with ansible-core 2.16). ([[docs.ansible.com](https://docs.ansible.com/ansible/latest/reference_appendices/release_and_maintenance.html?utm_source=chatgpt.com)][2])
* **Key collections to install for Cisco/networking:** `cisco.ios`, `cisco.nxos`, `cisco.iosxr`, `ansible.netcommon`, `ansible.network`, `napalm.napalm` (and their dependencies). Test compatibility and pin versions. ([[galaxy.ansible.com](https://galaxy.ansible.com/cisco/ios?utm_source=chatgpt.com)][3])

---

# Why this choice?

* Starting with `ansible-core` 2.16 many network-focused collections (ansible.netcommon, etc.) declare support for 2.16+. Using a `2.16.x` control node gives a balance of modern features and collection compatibility. Some collections were tested against `>=2.15`, but many netcollection maintainers have raised their minimums to 2.16. ([[docs.ansible.com](https://docs.ansible.com/ansible/latest/roadmap/ROADMAP_2_15.html?utm_source=chatgpt.com)][1])
* Ubuntu 22.04 ships Python 3.10 by default, which pairs well with `ansible-core 2.16` without needing to change the system Python. (If you later upgrade Ansible to a later major core release, check the Ansible docs for the required Python version.) ([[docs.ansible.com](https://docs.ansible.com/ansible/latest/reference_appendices/release_and_maintenance.html?utm_source=chatgpt.com)][2])

---

# Full step-by-step install & config (commands you can run)

> Run these commands on your **Ubuntu 22.04 control node** (assumes you have sudo).

1. **System prep**

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip git build-essential libffi-dev libssl-dev
```

2. **Create a dedicated Python virtual environment**

```bash
# in your home or project directory
mkdir -p ~/ansible-net
cd ~/ansible-net

python3 -m venv .venv
# activate
source .venv/bin/activate
# upgrade pip/setuptools
pip install --upgrade pip setuptools wheel
```

3. **Install ansible-core (pin to 2.16.x)**

* I recommend pinning to the latest patch of 2.16 (replace `2.16.4` below with the current patch if you want). Pinning avoids unexpected breaking changes from later major releases.

```bash
pip install "ansible-core==2.16.*"
# quick check
ansible --version
```

* `ansible --version` should show ansible-core 2.16.x and Python 3.10 path inside `.venv`.

(Why pin? Collections sometimes raise `requires_ansible` to `>=2.16` or higher; pinning ensures a tested combo.) ([[docs.ansible.com](https://docs.ansible.com/ansible/latest/roadmap/ROADMAP_2_15.html?utm_source=chatgpt.com)][1])

4. **Install common Python libs for network automation**

```bash
# for SSH/Netmiko
pip install netmiko paramiko

# for NETCONF / ncclient
pip install ncclient

# NAPALM support (optional but recommended for cross-vendor)
pip install napalm

# extras often useful for network automation work
pip install pyyaml jinja2
```

* `netmiko` is widely used for CLI automation over SSH; `ncclient` is for NETCONF; `napalm` lets you use napalm-based modules/collections. The napalm collection integrates with Ansible (see collection install later). ([[netdevops.it](https://netdevops.it/tutorials/ansible_cisco_napalm_diff/?utm_source=chatgpt.com)][4])

5. **Install Collections (preferred: requirements file)**

Create `collections/requirements.yml` (example):

```yaml
collections:
  - name: cisco.ios
    version: ">=10.0.0"   # adjust/pin to the version you validated
  - name: cisco.nxos
  - name: cisco.iosxr
  - name: ansible.netcommon
  - name: ansible.network
  - name: napalm.napalm
  - name: community.general   # useful helpers
```

Install with:

```bash
ansible-galaxy collection install -r collections/requirements.yml
```

* Many Cisco collections list compatibility and tested Ansible versions on their Galaxy/GitHub pages — check those pages and pin exact versions for production. For example, `cisco.ios` docs and releases are on Ansible Galaxy/GitHub. ([[galaxy.ansible.com](https://galaxy.ansible.com/cisco/ios?utm_source=chatgpt.com)][3])

6. **Optional: install useful CLI tools**

```bash
pip install ansible-lint yamllint
```

7. **Project layout suggestion**

```
~/ansible-net/
├── .venv/                # virtualenv
├── inventory/            # inventories (grouped by devices)
├── playbooks/
│   └── gather_facts.yml
├── group_vars/
├── host_vars/
├── collections/
│   └── requirements.yml
├── roles/
└── ansible.cfg
```

8. **Example `ansible.cfg` tuned for network work**
   Place in project root:

```ini
[defaults]
inventory = ./inventory
host_key_checking = False
timeout = 30
allow_world_readable_tmpfiles = False
retry_files_enabled = False
```

* You may also set `stdout_callback = yaml` during debugging or use `network_cli` connection options at group/host level in inventory.

9. **Example inventory (YAML) snippet for Cisco IOS devices**
   `inventory/devices.yml`:

```yaml
all:
  children:
    ios:
      hosts:
        sw1.example.local:
          ansible_host: 10.0.0.11
          ansible_user: admin
          ansible_network_os: cisco.ios.ios  # FQCN recommended for modern collections
          ansible_connection: network_cli
```

10. **Simple playbook to gather facts from Cisco IOS**
    `playbooks/gather_ios_facts.yml`:

```yaml
- name: Gather IOS facts
  hosts: ios
  gather_facts: no
  connection: network_cli
  tasks:
    - name: Collect facts using cisco.ios
      cisco.ios.ios_facts:
```

Run it:

```bash
ansible-playbook playbooks/gather_ios_facts.yml -i inventory/devices.yml
```

---

# Collections & libraries you should consider (compatible with ansible-core 2.16 / Python 3.10)

Below are collections / Python packages commonly used for Cisco and general network automation. After you pick exact versions, add them to `collections/requirements.yml` and `requirements.txt` (pip) and pin them.

**Ansible Galaxy collections**

* `cisco.ios` — Cisco IOS / IOS XE modules. ([[galaxy.ansible.com](https://galaxy.ansible.com/cisco/ios?utm_source=chatgpt.com)][3])
* `cisco.nxos` — Nexus (NX-OS) modules. ([[docs.ansible.com](https://docs.ansible.com/ansible/latest/collections/cisco/index.html?utm_source=chatgpt.com)][5])
* `cisco.iosxr` — IOS-XR support. ([[docs.ansible.com](https://docs.ansible.com/ansible/latest/collections/cisco/index.html?utm_source=chatgpt.com)][5])
* `ansible.netcommon` — networking common helpers (many collections depend on this). Note: netcommon moved to require ansible-core 2.16+ in recent versions — use a netcommon version that matches your ansible-core. ([[docs.ansible.com](https://docs.ansible.com/ansible/latest/collections/ansible/netcommon/index.html?utm_source=chatgpt.com)][6])
* `ansible.network` — generic network modules (interfaces, IP, etc.). ([[galaxy.ansible.com](https://galaxy.ansible.com/ansible/network?utm_source=chatgpt.com)][7])
* `napalm.napalm` (or `napalm` collection) — NAPALM integration for multi-vendor operations. Requires the Python `napalm` library. ([[napalm.readthedocs.io](https://napalm.readthedocs.io/en/latest/tutorials/ansible-napalm.html?utm_source=chatgpt.com)][8])
* `community.general` — many helpful modules used in playbooks.

**Python libraries (pip)**

* `netmiko` — CLI driver that the community often uses for device SSH sessions.
* `paramiko` — underlying SSH library.
* `ncclient` — for NETCONF operations.
* `napalm` — if you plan cross-vendor support via NAPALM.
* `pyyaml`, `jinja2` etc.

(Always pin versions — many collection maintainers recently raised minimum supported ansible-core versions; check each collection’s Galaxy page before upgrading Ansible core). ([[GitHub](https://github.com/ansible-collections/ansible.netcommon/releases?utm_source=chatgpt.com)][9])

---

# Version compatibility notes / gotchas (important)

* **Collections change their `requires_ansible` metadata.** For example `ansible.netcommon` and other network collections have bumped to require `ansible-core >= 2.16` in recent releases; if you install a very new collection release but run an older ansible-core you’ll see warnings/errors. Pin both collection and `ansible-core`. ([[GitHub](https://github.com/ansible-collections/ansible.netcommon/releases?utm_source=chatgpt.com)][9])
* **Some collections have versions that are only compatible up to a certain ansible-core.** Example: certain `cisco.ios` release notes mention the last versions known to be compatible with `ansible-core <= 2.18`. Always read the collection’s release notes on GitHub/Galaxy if you hit compatibility warnings. ([[GitHub](https://github.com/ansible-collections/cisco.ios/releases?utm_source=chatgpt.com)][10])
* **Python version:** Ansible docs indicate the control-node Python requirement depends on ansible-core version: 2.14/2.15 → Python 3.9+, 2.16+ → Python 3.10+ (ancestral compatibility guidance). On Ubuntu 22.04 the system Python 3.10 is a good fit for ansible-core 2.16. Always check the official Ansible "Control Node Requirements" page when you upgrade Ansible. ([[docs.ansible.com](https://docs.ansible.com/ansible/latest/reference_appendices/release_and_maintenance.html?utm_source=chatgpt.com)][2])

---

# Example `requirements.txt` (pip) and `collections/requirements.yml`

`requirements.txt` (pip):

```
ansible-core==2.16.4
netmiko>=4.0
paramiko>=2.11
napalm>=4.0
ncclient
ansible-lint
```

`collections/requirements.yml`:

```yaml
collections:
  - name: cisco.ios
    version: ">=10.0.0"
  - name: cisco.nxos
  - name: cisco.iosxr
  - name: ansible.netcommon
  - name: ansible.network
  - name: napalm.napalm
  - name: community.general
```

Install pip deps:

```bash
pip install -r requirements.txt
ansible-galaxy collection install -r collections/requirements.yml
```

---

# Quick troubleshooting checklist

* `ansible --version` shows control node ansible-core version and Python path (ensure it points to your virtualenv).
* If a collection complains about unsupported Ansible version, check `galaxy` or collection `meta/runtime.yml` for `requires_ansible` and pin accordingly. ([[GitHub](https://github.com/ansible-collections/ansible.netcommon/releases?utm_source=chatgpt.com)][9])
* For SSH connection problems to Cisco devices, prefer `ansible_connection: network_cli` and `ansible_network_os: cisco.ios.ios` (use FQCN to avoid ambiguity). See the network best practices in Ansible docs for inventory structure. ([[docs.ansible.com](https://docs.ansible.com/ansible/latest/network/user_guide/network_best_practices_2.5.html?utm_source=chatgpt.com)][11])

---

# Next steps & production tips

1. Create a reproducible `requirements.txt` and `collections/requirements.yml` and pin exact versions. Use those files in CI.
2. Use `ansible-lint` and test playbooks against a lab device (or CML/IOSv/IOX-E images).
3. If you use AWX/Tower or execution environments, the Ansible Automation Platform uses execution images that embed specific ansible-core versions — adapt your versions to those images or build a custom execution environment. ([[Red Hat Docs](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.4/html/red_hat_ansible_automation_platform_planning_guide/platform-system-requirements?utm_source=chatgpt.com)][12])

---

## Helpful links (official docs & references)

* Ansible core roadmap / release notes: official docs. ([[docs.ansible.com](https://docs.ansible.com/ansible/latest/roadmap/ROADMAP_2_15.html?utm_source=chatgpt.com)][1])
* Ansible control-node / Python support notes. ([[docs.ansible.com](https://docs.ansible.com/ansible/latest/reference_appendices/release_and_maintenance.html?utm_source=chatgpt.com)][2])
* `cisco.ios` collection (Galaxy / docs). ([[galaxy.ansible.com](https://galaxy.ansible.com/cisco/ios?utm_source=chatgpt.com)][3])
* `ansible.netcommon` docs (shows supported ansible-core versions). ([[docs.ansible.com](https://docs.ansible.com/ansible/latest/collections/ansible/netcommon/index.html?utm_source=chatgpt.com)][6])
* NAPALM + Ansible tutorial (how to wire napalm into Ansible). ([[napalm.readthedocs.io](https://napalm.readthedocs.io/en/latest/tutorials/ansible-napalm.html?utm_source=chatgpt.com)][8])

---

If you want, I can:

* produce the exact `requirements.txt` and `collections/requirements.yml` with exact version numbers I recommend after checking current patch releases, OR
* create a ready-to-run example repo (inventory + playbook + venv bootstrap script) you can clone and run on an Ubuntu 22.04 VM.

Which would you like me to do next?

[1]: https://docs.ansible.com/ansible/latest/roadmap/ROADMAP_2_15.html?utm_source=chatgpt.com "Ansible-core 2.15"
[2]: https://docs.ansible.com/ansible/latest/reference_appendices/release_and_maintenance.html?utm_source=chatgpt.com "Releases and maintenance - Ansible Documentation"
[3]: https://galaxy.ansible.com/cisco/ios?utm_source=chatgpt.com "cisco.ios - Ansible Galaxy"
[4]: https://netdevops.it/tutorials/ansible_cisco_napalm_diff/?utm_source=chatgpt.com "NAPALM with Ansible - NetDevOps.it"
[5]: https://docs.ansible.com/ansible/latest/collections/cisco/index.html?utm_source=chatgpt.com "Collections in the Cisco Namespace - Ansible Documentation"
[6]: https://docs.ansible.com/ansible/latest/collections/ansible/netcommon/index.html?utm_source=chatgpt.com "Ansible.Netcommon — Ansible Community Documentation"
[7]: https://galaxy.ansible.com/ansible/network?utm_source=chatgpt.com "ansible.network"
[8]: https://napalm.readthedocs.io/en/latest/tutorials/ansible-napalm.html?utm_source=chatgpt.com "napalm-ansible — NAPALM 3 documentation"
[9]: https://github.com/ansible-collections/ansible.netcommon/releases?utm_source=chatgpt.com "Releases · ansible-collections/ansible.netcommon"
[10]: https://github.com/ansible-collections/cisco.ios/releases?utm_source=chatgpt.com "Releases · ansible-collections/cisco.ios"
[11]: https://docs.ansible.com/ansible/latest/network/user_guide/network_best_practices_2.5.html?utm_source=chatgpt.com "Ansible Network Examples"
[12]: https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.4/html/red_hat_ansible_automation_platform_planning_guide/platform-system-requirements?utm_source=chatgpt.com "Chapter 4. System requirements | Red Hat Ansible ..."