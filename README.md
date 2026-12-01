# 4dc_demo

Ansible playbooks for provisioning and operating a four-array Hitachi VSP
replication topology (GAD + HUR/UR, with Virtual Storage Machine resource
groups and Thin Image snapshots) for a demo environment.

Most Day 0 playbooks use the
[`hitachivantara.vspone_block`](https://galaxy.ansible.com/ui/repo/published/hitachivantara/vspone_block/)
collection, which talks to each array over its REST API. The Day 1 and Day 3
playbooks drive the arrays through CCI (`raidcom`, HORCM instances) on the
control host.

## Repository layout

```
ansible.cfg              # Suppresses deprecation warnings
inventory/               # Empty; all playbooks target localhost
playbooks/
  site_a/
    day0/                # Initial build-out of both regions (numbered, run in order)
    day1/
      uc1/               # Provision new replicated LDEVs end to end
      uc2/               # Decommission: split, delete pairs/paths, remove from VSM
      uc3/               # Extend the size of replicated LDEVs
    day2/                # Replication operations (stop / modify / resume), placeholders
    day3/                # Thin Image snapshots (uc8)
  archive/               # One example playbook per module, plus *_facts variants
```

## Prerequisites

- Python 3 and Ansible (the checked-in `.venv/` was built with ansible-core
  2.21 and `hitachivantara.vspone_block` 4.8.2).
- REST API access to each storage system.
- For Day 1 and Day 3: Hitachi CCI (`raidcom`, `horcmstart.sh`, `paircreate`, ...)
  installed on the control host, and HORCM instances configured as in
  `playbooks/site_a/day1/uc1/horcm*.conf`.

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install ansible
ansible-galaxy collection install hitachivantara.vspone_block
```

## Configuration

Edit these files for your environment before running anything.

| File | Purpose |
| --- | --- |
| `playbooks/site_a/day0/0_ansible_vault_storage_var.yml` | Address, serial, and credentials for the four arrays (primary, secondary, third, fourth) |
| `playbooks/site_a/day0/0_storage_vars_region_a.yml`, `..._region_b.yml` | Pools, LDEV ranges, host groups, WWNs, resource groups, copy group and pair names, journals |
| `playbooks/site_a/day1/uc1/0_region_a.yml`, `0_region_b.yml` | Target LDEV, size, pool, CCI units, ports, HORCM instance for Day 1 |
| `playbooks/site_a/day3/uc8/0_vars.yml` | Snapshot group, mirror ID, P-VOL to S-VOL mappings, LUN ports |

**Credentials:** `0_ansible_vault_storage_var.yml` is meant to be encrypted
with Ansible Vault. Encrypt it before committing real credentials:

```sh
ansible-vault encrypt playbooks/site_a/day0/0_ansible_vault_storage_var.yml
```

## Usage

Run playbooks from the repository root. Add `--ask-vault-pass` once the
variables file is encrypted.

### Day 0: initial build-out

Run in numeric order. Each step has a region A and/or region B variant.

| Step | Playbook | What it does |
| --- | --- | --- |
| 1 | `1_resource_group_*` | Create VSM resource groups |
| 2 | `2_host_group_*_{mcu,rcu}` | Create host groups on each side |
| 3 | `3_pvols_*` | Create P-VOLs |
| 4 | `4_gad_pair_region_a` | Register remote storage and create GAD pairs |
| 5 | `5_create_hur_journals_*` | Create HUR journal volumes |
| 6 | `6_create_hur_delta_pair` | Create the HUR delta pair |
| 7 | `7_create_hur_pair` | Create the HUR pair |
| 8 | `8_gad_pair_region_b` | Create GAD pairs in region B |

```sh
ansible-playbook playbooks/site_a/day0/1_resource_group_region_a.yml --ask-vault-pass
```

### Day 1: use cases

- **uc1**: create LDEVs in region A, map to host groups, update HORCM configs,
  create the first GAD pair, repeat for region B, then create the UR pairs and
  second GAD pair. `0_uc1_end_to_end.yml` chains the steps.
- **uc2**: split and verify, delete replication pairs, delete LUN paths, update
  HORCM configs, remove the LDEV from the VSM.
- **uc3**: split pairs, extend LDEV capacity on all four arrays, resync.

### Day 2

`day2/uc1` (stop), `uc2` (modify), and `uc3` (resume) replication are empty
placeholders.

### Day 3

`day3/uc8/1_create_snapshots.yml` creates Thin Image snapshots, splits the
group, provisions S-VOLs, and assigns virtual LUNs. `day3/2_unmap_snapshots.yml`
cleans up the mappings and LUN paths.

### Archive

`playbooks/archive/` has a small standalone example for nearly every module in
the collection (for example `ldev.yml`, `hostgroup_facts.yml`, `gad_pair.yml`).
They are useful as copy-and-adapt references.

## Known issues

- `0_ansible_vault_storage_var.yml` is currently committed unencrypted.
