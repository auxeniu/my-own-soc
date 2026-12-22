# Deploying DVWA with Ansible

## Why Ansible

Manually repeating the same setup steps on each VM does not scale and is
easy to get wrong. Ansible describes the desired state once, applies it
over SSH with no agent required on the target, and is idempotent.
## Playbook

The playbook installs Docker, enables the service, and runs the DVWA
container with its Apache logs mounted to a host directory
(`/var/log/dvwa`), so Filebeat can read them without needing access inside
the container.

```yaml
- name: Deploy DVWA
  hosts: localhost
  connection: local
  become: true
  tasks:
    - name: Install docker and python docker module
      ansible.builtin.apt:
        update_cache: true
        name: [docker.io, python3-docker]
        state: present

    - name: Enable and start docker
      ansible.builtin.systemd:
        name: docker
        state: started
        enabled: true

    - name: Create host folder for DVWA logs
      ansible.builtin.file:
        path: /var/log/dvwa
        state: directory
        mode: "0755"

    - name: Run DVWA container
      community.docker.docker_container:
        name: dvwa
        image: cyberxsecurity/dvwa
        state: started
        restart_policy: always
        published_ports: 80:80
        volumes:
          - /var/log/dvwa:/var/log/apache2
```

## Issue: outdated Ansible version

The first control-node image used an Ansible release incompatible with the
Python runtime on the target VM, failing with
`ModuleNotFoundError: No module named 'ansible.module_utils.six.moves'`.
This was a version mismatch between an older Ansible core and a newer
Python 3.x, not a configuration error. It was resolved by installing a
current Ansible release directly on the target VM once the jumpbox was
removed (see `02-jumpbox-to-bastion.md`).

## Verification

```
ansible-playbook -i localhost, dvwa.yml
```

![First run](../evidence/ansible-playbook.png)
![Connectivity check](../evidence/ansible-ping-webservers.png)

Running the playbook a second time reported `changed=0`, confirming
idempotency.
