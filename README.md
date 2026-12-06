# CosmosBuild Azure connection bootstrap

This repository hosts the generic ARM JSON template for the experimental
CosmosBuild Azure connection setup. It does not contain application source,
application-specific infrastructure, credentials, or customer setup values.

## What this creates

In the resource group you select, the template creates:

- A user-assigned managed identity.
- A GitHub OpenID Connect trust for the exact repository and branch supplied
  by CosmosBuild. Its `oidcSubject` comes from the repository's actual GitHub
  settings, including immutable owner/repository IDs where enabled. Older setup
  codes without this field must be regenerated; the template never guesses it.
- A Contributor role assignment for that identity on the selected resource group.
- For native containers or app-managed accounts, a conditional Role Based Access
  Control Administrator assignment on the same group. Its condition permits only
  AcrPull and Contributor role assignments to service principals, for app image
  pulls and email access. It does not grant subscription-wide access or unrestricted
  role administration.

It does **not** deploy an application, a database, or an application hosting service.
After the return and read-only connection check, CosmosBuild separately asks for
paid application deployment approval. GitHub Actions then builds/deploys the
approved private source. This template alone does not publish that source.

## Setup

1. Start the connection setup in CosmosBuild and copy its generated setup code.
2. Follow the Azure Portal link provided by CosmosBuild. It references a
   commit-pinned copy of [azuredeploy.json](azuredeploy.json).
3. Sign in to your own Azure account, choose your subscription, and select a
   **new, dedicated resource group**. Do not select a group containing other workloads.
4. Paste the setup code into `setupCode`, review the resources and permissions,
   and approve the deployment.
5. After deployment, open the `finishSetup` output in the same browser as
   CosmosBuild. If it is plain text, copy the complete value into that browser.
6. Confirm the Azure destination in CosmosBuild and run its GitHub connection check.
7. Review the app revision, resources and ongoing costs, then approve publishing.
   Keep CosmosBuild open to follow the matching GitHub run and open the app.
   If necessary, paste `finishSetup` into the project's return-link field instead
   of navigating away. A copied link never automatically approves paid deployment.

Opening the return link alone does not verify the connection. The prototype
verifies it with a separate read-only GitHub Actions workflow.

## Permissions and privacy

You need permission to create the managed identity and assign roles in the
selected resource group. Contributor alone cannot assign roles. Organisational
policies may block this setup.

The identity receives Contributor access throughout that resource group, not
just to the identity itself. Treat write access to the trusted GitHub branch and
its workflows as deployment authority.
For app-managed or shared-identity apps, CosmosBuild stores the app's credentials
as an encrypted GitHub Actions secret in its private repository. The template and
workflow inputs contain no application credential. Existing encryption keys are
preserved on updates.

The generic template is public. Keep your generated setup code and return link
private; do not commit them or post them in issues. Setup values are submitted
to Azure during deployment and may appear in deployment history.

## Cleanup

The Azure identity and role assignment do not expire when a local setup expires.
Deleting the GitHub repository does not remove Azure resources or permissions.
For an abandoned test, remove the role assignment and managed identity, or delete
the dedicated resource group after confirming it contains nothing you need.

This is an experimental connection prototype, not a production deployment service.
