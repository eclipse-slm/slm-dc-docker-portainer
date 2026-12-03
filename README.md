# Ansible Collection - fabos.docker_portainer

Documentation for the collection.

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-docker-portainer`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/ansible-ee-base` (pinned via
  `ARG BASE_IMAGE`) and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-docker-portainer:X.Y.Z`, the branch `main` builds
`:main`, pull requests only build. The capability definition (`capability.json`) references the image and the git
`ref` of the playbooks with the same tag, e.g. `ghcr.io/eclipse-slm/ansible-ee-docker-portainer:1.1.0` and `1.1.0`.
