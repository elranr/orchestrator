# Developer self-service infrastructure and platform engineering (state as of December 2026)

Evidence-grade note for the report writer: page fetching was blocked in this environment (platformengineering.org, techtarget.com and thenewstack.io all failed DNS resolution), so **nothing below was read in full**. Every finding is tagged:
- **[snippet]** = taken from a search-result summary of the cited page (primary or independent source, not read in full)
- **[vendor]** = the number or claim originates from a vendor with a commercial interest, or from a competitor describing a rival
- **[secondary]** = an aggregator, blog or third-party tracker repeating someone else's figure

Treat all percentages as indicative. Where sources conflict, both are given.

## 1. How do developers experience infrastructure provisioning today?

### Takeaway
Platforms are now near-universal on paper (DORA 2025: 90% of organisations have at least one), but the evidence that developers actually get infrastructure without waiting is thin and mostly vendor-sponsored: the best figures available say more than half of developers still wait on another team or a ticket queue. No survey found gives a clean split of "developers who write IaC themselves" versus "developers who rely on a platform team".

### Cited Findings
- DORA 2025 (*State of AI-assisted Software Development*, released 23 Sept 2025): 90% of organisations have adopted at least one internal platform; a high-quality internal platform correlates with the ability to get value from AI. [snippet] — [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report?e=48754805)
- A DORA summary adds that 76% of organisations have dedicated platform teams. [snippet] — [InfoQ](https://www.infoq.com/news/2025/09/dora-state-of-ai-in-dev-2025)
- DORA's platform guidance: a platform is an internal product whose customers are developers; in 2025 data the platform capability most tied to good user experience was giving "clear feedback on the outcome of my tasks". [snippet] — [dora.dev](https://dora.dev/capabilities/platform-engineering/)
- DORA 2024 (released 22 Oct 2024) reported internal platform users had 8% higher individual productivity and 10% higher team performance, but throughput fell 8% and change stability fell 14%. [snippet] — [TechTarget](https://www.techtarget.com/searchITOperations/news/366615375/Google-DORA-issues-platform-engineering-caveats)
- DORA notes many organisations still require developers to raise tickets or send emails and wait days for environments. [snippet] — [dora.dev flexible infrastructure](https://dora.dev/capabilities/flexible-infrastructure/)
- Rafay survey (2023, 500+ platform teams and developers): 57% of developers said they have to wait on someone else or a ticketing system to provision environments; 61% of platform teams were "very satisfied" with the provisioning process while 52% of developers were unsatisfied or only somewhat satisfied; 94% of platform teams and 89% of developers said a self-service workflow or portal would be valuable. [vendor] — [Rafay press release](https://rafay.co/press-release/new-research-uncovers-a-developer-experience-gap-for-provisioning-environments-resulting-in-modern-application-deployment-delays/)
- Port's State of Internal Developer Portals: 78% of engineering teams wait a day or more for SRE/DevOps assistance. [vendor] — [Port](https://port.io/state-of-internal-developer-portals)
- Port 2025 report: half of engineers do not strongly trust the data in their central system of record; 90% of developers manually update software metadata at least weekly; only about half of organisations have adopted a portal. [vendor] — [The New Stack](https://thenewstack.io/50-of-engineers-lack-trust-in-the-data-they-rely-on-most/?p=22777570); [Port](https://www.port.io/state-of-internal-developer-portals)
- A 2015 Qualisystems survey found three-quarters of organisations took at least eight hours to deliver infrastructure and 43% took more than a week (old; shows the problem is long-standing). [vendor] — [The Register](https://www.theregister.co.uk/2015/12/16/qualisystems_survey_disses_it_ops/)
- Rackspace case study: a Backstage-based flow cut provisioning from seven days to 30 minutes. [vendor] — [Rackspace](https://www.rackspace.com/?p=8377)
- Perforce/Puppet State of DevOps: Platform Engineering 2026 (820 respondents, self-reported): 73% of mature platform organisations said platform maturity was a critical or significant factor in AI success versus 44% of less mature ones; mature organisations are nearly 2x more likely to run AI workflows autonomously. [vendor] — [Perforce press release](https://www.perforce.com/press-releases/state-of-platform-engineering-2026)
- State of Platform Engineering Vol. 4 (platformengineering.org, published around January 2026, 518 engineers): 55.9% of companies run more than one internal developer platform; the report defines an "infrastructure self-service rate" (share of requests resolved without a ticket). [secondary] — [Cloudmagazin](https://www.cloudmagazin.com/en/2026/03/01/platform-engineering-2026-why-80-of-companies-are-adopting-internal-developer-pl/); [report page](https://platformengineering.org/reports/state-of-platform-engineering-volume-4)
- Octopus *Future of Platform Engineering* 2026 (379 practitioners): struggling teams most often cite lack of clear strategy, ahead of technical complexity. [vendor] — [Octopus](https://octopus.com/blog/future-of-platform-engineering)
- Gartner forecast (widely quoted): by 2026, 80% of large software engineering organisations will have platform teams, up from 45% in 2022. [secondary] — [Roadie](https://roadie.io/blog/platform-engineering-in-2026-why-diy-is-dead/)
- Gartner 2025 Market Guide for Internal Developer Portals (31 Mar 2025): by 2028, 85% of organisations with platform teams will provide internal developer portals, up from 60% in 2025. [vendor quoting Gartner] — [Cortex](https://www.cortex.io/post/cortex-recognized-again-as-a-representative-vendor-in-the-2025-gartner-market-guide-for-internal-developer-portals); [ComputerWeekly](https://www.computerweekly.com/feature/How-to-make-developer-self-service-succeed)
- Firefly State of IaC 2025: 89% of organisations use IaC but only about 6% have fully codified their cloud (another Firefly post says 13%; the two figures conflict); under one-third continuously monitor drift; up to 20% cannot detect drift; 61% are retrofitting legacy infrastructure piece by piece. [vendor] — [Firefly report](https://www.firefly.ai/state-of-iac-2025); [The New Stack](https://thenewstack.io/the-maturing-state-of-infrastructure-as-code-in-2025/)
- Stack Overflow Developer Survey 2025: Terraform 51.8% admired, 15.7% desired; used by 17.8% of all respondents. [snippet] — [Stack Overflow 2025](https://survey.stackoverflow.co/2025/technology/); usage figure [secondary] — [commandlinux](https://commandlinux.com/statistics/terraform-vs-ansible-vs-pulumi-usage/)
- Stack Overflow 2026 survey coverage: Terraform 18.3% usage, Ansible 12%, OpenTofu 3.6%, Pulumi 2%; OpenTofu admired 61.1% versus Terraform 45.7%. [secondary] — [Virtualization Review](https://virtualizationreview.com/articles/2026/10/06/stack-overflow-survey-aws-leads-cloud-usage-azure-and-google-nearly-tied.aspx)

### Inferences
- Roughly one in five developers touch Terraform at all (Stack Overflow usage ~18%), so the large majority of developers get infrastructure through someone else's Terraform. This is the closest available proxy for "who writes IaC themselves".
- Terraform's "admired" score fell from 51.8% (2025) to 45.7% (2026, secondary) while OpenTofu scored higher, suggesting dissatisfaction is with the vendor and ergonomics as much as with the model.
- The gap between "90% have a platform" and "57% still wait on a ticket" (different surveys and years, so not strictly comparable) suggests that having a platform does not mean self-service works.
- DORA 2024's finding that platforms improved productivity but reduced throughput and stability is the strongest independent caution: an extra layer can slow delivery.

### Gaps
- No survey found gives the share of application developers who author IaC themselves versus rely on a platform team.
- No independent (non-vendor) 2025–2026 figure for median wait time for infrastructure. The Rafay (2023) and Port figures are vendor-run.
- The Vol. 4 "infrastructure self-service rate" result could not be retrieved; the full report needs to be read.
- No DORA 2026 report findings were found in search; unclear whether it has been published.
- Humanitec's own benchmarking studies were not surfaced in this run.

## 2. Internal developer platforms and portals: how each exposes infrastructure, and what sits underneath

### Takeaway
Almost every product is a front end (form, catalog, workload spec, canvas or CLI) over Terraform/OpenTofu, CloudFormation, Pulumi or Crossplane; none found here replaces the underlying engine or state model. The category is unstable: AWS Proton reached end of support on 7 October 2026 and Heroku went into sustaining engineering in February 2026.

### Cited Findings

**Portals (catalog and scaffolding; do not provision by themselves)**
- Backstage: Spotify reached 99% internal adoption, but Helen Greul (Spotify's head of engineering for Backstage) told The New Stack many adopters stall at around 10%. [secondary] — [dev.to](https://dev.to/danielwe/is-backstage-worth-it-the-real-question-is-whether-anyone-will-use-it-cni); Cortex cites 9% average external adoption [vendor, competitor] — [Cortex](https://www.cortex.io/post/break-up-with-backstage-without-losing-what-you-built)
- Backstage running cost: Cortex says organisations dedicate 3–15 full-time engineers to a Backstage instance; Atlassian estimates 4 full-stack engineers, roughly USD 1 million a year plus infrastructure. Both are competitors. [vendor] — [Cortex](https://www.cortex.io/post/the-ultimate-guide-to-running-spotify-backstage); [Atlassian](https://www.atlassian.com/software/compass/comparison/compass-vs-backstage)
- Spotify itself is reported to have run its portal with four full-time engineers for about 1,600 engineers. [secondary] — [dev.to](https://dev.to/jianreis/backstage-how-much-does-it-really-cost-31n5)
- One TCO estimate: 10 custom Backstage plugins cost 20–50 engineer-days a year in upgrade testing alone. [secondary] — [dev.to](https://dev.to/riya_mittal_cdd264250ad45/backstage-is-not-free-the-real-tco-of-building-vs-buying-an-internal-developer-platform-5ce)
- Spotify Portal is a fully managed Backstage-as-a-service for enterprises. [vendor] — [Spotify](https://backstage.spotify.com/discover/blog/backstage-as-a-service-spotify-portal)
- Port: per-seat SaaS portal with self-service actions; pricing in section 6. [vendor] — [Port pricing](https://port.io/pricing)
- Cortex and OpsLevel: commercial portals, quote-based pricing. [secondary] — [OpsLevel](https://www.opslevel.com/resources/port-vs-cortex-whats-the-best-internal-developer-portal)

**Orchestrators and application-centric models**
- Humanitec Platform Orchestrator: reads a Score workload file, works out which resources the application needs and generates the configuration to deploy it, in a "Read, Match, Create, Deploy" pattern. [vendor] — [Humanitec docs](https://developer.humanitec.com/platform-orchestrator/overview)
- Score began as Humanitec's workload spec and is now a CNCF sandbox project; the separate score-humanitec CLI is deprecated because the Humanitec CLI supports Score natively. [snippet] — [Thoughtworks Radar](https://www.thoughtworks.com/radar/languages-and-frameworks/score); [ecosyste.ms](https://awesome.ecosyste.ms/projects/github.com%2Fscore-spec%2Fscore-humanitec)
- Radius (Microsoft, open-sourced Oct 2023, CNCF sandbox 2024): Resource Types are the contract between developers and the platform; Recipes implement them using Bicep or Terraform, and one Resource Type can have different Recipes per Environment. [snippet] — [Radius docs](https://docs.radapp.io/concepts/); [review](https://devopsboys.com/blog/radius-application-platform-kubernetes-review-2026)
- A May 2026 Radius design note proposes about 30 application-oriented resource types (databases, caches, messaging, storage); Recipe Packs were still under development. Proposal status, not confirmed shipped. [snippet] — [radius-project design notes](https://github.com/radius-project/design-notes/pull/109.diff); [resource-types-contrib](https://pkg.go.dev/github.com/radius-project/resource-types-contrib)
- Kratix (Syntasso, open source): platform teams publish "Promises"; in a CNCF walkthrough a developer fills in a Backstage form for an S3 bucket and Kratix workflows generate the Terraform, so the developer never touches Terraform. [snippet] — [CNCF blog, Aug 2025](https://cncf.io/blog/2025/08/08/from-terraform-modules-to-platform-services-simplify-infrastructure-management-with-the-kratix-cli); [GitHub](https://github.com/syntasso/kratix)
- Crossplane / Upbound: CNCF project for building control planes; platform teams compose cloud resources into self-service APIs. Crossplane v2 (2025) made composite and managed resources namespaced and removed the need for claims; AWS was fully supported at launch with other providers catching up. [snippet] — [Crossplane docs](https://docs.crossplane.io/v2.0/whats-new/); [InfoQ](https://www.infoq.com/news/2025/08/crossplane-applications-v2); [Upbound](https://upbound.io/platform)
- Massdriver: ops teams package Terraform/OpenTofu/Bicep into "bundles" with policy; developers provision from a visual diagram without writing pipelines or YAML. Reviewers note a learning curve in converting modules to bundles. [vendor/secondary] — [toolradar](https://toolradar.com/tools/massdriver); [HN launch](https://news.ycombinator.com/item?id=43129301)
- Nuon: "bring your own cloud" platform for SaaS vendors to deploy into customers' cloud accounts; raised $16.5M at stealth exit (Dec 2024); ships Terraform modules and a Terraform provider. [snippet] — [TechCrunch](https://techcrunch.com/2024/12/17/nuon-helps-companies-deploy-their-software-into-their-customers-cloud-accounts); [PR Newswire](https://prnewswire.com/news-releases/nuon-exits-stealth-with-16-5-million-to-enable-bring-your-own-cloud-byoc-for-everyone-302333264.html); [GitHub](https://github.com/orgs/nuonco/repositories)

**PaaS on your own cloud account**
- Porter: creates a Kubernetes cluster (EKS/GKE/AKS) in the customer's account and deploys from a porter.yaml. [secondary] — [dev.to](https://dev.to/hidde_40baba52ffafe2089fb/6-byoc-cloud-platforms-that-deploy-to-your-own-aws-or-gcp-account-2026-mfa)
- Qovery: now describes itself as an "Agentic DevOps platform", never hosts customer apps. [vendor] — [Qovery](https://www.qovery.com/blog/paas-platforms-like-heroku-compared)
- Northflank: BYOC on AWS, GCP, Azure, Oracle, Civo and CoreWeave plus its own managed cloud. [vendor] — [Northflank](https://northflank.com/blog/best-options-for-byoc-in-cloud-computing)
- Heroku announced a move to "sustaining engineering" on 6 Feb 2026 (stability, security, reliability; reported as no new features and no new Enterprise contracts for new customers). [snippet] — [Simon Willison](https://simonwillison.net/2026/Feb/6/an-update-on-heroku/); [dev.to/DeployHQ](https://dev.to/deployhq/heroku-enters-sustaining-engineering-mode-what-it-means-and-when-to-consider-alternatives-2kb5)

**IaC management platforms with self-service**
- Spacelift Blueprints: YAML templates that create stacks, with ServiceNow and Backstage integration; a newer "Templates" feature (changelog Feb 2026) gives form-based deployment for non-experts. [vendor] — [Spacelift blueprints](https://spacelift.io/blog/introducing-spacelift-blueprints); [Spacelift templates](https://spacelift.io/blog/introducing-spacelift-templates); [changelog](https://feedback.spacelift.io/changelog/introducing-a-new-level-of-self-service-now-in-spacelift)
- env0: DevOps team authors a template, downstream teams self-serve it within guardrails. [secondary] — [Medium](https://medium.com/@elliotgraebert/6e0a3a0a5482)
- HCP Terraform no-code provisioning is tied to Terraform modules and a fixed workflow (competitor's description). [vendor, competitor] — [Spacelift](https://spacelift.io/blog/env-zero-vs-terraform-cloud)

**AWS**
- AWS Proton: deprecation announced 7 Oct 2025, end of support 7 Oct 2026; console and Proton resources no longer accessible and data deleted after that date; deployed CloudFormation stacks keep running. [snippet, primary AWS docs] — [AWS Proton deprecation guide](https://docs.aws.amazon.com/proton/latest/userguide/proton-end-of-support.html); [AWS sunset list](https://docs.aws.amazon.com/general/latest/gr/sunset_services.html)
- A third-party migration guide for Proton users recommends "raw Terraform + CI/CD pipelines" among the options. [secondary] — [dev.to](https://dev.to/dspv/aws-proton-is-deprecated-what-ecs-teams-should-do-before-october-7-h9d)

### Inferences
- The universal pattern is two personas: a platform engineer authors a template/bundle/recipe/promise/composition in existing IaC, and a developer consumes it through a form, a short spec or a canvas. No product found removes the platform engineer's need to write Terraform or equivalent; they only hide it from the developer.
- State stays in the underlying engine (Terraform state, CloudFormation stacks, Kubernetes etcd for Crossplane). The portal or orchestrator typically holds a second, partial record, which matches Port's finding that half of engineers do not trust their system of record. An authoritative state record is a real gap.
- Proton's shutdown strands template investments while leaving the CloudFormation stacks running; a replacement product should plan for "what happens to my infrastructure if you disappear".
- Backstage's 99% versus ~10% adoption gap is the best-known evidence that a portal alone does not deliver self-service.

### Gaps
- AWS Service Catalog: no current findings surfaced on its adoption or developer experience.
- HCP Terraform Stacks and HCP Waypoint: nothing surfaced.
- Humanitec's corporate status in 2026 (funding, any acquisition) was not found; a July 2026 profile mentioned no sale.
- No verified market-share numbers for any of these products; Backstage's share in Vol. 4 was not retrieved.
- Upbound and Kratix developer workflows are described only by vendors or their walkthroughs.

## 3. What level of abstraction succeeds?

### Takeaway
The evidence is anecdotal but consistent: platforms fail from being built as infrastructure projects without product discipline, and from abstractions that either hide too much (developers hit a wall and must dig through layers) or do not fit real workflows. The application-centric model ("declare what you need, the platform resolves it per environment") is where Score, Radius and Kratix converge, while the "infer infrastructure from code" category largely failed commercially.

### Cited Findings
- The New Stack "Infrastructure From Code: What Went Wrong" says many infrastructure-from-code companies went out of business or stopped development (Wing, Klotho named), others pivoted or went into maintenance, and only Nitric and Encore "seem to be still thriving". Date not confirmed from snippet. [snippet] — [The New Stack](https://thenewstack.io/infrastructure-from-code-what-went-wrong/)
- Encore (vendor) describes its model as inferring infrastructure from application code and provisioning the managed service, networking, IAM and secrets. Nitric lets developers declare APIs, buckets, queues and topics in SDKs and deploys through providers that generate Pulumi or Terraform. [vendor] — [Encore](https://encore.dev/articles/infrastructure-from-code)
- SST runs on Pulumi and keeps state in Pulumi's format (it moved from AWS CDK). [vendor] — [Pulumi blog](https://www.pulumi.com/blog/aws-cdk-vs-pulumi-why-sst-switched/); [Encore comparison](https://encore.dev/articles/encore-vs-terraform-cdk-pulumi-sst)
- Post-mortem: "We spent $400K building an internal platform, developers still won't use it" attributes the failure to treating it as an infrastructure project staffed entirely by infrastructure engineers. Single anonymous forum account. [secondary] — [tianpan.co forum](https://tianpan.co/forum/t/we-spent-400k-building-an-internal-platform-developers-still-wont-use-it-the-post-mortem-nobody-wants-to-share/2630)
- Post-mortem: a Backstage portal took nine months to build and was used enthusiastically for about two weeks before usage dropped to nearly zero. [secondary] — [tianpan.co forum](https://tianpan.co/forum/t/we-spent-9-months-building-our-backstage-portal-developers-used-it-for-2-weeks-heres-what-we-learned/3155)
- Post-mortem: 140 engineers logged in during month one; 80% stopped using the platform after three months. [secondary] — [HackerNoon](https://hackernoon.com/we-built-an-internal-developer-platform-80percent-of-devs-stopped-using-it-after-three-months)
- Gruntwork's failure-mode documentation lists violating "your developer platform is a product" as a core failure. [vendor] — [Gruntwork docs](https://docs.gruntwork.io/2.0/way/principles/failure-modes)
- CNCF-republished analysis gives an example of a platform that failed because it ignored the multi-cloud environments development teams actually used. [secondary] — [CNCF blog, Mar 2024](https://www.cncf.io/blog/2024/03/08/how-to-fail-at-platform-engineering/)
- Practitioner discussion: some users always need to go below the abstraction, and "the wrong abstraction is far worse than none"; platform layers should add only one or two layers over what users already must know. [secondary] — [platformengineering.org community](https://community.platformengineering.org/t/16366293/today-i-had-an-interesting-discussion-about-abstraction-and-); [The New Stack](https://thenewstack.io/tackling-the-fears-and-risks-of-cloud-abstractions/)
- Critique of PaaS-style promises: when something goes wrong, developers still dig through the hidden layers. [secondary] — [dev.to](https://dev.to/panasenco/how-complex-tech-stacks-make-organizations-unproductive-225)
- Radius and Score both separate the developer's declaration (resource type / workload spec) from the per-environment implementation (recipe / orchestrator matching). [snippet] — [Radius docs](https://docs.radapp.io/concepts/); [Humanitec docs](https://developer.humanitec.com/platform-orchestrator/overview)
- An "80% of internal developer platforms fail" figure circulates, attributed to platformengineering.org; not verified at source. [secondary, unverified] — [dev.to](https://dev.to/itzdaninja/why-most-internal-developer-platforms-fail-and-what-to-do-about-it-pd7)

### Inferences
- The surviving pattern is "declared intent resolved per environment" with an explicit, inspectable implementation underneath. The failed pattern is "magic inference" where the developer cannot see or override what was provisioned. A replacement should make the resolved low-level resources visible and overridable, not hidden.
- An escape hatch to native resources is not optional: the recurring failure is developers outgrowing the abstraction, and Proton and Heroku show that a platform's lifetime can be shorter than the infrastructure it created.
- Because infrastructure-from-code startups mostly died while template-over-Terraform products survived, buyers appear to prefer keeping an established engine underneath. A full Terraform replacement must overcome that preference, most plausibly by importing existing state and resources.

### Gaps
- No rigorous study quantifies abstraction-level success or failure; all post-mortems are single anonymous or semi-anonymous accounts.
- No named, attributable post-mortem from a well-known company was surfaced in this run.
- The date and full argument of the New Stack infrastructure-from-code article could not be read.

## 4. Governance and guardrails needed for self-service

### Takeaway
Self-service without lifecycle control produces waste and drift: about 29% of cloud spend is reported wasted, organisations take about a month to find idle or orphaned resources, and fewer than a third monitor drift continuously. Policy as code is well established as a practice, but the adoption data found is old or academic.

### Cited Findings
- Flexera 2026 State of the Cloud (753 respondents): estimated wasted cloud spend 29%. [secondary] — [byteiota](https://byteiota.com/cloud-waste-hits-47-240b-lost-on-idle-resources/); [Flexera](https://www.flexera.com/blog/finops/flexera-2026-state-of-the-cloud-report-the-convergence-of-cloud-and-value/)
- Harness survey: organisations take on average 31 days to identify and eliminate cloud waste such as idle, orphaned or unused resources; the same research projected USD 44.5 billion of needless cloud spend in 2025, attributed partly to a disconnect between FinOps and engineering. [vendor] — [ITPro](https://www.itpro.com/cloud/cloud-computing/enterprises-are-set-to-waste-usd44-5-billion-on-needless-cloud-spending-this-year-the-growing-disconnect-between-finops-and-engineering-teams-is-a-key-factor)
- Non-production environments are about 27% of cloud infrastructure spend at the average organisation (attributed to Flexera); PoC and staging environments sit idle 88% of the billed week (attributed to Zop.dev, unverified). [secondary] — [dev.to](https://dev.to/alfatehmustafa/the-poc-environment-nobody-kills-2m2h)
- Orphaned resources are typically left by CI/CD pipelines, temporary testing or incomplete deprovisioning and are hard to trace without lifecycle tracking and tag enforcement. [vendor] — [Quali whitepaper](https://www.quali.com/wp-content/uploads/2026/03/cloud_waste_whitepaper.html)
- Firefly 2025: under one-third of organisations continuously monitor drift; up to 20% cannot detect it. [vendor] — [Firefly](https://www.firefly.ai/state-of-iac-2025)
- Styra 2023 report: only 30% of organisations used policy as code in a significant capacity. [vendor, dated] — [InfoQ](https://www.infoq.com:443/news/2023/12/styra-policy-as-code-report/)
- MSR 2026 paper (Opdebeeck et al.): dataset of 10,000+ policy-as-code files across OPA, Kyverno and Sentinel in open-source repositories; PaC is used across all development stages and often co-occurs with IaC tools. [snippet, academic] — [arXiv 2601.05555](https://arxiv.org/html/2601.05555v1)
- Massdriver's HN launch pitch: Terraform variable and input checks "don't catch errors until it's too late", motivating validation at request time. [vendor] — [Hacker News](https://news.ycombinator.com/item?id=43129301)
- A February 2026 incident in which an AI agent ran `terraform destroy` against production is reported in a single secondary roundup; not independently verified. [secondary, unverified] — [dev.to](https://dev.to/grove_chatforest/infrastructure-as-code-mcp-servers-terraform-pulumi-aws-opentofu-spacelift-3151)
- Qovery was advertising a webinar titled "Agents in production: who gives the agent production access?" (December 2026), indicating agent permissioning is a live governance topic. [vendor] — [Qovery](https://www.qovery.com/alternatives/northflank)
- DORA 2025: the platform capability most tied to good experience is clear feedback on the outcome of tasks. [snippet] — [dora.dev](https://dora.dev/capabilities/platform-engineering/)

### Inferences
- The guardrail set a replacement must ship with, based on where current tools hurt: every resource has an owner and expiry at creation (addresses orphans and the 31-day detection lag); cost shown before approval; policy evaluated at request time rather than after a plan; continuous drift detection against the authoritative record; and a full audit trail of who or what (including agents) changed what.
- An authoritative state record directly addresses three measured problems: undetected drift, untraceable orphans, and distrust of the portal's data.
- Agent-driven changes raise the importance of approval gates and scoped permissions for destructive operations.

### Gaps
- No 2025–2026 survey found on adoption rates of OPA, Sentinel, Cedar, Checkov, AWS SCPs or Control Tower. OPA's 2025 community survey exists ([openpolicyagent.org](https://openpolicyagent.org/survey/2025)) but its results were not retrieved.
- Nothing surfaced on Infracost adoption, FinOps Foundation data on pre-deployment cost checks, approval-workflow practice, RBAC models, environment promotion or secret rotation.
- No data on the share of untagged resources or on orphans specifically from preview environments.

## 5. Multi-cloud reality

### Takeaway
Most organisations use several clouds (Flexera 2026: 88%), but this is largely accidental rather than the same workload running across providers, and portability is rarely achieved in practice. No survey found measures developers' preference for cloud-neutral abstractions versus native services.

### Cited Findings
- Flexera 2026: multi-cloud use at 88%, up two points; hybrid at 73%, up three points. [snippet] — [Flexera German press release](https://www.flexera.com/about-us/press-center/cloud-entwickelt-sich-vom-kostenfaktor-zum-werttreiber); [Flexera blog](https://www.flexera.com/blog/finops/flexera-2026-state-of-the-cloud-report-the-convergence-of-cloud-and-value/)
- Flexera says multi-cloud growth is "often driven by mergers, SaaS sprawl and decentralized teams rather than deliberate strategy". [snippet] — [Flexera](https://flexera.com/blog/finops/the-new-era-of-cloud-what-2026-data-tells-us-about-spend-scale-and-strategy)
- Leaseweb survey: 89% of businesses could not move critical workloads off their primary provider within three weeks. [vendor] — [Petri](https://petri.com/organizations-cannot-quickly-exit-cloud-provider/)
- Techstrong/Akamai research: 96% of organisations see value in workload portability but 71% have not achieved it. [vendor] — [Akamai](https://www.akamai.com/resources/white-paper/cloud-workload-portability-techstrong)
- Google Cloud/ESG survey (350 IT professionals): most deploy applications across two or more IaaS providers; 81% face application and data portability challenges; 39% cite AI/ML workloads as a top reason for using a secondary provider. [vendor] — [Google Cloud](https://cloud.google.com/blog/transform/multicloud-trends-esg-research-strategic-value-eliminate-complexity)
- 80% agree moving a workload to a new cloud is costly and time-consuming (2022 survey). [secondary, dated] — [VentureBeat](https://venturebeat.com/2022/02/02/report-83-of-it-leaders-say-a-hybrid-multicloud-is-the-ideal-operating-model/)
- Stack Overflow 2026: AWS leads cloud usage with Azure and Google nearly tied. [secondary] — [Virtualization Review](https://virtualizationreview.com/articles/2026/10/06/stack-overflow-survey-aws-leads-cloud-usage-azure-and-google-nearly-tied.aspx)
- Crossplane v2 launched with full namespaced support for AWS first, other clouds following. [snippet] — [Crossplane docs](https://docs.crossplane.io/v2.0/whats-new/)

### Inferences
- "Multi-cloud" in surveys means an organisation holds accounts with several providers; secondary clouds are chosen for specific native services (for example AI/ML). That argues against a lowest-common-denominator abstraction and for a model with a common core (database, queue, bucket, service) plus first-class access to each cloud's native services.
- A replacement can reasonably launch on one cloud (AWS first, as Crossplane v2 did) provided the organisational model (ownership, policy, state record) spans accounts and providers, because the organisation-level multi-cloud need is inventory and governance rather than workload portability.

### Gaps
- No figure found for the share of organisations that run the same workload across AWS, Azure and GCP.
- No survey found on developer preference for cloud-neutral abstraction versus native services.
- HashiCorp's State of Cloud Strategy survey was not surfaced.

## 6. Buyer and budget

### Takeaway
The buyer is the platform engineering team, typically on a budget under USD 1 million a year; portals cost roughly USD 25–70 per developer per month and orchestration or BYOC platforms are priced as platform fees or on compute. Typical staffing benchmarks run from one platform engineer per 15–20 developers to one per 50.

### Cited Findings
- State of Platform Engineering Vol. 4: 47.4% of platform initiatives operate on an annual budget of USD 0–1 million; average platform engineer salaries fell in both North America and Europe versus the previous year. [snippet] — [platformengineering.org](https://platformengineering.org/blog/announcing-the-state-of-platform-engineering-vol-4)
- The Register's summary of the report: success depends on measuring and proving value, not team size or budget. [snippet] — [The Register, 11 Feb 2026](https://www.theregister.com/2026/02/11/metrics_that_matter_platform/)
- DX DevProd headcount benchmarks (Q1 2026): about one developer-productivity engineer per 17 developers at the high end and one per 50 at the low end; DX says not to use it as a quota. [snippet] — [DX](https://getdx.com/blog/devprod-headcount-benchmarks-q1-2026/)
- Worked examples in practitioner guides: 50 developers → 3–4 platform engineers; 200 developers → 10–15 (about 1:15). [secondary] — [dev.to](https://dev.to/datanestdigital/platform-team-playbook-team-scaling-guide-772)
- Counter-view: there is no correct ratio; platform effort scales with complexity, not headcount. [secondary] — [Kubewright](https://kubewright.pages.dev/blog/platform-team-sizing)
- Port pricing: free tier; paid from about USD 30 per seat per month; Standard reported at USD 40 and elsewhere USD 48; platform fee plus per-seat. [vendor/secondary, conflicting] — [Port](https://port.io/pricing); [toolradar](https://toolradar.com/tools/port/pricing)
- Cortex: no public rate card; customers reportedly quoted about USD 69 per user per month, and a commissioned TEI study averaged USD 65 (both reported by competitor OpsLevel); another tracker says from about USD 25. [vendor, competitor/secondary] — [OpsLevel](https://www.opslevel.com/resources/port-vs-cortex-whats-the-best-internal-developer-portal); [toolradar](https://toolradar.com/compare/cortex-vs-port)
- OpsLevel: buyer data shows USD 13,051–60,320 per year. [secondary] — [Vendr](https://www.vendr.com/marketplace/opslevel)
- Humanitec: its pricing page lists a Teams plan at USD 999 per month for up to 15 users; a tracker reports USD 2,199 per month for 5 users and USD 5,499 per month for 50 users. Conflicting. [vendor/secondary] — [Humanitec](https://humanitec.com/pricing); [toolradar](https://toolradar.com/tools/humanitec/pricing)
- Massdriver: listed at USD 499 per month. [secondary] — [toolradar](https://toolradar.com/tools/massdriver)
- Porter: USD 13 per vCPU and USD 6 per GB RAM per month on top of the cloud bill. [secondary] — [dev.to](https://dev.to/hidde_40baba52ffafe2089fb/6-byoc-cloud-platforms-that-deploy-to-your-own-aws-or-gcp-account-2026-mfa)
- Qovery: Starter USD 299 per month, Growth USD 899 per month billed yearly (another Qovery post says from USD 29; conflicting). [vendor] — [Qovery](https://www.qovery.com/blog/heroku-alternatives-predictable-pricing-paas-comparison)
- Northflank BYOC: USD 0.01389 per vCPU-hour and USD 0.00139 per GB-hour. [vendor] — [Northflank](https://northflank.com/blog/northflank-vs-qovery)
- Self-run Backstage: roughly USD 1 million a year for four engineers (Atlassian estimate). [vendor, competitor] — [Atlassian](https://www.atlassian.com/software/compass/comparison/compass-vs-backstage)

### Inferences
- At USD 30–70 per developer per month, a 200-developer company pays roughly USD 72,000–168,000 a year for a portal (arithmetic from the cited per-seat prices), which fits inside the sub-USD 1 million budgets nearly half of platform initiatives report. The main cost in those budgets is platform engineers' salaries, not tooling.
- The economic pitch with most leverage is therefore reducing platform-engineer effort (Backstage's 3–15 engineers; template authoring and upkeep), not undercutting seat prices.
- Three pricing models coexist: per seat (portals), flat platform tiers (Humanitec, Qovery, Massdriver) and compute-based (Porter, Northflank). No dominant model for a state-holding provisioning engine was found.

### Gaps
- No survey data found on who signs the purchase (platform lead versus CTO/VP Engineering) or on reporting lines.
- Vol. 4 team-size tables were not retrieved.
- Pricing for Spacelift, env0, HCP Terraform, Upbound, Spotify Portal and Syntasso Kratix Enterprise was not found.
- Several price points conflict between vendor pages and trackers; all need checking on vendor sites.

## 7. What do developers say they want instead of Terraform/YAML?

### Takeaway
There is no survey that ranks preferred interfaces. Practitioner evidence shows dislike of HCL and of managing low-level resources, while market evidence shows general-purpose-language IaC remains niche (Pulumi about 2% usage) and inference-from-code startups mostly failed; the fastest-moving interface in 2026 is the agent, with every major vendor shipping MCP servers.

### Cited Findings
- Recurring criticism: Terraform forces developers to manage every low-level resource (IAM roles, security-group rules) to connect simple components. [secondary] — [The New Stack](https://thenewstack.io/infrastructure-as-code-in-2024-why-its-still-so-terrible/)
- Blog argument that developers dislike HCL and slow iteration, which is why the work lands on DevOps/SRE. [secondary] — [dabase.com](https://dabase.com/blog/2022/terraform/)
- The New Stack "IaC is too complicated, where's that easy button" reflects the same demand. [snippet, title only] — [The New Stack](https://thenewstack.io/iac-is-too-complicated-wheres-that-easy-button/)
- Opinion piece: platform teams mostly move YAML sprawl into version control; value comes from templates that generate correct configuration. [secondary] — [DZone](https://dzone.com/articles/the-platform-or-the-pile-how-gitops-and-developer)
- Usage: Stack Overflow 2026 shows Terraform 18.3%, OpenTofu 3.6%, Pulumi 2%. In 2024 Pulumi scored 63.4% admired on 1.0% usage. [secondary] — [Virtualization Review](https://virtualizationreview.com/articles/2026/10/06/stack-overflow-survey-aws-leads-cloud-usage-azure-and-google-nearly-tied.aspx); [commandlinux](https://commandlinux.com/statistics/terraform-vs-ansible-vs-pulumi-usage/)
- Infrastructure-from-code: Wing and Klotho stopped; Nitric and Encore described as the survivors. [snippet] — [The New Stack](https://thenewstack.io/infrastructure-from-code-what-went-wrong/)
- Pulumi Neo (announced Sept 2025) is an infrastructure agent for provisioning and operations; it works inside VS Code, Cursor, Claude Code and Windsurf via MCP, and can work on Terraform/HCL with Pulumi Cloud as the state backend. [vendor] — [InfoQ](https://www.infoq.com/news/2025/09/pulumi-neo/); [Pulumi](https://www.pulumi.com/topics/agentic-infrastructure/)
- Pulumi claims LLMs now drive over 20% of infrastructure deployments (on its platform; vendor figure). [vendor] — [Pulumi](https://www.pulumi.com/what-is/what-is-agentic-infrastructure/)
- HashiCorp's terraform-mcp-server is the most-starred IaC MCP server (about 1,300 stars) but is described as registry lookup rather than execution. [secondary] — [dev.to](https://dev.to/grove_chatforest/infrastructure-as-code-mcp-servers-terraform-pulumi-aws-opentofu-spacelift-3151)
- Massdriver exposes a visual canvas; Spacelift and Kratix/Backstage expose forms; Port has launched "AI Builder", described as vibe coding for platform engineering. [vendor] — [toolradar](https://toolradar.com/tools/massdriver); [Spacelift](https://spacelift.io/blog/introducing-spacelift-templates); [Port](https://www.port.io/state-of-internal-developer-portals-2024)
- Perforce/Puppet 2026 frames platform maturity as the precondition for autonomous AI workflows. [vendor] — [Perforce](https://www.perforce.com/press-releases/state-of-platform-engineering-2026)

### Inferences
- "Typed SDK in my own language" is admired but little used (Pulumi's high admired score versus ~2% usage), so a general-purpose-language SDK alone is unlikely to win application developers; they seem to want to not author infrastructure definitions at all.
- The realistic 2026–2027 interface mix is: an agent or chat interface for requests, a CLI and typed API for automation, and a UI for review and approval, all operating on the same authoritative record. The agent trend makes a queryable, trustworthy state model more valuable, since agents need live state to act safely (Pulumi's Context API is evidence vendors see this).
- Vendors are extending agents to manage Terraform itself (Pulumi Neo on HCL), meaning incumbents are positioning as the layer above Terraform rather than replacing it; this is the main competitive framing a replacement will meet.

### Gaps
- No survey found that asks developers to choose between SDK, CLI, UI, agent or inferred infrastructure.
- No Reddit r/devops or r/platformengineering threads were surfaced; the widely discussed Hacker News threads on this theme were not retrieved beyond the Massdriver launch.
- HashiCorp Project Infragraph and System Initiative: nothing surfaced.
- Independent data on how much infrastructure is actually provisioned by agents is absent; the only figure is Pulumi's.
