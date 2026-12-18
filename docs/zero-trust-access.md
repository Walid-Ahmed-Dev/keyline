# Zero Trust access to Argo CD on Amazon EKS

**I could inspect all 16 applications without permission to change them.** Cloudflare Access checked whether I could reach the staging dashboard. Argo CD then used a separate Microsoft Entra ID sign-in to decide what I could do there.

[Keyline overview](../README.md#the-organization-and-access) · [Workforce identity in AWS](workforce-identity.md)

[![The Argo CD browser uses Cloudflare Access, a dedicated in-cluster tunnel and native Entra OIDC. The AWS portal grants a separate read-only role. kubectl reaches the private EKS API through WARP and a Fargate connector.](../diagrams/staging-identity.png)](../diagrams/staging-identity.png?raw=true)

The first row follows this walkthrough. The other two show how I inspected the cluster through AWS and checked node readiness from the workstation. The role in Argo CD grants no AWS permissions.

## 1. Reach the staging dashboard

I opened the staging hostname for Keyline, a fictional sign-in service. The EKS API stayed private throughout the exercise.

[![Browser address bar showing the dedicated staging Argo CD hostname.](zero-trust-access/01-staging-address.png)](zero-trust-access/01-staging-address.png?raw=true)

Cloudflare Access redirected my browser to Microsoft Entra ID. The policy required my assigned workforce identity and membership in the operator group. A dedicated Cloudflare Tunnel connector running in EKS checked the Access token and forwarded the request to the Argo CD service inside the cluster.

[![Microsoft Entra sign-in prompt for the Cloudflare Access application, with the account hidden.](zero-trust-access/02-cloudflare-sign-in.png)](zero-trust-access/02-cloudflare-sign-in.png?raw=true)

## 2. Sign in to Argo CD

I selected **Log in via Microsoft Entra ID**. Argo CD used its own OpenID Connect client to validate the ID token and map the assigned application role to its staging Viewer role.

[![Argo CD login screen with an arrow pointing to the Microsoft Entra ID button.](zero-trust-access/03-argo-cd-sign-in.png)](zero-trust-access/03-argo-cd-sign-in.png?raw=true)

The Entra sign-in records confirmed that Conditional Access succeeded and the MFA requirement was satisfied for both applications. An existing session can satisfy MFA, so these records do not establish two separate MFA prompts.

## 3. Inspect the deployment

The sidebar shows **16 Synced** and **16 Healthy**. Synced means the deployed resources matched the desired state in Git. Healthy describes the resource health that Argo CD reported at the time.

[![First page of Argo CD applications with sidebar totals of 16 Synced, 16 Healthy and zero Degraded.](zero-trust-access/04-application-health.png)](zero-trust-access/04-application-health.png?raw=true)

On the second page, the root application, `staging`, tracks the `verified` branch. The counts on both pages describe the same 16 applications.

[![Second dashboard page showing the staging root, policies, observability and other applications with green status indicators.](zero-trust-access/05-staging-applications.png)](zero-trust-access/05-staging-applications.png?raw=true)

## What the Viewer could do

The dashboard displays **Sync** and **Delete** controls. I checked the permissions behind those buttons. The live server recorded the application list under the staging Viewer role. A separate local test of the Argo CD policy passed all 148 checks.

| Policy result | Checks |
| --- | ---: |
| Allowed reads of 16 applications and three projects | 19 |
| Denied operations including changes, log access, command execution and requests outside the assigned scope | 129 |

I completed this sign-in on the workstation-deployed cluster. A [later protected pipeline](staging-session.md) tested the route and permissions on a fresh cluster.

*December 18, 2026 · Keyline staging lab. These screenshots show selected steps from the exercise. Select any image for the full-size redacted PNG.*
