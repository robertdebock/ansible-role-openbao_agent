# [Ansible role openbao_agent](#ansible-role-openbao_agent)

Configure OpenBao Agent on your system.

|GitHub|GitLab|Downloads|Version|
|------|------|---------|-------|
|[![github](https://github.com/robertdebock/ansible-role-openbao_agent/workflows/Ansible%20Molecule/badge.svg)](https://github.com/robertdebock/ansible-role-openbao_agent/actions)|[![gitlab](https://gitlab.com/robertdebock-iac/ansible-role-openbao_agent/badges/master/pipeline.svg)](https://gitlab.com/robertdebock-iac/ansible-role-openbao_agent)|[![downloads](https://img.shields.io/ansible/role/d/robertdebock/openbao_agent)](https://galaxy.ansible.com/robertdebock/openbao_agent)|[![Version](https://img.shields.io/github/release/robertdebock/ansible-role-openbao_agent.svg)](https://github.com/robertdebock/ansible-role-openbao_agent/releases/)|

## [Example Playbook](#example-playbook)

This example is taken from [`molecule/default/converge.yml`](https://github.com/robertdebock/ansible-role-openbao_agent/blob/master/molecule/default/converge.yml) and is tested on each push, pull request and release.

```yaml
---
- name: Converge
  hosts: all
  become: true
  gather_facts: true

  roles:
    - role: robertdebock.openbao_agent
      openbao_agent_config: |
        vault {
          address = "http://127.0.0.1:8200"
        }
        auto_auth {
          method "approle" {
            config {
              role_id_file_path = "/opt/openbao/approle-role-id"
              secret_id_file_path = "/opt/openbao/approle-secret-id"
            }
          }
          sink "file" {
            config {
              path = "/opt/openbao/agent-token"
            }
          }
        }
      openbao_agent_environment:
        BAO_ADDR: "http://127.0.0.1:8200"
```

The machine needs to be prepared. In CI this is done using [`molecule/default/prepare.yml`](https://github.com/robertdebock/ansible-role-openbao_agent/blob/master/molecule/default/prepare.yml):

```yaml
---
- name: Prepare
  hosts: all
  become: true
  gather_facts: false

  roles:
    - role: robertdebock.bootstrap
    - role: robertdebock.openbao_repository
    - role: robertdebock.openbao

  tasks:
    # The Debian package creates /opt/openbao, the rpm package does not.
    - name: Create the OpenBao directory
      ansible.builtin.file:
        path: /opt/openbao
        state: directory
        owner: openbao
        group: openbao
        mode: "0750"
```

Also see a [full explanation and example](https://robertdebock.nl/how-to-use-these-roles.html) on how to use these roles.

## [Role Variables](#role-variables)

The default values for the variables are set in [`defaults/main.yml`](https://github.com/robertdebock/ansible-role-openbao_agent/blob/master/defaults/main.yml):

```yaml
---
# defaults file for openbao_agent

# Where to store the agent config file.
openbao_agent_config_file: /etc/openbao/agent.hcl

# Where to store the agent environment file.
openbao_agent_environment_path: /etc/openbao/agent.env

# Default configuration for openbao_agent
openbao_agent_config: ""
# openbao_agent_config: |
#   auto_auth {
#     method {
#       type = "token_file"
#       config {
#         token_file_path = "/Users/avean/.vault-token"
#       }
#     }
#   }

#   template_config {
#     static_secret_render_interval = "5m"
#     exit_on_retry_failure         = true
#   }

#   vault {
#     address = "http://localhost:8200"
#   }

#   env_template "FOO_PASSWORD" {
#     contents             = "{{ with secret \"secret/data/foo\" }}{{ .Data.data.password }}{{ end }}"
#     error_on_missing_key = true
#   }

#   env_template "FOO_USER" {
#     contents             = "{{ with secret \"secret/data/foo\" }}{{ .Data.data.user }}{{ end }}"
#     error_on_missing_key = true
#   }

#   exec {
#     command                   = ["./my-app", "arg1", "arg2"]
#     restart_on_secret_changes = "always"
#     restart_stop_signal       = "SIGTERM"
#   }

# Environment variables to set for openbao_agent. Dictionary of key-value pairs.
openbao_agent_environment: {}
# openbao_agent_environment:
#   SOME_VARIABLE: "some value"
```

## [Requirements](#requirements)

- pip packages listed in [requirements.txt](https://github.com/robertdebock/ansible-role-openbao_agent/blob/master/requirements.txt).

## [State of used roles](#state-of-used-roles)

The following roles are used to prepare a system. You can prepare your system in another way.

| Requirement | GitHub | GitLab |
|-------------|--------|--------|
|[robertdebock.bootstrap](https://galaxy.ansible.com/robertdebock/bootstrap)|[![Build Status GitHub](https://github.com/robertdebock/ansible-role-bootstrap/workflows/Ansible%20Molecule/badge.svg)](https://github.com/robertdebock/ansible-role-bootstrap/actions)|[![Build Status GitLab](https://gitlab.com/robertdebock-iac/ansible-role-bootstrap/badges/master/pipeline.svg)](https://gitlab.com/robertdebock-iac/ansible-role-bootstrap)|
|[robertdebock.openbao_repository](https://galaxy.ansible.com/robertdebock/openbao_repository)|[![Build Status GitHub](https://github.com/robertdebock/ansible-role-openbao_repository/workflows/Ansible%20Molecule/badge.svg)](https://github.com/robertdebock/ansible-role-openbao_repository/actions)|[![Build Status GitLab](https://gitlab.com/robertdebock-iac/ansible-role-openbao_repository/badges/master/pipeline.svg)](https://gitlab.com/robertdebock-iac/ansible-role-openbao_repository)|
|[robertdebock.openbao](https://galaxy.ansible.com/robertdebock/openbao)|[![Build Status GitHub](https://github.com/robertdebock/ansible-role-openbao/workflows/Ansible%20Molecule/badge.svg)](https://github.com/robertdebock/ansible-role-openbao/actions)|[![Build Status GitLab](https://gitlab.com/robertdebock-iac/ansible-role-openbao/badges/master/pipeline.svg)](https://gitlab.com/robertdebock-iac/ansible-role-openbao)|

## [Context](#context)

This role is part of many compatible roles. Have a look at [the documentation of these roles](https://robertdebock.nl/) for further information.

Here is an overview of related roles:
![dependencies](https://raw.githubusercontent.com/robertdebock/ansible-role-openbao_agent/png/requirements.png "Dependencies")

## [Compatibility](#compatibility)

This role has been tested on these [container images](https://hub.docker.com/u/robertdebock):

|container|tags|
|---------|----|
|[Debian](https://hub.docker.com/r/robertdebock/debian)|all|
|[EL](https://hub.docker.com/r/robertdebock/enterpriselinux)|all|
|[Fedora](https://hub.docker.com/r/robertdebock/fedora)|all|
|[Ubuntu](https://hub.docker.com/r/robertdebock/ubuntu)|jammy, noble|

The minimum version of Ansible (ansible-core) required is 2.20, tests are done with the latest release of ansible-core.

If you find issues, please register them on [GitHub](https://github.com/robertdebock/ansible-role-openbao_agent/issues).

## [License](#license)

[Apache-2.0](https://github.com/robertdebock/ansible-role-openbao_agent/blob/master/LICENSE).

## [Author Information](#author-information)

[robertdebock](https://robertdebock.nl/)

Please consider [sponsoring me](https://github.com/sponsors/robertdebock).
