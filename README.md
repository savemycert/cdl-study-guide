# CDL Study Guide: Google Cloud Digital Leader

A free, open study guide for the **Google Cloud Digital Leader (CDL)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full free lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide), where you can read every lesson free, [practice with explained questions](https://www.savemycert.com/practice/gcp-cloud-digital-leader/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide) and [take timed mock exams](https://www.savemycert.com/mocks/gcp-cloud-digital-leader/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide).

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Digital Transformation with Google Cloud](#domain-1-digital-transformation-with-google-cloud)
  - [Domain 2: Exploring Data Transformation with Google Cloud](#domain-2-exploring-data-transformation-with-google-cloud)
  - [Domain 3: Innovating with Google Cloud Artificial Intelligence](#domain-3-innovating-with-google-cloud-artificial-intelligence)
  - [Domain 4: Modernize Infrastructure and Applications with Google Cloud](#domain-4-modernize-infrastructure-and-applications-with-google-cloud)
  - [Domain 5: Trust and Security with Google Cloud](#domain-5-trust-and-security-with-google-cloud)
  - [Domain 6: Scaling with Google Cloud Operations](#domain-6-scaling-with-google-cloud-operations)
- [How to study for CDL](#how-to-study-for-cdl)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | CDL |
| Level | Foundational |
| Questions | 50–60 |
| Time limit | 90 min |
| Passing score | Pass / fail |
| Format | Multiple choice & select |
| Exam fee | $99 |
| Valid for | 3 years |

Exam details change. Always confirm them in the official [Google Cloud Digital Leader certification and exam guide](https://cloud.google.com/learn/certification/cloud-digital-leader) from Google Cloud.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Digital Transformation with Google Cloud](#domain-1-digital-transformation-with-google-cloud) | 18% | 2 |
| 2 | [Exploring Data Transformation with Google Cloud](#domain-2-exploring-data-transformation-with-google-cloud) | 18% | 3 |
| 3 | [Innovating with Google Cloud Artificial Intelligence](#domain-3-innovating-with-google-cloud-artificial-intelligence) | 18% | 2 |
| 4 | [Modernize Infrastructure and Applications with Google Cloud](#domain-4-modernize-infrastructure-and-applications-with-google-cloud) | 18% | 3 |
| 5 | [Trust and Security with Google Cloud](#domain-5-trust-and-security-with-google-cloud) | 18% | 2 |
| 6 | [Scaling with Google Cloud Operations](#domain-6-scaling-with-google-cloud-operations) | 10% | 2 |

That is 6 domains and 14 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

Google publishes these weights as approximate figures (for example "~20%").

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the complete, free lesson.

### Domain 1: Digital Transformation with Google Cloud

**Weight: 18%.** Why cloud drives digital transformation and its core concepts: the benefits and drivers of transformation, Google Cloud's differentiators, cloud architectures (private, hybrid, multicloud), networking basics, regions and zones, and the IaaS/PaaS/SaaS trade-offs. Official (approximate) weighting ~18%.

- [ ] **Explain why and how the cloud is revolutionizing businesses**
  <br>1 (guide launched August 12, 2026). Define the terms: cloud, agentic AI, infrastructure, digital transformation, open source, open standard; Explain the benefits of cloud technology to a business' digital transformation (e.g., scalability, cost-effectiveness, agility, speed, flexibility, enhanced security, global reach and high availability, data-driven insights, strategic value and focus); Describe the primary drivers that compel organizations to pursue digital transformation and the significant challenges they face (i.e., factors that motivate organizations to transform, common hurdles that can affect transformation, implications and risks of not adopting cloud); Recognize some of Google Cloud's top differentiators (e.g., world-leading AI, deep commitment to openness and interoperability, AI Hypercomputer, AI-ready data platform, security, global network).
  - 📖 Lesson: [Why Cloud Transforms Business: Benefits, Drivers and Google Cloud Differentiators (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/cloud-digital-transformation-google-cloud-benefits/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)
  - Must know: Cloud computing has five essential characteristics (NIST): on-demand self-service, broad network access, resource pooling, rapid elasticity and measured service.
  - Must know: Infrastructure is the compute, storage and networking layer that applications run on.
- [ ] **Describe fundamental cloud concepts**
  <br>2 (guide launched August 12, 2026). Identify the corresponding business use case and benefits of various cloud architectures (e.g., private cloud, hybrid cloud, multicloud); Define fundamental networking concepts and describe how Google Cloud's global network infrastructure supports digital transformation (e.g., IP address, domain name service (DNS), basic IP addresses, latency, bandwidth); Describe the components of Google Cloud's network and explain how they work together (e.g., regions, zones, edge locations); Describe the benefits and tradeoffs of different cloud service models: Infrastructure as a Service (IaaS), Platform as a Service (PaaS), and Software as a Service (SaaS).
  - 📖 Lesson: [Cloud Concepts: Hybrid and Multicloud, Regions and Zones, IaaS vs PaaS vs SaaS (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/cdl-cloud-concepts-regions-zones-iaas-paas-saas/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)
  - Must know: Private cloud is the cloud model on dedicated infrastructure: isolation and control, but the organization funds and maintains the hardware and its capacity is capped at what it owns.
  - Must know: Hybrid cloud combines on-premises or private infrastructure with public cloud; multicloud uses two or more public providers. One estate can be both (hybrid multicloud).

### Domain 2: Exploring Data Transformation with Google Cloud

**Weight: 18%.** The value of data and how Google Cloud manages it: databases vs warehouses vs lakes, data types and the data supply chain, governance, choosing among Cloud Storage, Spanner, Cloud SQL, AlloyDB, Bigtable, BigQuery and Firestore, storage classes, and analytics with Looker, Pub/Sub, Dataflow and Managed Service for Apache Spark. Official (approximate) weighting ~18%.

- [ ] **Describe the intrinsic role that data plays in an organization's digital transformation**
  <br>1 (guide launched August 12, 2026). Explain why data is valuable (e.g., generating real-time business insights, identifying trends, informing strategic decision making, fueling AI); Differentiate between databases, data warehouses, and data lakes; Recognize types of data (e.g., first-party, second-party, third-party, structured, unstructured, semi-structured); Describe an organization's data supply chain (e.g., data genesis, data collection, data processing, data storage, data analysis, data activation); Describe the data governance process and why it's important; Explain why openness and interoperability with data management platforms are critical for eliminating data silos and avoiding vendor lock-in.
  - 📖 Lesson: [Data in Digital Transformation: Databases, Lakes, Warehouses and Governance (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/data-transformation-data-lakes-warehouses-governance/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)
  - Must know: Data creates value when it is analysed and acted on: real-time insights, trends, evidence-based strategy and the raw material for AI. Storing or copying data alone adds no new insight.
  - Must know: AI models learn from data, so siloed, incomplete data weakens them. The fix is connecting the data, not adding volume or compute to a fragmented picture.
- [ ] **Determine which Google Cloud data management products are applicable to different business use cases**
  <br>2 (guide launched August 12, 2026). Determine which Google Cloud data management offering is best for each business use case (e.g., Cloud Storage, Spanner, Cloud SQL, AlloyDB, Bigtable, BigQuery, Firestore); Define key data management concepts and terms (e.g., relational, non-relational, object storage, structured query language [SQL], NoSQL); Differentiate between storage classes in Cloud Storage regarding cost and frequency of access (e.g., Standard, Nearline, Coldline, Archive, Autoclass); Describe the ways that an organization can migrate or modernize their current database in the cloud.
  - 📖 Lesson: [Google Cloud Data Products: Cloud SQL, Spanner, AlloyDB, Bigtable, BigQuery, Firestore and Storage Classes (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/google-cloud-databases-storage-classes-cloud-sql-spanner-bigquery/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)
  - Must know: Relational databases use linked tables, SQL and transactions; NoSQL databases use flexible models such as documents or wide-column rows; object storage keeps whole files in buckets.
  - Must know: Files such as images, video and backups go in Cloud Storage, not a database.
- [ ] **Discuss how smart analytics, business intelligence tools, and streaming analytics can add value in different business use cases**
  <br>3 (guide launched August 12, 2026). Describe how Looker democratizes access to data; Recognize the value of analyzing and visualizing data from BigQuery in Looker to create real-time reports, dashboards, and integrating data into workflows; Explain why real-time streaming analytics is critical for modern businesses; Describe the main Google Cloud products that modernize data pipelines (e.g., Pub/Sub, Dataflow, Managed Service for Apache Spark).
  - 📖 Lesson: [Smart Analytics on Google Cloud: Looker, Streaming Analytics, Pub/Sub, Dataflow and Spark (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/looker-bi-streaming-analytics-pubsub-dataflow/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)
  - Must know: Looker democratizes data: business users explore governed data and build reports without writing SQL, within role-based permissions.
  - Must know: Looker's semantic model, written in LookML, defines each metric once, so every report and self-service user gets the same numbers.

### Domain 3: Innovating with Google Cloud Artificial Intelligence

**Weight: 18%.** AI, ML and agentic AI for business value: core definitions, data quality, responsible and explainable AI, choosing Google Cloud AI solutions, Gemini Enterprise Agent Platform, pre-trained APIs, custom models with Agent Studio and AutoML, AI Hypercomputer and BigQuery ML. Official (approximate) weighting ~18%.

- [ ] **Describe fundamental AI and ML concepts and how they create business value**
  <br>1 (guide launched August 12, 2026). Recognize the definition of artificial intelligence (AI), machine learning (ML), generative AI (gen AI), data analytics, and business intelligence; Recognize some of the ways agentic AI is fundamentally reshaping different industries and the way people work (e.g., workforce productivity, customer support, sales experiences, product innovation, operations, research); Recognize the key benefits of Google Cloud's AI offerings (e.g., best infrastructure for AI, AI-ready data cloud, sophisticated 1P models, all-in-one AI developer platform, pre-built AI agents and applications); Identify the business problems that ML can solve, and describe key use cases and the business value that ML provides (e.g., replacing or simplifying rule-based systems, deriving business insights from large datasets [structured and unstructured], scaling business decisions); Explain why high-quality, accurate data is essential for successful AI models and identify the main dimensions of data quality (e.g., completeness, uniqueness, timeliness, validity, accuracy, consistency); Describe the business implications of explainable and responsible AI in AI systems.
  - 📖 Lesson: [AI, Machine Learning and Generative AI Fundamentals: Business Value, Data Quality and Responsible AI (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/ai-machine-learning-generative-ai-business-value/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)
  - Must know: ML is part of AI, and generative AI is part of ML; rule-based expert systems are AI but not ML.
  - Must know: Generative AI creates new content; predictive ML scores or classifies; analytics answers questions; BI reports performance.
- [ ] **Explain how Google Cloud's AI offerings can create business value**
  <br>2 (guide launched August 12, 2026). Describe the strategic considerations that organizations must make when selecting Google Cloud AI solutions (e.g., implementation speed, development effort, potential for business differentiation, technical expertise requirements, choice and flexibility); Describe the functionality of Gemini Enterprise Agent Platform and identify potential business use cases; Match the Google Cloud pre-trained API and foundation model to various business use cases (e.g., Agent Platform API, Vision API, Cloud Translation API, Speech-to-Text API, Gemini); Explain how an organization can build custom models using their own data to create business value (e.g., Agent Studio on Agent Platform, AutoML on Agent Platform); Recognize the core components of Google Cloud's AI Hypercomputer and how organizations benefit by gaining improved performance and efficiency for AI workloads (e.g., GPUs and TPUs, industry-leading software and open standards, cost control with flexible consumption models); Discuss how BigQuery ML lets users create and execute machine learning models in BigQuery by using standard SQL queries and flexibility to experiment with data.
  - 📖 Lesson: [Google Cloud AI Offerings for Business Value: Agent Platform, Pre-trained APIs, AI Hypercomputer and BigQuery ML (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/google-cloud-ai-offerings-agent-platform-bigquery-ml/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)
  - Must know: Choosing an AI solution trades speed, effort and expertise against differentiation: pre-built apps and pre-trained APIs are fastest; custom models on your own data differentiate but need data and skills.
  - Must know: Model Garden gives choice and flexibility: Google, open and partner models on one platform, so teams pick the best model per task and avoid lock-in. The Model Registry versions your own models.

### Domain 4: Modernize Infrastructure and Applications with Google Cloud

**Weight: 18%.** Moving to the cloud and modernizing: migration terms (rehost, replatform, refactor, reimagine), compute terms, Compute Engine, GKE, Cloud Run, hybrid and multicloud products, and the business value of APIs and Apigee. Official (approximate) weighting ~18%.

- [ ] **Describe how Google Cloud helps organizations transition to the cloud**
  <br>1 (guide launched August 12, 2026). Define fundamental cloud migration terms (e.g., workload, discovery and assessment, retire, retain, rehost [lift and shift], replatform [move and improve], refactor; reimagine); Define the fundamental cloud compute terms (e.g., virtual machines (VMs), containerization and containers, applications and microservices, serverless computing, spot VMs, Kubernetes, autoscaling and load balancing, managed services).
  - 📖 Lesson: [Cloud Migration Strategies and Compute Terms: Rehost, Replatform, Refactor, Containers, Serverless and Spot VMs (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/cloud-migration-strategies-and-compute-terms/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)
  - Must know: A workload is an application or service plus the resources it needs; migrations move workloads in waves, not servers.
  - Must know: Discovery and assessment come first: dependencies decide what moves together, usage decides size and cost.
- [ ] **Describe the functionality, business use cases, and business value of Google Cloud's infrastructure offerings**
  <br>2 (guide launched August 12, 2026). Discuss the business value of using Compute Engine to create and run virtual machines on Google's infrastructure; Describe the business value of modern application development (e.g., flexible architectures like microservices, accelerated deployment processes through managed services, cost optimization, enhanced scalability and resilience, improved operational efficiency); Describe the business value of using GKE to deploy and manage containers; Describe the business value of using serverless computing Google Cloud products (e.g., Cloud Run; Cloud Run functions); Recognize the Google Cloud products that are supported on multicloud and hybrid cloud environments (e.g., AlloyDB Omni, BigQuery Omni, GKE Enterprise, Cloud SQL, Looker).
  - 📖 Lesson: [Compute Engine, GKE, Cloud Run and Multicloud Products: Business Value of Google Cloud Infrastructure (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/google-cloud-compute-engine-gke-cloud-run-business-value/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)
  - Must know: Compute Engine gives full OS control and a fast way to move applications unchanged; you still patch what runs inside the VM.
  - Must know: Spot VMs are cheapest but can be reclaimed, so use them only for work that can restart.
- [ ] **Describe the business value of application programming interfaces (APIs)**
  <br>3 (guide launched August 12, 2026). Define application programming interface (API); Describe how organizations can create new business opportunities by exposing and monetizing public-facing APIs; Describe the business value of using Apigee API Management.
  - 📖 Lesson: [APIs and Apigee: The Business Value of APIs (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/google-cloud-apis-apigee-api-management-business-value/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)
  - Must know: An API is a contract between programs: agreed requests and responses, with the provider's internals hidden. Keep the contract stable and the provider can change everything behind it.
  - Must know: One API can serve every channel with the same live data, and a stable API layer lets an old backend be replaced piece by piece while apps keep shipping.

### Domain 5: Trust and Security with Google Cloud

**Weight: 18%.** Cloud security concepts and Google's defense-in-depth approach: threats, the CIA triad, zero trust, encryption states, authentication vs authorization, Google Threat Intelligence, Security Command Center, Google Security Operations, AI security (Model Armor, AI Protection), network and identity controls, and how Google earns trust. Official (approximate) weighting ~18%.

- [ ] **Describe fundamental cloud security concepts**
  <br>1 (guide launched August 12, 2026). Describe relevant cybersecurity threats and business implications (e.g., DDoS, ransomware, cryptomining, malware, viruses, phishing, misconfiguration, unsecured third party systems, physical damage, LLM attacks); Differentiate between cloud security and on-premises security; Describe the importance of control, compliance, confidentiality, integrity, and availability in a cloud security model; Define key security terms and concepts (e.g., data loss prevention, privileged access, least privilege, zero-trust architecture, security by default, security posture, cyber resilience, firewall, encryption, decryption); Explain how encryption safeguards an organization's data in different usage states (e.g., in use, in transit, at rest); Differentiate between authentication, authorization, and auditing (e.g., multi-factor authentication, two-step verification [2SV], IAM); Define the fundamental cloud security operations (SecOps) terms (e.g., security posture, threat intelligence, threat response).
  - 📖 Lesson: [Cloud Security Fundamentals: Threats, Shared Responsibility, Zero Trust, Encryption and IAM (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/cloud-security-concepts-threats-encryption-zero-trust-iam/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)
  - Must know: Name a threat by what it did: data locked for ransom is ransomware, a surprise compute bill is cryptomining, an outage from a traffic flood is DDoS, data exposed by your own settings is misconfiguration.
  - Must know: Malware is the family; a virus is the kind that spreads by infecting files.
- [ ] **Describe the business value of making Google part of an organization's security team with its defense-in-depth, multilayered approach to cloud security**
  <br>2 (guide launched August 12, 2026). Recognize how Google Cloud secures every layer of the AI stack (e.g., infrastructure, data, models, platform, agents); Recognize how Google Threat Intelligence provides organizations with proactive insights into cyber threats and identify the unique sources that power its analysis (e.g., Google's vast global visibility, Mandiant's frontline incident response expertise, VirusTotal's crowd sourced threat detection); Recognize the benefits of Security Command Center to proactively discover, prioritize, and remediate security risks and misconfigurations across the Google Cloud environment; Recognize the benefits of using a unified security operations platform, like Google Security Operations, to ingest telemetry and accelerate threat detection and response; Recognize the benefits of Google's secure-by-design cloud platform (e.g., core infrastructure, proprietary data centers, purpose-built servers and networking, custom security hardware and software); Recognize the functionality, business value, and use cases for Google Cloud's AI-assisted and AI-focused security offerings (e.g., Gemini in Google Security Operations, AI Protection, Model Armor); Recognize the functionality, use cases, and business value of Google's other security offerings (e.g., Cloud VPC, Cloud VPN, Cloud Interconnect, firewalls, Cloud Armor, Cloud Logging, IAM, Sensitive Data Protection, Confidential Computing, Certificate Manager, Identity-Aware Proxy); Describe how Google Cloud earns and maintains customer trust in the cloud (e.g., transparency reports, third-party audits, digital sovereignty, data residency, compliance resource manager).
  - 📖 Lesson: [Google Cloud Security Products and Defense in Depth: Threat Intelligence, Security Command Center, SecOps, Model Armor and More (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/google-cloud-security-products-defense-in-depth/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)
  - Must know: Defense in depth stacks independent layers; Google supplies and runs many of them, from hardware to AI security.
  - Must know: AI security covers every layer: infrastructure, data, models, platform and agents. Prompt screening alone cannot detect poisoned training data.

### Domain 6: Scaling with Google Cloud Operations

**Weight: 10%.** Cost control and modern operations: CapEx to OpEx and TCO, financial governance, the resource hierarchy, quotas, budgets and billing reports, Google Cloud Observability, resilience, the golden signals, and SRE concepts (SLIs, SLOs, SLAs). Official (approximate) weighting ~10%.

- [ ] **Recognize how Google Cloud supports an organization's ability to control their cloud costs**
  <br>1 (guide launched August 12, 2026). Explain how an organization's transition from an on-premises environment to the cloud shifts their capital expenditures (CapEx) to operational expenditures (OpEx), and how that affects their total cost of ownership (TCO); Describe Google-recommended practices for cloud financial governance (e.g., identify who manages cloud costs, Google Cloud's cost management tools); Recognize the role of people, process, and technology in controlling cloud costs; Recognize the components of Google Cloud's resource hierarchy (e.g., resources, projects, folders, organization node) and the benefits (e.g., access control, inheritance and propagation rules, security and compliance, visibility and auditing capabilities); Recognize how to control cloud consumption (e.g., resource quota policies, budget threshold rules, Cloud Billing reports, Dynamic Workload Scheduler, Spot VMs).
  - 📖 Lesson: [Controlling Cloud Costs: CapEx vs OpEx, FinOps, Resource Hierarchy, Quotas and Budgets (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/google-cloud-cost-control-finops-resource-hierarchy-budgets/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)
  - Must know: Cloud turns up-front CapEx into variable OpEx; finance moves from approving purchases to tracking and forecasting spend continuously.
  - Must know: A fair TCO counts facilities, power, cooling, staff and hardware refresh on premises, and sizes cloud resources to real usage rather than peak.
- [ ] **Describe the fundamental concepts of modern operations, reliability, and resilience in the cloud**
  <br>2 (guide launched August 12, 2026). Describe how to modernize operations by using Google Cloud's Observability (e.g., operations suite, Cloud Monitoring, Cloud Logging, Cloud Trace, Cloud Profiler, Error Reporting); Recognize the fundamental cloud operations terms (e.g., operational excellence, reliability, high availability); Recognize how to design resilient infrastructure and processes (e.g., redundancy, replication, scalable infrastructure, backups); Recognize how a system's performance and reliability are measured (e.g., latency, traffic, saturation, errors); Recognize fundamental concepts of DevOps and Site Reliability Engineering (e.g., service level indicators, service level objectives, service level agreements).
  - 📖 Lesson: [Cloud Digital Leader: Modern Operations, Observability, Resilience and SRE](https://www.savemycert.com/revision/gcp-cloud-digital-leader/google-cloud-observability-reliability-sre/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)
  - Must know: Google Cloud Observability (formerly the operations suite) is Google Cloud's managed suite for metrics, logs, traces, profiles and errors.
  - Must know: Cloud Monitoring = metrics, dashboards, alerting policies and uptime checks; Cloud Logging = central, searchable log entries.

## How to study for CDL

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. Every lesson is free on the [CDL revision notes](https://www.savemycert.com/revision/gcp-cloud-digital-leader/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide).
2. **Practice straight after reading.** Answer [CDL practice questions](https://www.savemycert.com/practice/gcp-cloud-digital-leader/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [CDL mock exam](https://www.savemycert.com/mocks/gcp-cloud-digital-leader/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)** under the real time limit. Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [CDL cheat sheet](https://www.savemycert.com/cheat-sheet/gcp-cloud-digital-leader/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked CDL questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Google Cloud Digital Leader certification and exam guide](https://cloud.google.com/learn/certification/cloud-digital-leader): the official source (Google Cloud)
- [CDL certification overview](https://www.savemycert.com/certifications/gcp-cloud-digital-leader/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)
- [CDL revision notes](https://www.savemycert.com/revision/gcp-cloud-digital-leader/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide): every lesson, free to read
- [CDL practice questions](https://www.savemycert.com/practice/gcp-cloud-digital-leader/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide): with an explanation on every option
- [CDL mock exams](https://www.savemycert.com/mocks/gcp-cloud-digital-leader/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide): full-length and timed
- [CDL cheat sheet](https://www.savemycert.com/cheat-sheet/gcp-cloud-digital-leader/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Google Cloud. Google Cloud Digital Leader and CDL are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
