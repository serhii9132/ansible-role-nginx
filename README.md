ansible-nginx
=========

An Ansible role for installing and configuring Nginx

Supported platfroms:
```
- Debian 12 (Bookworm)
- Debian 13 (Trixie)
- Ubuntu 22.04 (Jammy Jellyfish)
- Ubuntu 24.04 (Noble Numbat)
- Ubuntu 26.04 (Resolute Raccoon)
```

Requirements
------------

This role requires Ansible 2.19 or higher

Role Variables
--------------

None.

Dependencies
------------

None.

Example Playbook
----------------

```yaml
- hosts: servers
  gather_facts: false
  roles:
    - serhii9132.nginx
```

License
-------

MIT
