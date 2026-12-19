# Zero Trust access to Argo CD on Amazon EKS

**The Argo CD Viewer could inspect all 16 applications without permission to change them.** Cloudflare Access controlled entry to the staging dashboard. Argo CD used a separate Microsoft Entra ID sign-in to assign permissions within the application.

[Keyline overview](../README.md#the-organization-and-access) · [Workforce identity in AWS](workforce-identity.md)

[![The Argo CD browser uses Cloudflare Access, a dedicated in-cluster tunnel and native Entra OIDC. The AWS portal grants a separate read-only role. kubectl reaches the private EKS API through WARP and a Fargate connector.](../diagrams/staging-identity.png)](../diagrams/staging-identity.png?raw=true)

The first row follows the browser session. The other rows show the AWS console and the private Kubernetes API paths. The Argo CD role grants no AWS permissions.

## 1. Reach the staging dashboard

The browser connected to the staging hostname for Argo CD. The EKS API remained private throughout the session.

[![Browser address bar showing the dedicated staging Argo CD hostname.](zero-trust-access/01-staging-address.png)](zero-trust-access/01-staging-address.png?raw=true)

Cloudflare Access redirected the browser to Microsoft Entra ID. The policy required an assigned workforce identity and membership in the operator group. A dedicated Cloudflare Tunnel connector in EKS checked the Access token and forwarded the request to Argo CD inside the cluster.

[![Microsoft Entra sign-in prompt for the Cloudflare Access application, with the account hidden.](zero-trust-access/02-cloudflare-sign-in.png)](zero-trust-access/02-cloudflare-sign-in.png?raw=true)

## 2. Sign in to Argo CD

Selecting **Log in via Microsoft Entra ID** started a separate OpenID Connect flow. Argo CD validated the ID token with its own client and mapped the assigned application role to the staging Viewer role.

[![Argo CD login screen with an arrow pointing to the Microsoft Entra ID button.](zero-trust-access/03-argo-cd-sign-in.png)](zero-trust-access/03-argo-cd-sign-in.png?raw=true)

The Entra sign-in records confirmed that Conditional Access succeeded and the MFA requirement was satisfied for both applications. An existing session can satisfy MFA, so these records do not establish two separate MFA prompts.

## 3. Inspect the deployment

The sidebar shows **16 Synced** and **16 Healthy**. Synced means the deployed resources matched the desired state in Git. Healthy describes the resource health that Argo CD reported at the time.

[![First page of Argo CD applications with sidebar totals of 16 Synced, 16 Healthy and zero Degraded.](zero-trust-access/04-application-health.png)](zero-trust-access/04-application-health.png?raw=true)

On the second page, the root application, `staging`, tracks the `verified` branch. The counts on both pages describe the same 16 applications.

[![Second dashboard page showing the staging root, policies, observability and other applications with green status indicators.](zero-trust-access/05-staging-applications.png)](zero-trust-access/05-staging-applications.png?raw=true)

## What the Viewer could do

The dashboard displayed **Sync** and **Delete** controls. Server logs recorded the application list request under the staging Viewer role. In a separate local test, the Argo CD policy passed all 148 checks. The policy denied changes to applications.

| Policy result | Checks |
| --- | ---: |
| Allowed reads of 16 applications and three projects | 19 |
| Denied operations including changes, log access, command execution and requests outside the assigned scope | 129 |

This interactive sign-in took place on the cluster provisioned from the workstation. A [later protected pipeline](staging-session.md) tested the route and permissions on a fresh cluster.

*December 18, 2026 · Keyline staging on Amazon EKS. These screenshots show selected steps from the exercise. Select any image for the full-size redacted PNG.*
