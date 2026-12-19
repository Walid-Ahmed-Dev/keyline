# Keyline Platform

Keyline is an identity and sign-in platform spanning six AWS accounts. Its three Go services run on Kubernetes. The same signed images move from a local kind cluster to private Amazon EKS clusters provisioned for staging tests.

[Release path](#the-end-state-architecture) · [Private access](#the-organization-and-access) · [Monitoring](#monitoring) · [Failure drills](#failure-drills) · [AI operations](#ai-operations) · [Latest run](docs/staging-session.md) · [GitLab projects](#gitlab-projects-and-walkthroughs)

## The end-state architecture

[![One signed image moves from GitLab CI through tests on kind to a temporary EKS cluster. The error budget gates promotion, and AWS Backup copies the data to a separate account.](diagrams/keyline-overview-v2.png)](diagrams/keyline-overview-v2.png?raw=true)

GitOps selects the release. A separate Terraform pipeline creates the staging cluster in the NonProd account and removes it when the session ends. This separation lets GitOps evaluate a promotion even when the cluster is down.

The Prod account has its own guardrails. All release tests so far have run in development and staging. No production workloads have run.

## Measured results

**GitOps blocked a release after the staging cluster was gone.** Injected token failures exhausted the availability budget. After teardown, GitOps queried 28 days of retained metrics and refused promotion. A reviewed, time-limited exception allowed the same release through without resetting the budget.

| Test | Observed result |
| --- | --- |
| Release consistency | The image digests of all three services matched on kind and EKS. On December 12, all three passed staging tests in **194 seconds** after provisioning. |
| Database saturation | An alert fired **88 seconds** before the first of 54 connection refusals. With a four-replica cap, the same load peaked at 50 connections with **zero refusals**. |
| Cross-account recovery | A restore in the Backup account took **13 min 53 s** through verification. All **120 of 120** requests matched their results and ledger entries in Aurora and DynamoDB. |
| Delivery time | One automated run took **7 min 44 s** from merge to local deployment, including two independent builds. |

> The measurements come from development and staging tests with synthetic traffic and identity records.

**[December 18 · Protected EKS run](docs/staging-session.md)** — 16 healthy applications, six network probes passed across two zones, three qualified releases and 79 of 79 session resources removed. [Earlier runs](#status) include a December 16 startup timeout.

## The flow in 60 seconds

1. **Change review.** GitLab checks commit signatures, scans code and tests Terraform plans against policy. Routine workstation builds preview service changes. Publishing signed service releases requires hybrid CI with hosted runners.
2. **Artifact verification.** Two clean builds must produce the same digest. The pipeline signs with cosign through Sigstore and publishes the image, software bill of materials and provenance. GitOps checks source and image evidence and pins the chart revision and digest together.
3. **Deployment tests.** Argo CD reads the verified GitOps branch. Kyverno checks admission. After sync, the test job checks the deployed revision, runs k6 and ZAP, checks the release again and signs a passing result for each image.
4. **Promotion.** An operator requests staging. GitOps rechecks the signed development result and the token availability and latency budgets. A freeze requires a reviewed exception for that service and revision. Staging uses the same image digest that passed on kind.
5. **Teardown.** An expiry guard can start teardown if the operator leaves. In the December 11 exercise, teardown finished 24 min 18 s after expiry. The database, ledger, backups and service-level objective (SLO) history survive.

## Access, monitoring and recovery

### The organization and access

**Two browser walkthroughs on the same EKS cluster** · December 18, 2026

- [Zero Trust access to Argo CD](docs/zero-trust-access.md) · After sign-in through Cloudflare Access and Microsoft Entra ID, the read-only dashboard showed all 16 applications Synced and Healthy.
- [Workforce identity in AWS](docs/workforce-identity.md) · The AWS console showed the active EKS cluster under the `KL-ReadOnly` role. A separate Kubernetes check confirmed both workers were Ready and the Viewer lacked permission to read Secrets.

[Compare the dashboard, AWS console and kubectl paths](diagrams/staging-identity.png?raw=true)

AWS Control Tower governs an existing organization. The management account sits alongside Security, Shared, Prod, NonProd and Backup. NonProd joined the registered organizational units on December 14. AWS Config delivered snapshots in both governed Regions.

[![Operators use WARP and CI uses service tokens to reach the private EKS API through Fargate. Browsers reach the app and Grafana through Cloudflare Access and a load balancer.](diagrams/keyline-zero-trust.png)](diagrams/keyline-zero-trust.png?raw=true)

Operators and CI jobs each need temporary AWS credentials and a route to the private API. The Viewer and Operator roles use Kubernetes RBAC. The infrastructure apply role uses an EKS access policy. Cloudflare Gateway checks group membership, operating system and device certificate. Platform and GitOps each use a separate Access service token. In the access drill a Viewer could list both nodes and could not read Secrets. Disconnecting WARP made the API unreachable from the workstation. An anonymous request to the CI route returned HTTP 401.

**Browser access.** For Argo CD, Cloudflare Access checks the assigned Entra identity and operator group. A dedicated tunnel reaches Argo CD, which validates its own Entra ID token and maps the application role to read-only access. The app and Grafana use email PINs through Cloudflare Access. The proxy authenticates to the Application Load Balancer with mutual TLS. A temporary CloudFront and AWS WAF demo served only the app. Grafana stayed behind Access.

**Outbound traffic.** Each zone has its own AWS Network Firewall endpoint. Both zones share one NAT gateway to keep session costs down. Losing that gateway interrupts internet access from both zones. Regional S3 traffic uses a separate gateway endpoint restricted to organization resources and reads from the AWS bucket for regional ECR image layers.

### Monitoring

Prometheus records service indicators in each cluster. Alertmanager sends burn-rate alerts to Slack. Staging sends only SLO series to Amazon Managed Service for Prometheus (AMP). On December 11, Grafana served all 39 dashboard requests through Access. With staging gone, GitOps could still query the same history.

[![Managed Prometheus keeps SLO history for Grafana and GitOps. AWS Backup copies Aurora and DynamoDB to the Backup account for 14 days.](diagrams/monitoring-and-backups.png)](diagrams/monitoring-and-backups.png?raw=true)

**An identity check** starts with a database transaction that saves the request and an outbox event together. A relay publishes to SNS, and SQS delivers the work. The worker checks a DynamoDB ledger before calling the simulated vendor. It commits the result before deleting the message.

**Recovery** took two attempts. The first stopped while the database API was starting. The second restored both data stores in the Backup account. All 120 requests matched their results and ledger entries. The 833-second recovery time ends at data verification. Application cutover and regional failover remain untested.

## Failure drills

Eight of thirteen planned scenarios have recorded outcomes. Each row describes a separate exercise.

| Drill | Observation |
| --- | --- |
| V1 · Bad rollout | Argo Rollouts aborted a canary on kind after 261 of 10,184 sign-ins failed. |
| V3 · Database saturation | Scaling increased the number of connection pools. Limiting replicas to four eliminated refusals under the replayed load. |
| V4 · Admission | The policy suite passed 10 of 10 cases on each cluster, including rejection of unsigned service images. |
| V7 · Configuration drift | The nightly Terraform check detected a manual change. |
| V8 · Exhausted budget | The availability budget reached 408.399% spent. A refused promotion left Git unchanged. The approved retry recorded the same image digest tested in dev. |
| V9 · CI permissions | AWS denied all three attempted privilege changes. CloudTrail recorded each denial. |
| V12 · Recovery | Daily copies restored in a separate account in the same AWS Region passed all 120 record checks. |
| V13 · Worker interruption | Killing a worker caused 13 redeliveries. The batch produced 1,800 results and 1,800 simulated charges from 1,800 requests. |

The worker memory test has a baseline only. The remaining drills cover an EKS upgrade under load, a regional rebuild, poison-message recovery and a point-in-time restore after a bad migration.

## AI operations

**[Follow a Slack request through GitLab, Kubernetes and Confluence](docs/ai-operations.md)** · 13 screenshots from the development environment

The operations agent runs on kind behind an outbound proxy. It accepts requests in Slack, records them in Jira and seeks approval for each proposed action. An operator controls the merge. The agent has no Kubernetes credentials. Falco sends runtime alerts to Slack.

- **Dependency update.** The scheduled scan found no High or Critical vulnerabilities. A synthetic advisory against a real dependency triggered the approval workflow. After approval, the agent opened a GitLab merge request and linked it to the Jira issue.
- **Runbook publication.** An operator reviewed and merged the replica count and runbook draft in one GitOps change. Once all four pods were Ready, the operator separately approved publication to Confluence. The request took **26 min 35 s**, including human review, CI and rollout.

Both workflows used live integrations. A separate comparison used simulated integrations and the same 40 cases for each model. In one run per model, Sonnet 5.5 and Opus 5.5 each passed all 40 cases. Gemini 3.5 Flash-Lite passed 36. Sonnet made 31 fewer external calls than Opus.

## Status

**[December 18, 2026 · Protected deployment passed](docs/staging-session.md).** A fresh cluster reached 16 Synced and Healthy applications in 34 min 50 s. All six network probes passed. GitOps qualified three pinned releases in 3 min 26 s. Teardown archived both log streams and removed all 79 managed resources in 12 min 40 s. Staging is down.

**December 18 · Earlier workstation deployment.** The [two browser walkthroughs](#the-organization-and-access) show interactive sign-ins on the first cluster after repairs. The later protected run verified the access policy and login challenge on a fresh cluster.

**December 16, 2026 · Startup timed out.** Both private workers were ready and all three services were healthy. At the 20-minute startup limit, **12 of 15 Argo CD applications** were synced and healthy. Monitoring had an image pull failure and ingress admission hit a certificate error. The session stopped before qualification. Audit log export and teardown succeeded.

**December 12, 2026 · Successful data test.** All 120 requests reached the ledger. Provisioning took 1,509 seconds, qualification took 194 seconds and teardown took 658 seconds. The estimated cost for the 46-minute session was $0.35 before the addition of zonal firewalls.

**Open checks** include Network Access Analyzer, healthy GuardDuty Runtime Monitoring coverage on both workers and final cost reconciliation.

## GitLab projects and walkthroughs

The [Keyline group on GitLab](https://gitlab.com/groups/keyline) lists two projects. [Platform](https://gitlab.com/keyline/platform) builds the services and provisions infrastructure. [GitOps](https://gitlab.com/keyline/gitops) verifies releases and controls promotion. The project descriptions are public. Only project members can see the source code, READMEs, pipelines and run records.

Technical walkthroughs take 30–45 minutes and cover a release from review to EKS, the two promotion decisions or the restore timeline and verification records. Requests are welcome via LinkedIn.

## The decisions

<details>
<summary>Explore the 25 design decisions and their current scope</summary>

| ID | Decision | Current implementation |
| --- | --- | --- |
| D1 | Source and CI | GitLab with workstation runners for routine work and hosted capacity for signed service releases and staging |
| D2 | Visibility | Public results and architecture, members-only implementation |
| D3 | AWS layout | One existing organization with a management account and five members |
| D4 | Cost controls | Monthly and daily alerts plus an independent staging expiry guard |
| D5 | Repository boundaries | Separate platform, desired state and operations agent projects |
| D6 | SLO history | AMP retains staging SLO series between sessions |
| D7 | Network design | Two zones, one inspection endpoint per zone and one shared NAT gateway. Six probes passed. Network Access Analyzer remains open |
| D8 | Staff identity | Entra ID federation, Conditional Access MFA and scoped SCIM provisioning |
| D9 | Access | Entra ID and native OIDC for Argo CD. WARP for kubectl, service tokens for CI and an app-only CloudFront and WAF demo |
| D10 | DNS | One domain managed in Cloudflare |
| D11 | Pipelines | Child pipelines for service builds and a separate GitOps verifier |
| D12 | Artifact storage | Service releases in GitLab. Amazon ECR mirrors 12 pinned third-party staging images |
| D13 | Application data | Aurora PostgreSQL, a transactional outbox, SNS, SQS and a DynamoDB ledger |
| D14 | Recovery | Daily cross-account copies and a timed same-Region restore |
| D15 | Provenance | SLSA Build L1 |
| D16 | Signing | Keyless cosign signatures tied to the build identity |
| D17 | Cost estimates | Infracost on persistent infrastructure plans. Session costs estimated separately |
| D18 | Landing zone | AWS Organizations and Terraform, with reviewed plans applied through protected CI |
| D19 | Runtime checks | Signed test results per image on kind and EKS |
| D20 | Static analysis | Snyk and SonarQube Cloud |
| D21 | Network policy | Default-deny application policies with allowed and denied traffic tested in both worker zones |
| D22 | Vulnerability monitoring | Scheduled rescans of signed inventories for releases pinned on the verified GitOps branch |
| D23 | Commit integrity | CI verifies commit signatures against an approved key list |
| D24 | Governance | [Account defaults and Control Tower detection](docs/staging-session.md#which-controls-apply-across-the-organization). Three deliberate misconfigurations detected across Shared, Prod and Backup |
| D25 | AI operations | [One review for scaling and the runbook draft](docs/ai-operations.md#the-first-approval-opened-a-review), followed by a separate decision to publish |

</details>

## License

All rights reserved. See [LICENSE](LICENSE).
