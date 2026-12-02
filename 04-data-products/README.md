![You are here: Decision 4, on line II, what agents know](assets/strip.png)

*You are here: Decision 4, on line II, what agents know.*

# Raw tables or governed data products? Decide what a number means before an agent reports it

*Data platforms now offer agents a way in. My answer: let reports read data that a named owner has defined and checked, take one current record from its own system, open raw data only with that system owner's approval, and check which rules apply on each way in.*

**In this article**

- [What the vendors say, and what they leave out](#what-the-vendors-say-and-what-they-leave-out)
- [Three questions, three paths](#three-questions-three-paths)
- [My position](#my-position)
- [Behind this answer](#behind-this-answer)
- [What this changes for you](#what-this-changes-for-you)
- [Why the business should care](#why-the-business-should-care)
- [Four questions for your board](#four-questions-for-your-board)
- [What no source says](#what-no-source-says)
- [Receipts](#receipts)

Monday at the health network. Priya, the network's administrator, asks her AI assistant, now connected to the **data platform**, where data is stored and queried for analysis, how many appointments each clinic's patients missed last month.

The assistant could answer in seconds from booking tables. But one clinic records a late cancellation as a missed appointment, and the others do not. The figures would look exact, and that clinic could be blamed for a difference in counting.

So before a report reaches a manager, someone has to own what its words mean. Give the assistant a **data product**: data that a named owner has defined, checked and protected.

Funding rather than building? See "Why the business should care".

## What the vendors say, and what they leave out

A **raw table** is data as a system stores it, with no agreed meaning added. A **system of record** holds the official version of a fact.

An agent, an assistant that picks its own next step, can reach a platform through the vendor's own **data agent**, which answers questions from data, or through an **MCP server**, which offers the data as tools over the Model Context Protocol.

- **Databricks** offers MCP servers and says agents answer more accurately from its governed definitions than from raw tables, with no figure on that page. Its preview data agent, search and SQL servers keep data permissions but bypass its gateway's rules. It also learns meaning from dashboards and queries, prefers pages with a named owner, and says that knowledge needs review.
- **Snowflake** runs its MCP server under the caller's role, row and masking policies. Its search service differs: it reads with its owner's rights, so any role that may query it sees all it indexed. It advises against offering a general query tool beside a governed agent, which a client could then bypass. It generates descriptions of business meaning for review, and advises domain teams to own theirs.
- **Microsoft** says analytics and AI should not query the database a system runs on unless its owner approves and sets controls. Its read-only data agent can explore raw data held for analysis with the user's permissions, and can serve outside agents as an MCP server. Some workspace roles already hold data access, and some linked reads pass the item owner's identity, not the user's.
- **Google** calls queries generated from table layouts alone riskier where business rules shape the answer, and keeps queries an agent writes for internal exploration. Its catalogue keeps two conflicting definitions of a measure for data stewards to settle. A table copy can lose its row policies, and prompt instructions typically cannot enforce access.
- **AWS** shows agents that write their own queries, the requests that fetch data from a store, some straight against the databases systems run on. It says the boundary is the permission in the database: an agent that can run commands can go around an MCP server. Without passing identity through, its data agent reaches the warehouse as a project user.
- **Salesforce** keeps raw intake data away from what its AI reads, because it does not yet link related records or carry agreed measures. A **measure** is an agreed way to count, defined once. Its platform's MCP server lets authorised agents change data models and streams as well as query, and its training material says governance never configures itself.
- **SAP** makes data products the main governed way to its data for analysis and for agents. Its policy bars AI agents from calling its interfaces except through paths it endorses.
- **Oracle** and **IBM** offer MCP servers under the platform's access controls and audit. Oracle's newest database also enforces end-user rules for any client that passes the user's identity.
- **Anthropic** lets its analytics agents fall back to raw tables, with the source, freshness and owner stated under the answer. Another of its agents reads only governed data.
- **OpenAI** says its own data agent writes queries over its data warehouse under each user's permissions, guided by written definitions.

Where they agree:

- **Ways in and meaning.** Platform vendors give agents access and present governed meaning as what agents should work from. Parts are preview or only announced.

Where they differ:

- **Raw data.** Salesforce keeps it out of what its AI reads. AWS, Microsoft and Anthropic show controlled ways in, and OpenAI's agent queries warehouse tables. I found no vendor ban on every raw read.
- **Whose rights apply.** On some routes, such as Snowflake's search or Microsoft's linked reads, they are not the person's. SAP combines the person's and the agent's.
- **Where the boundary is.** AWS puts it in database permissions, Google warns against prompt instructions, and Snowflake against a general query tool.

What they leave out, in the passages I used:

- **Small counts.** Their guidance for agents sets no smallest number a report may show, although some platforms offer that control.
- **Shared data.** Salesforce and SAP do not say whether their rules travel with data shared into another platform.
- **Two names on a definition.** I found none that asks both a data owner and a business owner to approve a change.

## Three questions, three paths

Priya's question needs three systems: booking, visits and the directory of clinics.

So the network builds one product on its platform, **clinic operations**, from what the three system teams agree it may take. It carries:

- **Two names.** A **data owner** answers when a number is wrong. A **business owner** in clinic operations answers for what the words mean.
- A **contract**, the written promise of what the data means and how fresh it is. A missed appointment is defined once: booked, not cancelled before a set time, and no visit recorded.
- **A version.** Both owners approve a new meaning, as a new version.
- A **release check**. Duplicates, test entries or a way in that returns too much fail it. The data owner releases the product to assistants only after it passes, and checks again after a change.
- **A classification and access rules.** The product states how sensitive it is, and its rules are enforced where the data is held.

Neither Priya nor her assistant can change a definition. Every clinic is counted the same way, and the answer states the version and how fresh the data is.

Each way in, data agent or MCP server, is tested with the assistant's own identity. Priya's rights and the assistant's together decide what comes back.

Never let an assistant read as a database owner or administrator. Some products skip their **row rules**, which show each reader only permitted rows, for such roles: PostgreSQL, Amazon Redshift and Power BI among them.

One small clinic has one children's specialist, and last week one appointment there was missed. A report line showing 1 tells staff who it was. NIST describes hiding counts below a threshold, and warns that totals and repeated tables can give a hidden number back.

So the product shows "fewer than the minimum" and hides revealing totals. The data owner sets that minimum with a person who protects patients' privacy.

Two other questions take other paths.

- **Sam, the receptionist, asks whether the patient Anna is still booked today.** One current record comes from the booking system's own service, its controlled way to hand out records, under Sam's rights and the assistant's. A platform copy may lag behind.
- **Priya asks a question no product covers.** The assistant says so. A raw table opens only if its system's owner approves: read-only, under the same access rules, with the answer labelled as raw.

## My position

- **Reports and comparisons read data products**, or a **search index** built from them, a copy made so it can be searched quickly. Check its permissions too, as Microsoft advises.
- **The platform can enforce rules; people own the meaning.** Learned or generated meaning is a draft until the named owners approve it. I side with Snowflake's review and Google's stewards.
- **Every way in is checked,** by route and identity. I side with AWS: the permission in the database is the boundary. Rights follow the person and the assistant together, as SAP combines them.
- **One current record comes from its system's service.** AWS advises services of this kind for transaction systems, those that record each day's business.
- **Raw is a named exception.** I side with Microsoft's owner approval and Anthropic's label. I am stricter than AWS, which calls direct reads a good fit for stable, well understood databases, and than OpenAI's agent over warehouse tables.
- **A product earns its release.** Microsoft asks for an owner, purpose, quality status and security controls before publication. I add a release check.

I rejected reading tables now and correcting answers later: a wrong comparison reaches managers first.

I would change my mind about a store already documented, owned and checked to this standard, with no personal data the report does not need.

![Logical view of what an assistant may read: Priya's report goes through a way into the data platform and its access rules to the clinic operations data product; Sam's single record comes from the booking system's own service; a raw table stays closed without the system owner's approval](assets/picture.png)

*Logical view: three kinds of question and the data each may read, my own drawing.*

## Behind this answer

![ArchiMate view "Data products": the assistant's runtime gets reports from a data product through a way into the data platform, one current record from a system of record, and a raw table only if approved; a business owner, a data owner with a release check, a data protection officer and a system owner each have their part](assets/archimate.png)

*ArchiMate view "Data products", from the model of my AI Agentic Reference Architecture.*

- **TOGAF phases:** Information Systems Architectures (left) and Business Architecture (right).
- **Three paths:** "Agent runtime and reasoning engine" gets reports from "Data product" through "Way into the data platform", one current record from "Systems of record", and "Raw table" only if approved.
- **Who answers:** the business owner for meaning, the data owner for a wrong number and the release check, the system owner for a raw read. The data protection officer, who protects patients' privacy, helps set the smallest count.
- **Tested or guidance:** guidance, not tested. These rules are my positions.
- **Not in the view:** separate way-in boxes, the search index, classification and checks on repeated questions.

## What this changes for you

- **Integration architect.** List every way an agent can reach the platform, and give each kind of question its own path.
- **Security architect.** Test each way in, search included. Treat a small count as a possible leak.
- **Data architect.** Write the contract for a reader that has only what you wrote. Review generated definitions before anyone relies on them.

## Why the business should care

**Bottom line:** report only from data a named owner has defined and checked, take a current record from its own system, and open raw data only with that system owner's approval.

- **Budget:** a data platform does not replace owners' time. Start with reports that move staff or money.
- **Risk:** a confident wrong figure can blame the wrong clinic.
- **Privacy:** a small count can reveal a patient. The data owner sets the minimum with privacy advice.
- **Accountability:** one named business owner answers for what "missed" means.

**Ask your chief operating officer:** when two clinics count missed appointments differently, who decides which is right, and can that person be named today?

## Four questions for your board

1. Which data stores can an assistant read today, and which have a named owner and a written meaning?
2. Which terms, such as "missed" or "cancelled", are defined once, and who may change them?
3. By which ways can an agent reach your data platform, under whose identity, and does any read as an owner or administrator?
4. Which reports can show a count small enough to identify one person?

## What no source says

- In the vendor pages I used, no rule says an agent may never read raw data. Products for reports is the default I chose.
- I found no peer reviewed study comparing agent answers over raw tables and over governed products.
- No source sets the right minimum count for a clinic.
- I found no measure of how many organisations let agents read from a data platform, or of how often such reads fall outside its rules.
- I found no standard or platform rule that requires a release check before agents read a product and again after each change.
- The examples in the health network are invented.

## Receipts

| Claim | Kind | Source | Dated |
|---|---|---|---|
| No direct query of an operational database without its owner's approval; what a product needs before publication; check a search index's permissions | Vendor guidance | Microsoft Cloud Adoption Framework, "Operational standards for a unified data platform", https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/data/operational-standards-data-product-security-standards-unify-data-platform, read in full | Updated 27 Oct 2026 |
| A read-only data agent that uses the user's permissions and can explore raw data held for analysis | Product documentation | Microsoft Learn, "Fabric data agent concepts", https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent, read in part | Updated 11 May 2026 |
| Row rules in Power BI do not restrict workspace administrators and members | Product documentation | Microsoft Learn, "Row-level security with Power BI", https://learn.microsoft.com/en-us/power-bi/service-admin-rls, read in part | 13 May 2026 |
| Raw intake data stays out of the AI layer; define a measure once | Vendor guidance | Salesforce, "Build a Semantic Layer Your AI Agents Can Reason Over", https://www.salesforce.com/blog/semantic-layer-ai-agents-data-360/, read in full | 28 May 2026 |
| Agents writing queries; protection in the database, not the tool server; identity depends on the path; administrator roles skip row rules in Redshift | Vendor guidance | AWS Big Data Blog, "Guardrails and cost control for agentic workloads with Amazon Redshift", https://aws.amazon.com/blogs/big-data/guardrails-and-cost-control-for-your-agentic-workloads-with-amazon-redshift/, body read | 19 Nov 2026 |
| Direct reads suit operational databases with a stable, well understood layout | Vendor guidance | AWS Big Data Blog, "From silos to insights: federated data access patterns for AI agents", https://aws.amazon.com/blogs/big-data/from-silos-to-insights-federated-data-access-patterns-for-ai-agents/, body read | 4 Sep 2026 |
| Services offered as tools for transaction systems | Vendor guidance | AWS Database Blog, "Key components of a data-driven agentic AI application", https://aws.amazon.com/blogs/database/key-components-of-a-data-driven-agentic-ai-application, read in part | 3 Oct 2025 |
| A lagging copy can be taken for current data | Vendor guidance | AWS Architecture Blog, "Consistency is the new latency", https://aws.amazon.com/blogs/architecture/consistency-is-the-new-latency-ai-at-the-data-layer/, body read | 18 Aug 2026 |
| Queries from table layouts alone are riskier where business logic applies | Product documentation | Google Cloud, "Integration patterns" (Conversational Analytics API), https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/integration-patterns, read in part | Updated 17 Nov 2026 |
| Agent-written queries kept for internal exploration | Vendor guidance | Google Cloud, "Beyond the Query: 5 scenarios for an agentic data layer", https://cloud.google.com/blog/products/data-analytics/building-an-agentic-data-layer-on-google-cloud-5-key-scenarios, read in full | 19 May 2026 |
| A data platform can require a minimum group size | Product documentation | Google Cloud, "BigQuery analysis rules", https://docs.cloud.google.com/bigquery/docs/analysis-rules, read in part | Updated 10 Nov 2026 |
| Fallback to raw tables with source, freshness and owner stated | Vendor guidance | Anthropic, "How Anthropic enables self-service data analytics with Claude", https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude, body read | 3 Jun 2026 |
| An agent on a shared account held to governed data | Reported | Anthropic, "Self-service data analytics in Slack", https://claude.com/blog/self-service-data-analytics-in-slack-how-anthropic-deploys-claude-tag-for-ad-hoc-questions, body read | 13 Aug 2026 |
| A data agent writing queries over a warehouse under user permissions | Reported | OpenAI, "Inside our in-house data agent", https://openai.com/index/inside-our-in-house-data-agent/, body read | 29 Jan 2026 |
| Data products as the main governed way to data for analysis | Vendor guidance | SAP Architecture Center, "Foundation Layer: AI, Data and Knowledge Graph", https://architecture.learning.sap.com/docs/ai-native-north-star-architecture/foundation-layer, read in part | Updated 23 Oct 2026 |
| The person's and the agent's rights combined | Vendor guidance | SAP Architecture Center, "Agentic AI and AI Agents", https://architecture.learning.sap.com/docs/ref-arch/98efa0, read in part | Updated 26 Oct 2026 |
| Superusers, and normally table owners, skip row rules | Product documentation | PostgreSQL, "Row Security Policies", https://www.postgresql.org/docs/current/ddl-rowsecurity.html, read in part | |
| Hide counts below a threshold; totals and repeated tables can reveal them | Standard | NIST Special Publication 800-188, "De-Identifying Government Datasets", https://doi.org/10.6028/NIST.SP.800-188, read in part | Sep 2023 |
| Agents answer more accurately from governed definitions than from raw tables, with no figure; preview servers keep data permissions and bypass the gateway | Product documentation | Databricks documentation, "Databricks-provided MCPs", https://docs.databricks.com/aws/en/generative-ai/mcp/managed-mcp, read in full | Updated 18 Nov 2026 |
| Meaning learned from dashboards and queries; owned pages preferred; knowledge to be reviewed | Reported | Databricks blog, "Announcing GA of Genie Ontology", https://www.databricks.com/blog/announcing-ga-genie-ontology, read in part | 11 Nov 2026 |
| Caller's role and policies on the MCP server; search reads with owner's rights; domain teams own their meaning | Product documentation | Snowflake developer guide, "Snowflake-managed MCP or the Cortex Agents REST API", https://docs.snowflake.com/en/developer-guide/cortex-ai-cookbook/mcp-or-agent-rest-api, read in part | |
| No general query tool beside a governed agent | Vendor guidance | Snowflake documentation, "Snowflake-managed MCP server", https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp, read in part | |
| Generated descriptions of business meaning offered for review | Product documentation | Snowflake documentation, "Semantic View Autopilot", https://docs.snowflake.com/en/user-guide/views-semantic/autopilot, read in part | |
| The data agent can serve outside agents as an MCP server | Product documentation | Microsoft Learn, "Data agent as Model Context Protocol server", https://learn.microsoft.com/en-us/fabric/data-science/data-agent-mcp-server, read in part | Updated 4 Sep 2026 |
| Workspace roles already hold data access | Product documentation | Microsoft Learn, "OneLake security", https://learn.microsoft.com/en-us/fabric/onelake/security/get-started-security, read in part | Updated 1 Sep 2026 |
| Some linked reads pass the item owner's identity | Product documentation | Microsoft Learn, "OneLake shortcuts", https://learn.microsoft.com/en-us/fabric/onelake/onelake-shortcuts, read in part | Updated 8 Nov 2026 |
| Two definitions of a measure kept for data stewards to settle | Reported | Google Cloud blog, "Expanded semantic model support in Knowledge Catalog", https://cloud.google.com/blog/products/data-analytics/expanded-semantic-model-support-in-knowledge-catalog, read in part | 30 Oct 2026 |
| A copy without row policies removes them | Product documentation | Google Cloud, "Using row-level security with other BigQuery features", https://docs.cloud.google.com/bigquery/docs/using-row-level-security-with-features, read in part | Updated 1 Dec 2026 |
| Prompt instructions typically not enough to enforce access | Vendor guidance | Google Cloud documentation, secure agent interactions with MCP, https://docs.cloud.google.com/oracle/database/docs/secure-agent-interactions-mcp, read in part | Updated 11 Nov 2026 |
| An MCP server's agents can change models and streams as well as query | Reported | Salesforce press release, "Salesforce Turns Enterprise Applications into Enterprise Capabilities", https://www.salesforce.com/ap/news/press-releases/2026/08/25/salesforce-turns-enterprise-applications-into-enterprise-capabilities/, read in part | 25 Aug 2026 |
| Governance has to be configured | Vendor guidance | Salesforce Trailhead, "Prepare Your Data for Headless Functionality", https://trailhead.salesforce.com/content/learn/modules/data-foundation-for-headless-functionality/prepare-your-data-for-headless-functionality, read in part | |
| AI agents may call interfaces only through endorsed paths | Product documentation | SAP, "SAP API Policy", version 4.2026a, https://help.sap.com/doc/sap-api-policy/latest/en-US/API_Policy_latest.pdf, read in part | |
| An MCP server under database roles and row rules | Product documentation | Oracle documentation, "About MCP Server", https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/about-mcp-server.html, read in part | |
| End-user rules enforced in the database for any client, in the newest version | Product documentation | Oracle documentation, "Oracle Deep Data Security", https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/deep-data-security.html, read in part | |
| Access control, policies and audit as for people through the MCP server | Reported | IBM community blog, watsonx.data MCP server, https://community.ibm.com/community/user/blogs/rodrigo-de-andrade/2026/04/28/watsonxdata-mcp-server, read in part | 28 Apr 2026 |
| The three paths; checking every way in; two owners approving a meaning; the release check; the smallest count set with privacy advice | My position | My own position | |

**Next: a data agent that writes its own queries, or approved queries?**
