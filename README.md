# CosmosBuild Azure connection bootstrap

This repository hosts the generic ARM JSON template for the experimental
CosmosBuild Azure connection setup. It does not contain application source,
application-specific infrastructure, credentials, or customer setup values.

## What this creates

In the resource group you select, the template creates:

- A user-assigned managed identity.
- A GitHub OpenID Connect trust for the exact repository and branch supplied
  by CosmosBuild.
- A Contributor role assignment for that identity on the selected resource group.

It does **not** deploy an application, a database, or an application hosting service.
Application deployment is not implemented by this connection-only prototype.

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

Opening the return link alone does not verify the connection. The prototype
verifies it with a separate read-only GitHub Actions workflow.

## Permissions and privacy

You need permission to create the managed identity and assign roles in the
selected resource group. Contributor alone cannot assign roles. Organisational
policies may block this setup.

The identity receives Contributor access throughout that resource group, not
just to the identity itself. Treat write access to the trusted GitHub branch and
its workflows as deployment authority.

The generic template is public. Keep your generated setup code and return link
private; do not commit them or post them in issues. Setup values are submitted
to Azure during deployment and may appear in deployment history.

## Cleanup

The Azure identity and role assignment do not expire when a local setup expires.
Deleting the GitHub repository does not remove Azure resources or permissions.
For an abandoned test, remove the role assignment and managed identity, or delete
the dedicated resource group after confirming it contains nothing you need.

This is an experimental connection prototype, not a production deployment service.
