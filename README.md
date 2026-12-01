# stack-images

This repository holds no code. It exists so that the Turzi Stack's container images can be read by a pull credential that reads nothing else.

The images are built and signed by the workflows of Turzi's platform repository. On its `main` branch they name this repository as their source (`org.opencontainers.image.source`), so their packages under `ghcr.io/turzi-org` are linked here. A Read collaborator on this repository can pull them, and nothing in the platform's private repositories.

The packages stay private even though this repository is public. Their integrity comes from their signatures, which every Turzi Stack checks before it runs an image.

Nothing should be added here: no code, no workflows, no secrets.
