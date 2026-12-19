# Scaling a Kubernetes service from Slack

**A Slack request scaled `idp-web` from three replicas to four.** The operations agent prepared the GitOps change and a runbook. An operator reviewed the change, merged it and verified the rollout before approving publication to Confluence. The agent had no Kubernetes credentials.

| Elapsed time | Slack approvals | CI jobs passed | Pods ready |
| --- | --- | --- | --- |
| 26 min 35 s | 2 | 10 of 10 | 4 of 4 |

The December 14, 2026 exercise used a synthetic request and live integrations in development. Times below are UTC. Slack shows the preceding evening in US Central time.

## The request

**02:29:08** · The Slack request specified four replicas of `idp-web` and a runbook. The agent returned a proposal for approval.

[![A requester asks for four idp-web replicas in dev and a runbook. The agent asks for tech lead and requester approval.](ai-operations/01-slack-request.png)](ai-operations/01-slack-request.png?raw=true)

The agent opened a Jira issue at 02:29:29. Six seconds later it showed the proposed edit in Slack.

[![Jira records the dev scale request and the reviewed scaling procedure.](ai-operations/02-jira-request.png)](ai-operations/02-jira-request.png?raw=true)

The chart supplied three replicas by default. The diff shows `(none)` because dev had no explicit override.

[![The proposed edit sets the previously unset replicas field to four in the dev values file.](ai-operations/03-dev-replica-setting.png)](ai-operations/03-dev-replica-setting.png?raw=true)

## The first approval opened a review

**02:32:23** · One operator held both the requester and platform tech lead roles. A single reply satisfied both approval requirements for the proposal. The agent posted the merge request link about 20 seconds later.

[![The requester approves the proposal. The agent links the merge request for human review and says publication needs a separate approval.](ai-operations/04-slack-approval.png)](ai-operations/04-slack-approval.png?raw=true)

**02:42:09** · After four checks passed, the operator merged one commit containing the replica override and draft runbook. The service kept the same image.

[![The GitLab merge request shows Merged, one commit, one pipeline and two changed files.](ai-operations/05-gitlab-merge.png)](ai-operations/05-gitlab-merge.png?raw=true)

## The protected pipeline and the rollout

**02:50:40** · Five check jobs and a promotion job passed. The `verified` branch that Argo CD watches reached the merge commit. All ten jobs across the two pipelines ran locally.

[![The pipeline shows five successful check jobs leading to the successful verified job in the promote stage.](ai-operations/06-gitlab-pipeline.png)](ai-operations/06-gitlab-pipeline.png?raw=true)

**02:53:10** · The fourth pod became ready. At 02:53:35 Argo CD reported **Synced** and **Healthy** at the merged revision. The agent checked GitLab. The operator verified the rollout directly on the cluster.

The terminal capture below is a follow-up from 17 December. It shows four available replicas and four ready pods with zero restarts. The command omits pod names.

[![The Argo CD application reports Synced and Healthy. The rollout has four available replicas. All four pod rows show 1/1 ready and zero restarts.](ai-operations/07-rollout-readback.png)](ai-operations/07-rollout-readback.png?raw=true)

## Publication required a second decision

The agent requested publication approval at 02:50:51, before the rollout finished. The prompt instructed the operator to verify the deployment first.

[![The agent asks the requester to confirm Argo CD sync, health and four ready replicas before approving the Confluence page.](ai-operations/08-slack-verification-prompt.png)](ai-operations/08-slack-verification-prompt.png?raw=true)

**02:55:15** · After verifying the rollout, the operator approved publication in a separate thread. The proposal approval did not authorize publication.

[![A second approval is followed by confirmation that the agent created and verified the page.](ai-operations/09-publication-approval.png)](ai-operations/09-publication-approval.png?raw=true)

**02:55:40** · The agent read back version one of the Confluence page. All six paragraphs matched the merged draft. The last paragraph explains how to revert the override and verify a return to three replicas.

[![The published procedure covers capacity, the replica override, verification and how to return to three replicas if health declines.](ai-operations/10-confluence-runbook.png)](ai-operations/10-confluence-runbook.png?raw=true)

## The record of the change

**02:55:42** · The completed Jira issue linked to the merged change and the published procedure.

[![The Jira issue has a Confluence procedure link and a GitLab change link.](ai-operations/11-jira-links.png)](ai-operations/11-jira-links.png?raw=true)

[![The Jira issue status reads Done.](ai-operations/12-jira-done.png)](ai-operations/12-jira-done.png?raw=true)

**02:55:43** · The agent replied where the request began. The 26 minutes and 35 seconds include human review, both pipelines and the rollout.

[![The agent confirms publication, links and closure in the thread where the request began.](ai-operations/13-slack-reply.png)](ai-operations/13-slack-reply.png?raw=true)

## Where approval was required

[![A dependency proposal requires owner approval. The scaling exercise put the runbook and replica count in one GitOps merge request. A separate approval released the page to Confluence.](../diagrams/operations-approvals.png)](../diagrams/operations-approvals.png?raw=true)

The first row shows a separate exercise with a synthetic vulnerability advisory. The last two rows trace the scaling request. The agent checked the Git revision before requesting permission to publish the reviewed draft.

## What the run showed

- **Approval scope.** One operator made two decisions. This run did not exercise separation between two different people.
- **A limitation at intake.** An earlier message with a channel mention and no final period missed the exact request pattern. The agent closed that issue without proposing a change or publishing anything. The elapsed time above covers only the successful request.
- **Readiness.** All four pods passed their health checks. No application traffic arrived during the five-minute observation window, so this run provides no throughput measurement.

*The screenshots were captured on 17 December 2026. They show the original records after completion, plus the later terminal check. Identifying details are hidden.*

[Back to AI operations in the Keyline overview](../README.md#ai-operations)
