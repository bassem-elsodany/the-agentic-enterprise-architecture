![You are here: Decision 5, on line II, what agents know](assets/strip.png)

*You are here: Decision 5, on line II, what agents know.*

# Agent-written or approved queries?

*A number you act on should not change because a model wrote the query differently. My answer: use approved queries and defined measures for questions that must repeat, and let an agent write its own only to explore, read-only, limited and shown.*

**In this article**

- [What the vendors say, and what they leave out](#what-the-vendors-say-and-what-they-leave-out)
- [Does the same question give the same number?](#does-the-same-question-give-the-same-number)
- [My position](#my-position)
- [Behind this answer](#behind-this-answer)
- [What this changes for you](#what-this-changes-for-you)
- [Why the business should care](#why-the-business-should-care)
- [Four questions for your board](#four-questions-for-your-board)
- [What no source says](#what-no-source-says)
- [Receipts](#receipts)

![Use case. Monday at the health network. Priya, the network's administrator, asks her AI assistant how many patients waited over six weeks for a first visit. The assistant writes a query, a request to the data store, and answers 412. On Tuesday she asks again and gets 409. The second query counted cancelled bookings differently. Both figures look exact, and nobody can say which to act on.](assets/usecase-1.png)

*Use case: the same question, two numbers.*

So a question whose answer must repeat gets an **approved query**: one that people wrote, tested and signed off. The assistant calls it by name. It writes queries of its own only to explore, and shows them.

Funding rather than building? See "Why the business should care".

## What the vendors say, and what they leave out

Most of these vendors let a **data agent**, an agent that answers questions from data, write queries inside limits. Several also offer checked logic for the questions that come back: a **stored procedure**, a query saved in the database; a **verified query**, one a person has checked; or a **semantic layer**, one governed place for business terms and measures.

![Table of what each vendor says on who writes the query. Microsoft: SQL MCP Server turns no plain language into queries and uses listed tables or stored procedures; Fabric data agent writes and checks queries; Power BI returns approved answers. Google: fixed queries with typed values for live systems; BigQuery runs a verified query as written when it can. AWS: coded logic where it can do the job, approval before AI acts on critical data. Databricks: read-only queries, answers from verified logic, reviewed questions become tests. Snowflake: verified queries guide the model; run tests several times. OpenAI: tested against hand-written queries, reusable workflows, one read-only query tool with limits. Anthropic: a semantic layer first. SAP: a model writes the query against an exposed data model. Salesforce: a vote of ten raised good ratings from 50 to 80 percent. Oracle: generated queries can be wrong or unsafe; see before running. IBM: answers from defined measures, with query logic shown](assets/vendors.png)

*What the vendors say, product by product, in the passages I used.*

Where they differ:

- **Who writes the query.** Microsoft's SQL MCP Server, and Google for live systems, keep the model out. Fabric, Databricks, Snowflake, OpenAI and SAP let it write.
- **What a verified query does.** BigQuery runs it as written when it fits. Databricks answers from the checked logic. Snowflake uses it to guide the query its model writes.
- **How to get steadier answers.** Fixed queries, approved answers, reusable workflows, or a vote among several generated queries.

What they leave out, in the passages I used:

- **A list of questions that need a fixed query.** Google draws a line for live systems. The data agent pages set limits, but do not say which questions must never get a generated query.
- **Repeat testing.** Only Snowflake asks for the same tests to be run several times.

## Does the same question give the same number?

- Researchers asked four models 42 questions they had written, three times each. One model wrote the identical query all three times for 26 questions; the others for 13, 11 and 11. Other researchers have not yet checked this study.
- Different queries can still return the same result. In a second study, also not yet checked by other researchers, one system answered each question 100 times: on average, 84 to 95 percent of runs agreed with the majority on whether the answer was correct.
- Agreement is not correctness: when every run agrees and is wrong, counting agreement does not help.

## My position

- **Questions that must repeat get a fixed query:** a **governed metric**, one agreed measure called by name, or an approved query that runs unchanged. I side with Microsoft's SQL MCP Server and with Google's advice for live systems, and I welcome the reuse of checked logic at Databricks and OpenAI. I want more than a verified query used as a guide.
- **A model writes a query only to explore,** through a data agent with limits that reads grouped numbers, not one person's records, and shows every query and the data versions it read. That is narrower than the analysis uses Fabric, SAP and OpenAI describe.
- **A vote is no substitute.** Salesforce's vote improved ratings, but runs that agree can all be wrong.
- **A generated query is untrusted input.** Run it under a **read-only role**, a database account that can only read, enforced by the store, as Google advises. OWASP asks to treat model output as untrusted before it reaches a database. I add row and cost limits, and review before any action.
- **The limit sits outside the model.** In a published study that other researchers checked, a person chatting with applications built on an older version of a popular framework could read and change the whole database.
- **Test on your own questions, several times,** with varied wording, as Snowflake and Databricks advise.

My order is document search, then an approved query or governed metric, then a data agent.

I rejected waiting for a more consistent model. A query written afresh each time is a new reading of the question, however good the model.

I would change my mind about one area of data if its agent, over repeated runs on that area's own questions, returned the approved answers every time. It would stay read-only.

![Logical view of who writes the query: a report that must repeat runs a governed metric through an approved query, and an open question goes to a limited data agent; the agent's query passes a read-only role](assets/picture.png)

*Logical view: two kinds of question and where each query comes from, my own drawing.*

## Behind this answer

![ArchiMate view "Approved queries": an approved query and a governed metric answer a question that must repeat, called by name and run unchanged, released by the data owner, so a number does not change with how a query is written; an open question goes through the tool gateway to a read-only data agent, whose own queries read the data product under a read-only database role and which the evaluation service tests over repeated runs](assets/archimate.png)

*ArchiMate view "Approved queries", from the model of my AI Agentic Reference Architecture.*

The logical view is my drawing of the two paths. The ArchiMate view comes from the model and shows what stands behind the answer.

- **TOGAF phase:** the application and data phases for the two paths, the business phase for the data owner, and the architecture vision for the target that a number does not change with how a query is written.
- **Tested or guidance:** guidance. Requirements say that agents read data only through governed retrieval and registered data tools, that a data tool is read-only, that a data agent is read-only with limits on steps, rows, tokens and time, and that a metric is defined once. The view draws the paths these rules govern.
- **Guidance only:** no requirement says that a query an agent writes for itself is untrusted input and must be checked. That rule, and the order of paths, are in the chapters as my position. The view draws it on the data agent's line.
- **New in the model, as my position:** the approved query, the governed metric and the data agent. The **evaluation service**, the service that tests an agent on its own questions over repeated runs, tests the data agent.
- **Not in the model:** that a data agent reads only grouped numbers, that each approved query keeps its test questions and expected answers, and that tests vary the wording. The view leaves out document search, the first path.

## What this changes for you

- **Integration architect.** Offer repeat questions as named, versioned queries, as you govern APIs.
- **Security architect.** Run generated queries under a read-only role, with row, time and cost limits.
- **Data architect.** Keep each approved query with its test questions and expected answers.

## Why the business should care

**Bottom line:** act only on numbers from queries people approved; let an agent write its own to explore, read-only and with limits.

- **Budget:** writing, testing and approving queries takes owners' time first. Start with the questions leadership asks every month.
- **Risk:** two different answers to one question leave a decision with nothing to stand on.
- **Accountability:** a named owner approves each approved query and every change to it.

**Ask your chief operating officer:** which monthly figures have ever come back two ways, and which of them now run an approved query?

## Four questions for your board

1. Which questions must give the same answer every time, and does each use an approved query or a governed metric?
2. For each data agent, which open question does it answer that nothing simpler can, and what limits it?
3. What stops a generated query that runs too long or reads too much, and who reviews its answer before anyone acts?
4. Whose question set tests the agent, how many times is it run, and who accepts the result?

## What no source says

- No vendor page or standard I used makes approved queries a rule for every question that must repeat.
- I found no study checked by other researchers that measures whether a data agent gives the same result across repeated runs, and no study of what approved queries do for accuracy in production.
- Using a data agent only to explore, reading grouped numbers, showing the data versions it read, and my order of paths are my rules.
- The figures 412 and 409 are invented examples.

## Receipts

| Claim | Kind | Source | Dated |
|---|---|---|---|
| A database server for agents without plain-language queries; listed tables and stored queries | Product documentation | Microsoft Learn, "Overview of SQL MCP Server", https://learn.microsoft.com/en-us/azure/data-api-builder/mcp/overview, read in part | 14 May 2026 |
| A read-only data agent that validates each query before running it | Product documentation | Microsoft Learn, "Fabric data agent concepts", https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent, read in part | Updated 11 May 2026 |
| Approved answers returned for a matching question | Product documentation | Microsoft Learn, "Verified answers" for Power BI Copilot, https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-prepare-data-ai-verified-answers, read in part | 10 Sep 2026 |
| Arbitrary queries on live systems called highly dangerous; fixed queries with typed values | Product documentation | Google, MCP Toolbox for Databases, "Getting started", https://mcp-toolbox.dev/documentation/getting-started/, read in part | |
| A dedicated least-privilege, read-only database identity for generated queries | Product documentation | Google, MCP Toolbox for Databases, "Prebuilt configs", https://mcp-toolbox.dev/documentation/configuration/prebuilt-configs/, read in part | |
| A verified query run as written when usable, otherwise as a reference | Product documentation | Google Cloud, "Create data agents" in BigQuery, https://docs.cloud.google.com/bigquery/docs/create-data-agents, read in part | Updated 23 Nov 2026 |
| Coded logic where it can do the job; approval before AI acts on critical data | Vendor guidance | AWS Prescriptive Guidance, "Security for agentic AI on AWS", https://docs.aws.amazon.com/pdfs/prescriptive-guidance/latest/agentic-ai-security/agentic-ai-security.pdf, read in part | 8 Jan 2026 |
| Read-only queries; answers from verified logic | Product documentation | Microsoft Learn, "Genie Agent concepts" (Azure Databricks), https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts, read in part | 23 Nov 2026 |
| Example queries before instructions; reviewed questions become tests | Vendor guidance | Databricks, "Curate an effective Genie Agent", https://docs.databricks.com/aws/en/genie/best-practices, read in part | Updated 11 Sep 2026 |
| Two to four phrasings for each test question | Product documentation | Databricks, "Test and monitor a Genie Agent", https://docs.databricks.com/aws/en/genie/benchmarks, read in part | Updated 5 Nov 2026 |
| Verified queries guide the generated query | Product documentation | Snowflake, "Verified Query Repository", https://docs.snowflake.com/en/user-guide/views-semantic/verified-query-repository, read in part | |
| Repeated runs can score differently; run several times | Product documentation | Snowflake, "Cortex Agent evaluations", https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-evaluations, read in part | |
| A data agent tested against hand-written queries; reusable workflows | Reported | OpenAI, "Inside our in-house data agent", https://openai.com/index/inside-our-in-house-data-agent/, read in part | 29 Jan 2026 |
| One read-only query tool, limits, shown queries | Product documentation | OpenAI Developers, "Data analyst" example application, https://developers.openai.com/cookbook/examples/agents_api/apps/data_analyst/readme, read in part | |
| A semantic layer first | Vendor guidance | Anthropic, "How Anthropic enables self-service data analytics with Claude", https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude, read in part | 3 Jun 2026 |
| A generated query over an exposed data model | Vendor guidance | SAP Architecture Center, "Analytical Insights in Joule for SAP Analytics Cloud", https://architecture.learning.sap.com/docs/ref-arch/9efadc, read in part | Updated 12 May 2026 |
| Varying queries; a vote among ten raised good ratings from 50 to 80 percent | Vendor data | Salesforce Engineering, "Bridging Natural Language and SQL with Generative AI", https://engineering.salesforce.com/bridging-natural-language-and-sql-with-generative-ai/, read in part | 21 Apr 2025 |
| Generated queries can be wrong or unsafe; show before running | Product documentation | Oracle, "Generate SQL from Natural Language Prompts Using Select AI", https://docs.oracle.com/en/cloud/paas/autonomous-database/dedicated/adbaa/generate-sql-from-natural-language-prompts-using-select-ai.html, read in part | |
| Answers from defined measures, with query logic shown | Reported | IBM, "Redefining business intelligence with IBM watsonx BI", https://www.ibm.com/new/announcements/redefining-business-intelligence-with-ibm-watsonx-bi, read in part | 29 Jul 2025 |
| Identical query text on 26, 13, 11 and 11 of 42 questions over three runs | Research | Weber and Taneja, "Making Agents More Consistent", preprint, https://arxiv.org/abs/2609.25299, read in part | 21 Sep 2026 |
| Agreement across 100 runs on whether the answer was correct | Research | Anavi and others, "Knowing When to Stop", preprint, https://arxiv.org/abs/2607.03991, read in part | 4 Jul 2026 |
| Agreement does not help when all runs are wrong | Research | Venkat and Anjali, "Does a Governed Confidence Score Know When a Text-to-SQL Answer Is Right?", preprint, https://arxiv.org/abs/2610.17256, read in part | 2026 |
| Treat model output as untrusted before it reaches a database | Standard | OWASP, "LLM05:2025 Improper Output Handling", https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/, read in part | 2025 |
| Databases read and written through chat in an older framework version | Research | Pedro and others, "From Prompt Injections to SQL Injection Attacks", ICSE 2025, https://arxiv.org/abs/2308.01990, read in part | 2025 |
| The two paths, the order of paths, the limits on a data agent and the repeat tests | My position | My own position | |

**Next: who owns what an agent remembers?**
