# SLM Portainer capability (slm-dc-docker-portainer)

Deployment capability of [Eclipse SLM](https://github.com/eclipse-slm/slm): installs Docker and
[Portainer CE](https://www.portainer.io/) on a resource and deploys / updates / undeploys services as Portainer stacks
through the Portainer API.

## Description

* **Install** (`install.yml`, groups `ssh`, `winssh`): installs Docker with the role
  [`docker`](https://github.com/eclipse-slm/slm-ansible-role-docker) (version 1.0.7, see `roles/requirements.yml`;
  Ubuntu, Debian, Raspbian, CentOS, Windows 10 with Docker Desktop) and starts the container `portainer/portainer-ce`
  (Compose project `portainer`) with the role `setup` of this repository. Portainer listens on the service port
  (HTTPS, mapped to 9443 in the container) and on port 8000; both ports are opened in the firewall (iptables on Linux,
  Windows firewall on Windows). The admin password is written to the password file of Portainer (`/opt/portainer/data`
  on Linux). On Windows, the playbook also creates the local Docker endpoint `primary` through the Portainer API.
* **Uninstall** (`uninstall.yml`, groups `ssh`, `winssh`): removes the firewall rules of Portainer, stops and removes
  the Portainer container and deletes its data (`/opt/portainer` on Linux), and uninstalls Docker.
* **Deploy / update / undeploy** (`deploy.yml`, `update.yml`, `undeploy.yml`, group `http`): run on the Ansible
  controller (`connection: local`) and call the Portainer API at `https://<ansible_host>:<service port>` as user
  `admin` (TLS certificate not verified). They create, update (pulling the images) or delete the stack named
  `<service_id>` in the Portainer endpoint `primary`.

| Action | Playbook | Connection | Parameters |
|---|---|---|---|
| `INSTALL` (skippable) | `install.yml` | `ssh`, `WinSsh` | `portainer_password` (secret, required), `service_port` (default `9443`) |
| `UNINSTALL` | `uninstall.yml` | `ssh`, `WinSsh` | `service_port` |
| `DEPLOY` | `deploy.yml` | `http` | `service_id`, `docker_compose_file`, `portainer_password`, `service_port` |
| `UPDATE` | `update.yml` | `http` | same as `DEPLOY` |
| `UNDEPLOY` | `undeploy.yml` | `http` | `service_id`, `portainer_password`, `service_port` |

How the playbooks read the parameters:

* `slm_secrets.capability.portainer_password`: password of the Portainer user `admin` (config parameter
  `portainer_password` of the capability).
* `slm.service_meta.service_port`: HTTPS port of Portainer (config parameter `service_port`; `uninstall.yml` falls
  back to `9443`).
* `service_id`: id of the service instance, used as the stack name.
* `docker_compose_file`: the Docker Compose file as a mapping; it is converted to YAML and sent to Portainer.

Supported deployment types: `DOCKER_CONTAINER`, `DOCKER_COMPOSE`. The playbooks return no results.

## Usage with Eclipse SLM

The capability is defined by `capability.json` in this repository. Import it in the SLM UI under *Resource Management →
Capabilities → Import* with the repository URL `https://github.com/eclipse-slm/slm-dc-docker-portainer` and a tag
(e.g. `1.1.0`); it is also part of the default capabilities the SLM imports at startup. The SLM takes the git `ref` of
the playbooks from the imported tag and replaces `${capability.version}` in the image name with it, so the playbooks
of tag `1.1.0` run in `ghcr.io/eclipse-slm/ansible-ee-docker-portainer:1.1.0`. The SLM asks for the config parameters
when the capability is installed and passes them as `slm.service_meta` / `slm_secrets.capability` to all later jobs.

## Usage without Eclipse SLM

The playbooks are plain Ansible playbooks. `install.yml` / `uninstall.yml` need the target hosts in the group `ssh`
(Linux) or `winssh` (Windows via OpenSSH); `deploy.yml`, `update.yml` and `undeploy.yml` need the Portainer host in the
group `http` (they connect locally and use `ansible_host` as the address of Portainer):

```yaml
# inventory.yml
all:
  children:
    ssh:
      hosts:
        device1:
          ansible_host: 192.168.0.10
          ansible_user: admin
          # ansible_become_password: ...   (or run ansible-playbook with -K)
    http:
      hosts:
        device1-portainer:
          ansible_host: 192.168.0.10
```

Extra vars (`service_id` and `docker_compose_file` only for deploy / update / undeploy):

```yaml
# vars.yml
slm:
  service_meta:
    service_port: "9443"
slm_secrets:
  capability:
    portainer_password: "<admin password>"
service_id: my-service
docker_compose_file:
  services:
    web:
      image: nginx:1.27
      ports: ["8080:80"]
```

Get the collections and roles in one of two ways:

1. Install them locally and run the playbooks:
   ```bash
   ansible-galaxy collection install -r collections/requirements.yml
   ansible-galaxy role install -r roles/requirements.yml -p roles
   pip install -r execution-environment/requirements.txt
   ansible-playbook -i inventory.yml install.yml -e @vars.yml
   ansible-playbook -i inventory.yml deploy.yml -e @vars.yml
   ```
2. Run inside the execution environment image of the capability, which already contains them:
   ```bash
   docker run --rm -v "$PWD:/runner/project" -w /runner/project \
     -v ~/.ssh:/home/runner/.ssh:ro \
     ghcr.io/eclipse-slm/ansible-ee-docker-portainer:1.1.0 \
     ansible-playbook -i inventory.yml install.yml -e @vars.yml
   ```
   The image runs as user `1000:0` with home `/home/runner`; the mounted SSH key must be readable by uid 1000.

`requirements.yml` in the repository root only lists the roles of the molecule tests.

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-docker-portainer`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/ansible-ee-base:1.0.0` (pinned via
  `ARG BASE_IMAGE`; the base image is versioned independently of the SLM) and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-docker-portainer:X.Y.Z`, the
branch `main` builds `:main`, pull requests only build. `capability.json` references the image as
`ghcr.io/eclipse-slm/ansible-ee-docker-portainer:${capability.version}`, i.e. with the tag the capability is imported
from.

## Compatibility

| SLM version | capability version | playbook contract | notes |
|---|---|---|---|
| 1.3.0 | 1.0.0 | – | executed by AWX |
| 1.4.0 | 1.0.0 | – | executed by AWX |
| 1.5.0 | 1.1.0 | 1.0 | executed by the `ansible_service` |

From SLM 1.5.0 on, compatibility follows the playbook contract (`playbookContract` in `capability.json`): the major
version must equal the SLM's and the minor version must not be greater than the SLM's; the SLM rejects incompatible
capabilities at import.

## License

Apache License 2.0, see [LICENSE](LICENSE).
