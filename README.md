# SLM Portainer capability (slm-dc-docker-portainer)

Deployment capability of [Eclipse SLM](https://github.com/eclipse-slm/slm): installs Docker and
[Portainer CE](https://www.portainer.io/) on a resource and deploys / updates / undeploys services as Portainer stacks
through the Portainer API.

## Description

* **Install** (`install.yml`, groups `ssh`, `winssh`): installs Docker with the role
  [`docker`](https://github.com/eclipse-slm/slm-ansible-role-docker) (version 1.0.11, see `roles/requirements.yml`;
  Ubuntu, Debian, Raspbian, CentOS, Windows 10 with Docker Desktop) and starts the container `portainer/portainer-ce`
  (Compose project `portainer`) with the role `setup` of this repository. Portainer listens on the service port
  (HTTPS, mapped to 9443 in the container) and on port 8000; both ports are opened in the firewall (iptables on Linux,
  Windows firewall on Windows). The admin password is written to the password file of Portainer (`/opt/portainer/data`
  on Linux). On Windows, the playbook also creates the local Docker endpoint `primary` through the Portainer API.
  If Docker is not on the host yet (no `dockerd` / `docker` in the PATH; on Windows no `docker` and no Docker Desktop),
  the install writes the marker file `/var/lib/slm/docker-portainer/docker-installed-by-capability`
  (`C:\ProgramData\slm\docker-portainer\docker-installed-by-capability` on Windows) before it installs Docker; a
  Docker installation that was on the host before is used as it is and not marked.
* **Uninstall** (`uninstall.yml`, groups `ssh`, `winssh`): removes the firewall rules of Portainer, stops and removes
  the Portainer container and deletes its data (`/opt/portainer` on Linux). It uninstalls Docker and removes the marker
  file only if the marker file exists, i.e. if the install of the capability installed Docker; otherwise Docker and
  all other containers are kept. Hosts installed with capability versions up to 2.0.1 have no marker file, so their
  Docker is kept (remove it by hand if it is no longer needed, or create the marker file before the uninstall).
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

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1`
  (ansible-core 2.22, Python 3.13; pinned via `ARG BASE_IMAGE`; the base image is versioned independently of the SLM)
  and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm-ansible-service`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-docker-portainer:X.Y.Z`, the
branch `main` builds `:main`, pull requests only build. `capability.json` references the image as
`ghcr.io/eclipse-slm/ansible-ee-docker-portainer:${capability.version}`, i.e. with the tag the capability is imported
from.

ansible-core 2.22 requires **Python 3.9 or newer on the target hosts**. Supported targets are Ubuntu 22.04 / 24.04 /
26.04, Debian 12 / 13, CentOS Stream 9 / 10 and Windows 10 (Docker Desktop). Ubuntu 20.04 and 18.04 and CentOS 8 and 7
are no longer supported (system Python older than 3.9) and are no longer tested; at your own risk they can still be used
with a newer Python (e.g. built by the role `slm-ansible-role-python`) and `ansible_python_interpreter` pointing to it.
Capability versions up to 1.1.x run on the base image `ghcr.io/eclipse-slm/ansible-ee-base:1.0.0` (ansible-core 2.17,
Python 3.7 or newer on the targets).

## Tests

The playbooks are tested with molecule **in the execution environment of the capability**, i.e. with exactly the
ansible-core, collections, role `docker` and Python packages the SLM runs them with
([eclipse-slm/slm#97](https://github.com/eclipse-slm/slm/issues/97)): the test image
`ghcr.io/eclipse-slm/ansible-ee-docker-portainer:<tag>-molecule` is the execution environment plus molecule and the
molecule drivers (docker, OpenStack, vSphere), built by `.github/workflows/build-execution-environment.yml` next to the
execution environment (tag `X.Y.Z` -> `:X.Y.Z-molecule`, `main` -> `:main-molecule`, pull requests build only).

**Container tests** in GitHub Actions (scenario `molecule/container`, workflow `.github/workflows/molecule.yml` with the
shared workflow `molecule-container-test.yml` of Eclipse SLM): on every pull request, on pushes to `main`, weekly
(Monday 04:17 UTC, to detect breakage from updated distribution images and Portainer releases) and manually. One job
per platform builds a privileged container with systemd from the official distribution image and runs (Docker in
Docker: the Docker daemon and Portainer run inside that container)

1. `install.yml` (the `INSTALL` action, admin password and service port as the SLM passes them,
   `molecule/container/extra-vars.yml`) and verify: `docker-ce`, `docker-ce-cli`, `containerd.io` installed, service
   `docker` active and enabled, the Portainer container runs and accepts the admin password on the service port 9443,
   iptables rules for the ports 8000 and 9443,
2. `deploy.yml` (the `DEPLOY` action, connection `http` from the execution environment to the Portainer API of the
   resource, as in the SLM) with a compose file (busybox web server with a named volume and an own network) and verify:
   the container of the stack `<service_id>` runs and answers on the published port 8080, Portainer lists the stack,
3. `undeploy.yml` (the `UNDEPLOY` action) and verify: the containers of the stack are removed, the port is closed,
4. `uninstall.yml` (the `UNINSTALL` action) and verify: `/opt/portainer` and the iptables rules removed, Docker packages
   removed, no `dockerd` running, the marker file (written by the install, which installed Docker) removed.

A second scenario, `molecule/container-docker-preinstalled` (Ubuntu 24.04, Debian 13, CentOS Stream 10), installs
Docker with the role `docker` and starts an unrelated container in `prepare.yml`, then runs `install.yml` (verify as
above, but no marker file) and `uninstall.yml` and verifies that Portainer is removed while the Docker packages, the
running `docker` service and the unrelated container are kept.

`molecule/container/prepare.yml` makes the container look like a typical server: `/usr/sbin/policy-rc.d` of the
distribution images removed (it keeps the docker-ce packages from starting the daemon, which the role `docker` relies on
for Ubuntu/Debian), PyYAML and requests installed on the Debian family and packaging on CentOS (present on server/cloud
images; `community.docker.docker_compose_v2` and the role `docker` need them on the target).
`/var/lib/docker` and `/var/lib/containerd` are tmpfs mounts, because the overlayfs snapshotter cannot use the
container's own overlay filesystem. Run it locally (Docker on a cgroup v2 host, the repository writable for uid 1000):

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v "$PWD:$PWD" -w "$PWD" -e MOLECULE_IMAGE=debian:13 -e MOLECULE_PLATFORM_NAME=debian13 \
  ghcr.io/eclipse-slm/ansible-ee-docker-portainer:main-molecule molecule test -s container
```

Limits of the container tests (covered by the VM tests): the daemon shares the kernel of the runner and uses tmpfs as
storage, so storage drivers, kernel modules, iptables/nftables behaviour, reboots and long-running stacks are not
tested; the Edge agent port 8000, the `update` of a stack (`roles/use/tasks/update.yml`, no playbook of the capability)
and Windows are not tested.

**VM tests on Jenkins** (`Jenkinsfile`, vSphere VMs): one parallel branch per platform runs in the test image (as root),
installs only the test-only create/destroy role of the root `requirements.yml` (`molecule_vsphere`; nothing of the
execution environment is installed at test time), creates the VM (scenario `install-<platform>` of the role `setup`)
and runs the scenarios `install`, `deploy`, `undeploy` and `uninstall` on it; a separate branch tests a Node-RED stack
on Ubuntu 22.04. Image: `ghcr.io/eclipse-slm/ansible-ee-docker-portainer:<tag>-molecule` for a tag build,
`:main-molecule` for all other builds; the job parameter / environment variable `MOLECULE_TEST_IMAGE` overrides it.
Branch builds therefore use the execution environment of `main`: a change of `execution-environment/` is tested on
Jenkins only after its merge (the pull request build of the image in GitHub Actions covers the image itself).
Credentials: `VSPHERE_HOSTNAME` (Jenkins environment) and `jenkins_infra_account`. Jenkins does not report its results
to GitHub.

Approach and limits: `ee/README.md` (section *Molecule tests*) in
[eclipse-slm/slm-ansible-service](https://github.com/eclipse-slm/slm-ansible-service).

### Test matrix

| Operating system | GitHub Actions (containers) | Jenkins (vSphere VMs) |
|---|---|---|
| Ubuntu 26.04 | ✓ `ubuntu:26.04` | – |
| Ubuntu 24.04 | ✓ `ubuntu:24.04` | – |
| Ubuntu 22.04 | ✓ `ubuntu:22.04` | ✓ (+ Node-RED stack) |
| Ubuntu 20.04, 18.04 | – (not supported: system Python < 3.9) | – (not supported: system Python < 3.9; scenarios remain, not run) |
| Debian 13 | ✓ `debian:13` | – |
| Debian 12 | ✓ `debian:12` | – |
| CentOS Stream 10 | ✓ `quay.io/centos/centos:stream10` | – |
| CentOS Stream 9 | ✓ `quay.io/centos/centos:stream9` | – |
| CentOS 8, 7 | – (not supported: system Python < 3.9) | – (not supported: system Python < 3.9; scenarios remain, not run) |
| AlmaLinux / other RHEL compatibles | – (rejected by the role `docker`, which only accepts CentOS) | – |
| Windows 10 | – (no Windows containers) | ✓ (`win10-ssh`) |

## Compatibility

| SLM version | capability version | playbook contract | notes | automated tests |
|---|---|---|---|---|
| 1.3.0 | 1.0.0 | – | executed by AWX | – |
| 1.4.0 | 1.0.0 | – | executed by AWX | – |
| 1.5.0 | 1.1.0 | 1.0 | executed by the `ansible_service` | – |
| 1.5.0 | `main` (next release) | 1.0 | executed by the `ansible_service`; ansible-core 2.22 (targets need Python >= 3.9) | containers: Ubuntu 22.04/24.04/26.04, Debian 12/13, CentOS Stream 9/10; Jenkins VMs (see [Test matrix](#test-matrix)) |

From SLM 1.5.0 on, compatibility follows the playbook contract (`playbookContract` in `capability.json`): the major
version must equal the SLM's and the minor version must not be greater than the SLM's; the SLM rejects incompatible
capabilities at import.

## License

Apache License 2.0, see [LICENSE](LICENSE).
