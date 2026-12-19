# Zero Trust access to Grafana on Amazon EKS

**The Grafana Viewer could read live dashboards after one Microsoft Entra ID sign-in.** Cloudflare Access controlled entry with the same identity rules as Argo CD. Grafana checked the Access token itself and assigned the Viewer role.

[Keyline overview](../README.md#the-organization-and-access) · [Zero Trust access to Argo CD](zero-trust-access.md) · [Workforce identity in AWS](workforce-identity.md)

```mermaid
%% title: Zero Trust access to Grafana
%% note: Cloudflare Access checks the identity. The load balancer accepts only connections with the Keyline client certificate. Grafana checks the Access token before it shows a dashboard.
%%{init: {"theme":"base","themeVariables":{"fontSize":"16px","primaryColor":"#eff5fc","primaryBorderColor":"#6688ae","primaryTextColor":"#112f4d","lineColor":"#4a647e","edgeLabelBackground":"#ffffff","clusterBkg":"#f8fafc","clusterBorder":"#abc0d3","titleColor":"#173d60","nodeTextColor":"#102e49","tertiaryTextColor":"#173d60"},"flowchart":{"nodeSpacing":38,"rankSpacing":58,"curve":"basis","wrappingWidth":320}}}%%
flowchart TB
  user(["Dashboard user"]) --> edge
  subgraph edge["Cloudflare"]
    direction LR
    access["Access with Microsoft Entra ID<br/>Assigned operator and group"] --> proxy["Proxy<br/>Presents a client certificate"]
  end
  edge -->|"mutual TLS"| aws
  subgraph aws["Staging in AWS"]
    direction LR
    alb["Load balancer<br/>Verifies the certificate"] --> graf["Grafana on EKS<br/>Checks the Access token<br/>Assigns Viewer"] --> data[("Prometheus<br/>and AMP")]
  end

  classDef control fill:#e1f5ee,stroke:#248578,color:#10483f,stroke-width:1.5px
  class access,alb,graf control
  classDef entry fill:#d6e8fb,stroke:#356ba2,color:#123c68,stroke-width:1.5px
  class user entry
```

Grafana shares the staging load balancer with the Keyline app, but only the app accepts an email PIN. The Argo CD dashboard uses a dedicated tunnel and a second Entra sign-in of its own.

## 1. Reach the staging dashboard

The browser connected to the staging hostname for Grafana. Grafana runs only while a staging session is up.

[![Browser address bar showing the staging Grafana hostname.](zero-trust-grafana/10-staging-address.png)](zero-trust-grafana/10-staging-address.png?raw=true)

Cloudflare Access redirected the browser to Microsoft Entra ID. The policy required an assigned workforce identity and membership in the operator group. The proxy then forwarded the request to the staging load balancer over mutual TLS.

[![Microsoft Entra sign-in prompt for the Cloudflare Access application, with the account hidden.](zero-trust-grafana/11-cloudflare-sign-in.png)](zero-trust-grafana/11-cloudflare-sign-in.png?raw=true)

## 2. Sign in to Grafana

Grafana has no second sign-in. It validated the issuer and audience of the Cloudflare Access token and assigned the Viewer role. Anonymous, password and admin sign-in are off.

## 3. Read a live dashboard

The dashboard shows the availability, error budget and request rates of the Kubernetes API server, refreshed every ten seconds. The cluster was new, so the 30-day panels cover only about 40 minutes.

[![Grafana dashboard for the Kubernetes API server with live availability, error budget and request panels.](zero-trust-grafana/12-api-server-dashboard.png)](zero-trust-grafana/12-api-server-dashboard.png?raw=true)

Grafana's log recorded 1,044 metric queries from this account during the session. All of them were answered.

## Who got in

| Attempt | Result |
| --- | --- |
| Assigned operator, signed in with Entra ID | Grafana opened with the Viewer role |
| Entra account that isn't assigned to the application | Refused by Microsoft Entra ID |
| Valid token from the app's email PIN sign-in, sent as a header and as a cookie | Refused by Cloudflare Access on all three paths tried |

Entra ID refused the second account first, so this test did not reach Cloudflare's own group rule.

*December 19, 2026 · Keyline staging on Amazon EKS. These screenshots show selected steps from the exercise. Select any image for the full-size redacted PNG.*
