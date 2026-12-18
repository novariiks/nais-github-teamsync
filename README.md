# Nais GitHub team sync deployment

Deploys [nais/github-teamsync](https://github.com/nais/github-teamsync) for the
`novariiks-test` GitHub organization in Nais team `flais`, environment `test`,
on the `novari` tenant. This repository owns the
[application manifest](.nais/app.yaml) and
[deployment workflow](.github/workflows/deploy.yaml), not the application image.

The service polls the Nais API and mirrors Nais teams and their direct members
to closed GitHub teams under the `nais-teams` parent team, which it creates if
missing. A [Nais webhook](#webhook) triggers an immediate sync of a team when
its members or details change.

## Setup

### GitHub App

Create a GitHub App in `novariiks-test` with only **Organization permissions →
Members: Read and write**, and with webhooks disabled. Install it on the
organization and generate a private key.

### Configuration

All non-secret settings, including `DRY_RUN`, are set with `env` in the
[manifest](.nais/app.yaml), so changes are reviewed and versioned. Do not set
these variables in Nais Console: the manifest's `env` takes precedence, so a
Console value would be silently ignored.

### Nais Console

In team `flais`, environment `test`, create these Secrets. They are the only
values kept outside the repository.

- **`nais-github-teamsync-github-app`**: the GitHub App's PEM private key as
  `private-key.pem`.
- **`nais-github-teamsync-webhook`**: `WEBHOOK_SECRET`, the signing secret
  shared with the [webhook](#webhook). Create it before deploying; the
  application does not start without it.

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

### Webhook

Create the webhook in Nais Console under the team's **Team Settings →
Webhooks**, after the application is deployed:

- **URL**: `https://nais-github-teamsync.test.novari.cloud.nais.io/webhooks/nais`
- **Signing secret**: the same value as `WEBHOOK_SECRET`
- **Event sources**: all teams
- **Event types**: `io.nais.team.member.added`, `io.nais.team.member.removed`
  and `io.nais.team.updated`

`WEBHOOK_SOURCE` in the manifest must match the sender's CloudEvents source
exactly. The ingress exposes only `/webhooks/nais`; health and metrics stay
internal.

A webhook only queues a fresh sync of one team; it never deletes anything.
Nais has no events for team creation or deletion, so those changes wait for the
next poll. Polling also recovers missed deliveries. In the delivery history,
`202` means queued, `401` a wrong signing secret and `403` an unexpected source.
Repeated failed deliveries can disable the webhook.

## Deploy

Pushes to `main` deploy the [manifest](.nais/app.yaml) as-is, including the
image it pins by tag and digest. The workflow previews the manifest, then
deploys and waits for readiness. Run **Deploy GitHub team sync** manually in
GitHub Actions to redeploy without a change.

To upgrade, copy the image reference from the
[upstream releases](https://github.com/nais/github-teamsync/releases) into
`spec.image` in a pull request, keeping both the tag and the digest. Dependabot
does not update the image.

The application starts in dry-run mode and logs proposed GitHub writes without
applying them. Review the dry-run logs before enabling writes:

- The inventory contains every Nais team. A filtered inventory causes deletions.
- Every Nais member resolves to a GitHub login.
- The planned team and membership changes are expected.

Enable writes by setting `DRY_RUN` to `"false"` in a pull request; merging
deploys the change. To stop writes quickly, delete the application in Nais
Console, then revert the change; merging the revert redeploys the application
in dry-run mode.

Every direct child of `nais-teams` belongs to this service. Children missing
from the Nais inventory are deleted after a successful full sync. The
application runs as one replica with `Recreate` to avoid overlapping syncs.

Dependabot keeps the action versions and
[Actions lockfile](.github/workflows/actions.lock) up to date.

See the [upstream operations guide](https://github.com/nais/github-teamsync/blob/main/docs/OPERATIONS.md)
for configuration, identity providers and synchronization behavior, and the
[Nais documentation](https://docs.nais.io/) for platform configuration.
