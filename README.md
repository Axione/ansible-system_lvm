# ansible-system_lvm

[![Galaxy Role](https://img.shields.io/badge/galaxy-system_lvm-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/system_lvm)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-system_lvm.svg)](https://github.com/lotusnoir/ansible-system_lvm/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-system_lvm?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/system_lvm)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/system_lvm)](https://galaxy.ansible.com/lotusnoir/system_lvm)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

Creates and extends LVM volumes: finds the disks and the partitions by itself (BIOS or EFI), grows them when the disk has been extended, formats and mounts the volumes, and can move a directory such as /var to its own volume.

## Requirements

none

## Supported platforms

| OS | Versions |
|----|----------|
| Ubuntu | jammy, noble, resolute |
| Debian | bullseye, bookworm, trixie |
| Rocky | 8, 9, 10 |
| OracleLinux | 8, 9, 10 |
| RedHat | 8, 9, 10 |

## Benchmark

Mean time spent in the role during its CI tests, in a container. The second run has nothing to change.

| Distribution | First run | Second run | Tests |
|--------------|----------:|-----------:|------:|
| debian11 | 30.9 s | 14.8 s | 1 |
| debian12 | 34.4 s | 13.0 s | 1 |
| debian13 | 30.9 s | 16.3 s | 1 |
| oraclelinux10 | 4.5 s | 2.4 s | 1 |
| oraclelinux8 | 44.3 s | 26.9 s | 1 |
| oraclelinux9 | 37.4 s | 15.8 s | 1 |
| redhat10 | 14.3 s | 2.9 s | 1 |
| redhat8 | 40.6 s | 16.9 s | 1 |
| redhat9 | 16.5 s | 1.8 s | 1 |
| rocky10 | 28.3 s | 2.1 s | 1 |
| rocky8 | 13.9 s | 2.6 s | 1 |
| rocky9 | 27.9 s | 1.9 s | 1 |
| ubuntu22 | 10.8 s | 4.5 s | 1 |
| ubuntu24 | 14.3 s | 4.5 s | 1 |
| ubuntu26 | 9.1 s | 4.2 s | 1 |
| **Mean** | **23.9 s** | **8.7 s** | 15 |

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

### Volumes

| Variable | Default | Description |
|----------|---------|--------------|
| `manage_lvm` | `false` | Nothing is changed on the disks without it |
| `lvm_groups` | `[]` | Groups and volumes to create, extend or remove, see [defaults](/defaults/main.yml) for every key |
| `lvm_extend_mounts` | `[]` | Mount points to extend with all the free space of their group, after the volumes of `lvm_groups` |
| `lvm_grow_partitions` | `false` | Extends the partitions which hold a physical volume, when their disk has been extended |
| `lvm_migrate_reboot` | `false` | Moves the directories of the volumes with `migrate: true`, then restarts the host at once |

### Notes

> With `disks: auto`, a group takes its own disks when it exists, otherwise the empty disk of the host: no partition, no data. Prefer it to names such as `/dev/sdb`, which can change at each boot. Only one group can use it, and the role stops when several disks are empty.
>
> A volume is never formatted again: when it already contains another filesystem than the expected one, it is kept.
>
> `migrate: true` is for a volume which replaces a directory with files (`/var`, `/opt`, `/tmp`...). With `lvm_migrate_reboot: true`, the directory is copied, the volume is added to fstab, and the host restarts at once: no temporary mount point is needed. Without it, the volume is created but not mounted.
>
> What is written between the copy and the restart is lost: move the directories when the host is created, before its applications are installed, or stop them first. The first content stays under the mount point.
>
> The role stops, without changing the volume, when a mount point already belongs to another volume, when a directory and its volume both contain files, when the volume is too small, or when its content is not known. When the restart fails, the directories are not moved.
>

## Examples

Extend `/` after its disk has been extended, and use a second disk for `/data`, whatever their names:

```yaml
---
- hosts: system_lvm
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_lvm # or lotusnoir.base.system_lvm
  vars:
    manage_lvm: true
    lvm_grow_partitions: true
    lvm_extend_mounts: ["/"]
    lvm_groups:
      - vgname: data-vg
        disks: auto
        create: true
        lvnames:
          - { lvname: data, size: +100%FREE, create: true, filesystem: xfs, mount: true, mntp: /data }
```

Separate volumes on the group made by the installation of the system:

```yaml
---
- hosts: system_lvm
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_lvm # or lotusnoir.base.system_lvm
  vars:
    manage_lvm: true
    lvm_grow_partitions: true
    lvm_migrate_reboot: true
    lvm_groups:
      - vgname: vg0
        disks: auto
        create: true
        lvnames:
          - { lvname: root, size: 20g, create: true, filesystem: xfs, mount: true, mntp: / }
          - { lvname: swap, size: 8g, create: true, filesystem: swap }
          - { lvname: var, size: 20g, create: true, filesystem: xfs, mount: true, mntp: /var, migrate: true }
          - { lvname: tmp, size: 5g, create: true, filesystem: xfs, mount: true, mntp: /tmp, migrate: true, mopts: "nosuid,nodev" }
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
