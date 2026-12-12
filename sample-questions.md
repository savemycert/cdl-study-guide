# CDL Sample Questions with Answers

20 worked practice questions for the **Google Cloud Digital Leader (CDL)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [CDL practice questions](https://www.savemycert.com/practice/gcp-cloud-digital-leader/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide) on SaveMyCert.

## Question 1

*Digital Transformation with Google Cloud*

**A retailer's board keeps hearing that the company should "move to the cloud." Which description of cloud computing is accurate?** Choose one.

- **a.** On-demand access over a network to shared computing resources, paid for as they are used
- **b.** A second company-owned data center that holds backup copies of the retailer's systems
- **c.** A dedicated set of servers rented from a supplier under a fixed multi-year hardware lease
- **d.** Software installed on each employee laptop that copies files to a server over the internet

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ This is the core definition: the provider runs pooled resources, customers draw on them on demand over the network and pay for consumption.
- **b** ❌ A company-owned backup site is still the retailer's own infrastructure; nothing is drawn on demand from a provider.
- **c** ❌ A fixed lease of dedicated servers is traditional hosting: capacity and cost are set in advance rather than drawn on demand.
- **d** ❌ A sync client is one application that uses a network; it does not describe how computing resources are provided and paid for.

**The concept.** Cloud computing is the on-demand delivery of computing resources, such as servers, storage and software, over a network from a provider's shared pool, billed by use.

**Why this is correct.** The defining features are on-demand self-service, network access, shared provider-run resources and pay-for-what-you-use billing. A backup site the company owns, a fixed hardware lease and a laptop sync tool each miss at least one of these: either the company still owns and runs the capacity, or the capacity and price are fixed in advance.

**How to reason it out**

1. Recall the defining traits of cloud: on demand, over a network, shared provider resources, pay as you go.
2. Check who owns and runs the resources in each option.
3. Check whether capacity and cost follow use or are fixed up front.
4. Pick the option that has every trait.

> **Exam tip:** Cloud = provider-run, shared resources you reach over a network, take on demand and pay for as you use them.

</details>

📖 Learn this topic: [Why Cloud Transforms Business: Benefits, Drivers and Google Cloud Differentiators (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/cloud-digital-transformation-google-cloud-benefits/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 2

*Digital Transformation with Google Cloud*

**A CFO is told that after the migration the company will no longer run its own infrastructure. What does infrastructure mean in this statement?** Choose one.

- **a.** The contracts and policies that govern how the company buys services from its IT suppliers
- **b.** The customer and product data that the company collects and stores in its systems
- **c.** The business applications that employees use each day, such as email and payroll
- **d.** The compute, storage and networking resources that the company's applications run on

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Procurement contracts and policies are governance documents, not technical resources that workloads run on.
- **b** ❌ Data is stored on infrastructure, but the data itself is not the compute, storage and networking layer.
- **c** ❌ Email and payroll are applications that run on infrastructure; they are not the infrastructure itself.
- **d** ✅ Infrastructure is the foundation layer: servers, storage and networks, physical or virtual, on which applications run.

**The concept.** In cloud computing, infrastructure means the underlying compute, storage and networking resources, physical or virtual, that applications and data run on.

**Why this is correct.** When a company stops running its own infrastructure, a provider now operates the servers, storage and networks. The company's applications and data still exist and still belong to it; they simply run on the provider's infrastructure. Contracts and policies are governance, not infrastructure.

**How to reason it out**

1. Picture the layers: infrastructure at the bottom, applications and data on top.
2. Match the word to the bottom layer: compute, storage, networking.
3. Eliminate applications, data and governance documents, which sit on or around that layer.

> **Exam tip:** Infrastructure is the compute, storage and networking layer everything else runs on.

</details>

📖 Learn this topic: [Why Cloud Transforms Business: Benefits, Drivers and Google Cloud Differentiators (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/cloud-digital-transformation-google-cloud-benefits/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 3

*Digital Transformation with Google Cloud*

**A bank wants cloud-style self-service and automation for one core system, but the system must run on infrastructure that no other organization shares. Which cloud architecture fits?** Choose one.

- **a.** Hybrid cloud
- **b.** Public cloud
- **c.** Multicloud
- **d.** Private cloud

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Hybrid cloud places part of the estate in a public cloud; the stated system must not run on shared infrastructure at all.
- **b** ❌ Public cloud resources run on the provider's infrastructure alongside other customers, which breaks the requirement that no other organization shares it.
- **c** ❌ Multicloud combines public providers, so the infrastructure is still shared with their other customers.
- **d** ✅ A private cloud gives one organization cloud-style self-service and automation on infrastructure used by that organization alone.

**The concept.** A private cloud is cloud infrastructure and services dedicated to a single organization, run on premises or by a hosting partner.

**Why this is correct.** The deciding requirement is exclusive infrastructure combined with cloud-style operation. Only a private cloud delivers both. Public cloud and multicloud run on shared provider infrastructure, and a hybrid cloud deliberately puts some workloads on that shared infrastructure.

**How to reason it out**

1. Find the hard constraint: no other organization may share the infrastructure.
2. Remove every option that places the system on a public provider.
3. Check that the remaining option still offers cloud-style self-service.
4. Choose the private cloud.

> **Exam tip:** Private cloud = cloud operating model on infrastructure dedicated to one organization.

</details>

📖 Learn this topic: [Cloud Concepts: Hybrid and Multicloud, Regions and Zones, IaaS vs PaaS vs SaaS (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/cdl-cloud-concepts-regions-zones-iaas-paas-saas/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 4

*Digital Transformation with Google Cloud*

**A bank wants an AI system that takes a customer's dispute, looks up the transaction, opens a case and emails the customer, deciding each step itself. What kind of AI is this?** Choose one.

- **a.** A generative chat model
- **b.** An agentic AI system
- **c.** A rule-based workflow bot
- **d.** A predictive ML model

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A generative model drafts content in reply to a prompt, but on its own it does not open cases or send emails.
- **b** ✅ Agentic AI pursues a goal by planning steps and taking actions in other systems with limited human direction, which is exactly what the bank describes.
- **c** ❌ A fixed rule-based bot follows a script written in advance; it does not decide its own steps for each request.
- **d** ❌ A predictive model outputs a forecast or score, such as fraud risk; it does not carry out a sequence of actions.

**The concept.** Agentic AI refers to AI systems that work toward a goal by reasoning, planning a series of steps and using tools or other systems to act, with limited human direction.

**Why this is correct.** The bank's system must decide what to do next, call several systems (transaction lookup, case management, email) and finish the job. That combination of planning and acting is agentic AI. Predictive models score or forecast, generative models produce content, and rule-based bots follow a fixed script.

**How to reason it out**

1. Note what the system must do: decide steps and act in other systems.
2. Ask which kind of AI plans and takes actions toward a goal.
3. Eliminate options that only predict, only generate content, or only follow fixed rules.

> **Exam tip:** Agentic AI plans and acts toward a goal; generative AI produces content when prompted.

</details>

📖 Learn this topic: [Why Cloud Transforms Business: Benefits, Drivers and Google Cloud Differentiators (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/cloud-digital-transformation-google-cloud-benefits/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 5

*Exploring Data Transformation with Google Cloud*

**A retail chain's leaders review sales reports compiled at the end of each month. They want to adjust staffing and promotions while customer demand is still changing. What value of data would help them most?** Choose one.

- **a.** Real-time insights that show customer demand as it changes during the day
- **b.** Governance rules that define who may view the chain's sales figures
- **c.** Historical archives that keep past reports on customer demand for audits
- **d.** Third-party datasets that describe changing consumer spending in general

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Data analysed as it arrives lets leaders see demand while it is still shifting, so they can change staffing and promotions in time rather than a month later.
- **b** ❌ Governance controls access and quality. It is important, but it does not by itself give leaders faster insight into demand.
- **c** ❌ Archived reports support audits and long-term comparison, but they describe last month's demand, which is exactly the delay the leaders want to remove.
- **d** ❌ Broad market data can add context, but it does not show what is happening in this chain's own stores right now.

**The concept.** One core value of data is real-time business insight: acting on what is happening now instead of on a report that arrives after the moment has passed.

**Why this is correct.** The deciding requirement is acting 'while customer demand is still changing'. That needs insight produced as data arrives. Archives and monthly reports are tempting because the chain already has them, but they are backward-looking. Third-party trend data is general rather than specific to the chain, and governance rules protect data without speeding up insight.

**How to reason it out**

1. Find the business need: act during the day, not after the month ends.
2. Ask which kind of insight closes that delay.
3. Recognise that real-time data shows events as they happen.
4. Reject options that are historical, external or about control rather than speed.

> **Exam tip:** When the business must react while events unfold, the value of data is real-time insight.

</details>

📖 Learn this topic: [Data in Digital Transformation: Databases, Lakes, Warehouses and Governance (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/data-transformation-data-lakes-warehouses-governance/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 6

*Exploring Data Transformation with Google Cloud*

**A logistics company stores years of delivery records but uses them only to produce invoices. Leadership asks how the same records could create more value for the business. Which TWO uses describe that value? (Select TWO.)** Choose 2.

- **a.** Spot seasonal trends in delivery volumes to plan fleet capacity in advance
- **b.** Base routing and pricing decisions on measured evidence rather than instinct
- **c.** Archive the records in low-cost storage so old invoices can be reprinted on request
- **d.** Replicate the records to a second region so invoicing keeps working during an outage
- **e.** Rehost the invoicing application on cloud servers to retire old hardware

<details>
<summary>Show answer and explanation</summary>

**Answer: a, b**

- **a** ✅ Finding trends in historical records is a classic way data creates value: the company can plan vehicles and drivers before demand peaks.
- **b** ✅ Using the records to inform strategy is data-driven decision making, which replaces guesswork with evidence about costs and demand.
- **c** ❌ Archiving keeps the records safe and cheap to hold, but reprinting old invoices is the same transactional use the company already has; it produces no new insight.
- **d** ❌ Replication protects availability of the existing invoicing use. It is resilience, not a new way of getting value from what the records contain.
- **e** ❌ Moving the application may lower infrastructure costs, but it is an infrastructure change and does nothing new with the delivery data itself.

**The concept.** Data creates value by revealing trends and by informing strategic decisions, not only by supporting the transaction that produced it.

**Why this is correct.** The question is about what the data can do beyond invoicing. Identifying trends (seasonal volume) and informing strategic decisions (routing and pricing) are both value drawn from analysing the records. Archiving and replicating are tempting because they also handle the records, but they only keep the existing invoicing use cheaper or more reliable. Rehosting the application is an infrastructure change that leaves the data unused.

**How to reason it out**

1. Note that the records are used for one transactional purpose today.
2. Ask which options extract new insight from the same records.
3. Keep trend analysis and evidence-based decision making.
4. Reject options that only store, protect or rehost the existing invoicing use.

> **Exam tip:** Data that only completes transactions is under-used; its larger value comes from trends and better decisions.

</details>

📖 Learn this topic: [Data in Digital Transformation: Databases, Lakes, Warehouses and Governance (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/data-transformation-data-lakes-warehouses-governance/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 7

*Exploring Data Transformation with Google Cloud*

**An accounting team keeps invoices, customers and payments in separate tables linked by customer IDs, and staff write SQL queries that join them. What kind of database is this?** Choose one.

- **a.** A wide-column database
- **b.** A relational database
- **c.** A document database
- **d.** An object storage bucket

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A wide-column store such as Bigtable is a NoSQL model keyed by row for high throughput; it does not join related tables with SQL.
- **b** ✅ Tables with defined columns, linked by keys and queried with SQL joins, are the defining traits of a relational database.
- **c** ❌ A document database stores self-contained documents with flexible fields; it is not organised as linked tables queried with SQL joins.
- **d** ❌ Object storage holds files as objects with metadata. It does not keep rows in linked tables or run SQL joins.

**The concept.** A relational database organises data into tables with a defined schema, links tables through keys, and is queried with Structured Query Language (SQL).

**Why this is correct.** The clues are separate tables, a shared customer ID that links them, and SQL queries that join them. That is the relational model. Document and wide-column databases are non-relational (NoSQL) models with flexible structures, and object storage keeps whole files rather than rows.

**How to reason it out**

1. Spot how the data is organised: tables with fixed columns.
2. Notice the tables are linked by a shared key.
3. Note the query language: SQL joins across tables.
4. Match those traits to the relational model.

> **Exam tip:** Tables + keys + SQL joins = a relational database.

</details>

📖 Learn this topic: [Google Cloud Data Products: Cloud SQL, Spanner, AlloyDB, Bigtable, BigQuery, Firestore and Storage Classes (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/google-cloud-databases-storage-classes-cloud-sql-spanner-bigquery/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 8

*Exploring Data Transformation with Google Cloud*

**A company's sales managers wait several days for analysts to write queries whenever they need a new report. Leaders want managers to explore sales data themselves. Which Google Cloud product supports this?** Choose one.

- **a.** Pub/Sub
- **b.** Dataflow
- **c.** Managed Service for Apache Spark
- **d.** Looker

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Pub/Sub ingests and delivers event messages between systems. It moves data; it is not a reporting or exploration tool for business users.
- **b** ❌ Dataflow processes and transforms data in batch and streaming pipelines. It prepares data but gives managers no interface for exploring it.
- **c** ❌ This service runs Spark and Hadoop processing jobs on managed clusters. It is for data engineers running jobs, not for managers exploring reports.
- **d** ✅ Looker is Google Cloud's business intelligence platform: business users explore curated data, build their own reports and dashboards in a browser, and stop queueing behind analysts.

**The concept.** Looker democratizes data: it lets non-technical users answer their own questions from governed data instead of waiting for an analyst to write each query.

**Why this is correct.** The need is self-service exploration by business users, which is the job of a business intelligence tool. Looker fills that role on Google Cloud. Dataflow, Pub/Sub and Managed Service for Apache Spark are pipeline products: they ingest or process data upstream but offer no exploration interface for managers.

**How to reason it out**

1. Identify who needs the data: business managers, not engineers.
2. Identify the bottleneck: every new question waits for an analyst.
3. Match self-service exploration and reporting to a BI tool.
4. Recognise the other options as data pipeline products.

> **Exam tip:** Business users exploring data themselves without writing queries points to Looker.

</details>

📖 Learn this topic: [Smart Analytics on Google Cloud: Looker, Streaming Analytics, Pub/Sub, Dataflow and Spark (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/looker-bi-streaming-analytics-pubsub-dataflow/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 9

*Innovating with Google Cloud Artificial Intelligence*

**A manager hears colleagues use 'machine learning' and 'artificial intelligence' as if they mean the same thing. How does machine learning relate to artificial intelligence?** Choose one.

- **a.** It is a part of AI in which systems learn patterns from data rather than set rules
- **b.** It is a wider field than AI that also includes robotics and rule-based expert systems
- **c.** It is a separate field from AI that studies past data to produce business reports
- **d.** It is a part of generative AI that is limited to producing new text, images and code

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Machine learning is a subset of AI: rather than being programmed with explicit instructions, a model learns patterns from example data and applies them to new data.
- **b** ❌ The relationship runs the other way. AI is the wider field; robotics and expert systems are other approaches within or beside it, and machine learning sits inside AI.
- **c** ❌ Producing reports from past data is business intelligence. Machine learning is part of AI and builds models that make predictions on new data.
- **d** ❌ Generative AI is itself a kind of machine learning, not the other way round. Many ML models predict or classify and never generate content.

**The concept.** Artificial intelligence is the broad field of systems that perform tasks needing human-like intelligence; machine learning is the subset of AI where systems learn from data.

**Why this is correct.** Machine learning sits inside AI. Its defining trait is learning patterns from data rather than following instructions written by a programmer. The tempting distractors reverse the nesting (ML wider than AI, or ML inside generative AI) or confuse ML with reporting, which is business intelligence.

**How to reason it out**

1. Recall the nesting: AI contains ML, and ML contains generative AI.
2. Identify ML's defining trait: it learns from data.
3. Reject options that reverse the nesting.
4. Reject the option that describes reporting rather than learning.

> **Exam tip:** AI is the field, ML is how many AI systems learn from data, and gen AI is a kind of ML that creates content.

</details>

📖 Learn this topic: [AI, Machine Learning and Generative AI Fundamentals: Business Value, Data Quality and Responsible AI (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/ai-machine-learning-generative-ai-business-value/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 10

*Innovating with Google Cloud Artificial Intelligence*

**A board member asks what artificial intelligence means in its broadest sense. Which description fits?** Choose one.

- **a.** Computer systems that create new text, images or audio in response to a written prompt
- **b.** Computer systems that summarise historical business data in dashboards for decision makers
- **c.** Computer systems that learn from labelled examples to predict a category or a numeric value
- **d.** Computer systems that perform tasks that normally need human intelligence, like reasoning

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ This describes generative AI, a newer subset of machine learning. AI as a whole is much wider.
- **b** ❌ This describes business intelligence. Dashboards report on what happened; they do not perform tasks that need human-like intelligence.
- **c** ❌ This describes supervised machine learning, which is one approach within AI rather than the whole field.
- **d** ✅ This is the broad definition of AI. It covers many techniques, including machine learning, and many tasks, such as reasoning, understanding language and recognising images.

**The concept.** Artificial intelligence is the broad field of building computer systems that can carry out tasks that would normally require human intelligence.

**Why this is correct.** The board member wants the broadest definition, which is AI as a field: machines performing tasks that need human-like intelligence. The other options are real but narrower things: supervised ML (learning from labelled examples), generative AI (creating content) and business intelligence (reporting on data).

**How to reason it out**

1. Notice the stem asks for the broadest sense of AI.
2. Recognise that ML and generative AI are subsets of AI.
3. Recognise that dashboards are business intelligence, not AI.
4. Choose the description that covers the whole field.

> **Exam tip:** When asked for the broadest definition, AI means machines doing tasks that need human-like intelligence.

</details>

📖 Learn this topic: [AI, Machine Learning and Generative AI Fundamentals: Business Value, Data Quality and Responsible AI (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/ai-machine-learning-generative-ai-business-value/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 11

*Innovating with Google Cloud Artificial Intelligence*

**A retailer wants its mobile app to read the text on product labels within two weeks. It has no labeled training photos and no data scientists. Which approach fits best?** Choose one.

- **a.** Write custom training code and run it on GPUs in AI Hypercomputer
- **b.** Tune a foundation model in Agent Studio with its own label examples
- **c.** Call a pre-trained API that already detects text in images
- **d.** Train a custom image model on its own labeled photos with AutoML

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Custom training gives the most control but needs data scientists, labeled data and time — none of which the retailer has.
- **b** ❌ Tuning still needs a set of the retailer's own examples and prompt work; reading label text is a solved task a ready-made API covers.
- **c** ✅ A pre-trained API such as the Cloud Vision API already reads text in images, so the retailer can call it straight away with no training data and no ML expertise.
- **d** ❌ AutoML needs labeled training images, which the retailer does not have, and collecting and labeling them would not fit a two-week deadline.

**The concept.** The fastest, lowest-effort way to add a common AI capability is a pre-trained API, because Google has already trained the model.

**Why this is correct.** Reading text in images is a common task that a pre-trained API already performs. With no training data, no ML staff and a two-week deadline, calling the API is the only option that fits every constraint. AutoML and tuning both need the company's own labeled examples, and custom training also needs expert staff.

**How to reason it out**

1. Notice the constraints: two weeks, no training data, no data scientists.
2. Ask whether the task is common enough that Google has already trained a model for it.
3. Reading text in photos is a standard pre-trained API capability.
4. Reject options that need labeled data or ML skills.

> **Exam tip:** Common task, tight deadline, no ML team: start with a pre-trained API.

</details>

📖 Learn this topic: [Google Cloud AI Offerings for Business Value: Agent Platform, Pre-trained APIs, AI Hypercomputer and BigQuery ML (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/google-cloud-ai-offerings-agent-platform-bigquery-ml/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 12

*Innovating with Google Cloud Artificial Intelligence*

**A marketing team wants software that drafts new product descriptions and campaign images from a short written brief. Which type of AI does this describe?** Choose one.

- **a.** Business intelligence
- **b.** Generative AI
- **c.** Predictive machine learning
- **d.** Rule-based automation

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Business intelligence reports on existing business data through dashboards and reports. It does not create new marketing content.
- **b** ✅ Generative AI creates new content, such as text and images, in response to a prompt. Drafting descriptions and images from a brief is exactly that.
- **c** ❌ Predictive ML estimates an outcome, such as which customers will buy, from past data. It does not produce new descriptions or images.
- **d** ❌ Rule-based automation follows fixed if-then logic written by people. It can fill a template, but it cannot write original copy or produce new images.

**The concept.** Generative AI is a type of AI, built on machine learning, that creates new content such as text, images, audio and code from a prompt.

**Why this is correct.** The deciding detail is that the software must create new descriptions and images. Creating content is what makes AI generative. Predictive ML outputs a prediction, business intelligence outputs reports on existing data, and rule-based automation can only follow fixed logic.

**How to reason it out**

1. Find what the software must output: new text and images.
2. Match creating new content to generative AI.
3. Check that the other options produce predictions, reports or fixed actions.
4. Choose generative AI.

> **Exam tip:** If the output is new content, the technology is generative AI.

</details>

📖 Learn this topic: [AI, Machine Learning and Generative AI Fundamentals: Business Value, Data Quality and Responsible AI (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/ai-machine-learning-generative-ai-business-value/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 13

*Modernize Infrastructure and Applications with Google Cloud*

**A migration lead keeps saying the company will move its 'workloads' to Google Cloud in waves. What does a workload mean in this context?** Choose one.

- **a.** The total amount of computing power the company buys from its provider each month
- **b.** An application or service, with the compute and data it needs, moved as a unit
- **c.** The full list of physical servers in the data center, whatever software they run
- **d.** The project plan that sets the order and target dates of each migration wave

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ That is capacity or consumption, which is measured and billed. A workload is the application being moved, not how much compute is purchased.
- **b** ✅ A workload is a specific application or service together with the resources it uses. Migrations are planned workload by workload, which is why teams group them into waves.
- **c** ❌ A server inventory is an input to discovery, but a workload is defined by the application and what it does, not by the hardware it happens to sit on.
- **d** ❌ The plan sequences workloads into waves; it is not the workload itself. Each wave contains one or more workloads.

**The concept.** A workload is an application or service, plus the compute, storage and data it depends on, treated as one unit in a migration.

**Why this is correct.** Migration programs are organized around workloads: each application and its supporting resources is assessed, given a migration approach and scheduled into a wave. Capacity bought, a server list and the wave plan are all related, but none of them is the workload.

**How to reason it out**

1. Ask what is actually being moved in each migration wave.
2. Recognize that it is an application or service together with its resources.
3. Separate that from billing capacity, hardware lists and plans.

> **Exam tip:** A workload is the application plus what it needs to run; migrations move workloads, not servers.

</details>

📖 Learn this topic: [Cloud Migration Strategies and Compute Terms: Rehost, Replatform, Refactor, Containers, Serverless and Spot VMs (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/cloud-migration-strategies-and-compute-terms/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 14

*Modernize Infrastructure and Applications with Google Cloud*

**Before choosing how to move anything, a retailer wants a full inventory of its applications, how they depend on each other and how much they use, so it can estimate cloud costs. Which migration activity is this?** Choose one.

- **a.** Refactoring each of the applications into cloud microservices
- **b.** Retaining each application in the data center during review
- **c.** Discovery and assessment of the current application estate
- **d.** Rehosting each of the servers onto cloud VMs without changes

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Refactoring changes code during or after a move. It is chosen for some workloads once assessment shows it is worth the effort.
- **b** ❌ Retain is one outcome assessment can recommend for a workload. Keeping everything where it is does not build the inventory or estimate costs.
- **c** ✅ Discovery builds the inventory of applications, dependencies and resource use; assessment uses it to estimate cost and choose an approach for each workload. It comes before any move.
- **d** ❌ Rehosting is a way to move a workload. It happens after assessment has decided which workloads suit it, and it does not produce the inventory.

**The concept.** Discovery and assessment is the first migration phase: inventory workloads, map dependencies and usage, then decide the approach and estimate cost for each.

**Why this is correct.** The retailer is gathering facts about what it runs today so it can decide and budget. That is discovery (find and catalog) and assessment (analyze and decide). Rehost, refactor and retain are approaches that assessment chooses between afterwards.

**How to reason it out**

1. Notice nothing is being moved yet.
2. Identify the work as cataloguing applications, dependencies and usage.
3. Match it to the phase that precedes every migration approach.

> **Exam tip:** Discover and assess first; choose rehost, replatform, refactor, retain or retire afterwards.

</details>

📖 Learn this topic: [Cloud Migration Strategies and Compute Terms: Rehost, Replatform, Refactor, Containers, Serverless and Spot VMs (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/cloud-migration-strategies-and-compute-terms/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 15

*Modernize Infrastructure and Applications with Google Cloud*

**A company must move a legacy Windows Server application to Google Cloud within weeks. It cannot change the code and wants full control of the operating system. Which product fits?** Choose one.

- **a.** Cloud Run functions
- **b.** Cloud Run
- **c.** Compute Engine
- **d.** Google Kubernetes Engine

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Cloud Run functions run small pieces of event-driven code. A whole legacy application cannot move there without being rewritten.
- **b** ❌ Cloud Run runs stateless containers and manages the environment for you. The application would first need to be containerized, and the company would not control the OS.
- **c** ✅ Compute Engine runs virtual machines with the operating system you choose, so the application can move as it is and the company keeps full control of the OS.
- **d** ❌ GKE runs containers on Kubernetes. Packaging a legacy Windows application into containers is a change the company has ruled out for now.

**The concept.** Compute Engine lets organizations create and run virtual machines on Google's infrastructure, which suits applications that must move without code changes.

**Why this is correct.** With no code changes allowed and a need to control the OS, a virtual machine is the natural home. Compute Engine gives that control while Google owns the hardware. Cloud Run, GKE and Cloud Run functions all expect the application to be packaged or rewritten first.

**How to reason it out**

1. Note the constraints: no code changes and full OS control.
2. Recall that only virtual machines give the customer the operating system.
3. Rule out container and function platforms that need packaging or rewriting.
4. Choose Compute Engine.

> **Exam tip:** Need to move an app as it is and control the OS? Compute Engine.

</details>

📖 Learn this topic: [Compute Engine, GKE, Cloud Run and Multicloud Products: Business Value of Google Cloud Infrastructure (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/google-cloud-compute-engine-gke-cloud-run-business-value/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 16

*Modernize Infrastructure and Applications with Google Cloud*

**A board member asks the IT director what an application programming interface (API) is. Which description is accurate?** Choose one.

- **a.** A graphical screen that lets employees request data or actions from a business system
- **b.** A shared database that stores the data that business systems exchange with each other
- **c.** A private network link that carries data between data centers and the cloud
- **d.** A defined set of rules that lets one program request data or actions from another

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A screen used by people is a user interface. An API is used by software, not by employees clicking through screens.
- **b** ❌ A database stores data. An API sits in front of a system and defines how other programs may ask for its data or actions.
- **c** ❌ A network link such as a VPN or Interconnect moves traffic. An API defines the requests and responses that travel over a network.
- **d** ✅ An API is a contract: it states which requests a program may make and what it gets back, so two programs can work together without knowing each other's internals.

**The concept.** An application programming interface (API) is a defined set of rules that lets one piece of software request data or services from another.

**Why this is correct.** The deciding point is that an API is a contract between programs: requests in an agreed format, responses in an agreed format. A user interface serves people, a database stores data, and a network link only carries traffic.

**How to reason it out**

1. Ask who uses the thing: an API is used by software.
2. Recall that an API defines requests and responses.
3. Separate it from screens, databases and network links.
4. Choose the set of rules between programs.

> **Exam tip:** An API is a contract that lets one program ask another for data or actions.

</details>

📖 Learn this topic: [APIs and Apigee: The Business Value of APIs (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/google-cloud-apis-apigee-api-management-business-value/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 17

*Trust and Security with Google Cloud*

**A hospital finds its patient files encrypted overnight, with a note demanding payment before the key to restore them is released. Which threat has hit the hospital?** Choose one.

- **a.** Phishing
- **b.** Cryptomining
- **c.** Ransomware
- **d.** A computer virus

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Phishing tricks people into revealing credentials or opening malicious content. It may be how ransomware gets in, but the attack described is the encryption and ransom demand.
- **b** ❌ Cryptomining malware steals computing power to mine cryptocurrency. It runs up costs but does not lock files or demand a ransom.
- **c** ✅ Ransomware encrypts or locks an organization's data and demands payment for the key, which is exactly what the note describes.
- **d** ❌ A virus is malware that spreads by attaching itself to other files. The defining features here, encrypted data and a payment demand, point to ransomware.

**The concept.** Ransomware is malware that encrypts or locks data and demands payment to restore access; its business impact is downtime, lost data and pressure to pay.

**Why this is correct.** Encrypting the victim's files and demanding money for the key is the signature of ransomware. Phishing is often the delivery route, and a virus is a broad malware type, but neither names the attack the hospital is experiencing. Cryptomining abuses compute rather than holding data hostage.

**How to reason it out**

1. Spot the two clues: files encrypted, and payment demanded for the key.
2. Recall that holding data hostage for payment defines ransomware.
3. Separate the delivery method (phishing) from the attack itself.
4. Choose ransomware.

> **Exam tip:** Data locked and a ransom demanded = ransomware.

</details>

📖 Learn this topic: [Cloud Security Fundamentals: Threats, Shared Responsibility, Zero Trust, Encryption and IAM (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/cloud-security-concepts-threats-encryption-zero-trust-iam/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 18

*Trust and Security with Google Cloud*

**A retailer's leaders ask which measure would most reduce business disruption if ransomware did manage to encrypt the company's production servers. What should the retailer put in place?** Choose one.

- **a.** Regular backups kept separate from production, with tested restores
- **b.** Encryption at rest for the disks attached to the production servers
- **c.** A stricter network firewall placed in front of the production servers
- **d.** Two-step verification for employees who sign in to company email

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Isolated backups that are known to restore let the company rebuild without paying, which limits downtime and data loss after the attack succeeds.
- **b** ❌ Encryption at rest protects data on stolen or discarded disks. Ransomware runs with access to the live system and can still encrypt the files on top, so this does not help recovery.
- **c** ❌ A firewall can reduce how attackers get in, but the question asks about limiting damage once the servers are already encrypted. It does nothing to bring the data back.
- **d** ❌ 2SV makes stolen passwords less useful and helps prevent an attack. Once the servers are encrypted, it does not restore the data or shorten the outage.

**The concept.** Cyber resilience against ransomware depends on being able to recover: backups that the attacker cannot reach and that have been tested to restore.

**Why this is correct.** The stem assumes the attack has already succeeded, so prevention controls (firewall, 2SV) are no longer the answer. Encryption at rest is a common trap: it protects stored data from theft, not from an attacker who is already running on the system. Isolated, tested backups let the business restore service without paying.

**How to reason it out**

1. Note the timing: the servers are already encrypted.
2. Set aside controls that only prevent an attack.
3. Remember encryption at rest does not stop ransomware on a live system.
4. Choose separate, tested backups.

> **Exam tip:** Prevention keeps ransomware out; isolated, tested backups get you back up when it gets in.

</details>

📖 Learn this topic: [Cloud Security Fundamentals: Threats, Shared Responsibility, Zero Trust, Encryption and IAM (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/cloud-security-concepts-threats-encryption-zero-trust-iam/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 19

*Trust and Security with Google Cloud*

**A bank plans to run AI agents on Google Cloud. Its board asks how Google approaches securing AI workloads. Which statement best describes that approach?** Choose one.

- **a.** Protect the data and models, and trust the agents built on top of them
- **b.** Rely on the model's built-in safety filters to protect every layer
- **c.** Protect every layer, from infrastructure and data to models and agents
- **d.** Secure the infrastructure, and leave models and agents to app teams

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Agents need their own controls too: an over-privileged agent can misuse access even when the data and models are protected.
- **b** ❌ Safety filters screen what goes into and comes out of a model. They do not protect the infrastructure, the stored data or what agents are allowed to do.
- **c** ✅ Google's approach is defense in depth across the whole AI stack: infrastructure, data, models, the platform and the agents built on it.
- **d** ❌ Google's approach does not stop at the infrastructure. Data, models, the platform and agents each get their own Google-provided controls.

**The concept.** Google Cloud secures AI with a multilayered approach that covers every layer of the AI stack: infrastructure, data, models, platform and agents.

**Why this is correct.** Defense in depth means no single control is trusted to stop every attack. For AI, Google applies controls at each layer of the stack, so a weakness in one layer is caught by another. The other statements each leave a layer to chance: model filters alone, infrastructure alone, or trusting the agents.

**How to reason it out**

1. Recall the layers of the AI stack: infrastructure, data, models, platform and agents.
2. Recall that defense in depth layers several controls instead of relying on one.
3. Check each statement for a layer it leaves unprotected.
4. Choose the statement that covers every layer.

> **Exam tip:** Google secures AI at every layer of the stack, not at one chosen layer.

</details>

📖 Learn this topic: [Google Cloud Security Products and Defense in Depth: Threat Intelligence, Security Command Center, SecOps, Model Armor and More (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/google-cloud-security-products-defense-in-depth/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

## Question 20

*Scaling with Google Cloud Operations*

**A retailer is moving its data center workloads to Google Cloud. Its finance team asks which of its future IT costs will count as operational expenditure. Which example fits?** Choose one.

- **a.** Monthly charges for the virtual machines the retailer actually uses
- **b.** An up-front payment to build a new on-premises server room
- **c.** A five-year purchase of servers depreciated over their full useful life
- **d.** A one-time purchase of storage arrays sized for future growth

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Paying each month for the resources consumed is an operating expense: it is spent as the service is used, not invested up front in an asset.
- **b** ❌ Building a server room is a capital investment in a long-lived asset, so it is CapEx, not OpEx.
- **c** ❌ Buying servers and depreciating them over years is the classic capital expenditure that moving to the cloud replaces.
- **d** ❌ Buying storage hardware ahead of need is capital spending on an asset, which is what pay-as-you-go cloud storage avoids.

**The concept.** Moving to the cloud shifts IT spending from capital expenditure (buying and depreciating assets up front) to operational expenditure (paying for services as they are consumed).

**Why this is correct.** Operational expenditure is ongoing spending on services as they are used. Cloud resources billed monthly for actual usage fit that definition. Each other option buys or builds a long-lived asset in advance, which is capital expenditure: exactly the up-front investment the cloud's pay-as-you-go model removes.

**How to reason it out**

1. Recall that CapEx buys assets up front and depreciates them over time.
2. Recall that OpEx pays for services as they are consumed.
3. Check each option for an up-front purchase of an asset.
4. Choose the option billed for actual use.

> **Exam tip:** Buying hardware is CapEx; paying for cloud resources as you use them is OpEx.

</details>

📖 Learn this topic: [Controlling Cloud Costs: CapEx vs OpEx, FinOps, Resource Hierarchy, Quotas and Budgets (Cloud Digital Leader)](https://www.savemycert.com/revision/gcp-cloud-digital-leader/google-cloud-cost-control-finops-resource-hierarchy-budgets/?utm_source=github&utm_medium=readme&utm_campaign=cdl-study-guide)

---

[← Back to the CDL study guide](README.md)
