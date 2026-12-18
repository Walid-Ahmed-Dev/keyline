# Workforce identity from Microsoft Entra ID to Amazon EKS

**I used a read-only AWS role to inspect an active EKS cluster.** The AWS access portal offered two roles for the NonProd account. I chose `KL-ReadOnly` to check the cluster and its workers.

[Keyline overview](../README.md#the-organization-and-access) · [Zero Trust access to Argo CD](zero-trust-access.md)

[Compare the Argo CD, AWS console and private Kubernetes API paths](../diagrams/staging-identity.png?raw=true). The AWS console showed the cluster inventory. I used a separate Kubernetes session to check worker readiness.

## 1. Connect the identity provider

In the Keyline lab, AWS IAM Identity Center trusts Microsoft Entra ID as its external identity provider. Entra authenticates users through SAML. SCIM keeps assigned users and groups in sync.

This configuration view shows the external identity source. The workforce sign-in starts at the AWS access portal.

[![IAM Identity Center shows an external identity provider and the primary AWS Region.](workforce-identity/06-identity-source.png)](workforce-identity/06-identity-source.png?raw=true)

## 2. Sign in and choose a role

I opened the AWS access portal. It redirected me to Microsoft for sign-in.

[![Microsoft sign-in page reached from the AWS access portal, with the account hidden.](workforce-identity/07-portal-sign-in.png)](workforce-identity/07-portal-sign-in.png?raw=true)

Back in the portal, I expanded **keyline-nonprod**. I selected **KL-ReadOnly** because inspecting the cluster required no changes.

[![AWS access portal with the NonProd account expanded. An arrow identifies KL-ReadOnly below KL-Operator.](workforce-identity/08-nonprod-roles.png)](workforce-identity/08-nonprod-roles.png?raw=true)

## 3. Verify the role and cluster

The top right of the AWS console shows the active role. The cluster overview shows `kl-staging` was **Active**, with **two nodes in one node group**. The resource counts are a snapshot from this session.

[![Amazon EKS console showing KL-ReadOnly, an Active staging cluster, 48 pods, two nodes and one node group.](workforce-identity/09-eks-cluster.png)](workforce-identity/09-eks-cluster.png?raw=true)

## What the cluster allowed

I also checked Kubernetes permissions from the workstation. Cloudflare WARP provided the route to the private EKS API. An EKS access entry mapped the AWS role to a Kubernetes group. Kubernetes role-based access control determined what the group could read.

| Separate check through WARP | Observed result |
| --- | --- |
| List the worker nodes | Both workers were Ready, in separate Availability Zones. |
| Check permission to read Kubernetes Secrets | Kubernetes denied both get and list in the two namespaces tested. No Secret values were retrieved. |

*December 18, 2026 · Keyline is a fictional sign-in service running in a live lab. Select any image for the full-size redacted PNG.*
