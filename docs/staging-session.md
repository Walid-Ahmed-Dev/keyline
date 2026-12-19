# From an empty staging environment to three qualified releases

**December 18, 2026 · Amazon EKS**

A protected GitLab pipeline brought up a fresh cluster on its first launch. All 16 Argo CD applications reached Synced and Healthy. A separate GitOps pipeline tested the three releases already pinned for staging. Teardown removed all 79 managed session resources.

[Keyline overview](../README.md#status) · [Argo CD sign-in](zero-trust-access.md) · [AWS workforce identity](workforce-identity.md)

| Stage | Duration | Verified outcome |
| --- | ---: | --- |
| Start | 34 min 50 s | Two Ready workers in separate zones, six healthy add-ons, signed image admission and six successful network probes |
| Qualify | 3 min 26 s | All three releases passed the checks for prior dev qualification, rollout, end-to-end behavior and web security |
| Tear down | 12 min 40 s | Both log streams archived, three session states empty and unlocked, original network routes restored |

## What changed after the failed launch

On December 16, startup timed out with 12 of 15 applications healthy. Monitoring failed to pull an image, and a load balancer admission webhook encountered a certificate error. The revised deployment put cert-manager in charge of webhook certificates and added three pinned images to the private Amazon ECR mirror, bringing the total to 12. Service releases stayed in the GitLab registry.

On December 18, the Argo CD callback intermittently timed out on a cluster provisioned from the workstation. After DNS began preferring a resolver in the caller’s Availability Zone, interactive sign-in succeeded and the dashboard listed all 16 applications. The [Argo CD and AWS walkthroughs](../README.md#the-organization-and-access) show that cluster.

The later protected run configured DNS before bootstrap and checked it again before opening external access. It verified both certificates, the Cloudflare Access challenge and the Viewer policy. An early permission check and one image pull recovered during startup without manual intervention. The fresh cluster had no interactive sign-in test.

[![Platform starts a guarded cluster. GitOps qualifies the pinned releases independently. Teardown snapshots the logs, removes access and checks for leftover resources.](../diagrams/protected-staging.png)](../diagrams/protected-staging.png?raw=true)

## What the tests established

- **Network isolation.** Three probes in each worker zone exercised allowed web and vendor traffic, denied connections to Alertmanager, DNS restrictions and denial of an out-of-scope regional S3 object. Temporary probes and permissions were removed.
- **Release identity.** GitOps checked the deployed digests, ran k6 and ZAP, and verified one new staging signature and two existing signatures. This run used existing builds.
- **Audit recovery.** The archive held 50,767 audit events and 1,437 authenticator events in 32 encrypted parts. Verification covered object versions and checksums. The encrypted source logs remain available for 14 days if the export needs another attempt.

## Which controls apply across the organization?

Terraform sets account-level S3 Block Public Access in all six accounts and default EBS encryption in both allowed Regions. Three separate Control Tower detective controls check unrestricted SSH, bucket-level public access and backup vault deletion in Shared, Prod and Backup. NonProd joined the registered organizational units on December 14 with the mandatory baseline.

[![Account defaults apply across six accounts. Detective controls evaluate three selected organizational units. EventBridge forwards governance events to the security notifier.](../diagrams/security-controls.png)](../diagrams/security-controls.png?raw=true)

**Checked on December 19.** The six probes exercised specific paths. A second session ran Network Access Analyzer, which reported 18 internet paths from the two private subnets. Each crosses its own zone's firewall endpoint. GuardDuty Runtime Monitoring reported healthy coverage on both workers, confirmed twice. In between, it refused the agents' data for a few minutes, and the cause is unknown.

**Still open.** AWS Config usage and charges need final reconciliation. Staging is down.
