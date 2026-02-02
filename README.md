# devops

## Preriquisites

```
pip install ansible ansible-lint kubernetes
```

## Install a local cluster with Kind and Podman

```
ansible-playbook playbooks/local.yml --tags install -e with_cluster=kind -e container_tool=podman -e with_keycloak=true
```

## Initialize the keycloak for local development

```
ansible-playbook playbooks/keycloak-dev-init.yml
```
