![You are here: Decision 6, on line II, what agents know](assets/strip.png)

*You are here: Decision 6, on line II, what agents know.*

# Who owns what the agent remembers?

*An assistant that remembers keeps data about people, written by a model and read back by a model later. My answer: manage the state of a task apart from memory, give every memory a named owner and an expiry date, and be able to find and erase it.*

**In this article**

- [What the vendors say, and what they leave out](#what-the-vendors-say-and-what-they-leave-out)
- [What is known about planted memories](#what-is-known-about-planted-memories)
- [My position](#my-position)
- [Behind this answer](#behind-this-answer)
- [What this changes for you](#what-this-changes-for-you)
- [Why the business should care](#why-the-business-should-care)
- [Four questions for your board](#four-questions-for-your-board)
- [What no source says](#what-no-source-says)
- [Receipts](#receipts)

![Use case. Anna, a patient, tells her booking assistant: "I get dizzy when I stand up, and evenings suit me better." A month later the assistant offers her an evening appointment. It remembered. It may have kept the dizziness too. Health data then sits in a store that nobody classed, with no owner and no expiry date. Nobody may be able to show it to her, or delete it.](assets/usecase-1.png)

*Use case: what the assistant remembered.*

So treat **memory**, what an agent keeps from one task to use in another, as personal data. Each item has an owner, a source, a person and an expiry date. The symptom belongs in her patient record.

Funding rather than building? See "Why the business should care".

## What the vendors say, and what they leave out

"Memory" often covers two kinds of data. **Run state**, which many vendors keep as a session, is where a task has got to: the step reached and what has happened so far. Memory is what outlives the task. Vendors that document memory keep the two apart.

![Table of what each vendor says on memory. AWS: session events kept apart from long-term records; events expire, records stay until a limit is set; memory partitioned and every write checked. Microsoft: writes on the user's intent, no inferred health traits, a source on every entry, people view and delete; Copilot memories outside retention and audit, in preview; updates logged; a written contract naming owners. Google: a model extracts memories per scope, no default expiry, old versions readable 48 hours. Anthropic: files in the customer's storage, read-only stores against planted instructions, the Claude app keeps no sensitive subjects unless asked. OpenAI: ChatGPT chooses what to keep, deleting a chat may leave the memory, a separate health service, memory as advice. Salesforce: typed records admitted by a check. Databricks: identity from the signed-in user, not access control. IBM: user scope, deletion, sensitivity and source. Oracle: strip sensitive data, a memory authorises nothing, deleted messages leave memories. SAP: a planned personal memory. LangChain: injected instructions spread through shared memory](assets/vendors.png)

*What the vendors say, product by product, in the passages I used.*

Where they differ:

- **Expiry.** Long-term records at AWS and memories at Google do not expire until someone sets a limit.
- **Sensitive subjects.** The Claude app leaves them out unless asked, OpenAI separates health memories, Google asks its model to exclude them, and Microsoft's guidance keeps them only when the person states them.
- **Who decides what is kept.** Microsoft and AWS guidance put checks on every write. ChatGPT and Google's service let a model choose.

What they leave out, in the pages I used:

- **A named owner.** No product page gives each memory a named business owner.
- **The record of care.** No page gives a step that takes a health detail typed to an assistant into the patient record.
- **Erasure in one move.** Derived memories, versions or copies can outlive a delete.

## What is known about planted memories

**Memory poisoning** is planting false or hostile content in memory, so that later work acts on it.

- OWASP lists it first among seventeen threats to agentic systems. The list is numbered, not ranked.
- In 60 days of email traffic, Microsoft saw 50 attempts, from 31 companies, to plant promotional instructions in assistants' memory. It counted attempts, not changed memories.
- A researcher showed web pages and documents making ChatGPT and Gemini store planted memories. The data leak shown with ChatGPT was fixed; the researcher said planting remained possible.
- In a study that other researchers have not yet checked, an ordinary user planted records by chat alone, where memory was shared across users.

I found no confirmed incident with named victims, and no measure of how often it happens.

## My position

- **Run state and memory are managed apart.** The process team owns run state and its **checkpoint**, a saved copy of run state so a run can resume; both end with the task. A named business owner answers for each kind of memory about people. The separation is common; the owner is my rule, close to the Microsoft community post.
- **Every memory carries source, person, sensitivity and expiry.** I side with Microsoft on source and IBM on sensitivity. I would not accept the no-expiry defaults. An assistant that uses a memory says so, with its age.
- **The model proposes, a rule admits.** No instructions or credentials, and no inferred health data. I side with the Microsoft and AWS guidance, against a model choosing alone and against agents rewriting their own instructions.
- **A health detail goes to the patient record.** Microsoft's guidance would let an assistant keep what a patient states. A clinic already has a record with access rules, so I would not build a second health memory.
- **A memory is not the record of what happened.** That is read from the system of record, never from the agent's own account of it, as Anthropic advises for judging agents.
- **Reads are narrow.** Only for the one person in the task, with identity set outside the model, and treated as untrusted, as Databricks and Oracle advise.
- **Erasure reaches every copy:** memory, summaries, versions, logs and what the model provider keeps. A test then shows the fact changes no answer.

People may ask to see or delete what is kept. The OECD privacy guidelines give them the right to learn what is held about them, to challenge it and, if they succeed, to have it erased or corrected. France's data protection authority warns that with agent memory, people may not know which agent kept what, or where.

I rejected one memory shared across users, even though it makes the assistant smarter: that study's attack needed such sharing.

I would change my mind about building these controls myself if a platform proved, for every memory, its source, person and expiry, and erased every derived copy in one operation.

![Logical view of what gets remembered: a task step is kept as run state, a preference passes a write rule into memory with an owner and an expiry, a symptom Anna confirms goes to the patient record, and a planted instruction is never stored; deletion reaches every copy](assets/picture.png)

*Logical view: what may be remembered, and where, my own drawing.*

## Behind this answer

![The ArchiMate view "Memory": the assistant proposes a memory write that a rule admits only with source, person, sensitivity and expiry, and gets back memory for one person as untrusted input; a named business owner answers for memory; a health detail goes to the patient record, never into memory; run state is kept apart by the workflow engine, with no line to memory](assets/archimate.png)

*ArchiMate view "Memory", from the model of my AI Agentic Reference Architecture.*

The logical view is my drawing of the four paths. The ArchiMate view comes from the model and shows what stands behind the answer.

- **TOGAF phase:** the data and application phases for the assistant, memory, run state, identity and the system of record; the business phase for the business owner of memory; requirements management for the two rules on memory.
- **Tested or guidance:** "Long-term memory" realises the requirement that memory is classified, retained and deletable, and the rule that a health detail goes to the patient record, never into memory, with no inferred health data. Its tests cover both: a typed symptom is refused at write, and an erased person is absent from every item.
- **Guidance only:** the write and read lines, the run state line, the business owner of memory and the rule on health details are in the descriptions of the building blocks as my position.
- **Not in the model:** the separation of run state and memory is not an element. It shows as the absence of a line, because run state never flows into memory by itself. Also not in the model: showing a person what is kept, the process team as owner of run state, and erasure from what the model provider keeps.

## What this changes for you

- **Integration architect.** Keep run state in the engine that runs the process, not in the memory store.
- **Security architect.** Check every write path, and set read scope from the signed-in identity.
- **Data architect.** Treat memory as personal data, with its source, person, expiry and derived copies.

## Why the business should care

**Bottom line:** let an assistant remember only what a named person owns and you can show and delete.

- **Budget:** a list of what may be kept, an owner and working deletion need design time before launch.
- **Risk:** a planted or outdated memory can steer later answers.
- **Privacy:** health details in memory create another store to protect and search.
- **Accountability:** a named business owner answers for what is kept.

**Ask your head of risk:** if a patient asks today to see and delete what our assistants keep, who can do it, and how would we prove it?

## Four questions for your board

1. Where does each assistant keep run state, apart from memory about people, and who owns each?
2. What may be remembered, what checks each write, and where does a health detail go?
3. Whose memory can each assistant read, and who sets that identity?
4. When a person asks for deletion, which stores are reached, and which test proves it?

## What no source says

- No source I used requires source, person, sensitivity, retention and deletion together, or different owners for run state and memory.
- None requires showing a remembered item with its age. That is my rule, as are an expiry on every memory and a read bound to the one person in the task.
- No data protection text I read sets how, or by when, agent memory must be shown or erased. Ask your data protection officer.
- Anna's message is an invented example.

## Receipts

| Claim | Kind | Source | Dated |
|---|---|---|---|
| Session events apart from long-term records; expiry; deletion of events leaves records | Product documentation | Amazon Web Services, Bedrock AgentCore Developer Guide, memory pages, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html, read in part | |
| Partitioned memory and checks on every write path | Vendor guidance | AWS Well-Architected Framework, Agentic AI Lens, https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/agentsec01-bp01.html, read in full | |
| Writes on user intent, no inferred health data, source labels, user controls | Vendor guidance | Microsoft, Zero Trust guidance on agentic memory safety, https://learn.microsoft.com/en-gb/security/zero-trust/sfi/manage-agentic-memory-safety, read in full | |
| Memory in an agent service, in preview | Product documentation | Microsoft Learn, memory in Foundry agents, https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/what-is-memory, read in part | |
| Retention policies and compliance audit entries do not cover Copilot memories | Product documentation | Microsoft Learn, Copilot personalization and memory, https://learn.microsoft.com/en-us/microsoft-365/copilot/copilot-personalization-memory, read in full | Updated 3 Nov 2026 |
| Memory updates recorded in audit logs | Vendor guidance | Microsoft Security Blog, post on guarding AI memory, https://www.microsoft.com/en-us/security/blog/2026/06/22/guarding-ai-memory/, read in full | 22 Jun 2026 |
| A written contract for each memory, naming owners; a model proposes and a gate admits | Vendor guidance | Microsoft community blog, post on governed memory for production AI agents, https://techcommunity.microsoft.com/t5/microsoft-foundry-blog/architecting-governed-memory-state-for-production-ai-agents-with/ba-p/4566999, read in full | 29 Oct 2026 |
| Background extraction, scopes, exclusion of sensitive data, no default expiry, readable versions | Product documentation | Google Cloud, Memory Bank, https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank, read in part | Updated 20 Nov 2026 |
| Memory files in the customer's storage; strip sensitive data before writing | Product documentation | Anthropic, memory tool, https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool, read in part | |
| Planted content could be trusted later; read-only stores | Product documentation | Anthropic, memory for managed agents, https://platform.claude.com/docs/en/managed-agents/memory, read in part | |
| Sensitive subjects not kept unless a person opts in | Product documentation | Claude Help Center, chat search and memory, https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context, read in part | |
| ChatGPT decides what to remember; deleting a chat may leave the memory | Product documentation | OpenAI Help Center, memory questions, https://help.openai.com/en/articles/8590148-memory-faq, read in full | |
| Separate memories in a health service | Reported | OpenAI, "Introducing ChatGPT Health", https://openai.com/index/introducing-chatgpt-health/, read in part | 7 Jan 2026 |
| No sensitive identifiers or instructions in memory; memory as advice | Vendor guidance | OpenAI Developers cookbook, context personalization, https://developers.openai.com/cookbook/examples/agents_sdk/context_personalization, read in part | 5 Jan 2026 |
| Typed long-term records, write checks, business records ranked above conversation | Reported | Salesforce Engineering, interview on agent memory, https://engineering.salesforce.com/?p=8104, read in full | |
| Identity set by application code; the store as the boundary | Product documentation | Databricks, managed agent memory, https://docs.databricks.com/aws/en/agents/agent-memory/managed-memory, read in part | Updated 23 Nov 2026 |
| User scope, deletion, sensitivity class and source | Product documentation | IBM watsonx Orchestrate, memory, https://developer.watson-orchestrate.ibm.com/sdk/memory.md, read in full | |
| Remove sensitive data first; a memory authorises no privileged action and is not a source of truth; derived memories survive | Product documentation | Oracle Agent Memory, security guide, https://docs.oracle.com/en/database/oracle/agent-memory/26.6/guide/security.html, read in part | |
| A planned personal memory managed by the user | Vendor guidance | SAP Architecture Center, AI-native architecture questions, https://architecture.learning.sap.com/docs/ai-native-north-star-architecture/frequently-asked-questions, read in part | |
| Agents that rewrite their instructions; spread through shared memory | Product documentation | LangChain, memory concepts and Deep Agents memory, https://docs.langchain.com/oss/python/concepts/memory and https://docs.langchain.com/oss/python/deepagents/memory, read in part | |
| Memory poisoning first of seventeen listed threats, no ranking | Standard | OWASP GenAI Security Project, "Agentic AI - Threats and Mitigations", https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/, read in part | December 2025 |
| 50 observed attempts from 31 companies in 60 days | Vendor data | Microsoft Security Blog, "AI recommendation poisoning", https://www.microsoft.com/en-us/security/blog/2026/02/10/ai-recommendation-poisoning/, read in part | 10 Feb 2026 |
| Planted memory in ChatGPT; the data leak path later fixed, planting still possible | Reported | Embrace The Red, ChatGPT macOS app demonstration, https://embracethered.com/blog/posts/2024/chatgpt-macos-app-persistent-data-exfiltration/, read in full | 20 Sep 2024 |
| Planted memories in Gemini | Reported | Embrace The Red, Gemini memory demonstration, https://embracethered.com/blog/posts/2025/gemini-memory-persistence-prompt-injection/, read in full | 10 Feb 2025 |
| Records planted by chat alone where memory is shared | Research | Dong and others, "Memory Injection Attacks on LLM Agents via Query-Only Interaction", preprint, https://arxiv.org/abs/2503.03704, read in part | 12 Feb 2026 |
| The outcome is the state of the system, not the agent's claim | Vendor guidance | Anthropic Engineering, "Demystifying evals for AI agents", https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents, read in part | 9 Jan 2026 |
| Rights to learn what is held, to challenge it and to have it erased or corrected | Standard | OECD Privacy Guidelines, https://legalinstruments.oecd.org/public/doc/114/114.en.pdf, read in part | Revised 11 Jul 2013 |
| People may not know which agent kept what, or where | Reported | CNIL, note on agentic AI, in French, https://www.cnil.fr/sites/default/files/2026-07/ia-cianum-cnil.pdf, read in part | July 2026 |
| Named owners, expiry on every memory, the health rule, the read bounds and tested erasure | My position | My own position | |

**Next: what data may reach a model?**
