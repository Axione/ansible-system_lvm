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

Configure lvm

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

## Examples

```yaml
---
- hosts: system_lvm
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_lvm # or lotusnoir.base.system_lvm
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
