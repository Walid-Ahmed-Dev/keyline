# Workforce identity from Microsoft Entra ID to Amazon EKS

**Microsoft Entra ID federates workforce access to AWS through IAM Identity Center.** In the NonProd account, the `KL-ReadOnly` role provided access to the active EKS cluster’s inventory. A separate Kubernetes check confirmed that both workers were Ready.

[Keyline overview](../README.md#the-organization-and-access) · [Zero Trust access to Argo CD](zero-trust-access.md)

[Compare the Argo CD, AWS console and private Kubernetes API paths](../diagrams/staging-identity.png?raw=true)

## 1. Connect the identity provider

AWS IAM Identity Center trusts Microsoft Entra ID as its external identity provider. Entra authenticates users through SAML. SCIM keeps assigned users and groups in sync.

The configuration below identifies the trusted provider for the AWS access portal.

[![IAM Identity Center shows an external identity provider and the primary AWS Region.](workforce-identity/06-identity-source.png)](workforce-identity/06-identity-source.png?raw=true)

## 2. Sign in and choose a role

The AWS access portal redirected the browser to Microsoft Entra ID for sign-in.

[![Microsoft sign-in page reached from the AWS access portal, with the account hidden.](workforce-identity/07-portal-sign-in.png)](workforce-identity/07-portal-sign-in.png?raw=true)

The portal offered two roles under **keyline-nonprod**. Selecting **KL-ReadOnly** opened a read-only console session.

[![AWS access portal with the NonProd account expanded. An arrow identifies KL-ReadOnly below KL-Operator.](workforce-identity/08-nonprod-roles.png)](workforce-identity/08-nonprod-roles.png?raw=true)

## 3. Verify the role and cluster

The console identifies the active role in the upper right. The EKS overview recorded `kl-staging` as **Active**, with **two nodes in one node group** at the time of the session.

[![Amazon EKS console showing KL-ReadOnly, an Active staging cluster, 48 pods, two nodes and one node group.](workforce-identity/09-eks-cluster.png)](workforce-identity/09-eks-cluster.png?raw=true)

## What the cluster allowed

A separate `kubectl` session from the workstation reached the private EKS API through Cloudflare WARP. An EKS access entry mapped the AWS role to a Kubernetes group. Kubernetes role-based access control determined what the group could read.

| Separate check through WARP | Observed result |
| --- | --- |
| List the worker nodes | Both workers were Ready, in separate Availability Zones. |
| Check permission to read Kubernetes Secrets | Kubernetes denied both get and list in the two namespaces tested. No Secret values were retrieved. |

*December 18, 2026 · Keyline staging on Amazon EKS. Select any image for the full-size redacted PNG.*
