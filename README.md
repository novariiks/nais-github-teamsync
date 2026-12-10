# Nais GitHub team sync deployment

Deploys [nais/github-teamsync](https://github.com/nais/github-teamsync) for the
`novariiks-test` GitHub organization in Nais team `flais`, environment `test`,
on the `novari` tenant. This repository owns the
[application manifest](.nais/app.yaml) and
[deployment workflow](.github/workflows/deploy.yaml), not the application image.

The service polls the Nais API and mirrors Nais teams and their direct members
to closed GitHub teams under the `nais-teams` parent team, which it creates if
missing. Webhooks are not enabled.

## Setup

### GitHub App

Create a GitHub App in `novariiks-test` with only **Organization permissions →
Members: Read and write**, and with webhooks disabled. Install it on the
organization and generate a private key.

### Nais Console

In team `flais`, environment `test`:

- **Config `nais-github-teamsync`**: set the environment variables listed in the
  manifest, starting with `DRY_RUN=true`. Add `LOG_LEVEL=debug` to log every
  GitHub write while testing.
- **Secret `nais-github-teamsync-github-app`**: store the GitHub App's PEM private
  key as `private-key.pem`.

Authorize this repository to deploy for team `flais`. Bind the application to a
Nais API service account with read access to the full team inventory, deletion
status and member emails (after the first deployment if needed). Nais injects
the rotating workload token; do not store it in configuration or secrets.

### Identities

`novariiks-test` uses organization SAML and SCIM with Entra ID. The service maps
a Nais member to a GitHub user only when the user's SAML NameID equals their
Nais member email. Users without a linked SAML identity are skipped, so make
sure test users have signed in through SSO at least once.

Do not map Entra groups to teams under `nais-teams`: this service must be the
only membership authority for those teams.

## Deploy

Pushes to `main` deploy application configuration without an image override,
retaining the currently deployed image. For the first deployment or an image
upgrade, run **Deploy GitHub team sync** manually in GitHub Actions with an
image from the [upstream releases](https://github.com/nais/github-teamsync/releases),
pinned by digest. Both paths preview the manifest, then deploy and wait for
readiness.

Review the dry-run logs before setting `DRY_RUN=false` in the Config:

- The inventory contains every Nais team. A filtered inventory causes deletions.
- Every Nais member resolves to a GitHub login.
- The planned team and membership changes are expected.

Every direct child of `nais-teams` belongs to this service. Children missing
from the Nais inventory are deleted after a successful full sync. The
application runs as one replica with `Recreate` to avoid overlapping syncs.

Dependabot keeps the action versions and
[Actions lockfile](.github/workflows/actions.lock) up to date.

See the [upstream operations guide](https://github.com/nais/github-teamsync/blob/main/docs/OPERATIONS.md)
for configuration, identity providers and synchronization behavior, and the
[Nais documentation](https://docs.nais.io/) for platform configuration.
