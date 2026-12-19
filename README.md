# Keyline Platform

Keyline is an identity and sign-in platform spanning six AWS accounts. Its three Go services run on Kubernetes. The same signed images move from a local kind cluster to private Amazon EKS clusters provisioned for staging tests.

[Release path](#the-end-state-architecture) · [Private access](#the-organization-and-access) · [Monitoring](#monitoring) · [Failure drills](#failure-drills) · [AI operations](#ai-operations) · [Latest run](docs/staging-session.md) · [GitLab projects](#gitlab-projects-and-walkthroughs)

## The end-state architecture

[![One signed image moves from GitLab CI through tests on kind to a temporary EKS cluster. The error budget gates promotion, and AWS Backup copies the data to a separate account.](diagrams/keyline-overview-v2.png)](diagrams/keyline-overview-v2.png?raw=true)

<details>
<summary>Explore the full end-state architecture in Mermaid</summary>

```mermaid
%% title: Keyline architecture
%% note: GitOps tests the same signed digest on kind and Amazon EKS. Staging runs in us-east-1.
%%{init: {"theme":"base","themeVariables":{"fontSize":"16px","primaryColor":"#eff5fc","primaryBorderColor":"#6688ae","primaryTextColor":"#112f4d","lineColor":"#4a647e","edgeLabelBackground":"#ffffff","clusterBkg":"#f8fafc","clusterBorder":"#abc0d3","titleColor":"#173d60","nodeTextColor":"#102e49","tertiaryTextColor":"#173d60"},"flowchart":{"nodeSpacing":38,"rankSpacing":58,"curve":"basis","wrappingWidth":320}}}%%
flowchart LR
  eng(["Engineer"]) -->|"reviews and merges"| plat
  agent["AI ops agent on kind<br/>keyline/ops-agent<br/>Slack, Jira and Confluence"]
  agent -->|"seeded dependency MR"| plat
  agent --->|"dev scaling and runbook<br/>in one merge request"| gitops
  subgraph gl["GitLab.com"]
    plat["keyline/platform<br/>Hybrid release pipeline<br/>Signature checks and tests<br/>Trivy, Snyk, SonarQube Cloud, gitleaks"]
    reg[("GitLab container registry<br/>Digest, keyless signature, SBOM,<br/>provenance and scan result")]
    gitops["keyline/gitops<br/>Service and commit from Platform<br/>Source and test attestations<br/>Manual staging promotion<br/>Requires signed dev PASSED<br/>and a 28-day budget check"]
    ref["verified branch<br/>Chart commit and image digest"]
    plat --> gitops
    plat -->|"cosign via Sigstore"| reg
    gitops -->|"verifies image"| reg
    gitops -->|"pins each release"| ref
  end
  dev["dev on kind<br/>Argo CD pulls · Kyverno checks<br/>PostgreSQL, Moto, Valkey<br/>DynamoDB Local<br/>k6 and ZAP · dev PASSED"]
  ref -->|"dev pin"| dev
  staff["Microsoft Entra ID<br/>Conditional Access MFA"]
  browser(["Web user"]) --> cf["Cloudflare Access<br/>App only · email PIN"]
  browser ---> demo["CloudFront and AWS WAF<br/>App demo window only"]
  dashboard(["Dashboard user"]) --> dash["Cloudflare Access · Entra ID<br/>Conditional Access MFA<br/>Assigned identity and operator group"]
  dash --> tunnel["Argo CD tunnel per cluster"]
  tunnel --> viewers["Native Entra OIDC<br/>Argo CD viewers<br/>kind and EKS"]
  operator["Entra operators group<br/>WARP and Gateway"]
  jobs["Protected CI jobs<br/>Cloudflare Access service tokens"]
  subgraph aws["AWS Organization"]
    mgmt["Management account<br/>AWS Control Tower and SCPs<br/>IAM Identity Center<br/>Organization trail"]
    ci["Per-account CI roles<br/>OIDC and permissions boundary"]
    subgraph np["keyline-nonprod"]
      cfd["Private API connector<br/>ECS on Fargate"]
      subgraph alb["Staging ALB · HTTPS 443 · origin mTLS"]
        appHost["App host"]
        grafHost["Grafana host"]
      end
      eks["Staging on EKS<br/>Argo CD pulls · Kyverno checks<br/>idp-web, idp-worker, vendor-sim<br/>Grafana and Prometheus<br/>k6 and ZAP · staging PASSED"]
      fw["DNS Firewall on queries<br/>Zonal Network Firewall endpoints<br/>One shared NAT gateway"]
      amp[("AMP · kl-slo<br/>SLO history")]
      data[("Aurora PostgreSQL<br/>DynamoDB ledger")]
      bus["SNS and SQS<br/>Proofing events"]
      guard["Expiry guard"]
      mirrors[("Private ECR mirrors<br/>12 staging add-on images")] --> eks
    end
    sec["keyline-security<br/>S3 log archive and AWS Config<br/>Time-limited security trials"]
    bak[("keyline-backup<br/>kl-copies vault<br/>Governance lock")]
    mgmt -->|"CloudTrail logs"| sec
    cfd -->|"private EKS API"| eks
    appHost -->|"idp-web"| eks
    grafHost -->|"Grafana validates Access JWT<br/>Viewer role"| eks
    eks -->|"SLO series"| amp
    eks --> data
    eks --> fw
    eks --> bus
    eks --->|"audit and authenticator<br/>log export"| sec
    data -->|"AWS Backup daily copy"| bak
    guard -->|"env:down via CI"| eks
  end
  operator -->|"private routes"| cfd
  jobs -->|"CI tunnel"| cfd
  staff --->|"SAML and scoped SCIM"| mgmt
  plat --->|"Terraform plans and applies"| ci
  ref --->|"staging pin"| eks
  cf --> appHost
  demo --> appHost
  dash -->|"Grafana via Cloudflare proxy"| grafHost

  classDef control fill:#e1f5ee,stroke:#248578,color:#10483f,stroke-width:1.5px
  class cf,dash,tunnel,fw,guard control
  classDef retained fill:#eeedff,stroke:#8174ae,color:#362d60,stroke-width:1.5px
  class amp,data,bak,mirrors,reg retained
  classDef entry fill:#d6e8fb,stroke:#356ba2,color:#123c68,stroke-width:1.5px
  class eng,agent,dashboard,dev,eks entry
```

</details>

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

<details>
<summary>Delivery pipelines from GitLab to Argo CD</summary>

```mermaid
%% title: Delivery pipelines
%% note: Local checks and previews run on the workstation. Hybrid CI publishes signed releases and runs staging. GitOps stores signed verification summary attestations (VSAs) in its package registry. Documentation uses zero runner jobs.
%%{init: {"theme":"base","themeVariables":{"fontSize":"16px","primaryColor":"#eff5fc","primaryBorderColor":"#6688ae","primaryTextColor":"#112f4d","lineColor":"#4a647e","edgeLabelBackground":"#ffffff","clusterBkg":"#f8fafc","clusterBorder":"#abc0d3","titleColor":"#173d60","nodeTextColor":"#102e49","tertiaryTextColor":"#173d60"},"flowchart":{"nodeSpacing":38,"rankSpacing":58,"curve":"basis","wrappingWidth":320}}}%%
flowchart LR
  subgraph scheduled["Nightly checks"]
    direction LR
    drift["Terraform drift check"] -->|"changes"| slack["Slack · platform"]
    rescan["Rescan deployed SBOMs<br/>Digests from verified"] -->|"new findings"| agent["AI ops agent on kind<br/>Reads findings via proxy<br/>Sends real findings for triage"]
    agent -->|"approved exercise only"| fix["keyline/platform<br/>Dependency fix MR<br/>Human merge"]
  end
  subgraph runtime["Cluster delivery"]
    direction LR
    argo["Argo CD · kind and EKS"] -->|"pulls desired state"| ref["keyline/gitops · verified<br/>Chart commit and digest"]
    argo -->|"pulls pinned chart"| chart["keyline/platform<br/>Service chart at release commit"]
    argo -->|"requests deployment"| kyv["Kyverno admission<br/>Signed digest, SBOM,<br/>provenance and scan"]
    kyv -->|"verifies against"| imgs[("GitLab container registry")]
    ecr[("NonProd private ECR<br/>12 pinned add-on mirrors")] -->|"add-on images only"| addons["Staging add-ons<br/>including cert-manager"]
    kyv -->|"admits"| wl["Service workloads<br/>idp-web canary with<br/>Argo Rollouts"]
  end
  subgraph ops["keyline/gitops"]
    direction LR
    source["Hybrid source VSA signer<br/>Checks Platform main and MR<br/>Reconciles missed revisions"] -->|"Source PASSED"| dev
    handoff["Platform trigger<br/>Service and commit"] --> dev["promote:dev<br/>Verify signed image evidence<br/>Commit dev pin on main"]
    dev -->|"after verified advances"| q["qualify:dev<br/>Protected workstation runner<br/>k6 and ZAP on kind"]
    q -->|"signed dev PASSED"| st["promote:staging<br/>Manual · same digest<br/>AMP budget check"]
    st -->|"release pin"| state["GitOps main<br/>Advance verified after checks"]
    dev -->|"release pin"| state
    checks["GitOps CI<br/>gitleaks, Trivy, promtool<br/>Recheck releases and chart pins<br/>Check pool size and HPA cap"] --> state
  end
  subgraph platform["keyline/platform"]
    direction LR
    pc["Local pre-commit<br/>gitleaks and formatting"] --> mr["MR checks by changed path<br/>Signatures, tests, gitleaks, Trivy<br/>Snyk dependencies, SonarQube Cloud<br/>Conftest and Infracost for plans"]
    mr -->|"protected merge"| main["Platform main<br/>Local or hybrid mode"]
    main -->|"local"| preview["Workstation preview<br/>Build, scan and inventory<br/>No release or promotion"]
    main -->|"hybrid"| release["Hosted build per service<br/>Rebuild must match digest<br/>Trivy, cosign via Sigstore"]
    release --> registry[("GitLab container registry<br/>Digest, signature, CycloneDX SBOM<br/>SLSA provenance and scan result")]
    main -->|"hybrid"| tf["Terraform stack plan<br/>Policy and cost checks"]
    tf -->|"saved plan"| apply["Manual apply on main<br/>AWS role via OIDC and boundary<br/>Stale plans refused"]
  end

  classDef control fill:#e1f5ee,stroke:#248578,color:#10483f,stroke-width:1.5px
  class kyv,source,checks,q,st control
  classDef retained fill:#eeedff,stroke:#8174ae,color:#362d60,stroke-width:1.5px
  class registry,ecr,imgs,ref retained
  classDef attention fill:#fff3d8,stroke:#c1852d,color:#693c05,stroke-width:1.5px
  class preview,apply attention
  classDef entry fill:#d6e8fb,stroke:#356ba2,color:#123c68,stroke-width:1.5px
  class main,argo,dev,rescan entry
```

</details>

<details>
<summary>Release checks on kind, the error budget and promotion to EKS</summary>

```mermaid
%% title: Release and promotion gates
%% note: One digest moves from dev to staging. GitOps stores signed verification summary attestations (VSAs) in its package registry. Both clusters require the chart commit and digest in one ApplicationSet update.
%%{init: {"theme":"base","themeVariables":{"fontSize":"16px","primaryColor":"#eff5fc","primaryBorderColor":"#6688ae","primaryTextColor":"#112f4d","lineColor":"#4a647e","edgeLabelBackground":"#ffffff","clusterBkg":"#f8fafc","clusterBorder":"#abc0d3","titleColor":"#173d60","nodeTextColor":"#102e49","tertiaryTextColor":"#173d60"},"flowchart":{"nodeSpacing":38,"rankSpacing":58,"curve":"basis","wrappingWidth":320}}}%%
flowchart LR
  subgraph test["4 · Test on EKS"]
    direction LR
    up["Staging session<br/>Argo CD pulls verified<br/>Kyverno checks admission"] --> qs["qualify:staging<br/>Verify dev PASSED for each image<br/>Require successful sync at commit"]
    qs --> repeat["Run k6 and ZAP on EKS<br/>Recheck running releases"]
    repeat -->|"success"| sp["Signed staging PASSED<br/>Per image, linked to dev VSA"]
  end
  subgraph gate["3 · Promote manually"]
    direction LR
    manual["promote:staging<br/>Recheck current dev pin,<br/>source, image and dev PASSED"] --> amp["AMP · 28-day budget spent<br/>Token availability and latency<br/>Proofing is informational"]
    amp -->|"Normal below 50%<br/>Watch 50% to below 75%"| pin["Same digest in envs/staging<br/>Advance verified"]
    amp -->|"75% to below 100%"| warn["Caution<br/>Require recorded sign-off"]
    amp -->|"Freeze at 100% or more<br/>or AMP unreadable"| freeze["Block promotion<br/>Require reviewed exception"]
    warn --> record["GitOps approval record<br/>Service, commit, class, reason,<br/>approver and expiry"]
    freeze --> record
    record -->|"valid for this release"| pin
  end
  subgraph qualify["2 · Test on kind"]
    direction LR
    kind["Argo CD pulls verified<br/>Kyverno checks admission"] --> run["Rollout or Deployment<br/>idp-web canary only<br/>Argo Rollouts checks 5xx ratio and p99"]
    run -->|"analysis fails"| abort["Automatic abort<br/>Human rollback via revert MR"]
    run -->|"settled"| qd["qualify:dev<br/>Check actual sync at commit<br/>k6 end-to-end and ZAP baseline<br/>Recheck release after tests"]
    qd -->|"success"| dp["Signed dev PASSED<br/>Image digest"]
  end
  subgraph build["1 · Verify release"]
    direction LR
    main["keyline/platform<br/>Reviewed merge to main<br/>Commit signature checks"]
    main -->|"hosted build"| reg[("GitLab container registry<br/>Reproducible image by digest<br/>Keyless signature, SBOM,<br/>SLSA provenance and Trivy result")]
    main -->|"separate verifier"| source["keyline/gitops<br/>Source VSA for the commit<br/>Protected main, MR and CI"]
    reg -->|"signed evidence"| dev["promote:dev<br/>Match commit and provenance<br/>Reject fixable HIGH or CRITICAL<br/>Pin release in envs/dev"]
    source -->|"Source PASSED"| dev
  end

  classDef control fill:#e1f5ee,stroke:#248578,color:#10483f,stroke-width:1.5px
  class dp,sp,source,qd,qs control
  classDef retained fill:#eeedff,stroke:#8174ae,color:#362d60,stroke-width:1.5px
  class reg,pin retained
  classDef attention fill:#fff3d8,stroke:#c1852d,color:#693c05,stroke-width:1.5px
  class freeze,warn,abort attention
  classDef entry fill:#d6e8fb,stroke:#356ba2,color:#123c68,stroke-width:1.5px
  class manual,main,kind,up entry
```

</details>

<details>
<summary>Staging setup, qualification and teardown</summary>

```mermaid
%% title: Staging delivery and qualification
%% note: Promotion records desired state. Platform creates a temporary cluster. Check the GitOps child job directly because the trigger allows failure. The guard covers partial builds too.
%%{init: {"theme":"base","themeVariables":{"fontSize":"16px","primaryColor":"#eff5fc","primaryBorderColor":"#6688ae","primaryTextColor":"#112f4d","lineColor":"#4a647e","edgeLabelBackground":"#ffffff","clusterBkg":"#f8fafc","clusterBorder":"#abc0d3","titleColor":"#173d60","nodeTextColor":"#102e49","tertiaryTextColor":"#173d60"},"flowchart":{"nodeSpacing":38,"rankSpacing":58,"curve":"basis","wrappingWidth":320}}}%%
flowchart LR
  subgraph close["4 · Archive and remove"]
    direction LR
    extend["env:extend"] -->|"moves expiry"| expiry["SSM session expiry"]
    expiry -->|"every 15 min"| guard["Expiry guard<br/>EventBridge Scheduler and Lambda"]
    guard -->|"still registered<br/>one hour overdue"| fallback["Scale node groups to zero<br/>Send notice"]
    guard -->|"expired"| down
    manual(["Operator"]) --> down["Platform · env:down<br/>Snapshot delivered audit and<br/>authenticator events to Security"]
    down -->|"even if export fails"| cleanup["Remove session DNS and connector<br/>Clean cluster and destroy<br/>session and demo resources"]
    cleanup --> done["Remove expiry parameters<br/>Check for orphans and report result"]
    done -.->|"if export failed"| retry["Retry audit export within<br/>14-day CloudWatch retention"]
  end
  subgraph qualification["3 · Qualify releases"]
    direction LR
    up["Successful env:up"] --> trigger["Platform · env:qualify<br/>Trigger allows failure"]
    trigger -->|"action: qualify-staging"| test["GitOps · qualify:staging<br/>Read all three release pins<br/>Verify dev PASSED and rollout"]
    test --> verify["Run k6 and ZAP on EKS<br/>Recheck the deployed releases"]
    verify -->|"success"| result["Verify a staging PASSED<br/>attestation for each digest<br/>linked to its dev result"]
    up -.-> paths["Manual env:paths<br/>Network Access Analyzer"]
    up -.-> demo["Optional app demo<br/>env:demo-up and env:demo-down<br/>CloudFront and AWS WAF"]
  end
  subgraph readiness["2 · Open the edge"]
    direction LR
    services["Synced applications<br/>Load balancer controller<br/>External Secrets Operator<br/>cert-manager and Kyverno"] --> admit["Check admission certificates<br/>and signed image enforcement"]
    admit --> probes["Test metadata isolation<br/>Run six probes across two zones"]
    probes --> health["Recheck application health<br/>and same-zone DNS"]
    health --> edge["Check ALB, DNS and origin mTLS<br/>Start Argo CD browser connector<br/>Verify Access challenges"]
    edge --> ready["env:up succeeds"]
    services --> ms["metrics-server"] -->|"resource metrics"| hpa["Horizontal Pod Autoscaler<br/>Pool-based replica cap"] --> roll["Scale idp-web Rollout"]
  end
  subgraph provision["1 · Start the session"]
    direction LR
    run["keyline/platform<br/>Protected env:up"] --> ttl["Register expiry in SSM<br/>before creating resources"]
    ttl --> build["Terraform cluster stack<br/>EKS, nodes and Pod Identity<br/>NAT, zonal firewalls and API tunnel"]
    build --> dns["CoreDNS · PreferSameZone<br/>Check both workers and zone hints"]
    dns --> boot["Terraform bootstrap<br/>Install Argo CD and root Application"]
    boot --> argo["Argo CD pulls verified<br/>ApplicationSet pairs chart<br/>commit and image digest"]
    promote["Manual promote:staging<br/>GitOps main to verified"] -->|"staging pins"| argo
  end

  classDef control fill:#e1f5ee,stroke:#248578,color:#10483f,stroke-width:1.5px
  class dns,admit,probes,health,edge,test,verify,done control
  classDef retained fill:#eeedff,stroke:#8174ae,color:#362d60,stroke-width:1.5px
  class ttl,expiry,result retained
  classDef attention fill:#fff3d8,stroke:#c1852d,color:#693c05,stroke-width:1.5px
  class paths,demo,fallback,retry attention
  classDef entry fill:#d6e8fb,stroke:#356ba2,color:#123c68,stroke-width:1.5px
  class run,argo,services,ready,up,guard,down entry
```

</details>

## Access, monitoring and recovery

### The organization and access

**Three browser walkthroughs on Amazon EKS** · December 18 and 19, 2026

- [Zero Trust access to Argo CD](docs/zero-trust-access.md) · After sign-in through Cloudflare Access and Microsoft Entra ID, the read-only dashboard showed all 16 applications Synced and Healthy.
- [Zero Trust access to Grafana](docs/zero-trust-grafana.md) · After the same sign-in, the read-only dashboard showed live Kubernetes metrics. This ran on a later cluster, on December 19.
- [Workforce identity in AWS](docs/workforce-identity.md) · The AWS console showed the active EKS cluster under the `KL-ReadOnly` role. A separate Kubernetes check confirmed both workers were Ready and the Viewer lacked permission to read Secrets.

[Compare the dashboard, AWS console and kubectl paths](diagrams/staging-identity.png?raw=true)

<details>
<summary>Identity and permission checks for each access path</summary>

```mermaid
%% title: Access architecture · profile P1
%% note: A browser can inspect EKS through the AWS console or open Argo CD through a dedicated tunnel. Direct Kubernetes API calls require both a private route and AWS credentials.
%%{init: {"theme":"base","themeVariables":{"fontSize":"16px","primaryColor":"#eff5fc","primaryBorderColor":"#6688ae","primaryTextColor":"#112f4d","lineColor":"#4a647e","edgeLabelBackground":"#ffffff","clusterBkg":"#f8fafc","clusterBorder":"#abc0d3","titleColor":"#173d60","nodeTextColor":"#102e49","tertiaryTextColor":"#173d60"},"flowchart":{"nodeSpacing":38,"rankSpacing":58,"curve":"basis","wrappingWidth":320}}}%%
flowchart TB
  entra["Microsoft Entra ID<br/>Conditional Access MFA"]
  entra -->|"SAML sign-in<br/>Scoped SCIM provisioning"| sso
  subgraph management["Management account"]
    sso["IAM Identity Center"]
    emergency["Emergency console access<br/>Root and emergency IAM user<br/>TOTP and alarms"]
  end
  sso -->|"AWS access portal"| portal["NonProd · KL-ReadOnly<br/>AWS console · EKS overview"]
  sso -->|"member role credentials"| tools["Workstation kubectl<br/>AWS CLI signs EKS token"]
  entra -->|"OIDC and operators group"| enroll["Cloudflare Access<br/>WARP enrollment"]
  tools --> warp["Enrolled WARP client"]
  enroll --> warp
  warp --> gw["Cloudflare Gateway<br/>Group, Debian and certificate<br/>Private routes · TCP 443"]
  ci["Protected GitLab CI jobs"]
  ci -->|"separate service tokens"| access["Cloudflare Access<br/>CI application and tunnel"]
  ci -->|"OIDC via AWS STS"| roles["AWS roles<br/>Terraform plan and apply<br/>Staging qualification<br/>AMP budget query"]
  emergency -->|"emergency user switches role"| switch["Member account administration<br/>OrganizationAccountAccessRole"]
  subgraph np["keyline-nonprod"]
    cfd["Private API connector<br/>ECS on Fargate outside EKS"]
    api["Private EKS API<br/>EKS access entries, policies<br/>and Kubernetes RBAC"]
    subgraph alb["Staging ALB · origin mTLS"]
      appHost["App host"]
      grafHost["Grafana host"]
    end
    pod["Session tunnel connector<br/>Pod in argocd-access"]
    stage["Argo CD on EKS<br/>Native Entra OIDC<br/>Keyline.ArgoCD.Staging.View"]
    cfd -->|"TLS 443"| api
    appHost --> web["idp-web"]
    grafHost --> graf["Grafana · Viewer<br/>Checks Access JWT issuer and audience"]
    pod -->|"in-cluster service"| stage
  end
  gw --> cfd
  access --> cfd
  browser(["Web user"]) -->|"Email PIN"| otp["Cloudflare Access · App only"]
  otp -->|"Cloudflare proxy"| appHost
  dashboard(["Dashboard user"]) --> dash["Cloudflare Access · Entra ID<br/>Conditional Access MFA<br/>Assigned identity and operator group"]
  dash -->|"Grafana via Cloudflare proxy"| grafHost
  dash -->|"staging tunnel"| pod
  dash -->|"workstation tunnel"| local["Loopback port-forward"]
  local --> kind["Argo CD on kind<br/>Native Entra OIDC<br/>Keyline.ArgoCD.View"]
  stage --> sv["Staging viewer · read only"]
  kind --> dv["Kind viewer · read only"]

  classDef control fill:#e1f5ee,stroke:#248578,color:#10483f,stroke-width:1.5px
  class sso,enroll,gw,access,otp,dash,sv,dv control
  classDef attention fill:#fff3d8,stroke:#c1852d,color:#693c05,stroke-width:1.5px
  class emergency,switch attention
  classDef entry fill:#d6e8fb,stroke:#356ba2,color:#123c68,stroke-width:1.5px
  class entra,ci,browser,dashboard,portal,api entry
```

</details>

AWS Control Tower governs an existing organization. The management account sits alongside Security, Shared, Prod, NonProd and Backup. NonProd joined the registered organizational units on December 14. AWS Config delivered snapshots in both governed Regions.

[![Operators use WARP and CI uses service tokens to reach the private EKS API through Fargate. Browsers reach the app and Grafana through Cloudflare Access and a load balancer.](diagrams/keyline-zero-trust.png)](diagrams/keyline-zero-trust.png?raw=true)

*Step 3 shows the December 2026 staging setup. In the end-state design, dashboard users sign in to Grafana through Microsoft Entra ID.*

<details>
<summary>AWS accounts, Control Tower and role assignments</summary>

```mermaid
%% title: AWS organization and workforce access
%% note: Each account has a budget, S3 state and a KMS key. Member access uses IAM Identity Center. Management SSO and key retirement require separate verification.
%%{init: {"theme":"base","themeVariables":{"fontSize":"16px","primaryColor":"#eff5fc","primaryBorderColor":"#6688ae","primaryTextColor":"#112f4d","lineColor":"#4a647e","edgeLabelBackground":"#ffffff","clusterBkg":"#f8fafc","clusterBorder":"#abc0d3","titleColor":"#173d60","nodeTextColor":"#102e49","tertiaryTextColor":"#173d60"},"flowchart":{"nodeSpacing":38,"rankSpacing":58,"curve":"basis","wrappingWidth":320}}}%%
flowchart TB
  entra["Microsoft Entra ID<br/>Conditional Access MFA"]
  gl["GitLab CI"]
  subgraph mgmt["Management account"]
    idc["IAM Identity Center<br/>Member permission sets<br/>and group assignments"]
    bg["Emergency console access<br/>Root and emergency IAM user<br/>TOTP and alarms"]
    org["AWS Organizations<br/>Consolidated budgets<br/>CloudTrail · kl-org-trail<br/>CI manages accounts, OUs and SCPs"]
    ct["AWS Control Tower 4.0<br/>Mandatory SCPs on<br/>Keyline and Backup OUs<br/>CI registers OUs and enables controls"]
  end
  entra -->|"SAML sign-in<br/>Scoped SCIM provisioning"| idc
  idc --> tiers["Member permission sets<br/>Viewer and Break-glass in all five<br/>Operator in Shared, Prod and NonProd"]
  gl -->|"Assumes roles directly in<br/>each account via OIDC"| ci["CI roles in all six accounts<br/>Management and five members<br/>kl-ci-plan · read-only Terraform plans<br/>kl-ci-apply · protected main only<br/>kl-ci-boundary limits the apply role"]
  org --> root["Organization root · member SCPs<br/>Region limits, no IAM users or access keys<br/>Members cannot leave the organization<br/>Root use limited to root sessions<br/>Guardrail roles protected"]
  root --> sec["Security OU · keyline-security<br/>Outside Control Tower registration<br/>Config aggregator and Security Roles<br/>Time-limited security trials<br/>CI manages the S3 log archive<br/>and compliance notifications"]
  root ---> kl["Keyline OU<br/>Registered parent<br/>Children inherit its SCP"]
  root --> bk["Backup OU · keyline-backup<br/>Config and detective controls<br/>Additional Backup OU SCP<br/>CI manages the kl-copies vault,<br/>its lock and KMS key"]
  kl --> sh["Shared OU<br/>keyline-shared<br/>Config and detective controls<br/>CI runs only the identity check"]
  kl --> pr["Prod OU<br/>keyline-prod<br/>Config and detective controls<br/>CI runs only the identity check"]
  kl --> np["NonProd OU<br/>keyline-nonprod<br/>Registered · mandatory baseline<br/>AWS Config measurement<br/>CI manages the base tier<br/>(VPC, data, ECR mirrors)<br/>and staging EKS sessions"]

  classDef control fill:#e1f5ee,stroke:#248578,color:#10483f,stroke-width:1.5px
  class idc,ct,tiers control
  classDef attention fill:#fff3d8,stroke:#c1852d,color:#693c05,stroke-width:1.5px
  class bg attention
  classDef entry fill:#d6e8fb,stroke:#356ba2,color:#123c68,stroke-width:1.5px
  class entra,gl,np entry
```

</details>

<details>
<summary>Security controls, audit logs and alerts</summary>

```mermaid
%% title: Security controls, audit and alerts
%% note: Account defaults prevent exposure. Control Tower evaluates three controls on selected OUs. The Security account receives the logs, aggregates Config data and routes alerts.
%%{init: {"theme":"base","themeVariables":{"fontSize":"16px","primaryColor":"#eff5fc","primaryBorderColor":"#6688ae","primaryTextColor":"#112f4d","lineColor":"#4a647e","edgeLabelBackground":"#ffffff","clusterBkg":"#f8fafc","clusterBorder":"#abc0d3","titleColor":"#173d60","nodeTextColor":"#102e49","tertiaryTextColor":"#173d60"},"flowchart":{"nodeSpacing":38,"rankSpacing":58,"curve":"basis","wrappingWidth":320}}}%%
flowchart LR
  subgraph trials["Time-limited trials"]
    direction LR
    hub["Security Hub · NIST controls"] --> recorded["43 separate evaluations<br/>in NonProd"]
    gd["GuardDuty · delegated administration<br/>EKS Runtime Monitoring"] -.-> runtime["Required evidence<br/>Healthy coverage on both workers<br/>in one session"]
  end
  subgraph logging["Audit and retention"]
    direction LR
    trail["Management · kl-org-trail<br/>CloudTrail management events<br/>across all six accounts"] -->|"logs and digests"| archive[("Security · S3 log archive<br/>KMS encryption<br/>CloudTrail digest validation<br/>EKS audit snapshots")]
    data["Selected S3 data events<br/>Six state buckets and the archive<br/>Exclude uploads under AWSLogs/"] --> trail
    eks["NonProd · EKS<br/>Audit and authenticator logs"] --> cw[("Encrypted CloudWatch Logs<br/>14 days across sessions")]
    cw -->|"snapshot at teardown"| archive
  end
  subgraph detection["Detection and response"]
    direction LR
    cfg["AWS Config recorders<br/>Shared, Prod and Backup"] --> rules["Control Tower detective controls<br/>Unrestricted SSH, bucket public access<br/>and backup vault deletion"]
    measured["NonProd · AWS Config<br/>Mandatory baseline"] --> agg["Security · Config aggregator"]
    cfg --> agg
    rules -->|"compliance changes"| sns["SNS forwarder and<br/>aggregate topics in Security"]
    events["Management · any actor<br/>Control Tower drift<br/>UpdateTrail, PutEventSelectors<br/>DetachPolicy · includes failed attempts"] --> eb["EventBridge<br/>Event type, time and ID"]
    eb --> fn["Security · Lambda<br/>kl-compliance-notify"]
    sns --> fn
    fn --> slack["Slack · compliance and governance"]
    fn -->|"retries exhausted"| dlq["Failed deliveries<br/>SQS · 14 days"]
    fn -->|"errors"| errors["Lambda error alarm<br/>Separate SNS email"]
    flow["NonProd · VPC Flow Logs"] --> alarm["Outbound DNS and<br/>unexpected destination ports"] --> topic["SNS · kl-env-guard"] --> guardmail["Guard email"]
  end
  subgraph protect["Account protection"]
    direction LR
    bootstrap["Account bootstrap<br/>All six accounts"] --> s3["S3 Block Public Access<br/>Account level"]
    bootstrap --> ebs["Default EBS encryption<br/>Both allowed Regions"]
    resources["Organization resource policies"] --> aa["IAM Access Analyzer<br/>External access across<br/>the AWS organization"]
    bg["Management · root and emergency user<br/>Sign-ins, writes and identity changes"] -->|"EventBridge and SNS"| mail["Emergency email"]
  end

  classDef control fill:#e1f5ee,stroke:#248578,color:#10483f,stroke-width:1.5px
  class s3,ebs,rules,aa,measured,fn control
  classDef retained fill:#eeedff,stroke:#8174ae,color:#362d60,stroke-width:1.5px
  class archive,cw retained
  classDef attention fill:#fff3d8,stroke:#c1852d,color:#693c05,stroke-width:1.5px
  class alarm,dlq,errors,runtime,bg attention
  classDef entry fill:#d6e8fb,stroke:#356ba2,color:#123c68,stroke-width:1.5px
  class bootstrap,events,cfg,trail,gd,hub entry
```

</details>

Operators and CI jobs each need temporary AWS credentials and a route to the private API. The Viewer and Operator roles use Kubernetes RBAC. The infrastructure apply role uses an EKS access policy. Cloudflare Gateway checks group membership, operating system and device certificate. Platform and GitOps each use a separate Access service token. In the access drill a Viewer could list both nodes and could not read Secrets. Disconnecting WARP made the API unreachable from the workstation. An anonymous request to the CI route returned HTTP 401.

<details>
<summary>Workforce and CI identities, AWS roles and Kubernetes permissions</summary>

```mermaid
%% title: Workforce and CI identity
%% note: The console, Kubernetes API and Argo CD make separate authorization decisions. SCIM provisions users and groups. SAML signs staff in to AWS.
%%{init: {"theme":"base","themeVariables":{"fontSize":"16px","primaryColor":"#eff5fc","primaryBorderColor":"#6688ae","primaryTextColor":"#112f4d","lineColor":"#4a647e","edgeLabelBackground":"#ffffff","clusterBkg":"#f8fafc","clusterBorder":"#abc0d3","titleColor":"#173d60","nodeTextColor":"#102e49","tertiaryTextColor":"#173d60"},"flowchart":{"nodeSpacing":38,"rankSpacing":58,"curve":"basis","wrappingWidth":320}}}%%
flowchart TB
  staff["Microsoft Entra ID<br/>Conditional Access MFA"]
  staff -->|"SAML sign-in<br/>Scoped SCIM provisioning"| idc["IAM Identity Center<br/>Terraform assigns member tiers"]
  idc -.-> admin["Management SSO target<br/>Prove access and recovery<br/>before retiring the key"]
  idc --> tiers["Member permission sets<br/>KL-ReadOnly · 8 h<br/>KL-Operator · 4 h<br/>KL-BreakGlass · 1 h, no standing users"]
  tiers -->|"AWS access portal"| portal["NonProd · KL-ReadOnly<br/>AWS console · EKS cluster overview"]
  tiers -->|"selected role"| cli["kubectl on Debian<br/>AWS CLI signs EKS token"]
  staff -->|"OIDC and operators group"| enroll["Cloudflare Access<br/>WARP enrollment"]
  enroll --> warp["WARP and Gateway<br/>Group, Debian and client certificate<br/>TCP 443 to two private subnets"]
  cli --> warp
  staff -->|"assigned user and operator group"| grafAccess["Cloudflare Access · Grafana"]
  grafAccess -->|"Cloudflare proxy · origin mTLS"| alb["Staging ALB · Grafana host"]
  alb --> graf["Grafana · Viewer<br/>Checks Access JWT issuer and audience"]
  staff -->|"assigned user and operator group"| edge["Cloudflare Access · Argo CD<br/>Dedicated tunnel per environment"]
  edge --> oidc["Argo CD validates Entra ID token<br/>Separate OIDC client per cluster"]
  oidc -->|"Keyline.ArgoCD.View"| dev["Kind viewer · read only<br/>Dev root, platform, keyline and agent"]
  oidc -->|"Keyline.ArgoCD.Staging.View"| stage["Staging viewer · read only<br/>Staging root, platform and keyline"]
  jobs["GitLab CI · protected main<br/>keyline/platform and keyline/gitops"]
  jobs -->|"OIDC ID tokens"| sts["AWS STS<br/>Temporary role credentials"]
  sts --> pj["Platform lifecycle<br/>kl-ci-apply"]
  sts --> gj["GitOps qualification<br/>kl-staging-qualify"]
  sts --> budget["GitOps promotion<br/>Query-only role for AMP<br/>Independent of the EKS session"]
  pj -->|"Platform service token"| acc["Cloudflare Access<br/>CI application"]
  gj -->|"GitOps service token"| acc
  warp -->|"private routes"| conn["Staging cloudflared<br/>ECS on Fargate · keyline-nonprod"]
  acc -->|"JWT and audience check<br/>TCP relay"| conn
  conn -->|"EKS TLS and AWS identity"| eks["Private EKS API<br/>Role-based access entries"]
  eks --> rb["Kubernetes RBAC<br/>Viewer reads workloads and nodes<br/>Operator can also scale workloads,<br/>delete or evict pods and control canaries<br/>in keyline and keyline-data<br/>Neither can read Secrets or exec"]
  eks --> test["Kubernetes RBAC<br/>keyline:qualify<br/>Read releases and run test Jobs<br/>in keyline-lab"]
  eks --> privileged["EKS cluster-admin policy<br/>Platform apply and<br/>SSO Break-glass"]

  classDef control fill:#e1f5ee,stroke:#248578,color:#10483f,stroke-width:1.5px
  class edge,grafAccess,oidc,idc,warp,sts,acc,rb,test control
  classDef attention fill:#fff3d8,stroke:#c1852d,color:#693c05,stroke-width:1.5px
  class admin,privileged attention
  classDef entry fill:#d6e8fb,stroke:#356ba2,color:#123c68,stroke-width:1.5px
  class staff,jobs,portal,dev,stage,eks entry
```

</details>

**Browser access in the end-state design.** An email PIN opens only the Keyline app. Dashboard users sign in through Microsoft Entra ID with MFA. Cloudflare Access checks their identity and operator group membership before allowing access to Argo CD or Grafana. A dedicated tunnel reaches each Argo CD instance, which validates the Entra ID token and maps the application role to read-only access. Grafana checks the issuer and audience of the Cloudflare Access token and grants Viewer permissions. Cloudflare connects to the staging load balancer over mutual TLS for the app and Grafana. The CloudFront and AWS WAF demo serves only the app.

<details>
<summary>Cloudflare routes for the app, dashboards and private API</summary>

```mermaid
%% title: Cloudflare access paths
%% note: Cloudflare Access and Argo CD check the Entra identity separately. The connectors initiate outbound tunnels. Only the app switches to CloudFront during a demo.
%%{init: {"theme":"base","themeVariables":{"fontSize":"16px","primaryColor":"#eff5fc","primaryBorderColor":"#6688ae","primaryTextColor":"#112f4d","lineColor":"#4a647e","edgeLabelBackground":"#ffffff","clusterBkg":"#f8fafc","clusterBorder":"#abc0d3","titleColor":"#173d60","nodeTextColor":"#102e49","tertiaryTextColor":"#173d60"},"flowchart":{"nodeSpacing":38,"rankSpacing":58,"curve":"basis","wrappingWidth":320}}}%%
flowchart TB
  subgraph zone["Cloudflare DNS"]
    mail["keylineplatform.com<br/>Non-sending domain<br/>SPF · v=spf1 -all<br/>DMARC · p=reject"]
    names["Proxied app and Grafana CNAMEs<br/>Demo switches app to DNS only"]
  end
  op(["Debian workstation"]) -->|"Entra OIDC<br/>Operators group"| warp["WARP enrollment<br/>Two private subnet routes"]
  warp --> gw["Cloudflare Gateway<br/>Group, Debian version and<br/>client certificate · TCP 443"]
  plat["keyline/platform<br/>env:up and env:down"] -->|"Platform service token"| ci
  gitops["keyline/gitops<br/>qualify:staging"] -->|"GitOps service token"| ci
  ci["Cloudflare Access<br/>k8s.keylineplatform.com<br/>Service authentication only"]
  gw -->|"private routes"| cfd
  ci -->|"tunnel, JWT check<br/>and loopback relay"| cfd
  cfd["API connector · cloudflared<br/>ECS on Fargate · NonProd"]
  cfd -->|"TLS 443"| eks["Private EKS API<br/>AWS credentials and access entries"]
  user(["Dashboard user"]) --> access["Cloudflare Access · Entra ID<br/>Conditional Access MFA<br/>Assigned identity and operator group"]
  access -->|"argocd.keylineplatform.com"| local["Workstation cloudflared<br/>Access JWT and audience check<br/>Loopback port-forward"]
  access -->|"argocd-staging.keylineplatform.com"| stage["EKS cloudflared pod<br/>Access JWT and audience check<br/>Session only · argocd-access"]
  local -->|"127.0.0.1:18080"| kind["Argo CD on kind<br/>Native Entra OIDC<br/>Validate ID token and role"]
  stage -->|"argocd-server service<br/>TCP 8080"| argo["Argo CD on EKS<br/>Native Entra OIDC<br/>Validate ID token and role"]
  kind -->|"Keyline.ArgoCD.View"| dv["Kind viewer<br/>Read-only dashboard"]
  argo -->|"Keyline.ArgoCD.Staging.View"| sv["Staging viewer<br/>Read-only dashboard"]
  browser(["Web user"]) -->|"Email PIN"| webauth["Cloudflare Access<br/>app.keylineplatform.com"]
  webauth --> proxy["Cloudflare proxy<br/>Authenticated Origin Pulls"]
  access -->|"grafana.keylineplatform.com"| grafProxy["Cloudflare proxy<br/>Authenticated Origin Pulls"]
  public(["Demo visitor"]) --> demo["CloudFront and AWS WAF<br/>App only · outside Access<br/>No caching"]
  subgraph alb["Staging ALB · HTTPS 443 · verifies origin client certificate"]
    appHost["App host<br/>Cloudflare and CloudFront origin ranges"]
    grafHost["Grafana host<br/>Cloudflare proxy"]
  end
  proxy -->|"origin mTLS"| appHost
  demo -->|"origin mTLS"| appHost
  grafProxy -->|"origin mTLS"| grafHost
  appHost --> web["idp-web"]
  grafHost --> graf["Grafana · Viewer<br/>Validates Access JWT<br/>issuer and audience"]

  classDef control fill:#e1f5ee,stroke:#248578,color:#10483f,stroke-width:1.5px
  class gw,access,webauth,ci,kind,argo,graf control
  classDef attention fill:#fff3d8,stroke:#c1852d,color:#693c05,stroke-width:1.5px
  class demo attention
  classDef entry fill:#d6e8fb,stroke:#356ba2,color:#123c68,stroke-width:1.5px
  class op,user,browser,public,eks,dv,sv entry
```

</details>

**Outbound traffic.** Each zone has its own AWS Network Firewall endpoint. Both zones share one NAT gateway to keep session costs down. Losing that gateway interrupts internet access from both zones. Regional S3 traffic uses a separate gateway endpoint restricted to organization resources and reads from the AWS bucket for regional ECR image layers.

<details>
<summary>Staging subnets, firewall routes and the S3 gateway</summary>

```mermaid
%% title: Staging network and Internet egress
%% note: NonProd uses seven subnets in two zones in us-east-1. Each private subnet routes through its own firewall endpoint in both directions. Both zones depend on the same NAT gateway for internet access.
%%{init: {"theme":"base","themeVariables":{"fontSize":"16px","primaryColor":"#eff5fc","primaryBorderColor":"#6688ae","primaryTextColor":"#112f4d","lineColor":"#4a647e","edgeLabelBackground":"#ffffff","clusterBkg":"#f8fafc","clusterBorder":"#abc0d3","titleColor":"#173d60","nodeTextColor":"#102e49","tertiaryTextColor":"#173d60"},"flowchart":{"nodeSpacing":38,"rankSpacing":58,"curve":"basis","wrappingWidth":320}}}%%
flowchart LR
  subgraph routes["Access and policy"]
    direction LR
    cfd["API connector · ECS on Fargate"] -->|"TLS 443"| api["Private EKS API"]
    browser["Dashboard connector · EKS pod"] -->|"TCP 8080"| argo["Argo CD service"]
    internet["Internet egress<br/>Worker pulls, pods and connectors"] --> acl["Private subnet ACL<br/>Allow VPC traffic first<br/>Deny external TCP and UDP 53 and 853"]
    acl -->|"source zone"| fw["Both firewall endpoints<br/>TLS names and Route 53 IP validation<br/>Drop outbound DNS on 53 and 853<br/>TCP 7844 only to tunnel ranges"]
    flows["VPC Flow Logs<br/>CloudWatch Logs"] --> alarm["Outbound DNS and unexpected ports<br/>SNS · kl-env-guard"]
    naa["Network Access Analyzer<br/>Manual env:paths check"] -.-> paths["Test both private subnets<br/>for paths around inspection"]
  end
  subgraph outbound["Zonal inspection"]
    direction LR
    a["Private /20 · zone A<br/>Approved internet traffic"] -->|"default route A"| fa["Inspection subnet A<br/>Network Firewall endpoint A"]
    b["Private /20 · zone B<br/>Approved internet traffic"] -->|"default route B"| fb["Inspection subnet B<br/>Network Firewall endpoint B"]
    fa <-->|"out and back via A"| nat["Public NAT subnet · zone A<br/>One NAT gateway<br/>One Elastic IP<br/>Return route per private subnet"]
    fb <-->|"out and back via B"| nat
    nat --> igw["Internet gateway"] --> inet(["Internet"])
  end
  subgraph application["Application and data"]
    direction LR
    edge["Cloudflare proxy<br/>CloudFront and WAF for app demos"] -->|"origin mTLS"| alb["Two public ALB subnets<br/>HTTPS 443 · Cloudflare ranges<br/>and CloudFront origin prefix list"]
    alb -->|"IP targets"| pods["EKS pods · idp-web and Grafana<br/>Strict VPC CNI enforcement<br/>App ingress and egress default-deny<br/>Restricted Alertmanager ingress"]
    nodes["Bottlerocket workers<br/>IMDSv2 · hop limit 1"] -->|"host"| pods
    pods -->|"idp-web · local route<br/>IAM over TLS 5432"| db[("Aurora PostgreSQL<br/>Shared private subnets<br/>Session access from the cluster<br/>security group on TCP 5432")]
    nodes -->|"regional S3 route<br/>ECR image layers"| s3["S3 gateway endpoint<br/>Organization resources plus read-only<br/>regional ECR layer bucket<br/>Bypasses NAT and inspection"]
    pods -->|"DNS"| dns["CoreDNS · PreferSameZone<br/>Verify zone hints before the edge"] --> resolver["Route 53 Resolver<br/>DNS Firewall allowlist<br/>Query logs"]
  end

  classDef control fill:#e1f5ee,stroke:#248578,color:#10483f,stroke-width:1.5px
  class fa,fb,acl,fw,dns,resolver,s3 control
  classDef retained fill:#eeedff,stroke:#8174ae,color:#362d60,stroke-width:1.5px
  class db retained
  classDef attention fill:#fff3d8,stroke:#c1852d,color:#693c05,stroke-width:1.5px
  class nat,alarm,naa,paths attention
  classDef entry fill:#d6e8fb,stroke:#356ba2,color:#123c68,stroke-width:1.5px
  class edge,pods,a,b,cfd,browser entry
```

</details>

### Monitoring

Prometheus records service indicators in each cluster. Alertmanager sends burn-rate alerts to Slack. Staging sends only SLO series to Amazon Managed Service for Prometheus (AMP). On December 11, Grafana served all 39 dashboard requests through Access. With staging gone, GitOps could still query the same history.

```mermaid
flowchart TB
  app["EKS services"] --> prom["Session Prometheus"]
  app --> db[("Aurora PostgreSQL")]
  app --> ledger[("DynamoDB ledger")]
  prom -->|SLO series only| amp[("Managed Prometheus")]
  db --> vault["AWS Backup<br/>Daily copies"]
  ledger --> vault
  amp --> graf["Grafana during staging"]
  amp --> check["GitOps budget check"]
  vault --> backup["Backup account<br/>14-day retention"]
```

<details>
<summary>Service metrics, SLO history and alert routing</summary>

```mermaid
%% title: Monitoring and alert delivery
%% note: Both environments track 28-day SLOs for token availability, token latency and proofing results. Only staging sends SLO series to Amazon Managed Service for Prometheus (AMP).
%%{init: {"theme":"base","themeVariables":{"fontSize":"16px","primaryColor":"#eff5fc","primaryBorderColor":"#6688ae","primaryTextColor":"#112f4d","lineColor":"#4a647e","edgeLabelBackground":"#ffffff","clusterBkg":"#f8fafc","clusterBorder":"#abc0d3","titleColor":"#173d60","nodeTextColor":"#102e49","tertiaryTextColor":"#173d60"},"flowchart":{"nodeSpacing":38,"rankSpacing":58,"curve":"basis","wrappingWidth":320}}}%%
flowchart LR
  subgraph aws["AWS alarms"]
    direction LR
    backup["AWS Backup<br/>Backup and copy jobs"] --> rule["EventBridge<br/>Failed, aborted or expired"]
    rule --> topic["SNS · kl-env-guard"]
    timer["Session expiry and orphans"] --> guard["Expiry guard"] --> topic
    flow["VPC Flow Logs<br/>Outbound DNS and unexpected ports"] --> alarm["Egress alarm"] --> topic
    topic --> mail["Guard, egress and backup email"]
  end
  subgraph account["Account controls"]
    direction LR
    bg["Root and emergency IAM user<br/>Sign-ins, writes and identity changes"] -->|"EventBridge and SNS"| bgmail["Emergency access email"]
    cost["AWS Budgets<br/>Monthly and daily"] --> budgetmail["Budget email"]
  end
  subgraph operations["Operations alerts"]
    direction LR
    tf["Nightly Terraform drift"] --> platform["Slack · platform"]
    drift["Control Tower drift"] --> eb["Management EventBridge"] --> fn
    changes["Any actor · including failed attempts<br/>UpdateTrail, PutEventSelectors<br/>and DetachPolicy"] --> eb
    config["Config compliance changes"] --> sns["Control Tower SNS forwarder<br/>Aggregate topics in keyline-security"] --> fn["kl-compliance-notify<br/>Lambda"]
    fn --> compliance["Slack · compliance and governance"]
    fn -->|"errors"| err["SNS error email"]
    fn -->|"retries exhausted"| dead["SQS · 14 days"]
    falco["Falco on kind"] --> side["Falcosidekick"] --> agent["Slack · agent alerts"]
  end
  subgraph scale["Staging capacity"]
    direction LR
    ms["metrics-server"] -->|"resource metrics"| hpa["Horizontal Pod Autoscaler (HPA)<br/>Pool-based replica cap"]
    hpa -->|"scales"| roll["idp-web Rollout"]
    roll -->|"pool connections"| pools["Staging Prometheus<br/>Pool and HPA metrics"]
    pools -->|"capacity data"| dash["Grafana · capacity dashboard<br/>Pools by pod and HPA replicas"]
    cw["CloudWatch · Aurora<br/>DatabaseConnections"] -->|"compare with maximum"| compare["Connection budget check<br/>Compare totals under load"]
    dash --> compare
  end
  subgraph metrics["Service telemetry"]
    direction LR
    dev["dev on kind<br/>idp-web, idp-worker, vendor-sim"] -->|"metrics"| dp["Prometheus on kind<br/>Local SLO and burn-rate rules"]
    dp --> da["Alertmanager on kind<br/>Burn alerts and missing SLIs"]
    da --> oncall["Slack · on-call"]
    apps["Staging on EKS<br/>idp-web, idp-worker, vendor-sim"] -->|"metrics"| prom["Staging Prometheus<br/>SLO and burn-rate rules<br/>Pool alert at 80% of budget"]
    prom --> am["Staging Alertmanager<br/>Restricted ingress<br/>Burn, pool and missing SLI alerts<br/>Remote-write failures and Watchdog"]
    am --> oncall
    prom -->|"slo: series only"| amp[("AMP · kl-slo<br/>keyline-nonprod<br/>150 days of history")]
    graf["Staging Grafana<br/>Cloudflare Access"] -->|"service detail"| prom
    graf -->|"SLO history"| amp
    budget["promote:staging<br/>Token error budgets"] -->|"28-day query"| amp
  end

  classDef control fill:#e1f5ee,stroke:#248578,color:#10483f,stroke-width:1.5px
  class guard,fn,hpa,compare control
  classDef retained fill:#eeedff,stroke:#8174ae,color:#362d60,stroke-width:1.5px
  class amp retained
  classDef attention fill:#fff3d8,stroke:#c1852d,color:#693c05,stroke-width:1.5px
  class alarm,err,dead attention
  classDef entry fill:#d6e8fb,stroke:#356ba2,color:#123c68,stroke-width:1.5px
  class dev,apps,graf,budget entry
```

</details>

### Identity proofing and recovery

**An identity check** starts with a database transaction that saves the request and an outbox event together. A relay publishes to SNS, and SQS delivers the work. The worker checks a DynamoDB ledger before calling the simulated vendor. It commits the result before deleting the message.

**Recovery** took two attempts. The first stopped while the database API was starting. The second restored both data stores in the Backup account. All 120 requests matched their results and ledger entries. The 833-second recovery time ends at data verification. Application cutover and regional failover remain untested.

<details>
<summary>Identity proofing, message delivery and cross-account recovery</summary>

```mermaid
%% title: Data, messaging and backups
%% note: In keyline-nonprod, the data layer outlives each EKS session. The kl-data key protects Aurora, the ledger and the local vault. AWS Backup re-encrypts copies in keyline-backup in the same Region.
%%{init: {"theme":"base","themeVariables":{"fontSize":"16px","primaryColor":"#eff5fc","primaryBorderColor":"#6688ae","primaryTextColor":"#112f4d","lineColor":"#4a647e","edgeLabelBackground":"#ffffff","clusterBkg":"#f8fafc","clusterBorder":"#abc0d3","titleColor":"#173d60","nodeTextColor":"#102e49","tertiaryTextColor":"#173d60"},"flowchart":{"nodeSpacing":38,"rankSpacing":58,"curve":"basis","wrappingWidth":320}}}%%
flowchart TB
  subgraph np["keyline-nonprod"]
    web["idp-web · Pod Identity<br/>POST /token and POST /verify<br/>Transactional outbox relay"]
    vk[("Valkey<br/>Token rate limits")]
    wk["idp-worker · Pod Identity<br/>Poll SQS and delete only<br/>after the result commits"]
    vs["vendor-sim<br/>Request ID as idempotency key"]
    job["PreSync migration Job<br/>Separate Pod Identity role"]
    eso["External Secrets Operator<br/>Reads AWS Secrets Manager<br/>data-endpoints to keyline-db<br/>Separate token signing key"]
    db[("Aurora PostgreSQL 16<br/>Serverless v2 · 0–2 ACU<br/>Pause after 5 min idle<br/>IAM over verified TLS for services")]
    sm["AWS Secrets Manager<br/>RDS-managed master secret"]
    sns["SNS · domain-events<br/>Request and result events"]
    sqs["SQS · proofing-requests"]
    dlq["Dead-letter queue<br/>After five unsuccessful receives"]
    ddb[("DynamoDB · proofing-ledger<br/>Conditional writes, TTL<br/>Point-in-time recovery")]
    plan["AWS Backup<br/>Daily at 09:00 UTC<br/>Local vault · 7 days"]
    events["EventBridge<br/>Backup and copy jobs<br/>Failed, aborted or expired"]
    notices["SNS · kl-env-guard<br/>Email notices"]
  end
  subgraph bk["keyline-backup"]
    vault[("kl-copies vault<br/>Own KMS key · 14-day copies<br/>Governance lock · 7–35 days")]
    scp["SCP inherited from Backup OU<br/>Protects lock, vault policy<br/>and key policy except for<br/>break-glass"]
    restore["AWS Backup restore drill<br/>Backup account role only"]
    verify["Verify Aurora rows and<br/>ledger items, record times<br/>and remove restored resources"]
  end
  eso -->|"DB URL"| wk
  eso -->|"DB URL and topic<br/>Token signing key"| web
  eso -->|"master secret ARN"| job
  web --->|"POST /token"| vk
  web -->|"publish outbox events"| sns
  sns -->|"proofing.requested only"| sqs
  sqs -->|"requests"| wk
  sqs --> dlq
  wk -->|"check and record outcome"| ddb
  wk -->|"on ledger miss"| vs
  wk --->|"result and outbox row"| db
  web --->|"request and outbox row<br/>in one transaction"| db
  job -->|"reads directly"| sm
  job ---->|"master over verified TLS"| db
  db --> plan
  ddb --> plan
  plan -->|"cross-account copy"| vault
  scp -->|"protects"| vault
  vault --> restore
  restore --> verify
  plan --> events
  events --> notices

  classDef control fill:#e1f5ee,stroke:#248578,color:#10483f,stroke-width:1.5px
  class eso,scp,verify control
  classDef retained fill:#eeedff,stroke:#8174ae,color:#362d60,stroke-width:1.5px
  class db,ddb,vault,sm retained
  classDef attention fill:#fff3d8,stroke:#c1852d,color:#693c05,stroke-width:1.5px
  class dlq,notices attention
  classDef entry fill:#d6e8fb,stroke:#356ba2,color:#123c68,stroke-width:1.5px
  class web,wk,vs,job entry
```

</details>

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

<details>
<summary>AI operations, human approvals and runbook publication</summary>

```mermaid
%% title: AI operations and human approvals
%% note: The keyline/ops-agent service runs on kind. One person holds the lab approval roles. The agent cannot merge and has no AWS or Kubernetes API credentials. Git remains the source for the runbook.
%%{init: {"theme":"base","themeVariables":{"fontSize":"16px","primaryColor":"#eff5fc","primaryBorderColor":"#6688ae","primaryTextColor":"#112f4d","lineColor":"#4a647e","edgeLabelBackground":"#ffffff","clusterBkg":"#f8fafc","clusterBorder":"#abc0d3","titleColor":"#173d60","nodeTextColor":"#102e49","tertiaryTextColor":"#173d60"},"flowchart":{"nodeSpacing":38,"rankSpacing":58,"curve":"basis","wrappingWidth":320}}}%%
flowchart LR
  subgraph benchmark["Model comparison"]
    direction LR
    evals["Simulated tool integrations<br/>Ownership, approvals and refusals"] --> results["40 scenarios per model<br/>Sonnet and Opus · 40/40 each<br/>Gemini · 36/40"]
  end
  subgraph rescan["Dependency proposal"]
    direction LR
    scan["Nightly GitOps rescan<br/>Signed inventories for verified digests"] -->|"new findings"| assess["Agent reads via proxy<br/>Fixable HIGH or CRITICAL"]
    assess -->|"real finding"| triage["Notify owner and security<br/>for triage"]
    assess -->|"seeded exercise only"| owner["Owner approves the exact<br/>reviewed dependency change"]
    owner --> patch["keyline/platform<br/>Bot-signed dependency fix<br/>Await human review"]
    patch -.->|"if a human merges"| release["Hybrid release pipeline<br/>Signed dev qualification"]
  end
  subgraph runbook["Dev change and publication"]
    direction LR
    request["Slack request<br/>Four dev web replicas<br/>and a runbook"] --> approve["First approval<br/>Requester and platform lead<br/>approve the exact proposal"]
    approve --> scale["One GitOps merge request<br/>Replica override and draft<br/>runbook in the same change"]
    scale -->|"human merge"| sync["GitOps advances verified<br/>Agent checks merged revision<br/>Argo CD syncs on kind"]
    sync --> check["Human verifies four Ready pods<br/>Requester separately approves<br/>publication in Slack"]
    check --> page["Agent publishes via proxy<br/>Verifies Confluence version 1<br/>Links both artifacts and closes Jira"]
  end
  subgraph kind["Kind and external services"]
    direction LR
    syncagent["Argo CD pulls envs/dev/agent<br/>from keyline/gitops · verified"] --> kyv["Kyverno admission<br/>Signed digests and pod restrictions"]
    kyv -->|"agent image"| loop["Agent pod · keyline-agent<br/>Restricted, read-only root<br/>Policy and kill switch<br/>$0.50, 24 model calls and<br/>two changes per session"]
    kyv -->|"requires gVisor"| code["Isolated code Jobs<br/>keyline-agent-code<br/>No network or token"]
    kyv -->|"proxy image"| proxy["Egress proxy<br/>Namespace default-deny policy<br/>HTTPS allowlist"]
    creds["Kubernetes Secrets<br/>Scoped tool credentials<br/>and model API key"] -->|"mounted files"| loop
    rules["Git policy files<br/>ownership.yaml<br/>decision-rights.yaml"] -->|"owner and approver"| loop
    loop -->|"only network path"| proxy
    loop -->|"persists"| state[("Persistent volume<br/>Pending approvals<br/>Hash-chained audit log")]
    proxy -->|"polls and posts"| slack["Slack · agent channel<br/>Requests, approvals and notices"]
    proxy -->|"records work"| jira["Jira · one project<br/>Approvals, audit links and closure"]
    proxy -->|"requests proposals"| model["Model API · spending cap<br/>No tool credentials"]
    falco["Falco watches the agent pod"] --> side["Falcosidekick"] --> alerts["Slack · agent alerts"]
  end

  classDef control fill:#e1f5ee,stroke:#248578,color:#10483f,stroke-width:1.5px
  class kyv,proxy,rules,approve,check,owner,assess control
  classDef retained fill:#eeedff,stroke:#8174ae,color:#362d60,stroke-width:1.5px
  class state,page retained
  classDef attention fill:#fff3d8,stroke:#c1852d,color:#693c05,stroke-width:1.5px
  class patch,release attention
  classDef entry fill:#d6e8fb,stroke:#356ba2,color:#123c68,stroke-width:1.5px
  class loop,request,scale,scan,evals entry
```

</details>

- **Dependency update.** The scheduled scan found no High or Critical vulnerabilities. A synthetic advisory against a real dependency triggered the approval workflow. After approval, the agent opened a GitLab merge request and linked it to the Jira issue.
- **Runbook publication.** An operator reviewed and merged the replica count and runbook draft in one GitOps change. Once all four pods were Ready, the operator separately approved publication to Confluence. The request took **26 min 35 s**, including human review, CI and rollout.

Both workflows used live integrations. A separate comparison used simulated integrations and the same 40 cases for each model. In one run per model, Sonnet 5.5 and Opus 5.5 each passed all 40 cases. Gemini 3.5 Flash-Lite passed 36. Sonnet made 31 fewer external calls than Opus.

## Status

**December 19, 2026 · Network paths and GuardDuty checked.** Network Access Analyzer reported 18 internet paths from the two private subnets. Each crosses its own zone's firewall endpoint. GuardDuty Runtime Monitoring reported healthy coverage on both workers in one session, confirmed twice. In between, it refused the agents' data for a few minutes, and the cause is unknown. Teardown removed all 79 managed resources.

**[December 18, 2026 · Protected deployment passed](docs/staging-session.md).** A fresh cluster reached 16 Synced and Healthy applications in 34 min 50 s. All six network probes passed. GitOps qualified three pinned releases in 3 min 26 s. Teardown archived both log streams and removed all 79 managed resources in 12 min 40 s. Staging is down.

**December 18 · Earlier workstation deployment.** The [Argo CD and AWS walkthroughs](#the-organization-and-access) show interactive sign-ins on the first cluster after repairs. The later protected run verified the access policy and login challenge on a fresh cluster.

**December 16, 2026 · Startup timed out.** Both private workers were ready and all three services were healthy. At the 20-minute startup limit, **12 of 15 Argo CD applications** were synced and healthy. Monitoring had an image pull failure and ingress admission hit a certificate error. The session stopped before qualification. Audit log export and teardown succeeded.

**December 12, 2026 · Successful data test.** All 120 requests reached the ledger. Provisioning took 1,509 seconds, qualification took 194 seconds and teardown took 658 seconds. The estimated cost for the 46-minute session was $0.35 before the addition of zonal firewalls.

**Final cost reconciliation** is the remaining open check.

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
| D7 | Network design | Two zones, one inspection endpoint per zone and one shared NAT gateway. Six probes passed, and every internet path that Network Access Analyzer reported crosses the firewall |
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
