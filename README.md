# Keyline Platform

A working, scaled-down build of the platform behind **Keyline**, a fictional federal identity and sign-in service: multi-account AWS, an EKS environment that exists only while it's needed, GitOps, signed releases, policy as code, and SLOs. One person owns and runs it, on a personal budget. The results are published with their numbers and their failures, and five of the thirteen failure scenarios have evidence so far.

> Keyline, the agency that runs it, and everything about its organization are fictional. Nothing here describes a real agency's or contractor's systems.

## Walk through it with me

The implementation lives in private repositories on [GitLab](https://gitlab.com/keyline): the Terraform, the CI, the policies, the services, and the evidence behind every number. I'm happy to walk you through it. In 30 to 45 minutes I show:

- one change, from merge request to a running environment, with every check it passes;
- a failure the platform caught, and how it was fixed;
- the trade-offs behind the decisions below, and what I'd change at your scale.

To arrange one, message me on LinkedIn.

## In a minute

- **A merged change reaches the cluster in 7 min 44 s with no manual step.** The release is built twice from empty caches and must come out identical, then signed and checked before Argo CD deploys it.
- **Only releases the supply chain vouches for run.** Images are signed keyless, with an SBOM and SLSA provenance; Kyverno refuses anything else, by digest, on kind and on EKS, 10 of 10 cases.
- **A bad release aborts itself.** A canary's analysis scaled it away after 261 of 10,184 sign-ins had failed, and a burn-rate alert paged.
- **Workers killed mid-batch lose nothing.** 1,800 requests, 1,800 results, billed 1,800 times.
- **An AWS environment exists only while someone needs it.** From nothing to serving in 1,493 s, back to nothing in 888 s with nothing left behind, at about $0.33 an hour. If nobody ends it, a guard does, under 8 minutes after the expiry in the first test.
- **Egress is blocked by name.** In the last session, 806 DNS queries for 70 names, and the only five names blocked were the five expected ones.
- **CI reaches AWS with no stored credential,** plans every change against tested policies, and can't escalate: three live attempts by CI's own job were denied.
- **Governance went onto an existing organization, not a fresh one.** AWS Control Tower 4.0 was set up from the CLI with a reviewed runbook. Its OU registrations run through CI under the plan policy. CI can't change the landing zone or reset a registration, so a person repairs a failed one.

Every number has recorded evidence behind it, shown in a walkthrough.

## The end-state architecture

```mermaid
flowchart LR
  eng(["Engineer"]) -->|"merge request"| plat["keyline/platform<br/>GitLab CI: signed commits,<br/>plan policy, scans"]
  plat -->|"signed, reproducible release<br/>with SBOM and provenance"| reg[("GitLab registry<br/>and Sigstore")]
  plat -->|"pins the digest"| gitops["keyline/gitops<br/>verified branch"]
  subgraph envs["Environments: Kyverno admits signed digests only"]
    dev["dev on kind<br/>tests, a DAST scan:<br/>signed dev PASSED"] -->|"a person<br/>promotes"| staging["staging on EKS<br/>one session at a time:<br/>signed staging PASSED"]
    staging -.->|"a person<br/>promotes"| prod["prod on EKS<br/>its own account"]:::designed
    staging -.- data["AWS data layer<br/>and backups, M4"]:::planned
    staging -.- lb["load balancer,<br/>Prometheus, Grafana, M5"]:::planned
  end
  gitops -->|"Argo CD syncs"| dev
  users(["Public users and<br/>partner agencies"]) -.->|"sign-in; agencies federate<br/>through OIDC and SAML"| edge["CloudFront and WAF,<br/>the public edge, D9"]:::designed
  edge -.-> prod
  subgraph aws["Landing zone: one AWS Organization"]
    org["6 accounts, SCPs,<br/>Identity Center tiers"] --- ct["AWS Control Tower<br/>4 OUs registered"]
    cirole["CI roles through OIDC,<br/>capped by a boundary"]
    dns["DNS Firewall:<br/>egress by name"]
    guard["expiry guard"]
  end
  entra["Entra ID: staff sign-in<br/>and MFA, D8"]:::designed -.->|"SAML and SCIM"| org
  plat -->|"plans and applies<br/>Terraform"| cirole
  guard -->|"tears down what<br/>outlives its expiry"| staging
  dns -->|"allowlist"| staging
  subgraph ops["Operations"]
    agent["AI ops agent, D25:<br/>proposes, people approve"]:::designed
    slack["Slack: SLO and<br/>drift alerts"]
    jira["Jira: the record of<br/>the agent's work"]:::designed
  end
  agent -.->|"merge requests,<br/>never merges"| plat
  agent -.- slack
  agent -.- jira
  classDef designed stroke-dasharray: 6 4
  classDef planned stroke-dasharray: 2 4,color:#666666
```

Solid boxes are built and proven, each with recorded evidence. Dashed boxes are designed and decided, but not built. Dotted ones are planned. Rounded boxes are people.

## The flow in 60 seconds

1. **An engineer opens a merge request.** CI does three things:
    - checks that every commit is signed by a listed key;
    - plans each changed Terraform stack against tested policies;
    - scans the code and the images.

    *Proven*.
2. **A merge releases each changed service.** It's built twice from empty caches and must come out identical. It's then signed keyless, with an SBOM and SLSA provenance. *Proven*.
3. **The release's digest is pinned in `keyline/gitops`.** Argo CD deploys it to dev on kind. End-to-end tests and a ZAP scan run there, and produce a signed "dev PASSED". *Proven*.
4. **A person promotes it to staging,** an EKS environment that exists only during a session. Kyverno admits only signed, digest-pinned images, and the same tests sign "staging PASSED". *Proven*.
5. **Prod takes the same gate, in its own account.** *Designed:* the account and its guardrails exist, but no prod environment has run.
6. **The landing zone surrounds all of it:**
    - CI reaches AWS with short-lived OIDC credentials, capped by a permissions boundary;
    - SCPs and AWS Control Tower govern the accounts;
    - DNS Firewall allows egress by name only;
    - a guard tears down any environment that outlives its expiry;
    - staff sign in through Identity Center, in three tiers: Viewer, Operator, Break-glass. Its own directory serves today; Entra ID takes over as the identity source with D8.

    *Proven*.
7. **Next:**
    - the AWS data layer (M4);
    - the load balancer, with dashboards (M5);
    - the public edge, CloudFront and WAF (D9), where the public and partner agencies reach the sign-in service;
    - an AI ops agent that proposes changes as merge requests and asks people to approve them.

    *Planned, or designed.*

## Closer views

### The organization and access

```mermaid
flowchart TB
  entra["Entra ID:<br/>staff sign-in and MFA, D8"]:::designed -.->|"SAML and SCIM"| mgmt
  gl["GitLab CI"] -->|"OIDC ID tokens,<br/>no stored keys"| mgmt
  mgmt["Management account<br/>Organizations,<br/>Identity Center,<br/>Control Tower 4.0,<br/>CI roles and boundary"] --> root["Root<br/>SCPs: allowed Regions,<br/>baseline guardrails"]
  root --> sec["Security OU<br/>keyline-security:<br/>the org trail, AWS Config,<br/>Control Tower's audit roles"]
  root --> bak["Backup OU<br/>keyline-backup<br/>registered"]
  root --> kl
  subgraph kl["Keyline OU, registered with Control Tower"]
    sh["Shared OU<br/>keyline-shared<br/>registered"]
    pr["Prod OU<br/>keyline-prod<br/>registered"]
    np["NonProd OU<br/>keyline-nonprod:<br/>staging sessions<br/>Control Tower: last"]
  end
  classDef designed stroke-dasharray: 6 4
```

Every account exists. Keyline, Shared, Prod, and Backup are registered with Control Tower, and NonProd comes last, after a measured session. Staff sign in through Identity Center. Its own directory serves today, and Entra ID takes over as the identity source with D8.

### Monitoring

```mermaid
flowchart LR
  apps["idp-web, idp-worker, vendor-sim<br/>on kind and EKS"] -->|"metrics"| prom["Prometheus per environment<br/>SLI recording,<br/>burn-rate rules"]
  prom --> am["Alertmanager"] --> slack["Slack: alerts channel"]
  prom -.->|"remote write, M5"| amp["Amazon Managed Prometheus<br/>SLO history<br/>across sessions, D6"]:::planned
  amp -.-> graf["Grafana dashboards, M5"]:::planned
  apps -.->|"OpenTelemetry"| otel["collector agent and gateway<br/>tail sampling, PII redaction"]:::designed
  otel -.-> tl["Tempo traces, Loki logs"]:::designed
  drift["nightly Terraform drift check"] --> slack
  cfg["AWS Config through<br/>Control Tower, aggregated<br/>in keyline-security"] -.->|"compliance changes"| slack
  falco["Falco on the agent's pod"]:::designed -.->|"runtime alerts"| slack
  classDef designed stroke-dasharray: 6 4
  classDef planned stroke-dasharray: 2 4,color:#666666
```

Prometheus runs in each environment, records the SLIs, and alerts Slack on burn rate; the nightly drift check reports there too. Grafana, and the SLO history that outlives a session, come with M5. The OpenTelemetry pipeline for traces and logs is designed.

## The decisions

| # | Decision | Choice | State |
|---|---|---|---|
| D1 | Source and CI | GitLab.com, Free tier | Built |
| D2 | Visibility | This public showcase; the implementation in private projects | Decided |
| D3 | AWS layout | An existing AWS Organization, its management account as Keyline's | Built |
| D4 | Budget | $200 a month with alerts, plus a $20 daily budget that catches a forgotten environment | Built |
| D5 | Repository split | `platform` (code, infrastructure, docs) and `gitops` (desired state) | Built |
| D6 | Metrics that outlive a session | Amazon Managed Prometheus | Planned (M5) |
| D7 | Target profile | A zero-trust platform, with heavier layers only where a job target asks for them | Decided |
| D8 | Staff identity | Entra ID into IAM Identity Center | Designed |
| D9 | Staff access and public edge | Cloudflare Zero Trust for staff; CloudFront and AWS WAF for the app | Designed |
| D10 | Domain | One domain with its DNS on Cloudflare | Designed |
| D11 | Pipeline layout | One repository with a child pipeline per component, plus a GitOps repository | Built |
| D12 | Artifactory | Skipped: one registry holds every deployable | Decided |
| D13 | The app's data layer | Postgres with a transactional outbox; SNS to SQS with a dead-letter queue | Built on kind; AWS in M4 |
| D14 | Disaster recovery | Backup and restore with a measured recovery time | Planned (M4) |
| D15 | SLSA build level | Build L1, stated plainly rather than overclaimed | Built |
| D16 | Registry and signing | GitLab's container registry; keyless signing bound to the pipeline's identity | Built |
| D17 | Cost on every plan | Infracost in each Terraform plan job | Built |
| D18 | Landing zone tooling | AWS Organizations and Terraform, applied by CI | Built |
| D19 | First run-time tests | On kind for every release, signed "dev PASSED"; repeated on EKS, signed "staging PASSED" | Built |
| D20 | Static analysis | Snyk and SonarQube Cloud | Built |
| D21 | Network policy | Default-deny in the app namespaces | Decided |
| D22 | New vulnerabilities after release | A nightly rescan of what's deployed, reporting only what's new | Decided |
| D23 | Commit signatures | Every commit signed by a listed key, checked in CI | Built |
| D24 | AWS Control Tower | Integrated into the existing organization, not a migration | Built (in progress) |
| D25 | AI ops agent | Its own agent loop; the model chosen by an evaluation | Designed |

## Status

| Phase | Scope | Status |
|---|---|---|
| 0 Foundations | Cost guardrails, state backend, CI identity | ✅ Done 2026-10-29 |
| 1 Walking skeleton | Services, supply chain, GitOps, policy, canary, and SLO alerts on kind | ✅ Done 2026-10-30. Six milestones: M1, M2, M3, M4, M5, M6 |
| 2 Landing zone | Organization, SCPs, Identity Center, Terraform pipeline, drift detection | ✅ Done 2026-11-02, with 13 result documents from the CI identity to Identity Center |
| 3 EKS environment | Ephemeral EKS, data services, edge; same GitOps repository | In progress. M1 to M3 are done, and the releases a session runs are tested on EKS as well, each with a signed result. Next: the AWS data layer (M4) and the load balancer path with dashboards (M5) |
| 4 Operate and validate | 13 failure scenarios, each with evidence | Started. Evidence exists for V1 (on kind), V4, V7, V9, and V13 |
| 5 Write-up | As-built diagram, results, demo | Under way: this page and the end-state diagram above |
| Beyond the phases | AWS Control Tower on the existing organization (D24); an AI ops agent (D25) | Control Tower's landing zone was set up on 2026-12-04, with Security Roles on, and four OUs were registered on 2026-12-04 and 12-05. The AI ops agent is designed, not built |

## License

Copyright (c) 2026 Walid-Ahmed-Dev. All rights reserved. See [LICENSE](LICENSE).
