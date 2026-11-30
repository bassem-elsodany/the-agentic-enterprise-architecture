![You are here: Decision 3, on line I, the shape](assets/strip.png)

*You are here: Decision 3, on line I, the shape.*

# How much may an agent do on its own? Decide it tool by tool

*Not every action of an AI assistant needs a yes. My answer: set a level for each tool, meaning each lookup or action it can use, by what a wrong action costs and what data it touches. Let permitted reads run, hold costly changes for people, and raise a level only on evidence.*

**In this article**

- [What the vendors say, and what they leave out](#what-the-vendors-say-and-what-they-leave-out)
- [A level for each tool, and how it rises](#a-level-for-each-tool-and-how-it-rises)
- [My position](#my-position)
- [Behind this answer](#behind-this-answer)
- [What this changes for you](#what-this-changes-for-you)
- [Why the business should care](#why-the-business-should-care)
- [Four questions for your board](#four-questions-for-your-board)
- [What no source says](#what-no-source-says)
- [Receipts](#receipts)

Monday at the health network. A clinic will be closed tomorrow. Sam, the receptionist, asks the front desk assistant to move its appointments and tell the patients.

The assistant could do it all at once and book people into the wrong place or hour, and a sent message cannot be taken back. Yet approve every step, each search for a free appointment included, and the assistant saves little.

So set the freedom for each **tool**. The search runs at once. Each move waits for a person until evidence justifies more freedom. Each message always waits.

Funding rather than building? See "Why the business should care".

## What the vendors say, and what they leave out

**Agency** is how much an agent does on its own: who starts the work, and whether a person approves each change before it runs. On risk, the vendors point the same way.

- **AWS** publishes four scopes for an agent: no agency (it informs, a person makes any change), prescribed (authorised people approve every change), supervised (it runs a task inside set limits without further approval) and full (it starts its own work).
  - Its architecture guidance also sorts single actions: low-risk reversible ones run alone, medium-risk ones notify a person, high-risk or irreversible ones wait for approval.
- **OpenAI** rates each tool low, medium or high: does it read or write, can the action be undone, which permissions it needs, how much money is at stake. High-risk actions pause for checks or go to a person.
- **Microsoft** rates an agent's risk by its autonomy and the impact of a wrong action. It calls the move from assisting to executing the clearest risk signal, and asks for approval of high-risk or irreversible actions.
- **Google** strongly recommends human oversight and explicit approval, above all for critical or consequential actions. It names healthcare and hard-to-reverse changes to live data.
- **Anthropic** wants people to keep control, particularly before high-stakes decisions.
- **Salesforce** asks for explicit human gates before irreversible actions in highly agentic workflows.

Joint guidance from the cyber security agencies of five countries says the same: sort agent actions by impact, likelihood and reversibility, and match the safeguards.

Two more points recur, and on three questions they differ.

![Diagram of where the vendors agree: do not ask a person about everything (AWS, Anthropic, OpenAI), and widen autonomy gradually (AWS, OpenAI, Salesforce). Where they differ: what carries the level, whether a model may stand in for the person, and who raises autonomy](assets/vendors.png)

*Where the vendors agree and where they differ, in the passages I used.*

What they leave out, in the passages I used, is a shared scale. The scales differ, several vendors define none, and none sets an autonomy level for each tool.

## A level for each tool, and how it rises

First, two simpler tools. Dr Rao, a doctor at one clinic, has an assistant that reaches the clinics' systems only through a **tool gateway**, a controlled doorway that allows, refuses or records each request. For tools served over MCP, a standard way for agents to call tools, this is the MCP gateway.

I use AWS's four names as the levels, one for each tool. The **capability catalog**, the list of tools with their ratings, records each level, and the gateway applies it. Neither Dr Rao nor her assistant can change it.

- **Reading her patient Anna's record** changes nothing. Its level is no agency and nobody is asked. The gateway still checks that Dr Rao and the assistant may both read it, and the network decides which health data the assistant may see.
- **Changing her medication list** can harm her, so that tool is prescribed. The **action policy and approval gate** holds it for Dr Rao's **consent**, her yes to the exact change, and for the **approver**, a second named person who did not ask. If either says no, the list stays.

Sam's request is a bigger job. Moving the closed clinic's appointments and telling the patients is a candidate for AWS's supervised level, where an agent runs a task inside set limits. It does not start there.

1. **Start at prescribed.** A person approves each move and each message before it runs.
2. **Collect the evidence.** Count what approvers reject and why, and how long each decision takes. Plant wrong moves and see whether they are caught.
3. **Name who decides.** The **business process owner**, who answers for how the task is done, and a **technical lead**, who answers for the tool's controls, approve the rise. If the **AI governance board**, which sets the network's limits for agents, holds the assistant lower, it must raise that limit too.
4. **Record it.** The new level goes into the capability catalog, and the gateway applies it from then on.

A higher level does not remove every yes. The board also decides which changes may then run while a person watches. Until it does, a move still waits for a named approver. A message cannot be unsent, so sending keeps a second person.

A level does not cover every harm. When Anna describes her symptoms, the assistant changes nothing, yet bad advice can hurt her. A named clinical owner, with the authority to change or stop the advice, answers for it.

## My position

Set a level for each tool. My AI Agentic Reference Architecture calls the principle **least agency**: give an agent the lowest autonomy that does the job.

- **Rate the tool, as OpenAI does.** Ask what a wrong action costs, whether it can be undone and what data it touches. Singapore's framework for agentic AI also counts access to sensitive data in the risk of a use case.
- **Let permitted reads run.** I side with AWS, Anthropic and OpenAI against asking a person about everything.
- **Hold costly changes for people.** No model approves a change to a patient's record here, although Anthropic and OpenAI let one approve some actions in their coding tools.
- **Raise a level on evidence, with names on it.** AWS also asks for a business owner and a technical lead. Unlike one AWS blog design, a score never promotes a tool by itself.
- **Stay stricter at supervised.** AWS's scope asks no further approval there. I keep one on a change of medium impact until the board allows otherwise, and on any change that is costly or hard to undo, a message among them.

Priya switches tools on for an assistant within the approved level. She cannot raise it. Nor can a user's "always allow" setting, such as the one Anthropic's apps offer.

I rejected one setting for the whole programme. Approving everything spends people's attention on harmless searches. Letting everything run leaves a costly change with nobody checking.

I would change my mind about a level for each tool if teams could not keep the ratings current, so that tools ran at levels nobody had reviewed.

![Logical view of the levels: a read at no agency runs, a medication change and a closed clinic's day are held at prescribed, the clinic tool rises to supervised on evidence, and Priya cannot raise a level](assets/picture.png)

*Logical view: tools by level and how one rises, from my AI Agentic Reference Architecture; the level names are AWS's.*

## Behind this answer

![ArchiMate view "How much alone": the goal and the principle Least agency, who approves a rise of a tool's level, and the paths of a read and of a change](assets/archimate.png)

*ArchiMate view "How much alone", from the model of my AI Agentic Reference Architecture.*

The logical view is my drawing of the levels and of one tool's rise. The ArchiMate view comes from the model and shows what stands behind the answer.

- **TOGAF phases:** the goal and the principle in the Preliminary phase and Architecture Vision (violet), the rise of a level and the people in Business Architecture (yellow), the two paths in Information Systems Architectures (cyan).
- **What it shows:** a read at no agency and a change at prescribed, both through the tool gateway (centre). The capability catalog (bottom left) records each tool's level. The assistant appears under the model's name, agent runtime and reasoning engine (left, above the capability catalog). The end user is the person who asked, and the audit record holds each yes or no.

## What this changes for you

- **Integration architect.** Give each tool a stated level and record it where the gateway reads it. To raise one, change that record, within the limit the board sets for the assistant.
- **Security architect.** Rate each tool before release and enforce its level at the gateway. Refuse a tool that lacks the controls of its level.
- **Data architect.** A read is the safest start, and it still sees health data. Make the sensitivity of the data part of each rating.

## Why the business should care

**Bottom line:** let permitted searches run, keep a person on costly changes, and widen the assistant's freedom only on evidence.

- **Budget:** each approval costs staff time. Count how many there are and how long each takes.
- **Value:** ask for approval of everything and the assistant saves little.
- **Risk:** once a wrong batch of messages reaches patients, it cannot be taken back.
- **Accountability:** the business process owner and a technical lead sign each rise; your governance board decides what then runs without a prior yes.

**Ask your chief operating officer:** what is the largest mistake you would accept with nobody checking first, and who signs to raise that limit?

## Four questions for your board

1. For each tool an assistant can call, what is its level, and which business process owner approved it?
2. What can a wrong action cost, can it be undone, what data does it touch, and where is that written down?
3. How many approvals does each tool ask for in a week, and how long does each take?
4. What evidence would raise a tool by one level, and who signs?

## What no source says

- No source I used names an autonomy level for each tool. Joining AWS's level names to a rating of each tool is my reading.
- None sets a level from a class of data by a defined rule.
- None requires a governance board to approve each rise. AWS names a technical lead, a business owner and other stakeholders.
- The evidence I ask for before a rise, and the approvals I keep at supervised, are my positions. So are Priya's limit and the limit on "always allow".
- The health guidance I read does not say one named clinician answers for symptom advice. A UK national commission recommends that responsibility fit the role, with the authority and resources to carry it.
- The matrix graphic on AWS's page is an image that I did not see. The closed clinic is my invented example.

## Receipts

| Claim | Kind | Source | Dated |
|---|---|---|---|
| Four agency scopes and who approves at each | Vendor guidance | AWS, "Agentic AI Security Scoping Matrix", https://aws.amazon.com/ai/security/agentic-ai-scoping-matrix/, page text read, graphic not seen | |
| Actions sorted by impact and reversibility: run, notify, approve | Vendor architecture guidance | AWS Well-Architected, Agentic AI Lens, "AGENTREL02-BP05", https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/agentrel02-bp05.html, read in full | |
| A higher autonomy level needs several approvers, a technical lead and a business owner among them | Vendor architecture guidance | AWS Well-Architected, Agentic AI Lens, "AGENTOPS06-BP03", https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/agentops06-bp03.html, read in full | |
| Approval of everything becomes a reflex | Vendor blog | AWS Security Blog, "Four security principles for agentic AI systems", https://aws.amazon.com/blogs/security/four-security-principles-for-agentic-ai-systems, read in full | 2 Apr 2026 |
| Start in a lower scope and advance as confidence grows | Vendor blog | AWS Security Blog, "The Agentic AI Security Scoping Matrix: A framework for securing autonomous AI systems", https://aws.amazon.com/blogs/security/the-agentic-ai-security-scoping-matrix-a-framework-for-securing-autonomous-ai-systems/, read in full | 21 Nov 2025 |
| A design that promotes an agent automatically by score | Vendor blog | AWS Architecture Blog, "Closing the AI agent trust gap with graduated autonomy", https://aws.amazon.com/blogs/architecture/closing-the-ai-agent-trust-gap-with-graduated-autonomy/, read in full | 26 Aug 2026 |
| Each tool rated low, medium or high; a person for high-risk actions until confidence grows | Vendor guidance | OpenAI, "A practical guide to building agents", https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf, text read | |
| A second agent approves at one boundary of a coding tool; frequent prompts push users to weaker settings | Vendor research blog | OpenAI, "Auto-review of agent actions without synchronous human oversight", https://alignment.openai.com/auto-review, read in full | 30 Apr 2026 |
| Risk set by autonomy level and the impact of a wrong action | Vendor architecture guidance | Microsoft Cloud Adoption Framework, "Architecture and governance for AI agents", https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/governance-security-across-organization, read in full | 14 Nov 2026 |
| Assisting to executing is the clearest risk signal; move to a higher tier as scope or autonomy grows | Vendor guidance | Microsoft Learn, "Govern agents by risk", https://learn.microsoft.com/en-us/agents/center-of-excellence/govern-agents-risk, read in full | 22 Oct 2026 |
| A central team of experts owns the autonomy limits | Vendor guidance | Microsoft Learn, "Define roles, responsibilities, and decision rights", https://learn.microsoft.com/en-us/agents/center-of-excellence/roles-responsibilities, read in part | 14 Jul 2026 |
| Approval for high-risk or irreversible actions | Vendor guidance | Microsoft Learn, Zero Trust, "Identify risk for autonomous agentic AI systems", https://learn.microsoft.com/en-us/security/zero-trust/sfi/manage-agentic-risk, article read | 4 Nov 2026 |
| The model must not decide when review is needed | Vendor blog | Microsoft Security Blog, "Defense in depth for autonomous AI agents", https://microsoft.com/en-us/security/blog/2026/05/14/defense-in-depth-autonomous-ai-agents, read in full | 14 May 2026 |
| Human oversight and approval strongly recommended; healthcare and hard-to-reverse data changes named | Vendor use guidelines | Google Cloud, "Agentic AI Responsible Use Guidelines", https://cloud.google.com/terms/agentic-ai-use-guidelines, guideline text read | 12 Oct 2026 |
| People keep control, particularly before high-stakes decisions | Vendor guidance | Anthropic, "Our framework for developing safe and trustworthy agents", https://www.anthropic.com/news/our-framework-for-developing-safe-and-trustworthy-agents, read in full | 4 Aug 2025 |
| Mandating approval of every action adds friction without necessarily adding safety | Vendor research | Anthropic, "Measuring AI agent autonomy in practice", https://www.anthropic.com/research/measuring-agent-autonomy, body read | 18 Feb 2026 |
| A user can set each action to always allow, needs approval or block | Vendor article | Anthropic, "Trustworthy agents in practice", https://www.anthropic.com/research/trustworthy-agents, read in full | 9 Apr 2026 |
| A model approves each action in a coding tool and blocks irreversible ones | Vendor blog | Anthropic, "How we built Claude Code auto mode", https://www.anthropic.com/engineering/claude-code-auto-mode, read in part | 25 Mar 2026 |
| Explicit human gates for irreversible actions in highly agentic workflows | Vendor architecture guidance | Salesforce Architects, "Determining Agentic and Traditional Workflow Automation", https://architect.salesforce.com/docs/architect/decision-guides/guide/determining-agentic-vs-traditional-workflow-automation, read in full | |
| Autonomy granted step by step, by policy | Vendor interview | Salesforce, "How to Give AI Autonomy Without Letting It Run Wild", https://www.salesforce.com/news/stories/giving-ai-autonomy-without-running-wild/, read in full | 6 Oct 2026 |
| Agent actions sorted by impact, likelihood and reversibility | Government guidance | Cyber security agencies of Australia, the United States, Canada, New Zealand and the United Kingdom, "Careful adoption of agentic AI services", https://www.cyber.gc.ca/en/guidance/careful-adoption-agentic-ai, read in part | 1 May 2026 |
| Sensitive data counts in the risk of a use case | Government framework | Infocomm Media Development Authority, Singapore, "Model AI Governance Framework for Agentic AI", https://www.imda.gov.sg/assets/d1e45a56-d898-4b9f-972e-8ae94be1a5a5.pdf, read in part | Updated 5 Jun 2026 |
| Responsibility fits the role, with authority and resources | Commission recommendation | UK National Commission, "Recommendations for a future regulatory framework", https://assets.publishing.service.gov.uk/media/6aa2662962ec7fe7bedf52b9/Full_National_Commission_Report_-_Publication__1_.pdf, read in part | 10 Sep 2026 |
| Least agency; a level for each tool; the evidence for a rise; business process owner and technical lead approve it; at supervised a move waits until the board allows otherwise and a message keeps a second person | My position | My AI Agentic Reference Architecture, and my own reading where "What no source says" states it | |

**Next: part II, what agents know. Raw tables or governed data products?**
