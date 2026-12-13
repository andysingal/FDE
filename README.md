# FDE
<img width="931" height="382" alt="Screenshot 2026-12-13 at 1 06 25 PM" src="https://github.com/user-attachments/assets/fbaa7e4e-5bf7-4a06-87e5-8104637a010c" />

<img width="947" height="562" alt="Screenshot 2026-12-13 at 1 07 11 PM" src="https://github.com/user-attachments/assets/4bab9713-9c2d-4c9b-8808-691fb73e3f82" />

<img width="901" height="385" alt="Screenshot 2026-12-13 at 1 08 15 PM" src="https://github.com/user-attachments/assets/59d523f5-ca3a-4777-a8a4-dc5588369755" />

### Agent build and review 

<img width="886" height="440" alt="Screenshot 2026-12-13 at 1 12 10 PM" src="https://github.com/user-attachments/assets/67028210-35a3-4669-aafe-0f700f55e39d" />

<img width="912" height="458" alt="Screenshot 2026-12-13 at 2 42 11 PM" src="https://github.com/user-attachments/assets/f378dc4c-012d-41a7-a0d7-5d9ff3d5d811" />


### Three Project kinds lead 

- Support Agents ... Chat and vice like Demo store
- Back office agents ... Finance checks, claims, purchasing
- Knowledge Assistant.... Answers that point to the source
- Old code updates
- Document processing

<img width="924" height="434" alt="Screenshot 2026-12-13 at 2 52 47 PM" src="https://github.com/user-attachments/assets/514e363c-90d3-44af-aed6-077554d91e4b" />

<img width="912" height="344" alt="Screenshot 2026-12-13 at 2 57 11 PM" src="https://github.com/user-attachments/assets/a2c48f6a-f5d5-4383-aa84-78e78b2fd264" />

### Questions to ask during discovery:
- Users
- Goals
- Numbers
<img width="911" height="322" alt="Screenshot 2026-12-13 at 3 02 52 PM" src="https://github.com/user-attachments/assets/92853bb8-451a-4261-87f9-ffb98326678d" />
----- Ledgerline, the ERP.. Orders, shipments, invoices, returns.
  ---- Atlas.. The Store: catalog, prices, company contracts
  --- ServiceNow: The help desk .. cases and live chats
  --- Deliver statuses in a file
  <img width="893" height="423" alt="Screenshot 2026-12-13 at 3 07 38 PM" src="https://github.com/user-attachments/assets/a5fa7feb-a622-4b4d-8171-9f3447aa63fc" />


- Data

<img width="892" height="447" alt="Screenshot 2026-12-13 at 2 58 15 PM" src="https://github.com/user-attachments/assets/65a14410-11bb-46b9-b737-224395a6f21f" />

```
 
## Tue 6 Oct 2026 — session with Marco Rossi (Head of Customer Support) + 2 agents

### Agent observations
- Agents handle two frequent questions:
  - "Where is my order?"
  - "How do I return this?"
- Current process involves checking multiple information sources.
- Existing sources reviewed:
  - Return policies in Confluence.
  - Help pages.
  - Historical support chats.
- The team spends time locating information and composing answers.
- Marco reported that approximately four in ten chats concern order status. **Needs validation against the ServiceNow sample.**

### Evidence to collect
- Obtain the ServiceNow sample and calculate the actual percentage of order-status conversations.
- Review a representative sample of return-related conversations.
- Identify the information agents need to answer each question.
- Record how often agents need to escalate or ask customers for additional information.
- Establish baseline handling time for both workflows.

---

## Initial discovery synthesis

### 1. Business problem
DemoStore is considering a chatbot, but the underlying problem has not yet been quantified.

The initial discovery suggests:
- Customers experience delays when contacting support.
- Support agents spend time answering repetitive questions.
- Information is distributed across several internal knowledge sources.
- Leadership is concerned about increasing support costs and customer waiting times.

### 2. Stakeholder perspectives

**Executive sponsor — Lena Brandt**
- Wants a measurable business outcome rather than simply launching a chatbot.
- Needs short updates, numbers and clear decisions.
- Is concerned about adoption, wasted investment and reputational risk.
- Wants to understand what will be different within three months.
- Prefers not to attend agent discovery sessions because agents communicate more openly without management present.

**Head of Customer Support — Marco Rossi**
- Identifies order-status questions as a significant source of support volume.
- Reports that customers can wait up to twenty minutes during sales.
- Wants to improve how the team handles repetitive questions.

**Support agents**
- Their actual workflows and pain points need further validation.
- Shadowing is important to understand the difference between documented procedures and real working practices.

---

## 3. Problem statement

Customers contacting DemoStore support about order status and returns may experience unnecessary delays because agents need to locate information across different systems and knowledge sources.

This creates a potential opportunity to reduce repetitive work, improve response times and help agents find accurate answers faster.

This is an initial hypothesis, not yet a validated business case.

---

## 4. Initial use-case opportunities

### Use case A — Order status
- Identify the customer's order.
- Retrieve the latest available order status.
- Explain the status in clear language.
- Direct the customer to a human agent when information is unavailable or requires investigation.

### Use case B — Return policy questions
- Retrieve the relevant return policy.
- Answer common questions using approved documentation.
- Explain the next steps in the return process.
- Escalate exceptions or ambiguous cases to a human agent.

**Important:** These are candidate workflows. Data access, system integration, business rules and permissions must be validated before implementation.

---

## 5. Initial hypotheses to validate

| Hypothesis | Validation method |
|---|---|
| Order-status questions represent a significant share of support volume. | Analyze ServiceNow conversations. |
| Customers wait longer during sales periods. | Compare waiting times across periods. |
| Agents spend considerable time searching for information. | Observe live support sessions. |
| Return questions can be answered using existing documentation. | Test against real, anonymized examples. |
| Automating repetitive questions could reduce support workload. | Establish baseline and run a controlled pilot. |

---

## 6. Success metrics

Establish baselines before setting targets.

- Average customer waiting time.
- Average handling time per conversation.
- Percentage of conversations about order status.
- Percentage of conversations about returns.
- First-contact resolution rate.
- Escalation rate.
- Agent time spent searching for information.
- Customer satisfaction.
- Answer accuracy and policy compliance.
- Self-service resolution rate, if automation is introduced.

The three-month outcome should be agreed with Lena before defining numerical targets.

---

## 7. Risks and constraints

- **Adoption risk:** Customers and agents may not use the solution.
- **Accuracy risk:** Incorrect order information or return-policy guidance could damage trust.
- **Integration risk:** Order information may not be accessible through the required systems.
- **Knowledge risk:** Existing documentation may be incomplete or outdated.
- **Reputational risk:** A public-facing chatbot could make incorrect promises.
- **Measurement risk:** Current pain points and reported figures have not yet been independently verified.

A human escalation path and clear boundaries for automated answers will be important.

---

## 8. Open discovery questions

### Business
- What specific outcome does Lena expect after three months?
- Is the priority reducing support costs, reducing waiting time, or improving customer satisfaction?
- What is the current support volume?
- How does support demand change during sales periods?

### Customer support
- How many conversations concern order status?
- How many concern returns?
- Which questions take the longest to resolve?
- What causes an agent to escalate a conversation?
- Which parts of the process require human judgment?

### Technical
- Which system is the source of truth for order status?
- Is ServiceNow the source of historical support data?
- Can order information be accessed through an API?
- Where are the approved return policies maintained?
- How frequently is the documentation updated?
- What authentication and customer-data permissions are required?

### Operational
- Who owns the knowledge base?
- Who approves changes to customer-facing answers?
- Who monitors answer quality?
- What should happen when the system cannot confidently answer?

---

## 9. Proposed next steps

1. Obtain and analyze the ServiceNow conversation sample.
2. Validate the reported order-status conversation percentage.
3. Complete agent shadowing and document the actual workflows.
4. Map the order-status and returns processes from customer question to resolution.
5. Identify the systems and data required for each workflow.
6. Review knowledge-base quality and ownership.
7. Establish baseline performance metrics.
8. Select one narrow, high-volume use case for a potential pilot.
9. Agree on measurable three-month success criteria with Lena.
10. Present findings, risks and a recommended next step to the sponsor.

---

## 10. Current FDE assessment

**Discovery status:** Early discovery — problem not yet quantified.

**Strongest initial opportunity:** Order-status questions, subject to validation of conversation volume and data accessibility.

**Secondary opportunity:** Common return-policy questions, subject to knowledge quality and policy validation.

**Main blocker:** Insufficient verified evidence to establish the business case or select an implementation approach.

**Recommended immediate action:** Validate the ServiceNow sample and complete agent workflow observation before proposing a chatbot architecture.

**FDE principle:** Understand the operational problem first. Do not assume that building a chatbot is the solution simply because the sponsor requested one.

---

*Note: This document contains a mixture of interview observations, initial hypotheses and proposed discovery activities. Hypotheses and proposed activities should not be represented as confirmed customer findings.*
```
Write docs/problem-statement.md (one page: who has the problem, what it costs today, what success looks like) and docs/requirements.md (user stories with acceptance criteria, non-functional requirements, open questions). Use only what the notes say. Anything the notes do not answer goes under open questions

For every requirement and every number in both files, add in brackets the line of docs/discovery-notes.md it comes from. If a statement has no line in the notes, move it to open questions 

Use in claude to answer it 

make sure to save everything 

git diff --stat 

<img width="979" height="497" alt="Screenshot 2026-12-13 at 5 10 46 PM" src="https://github.com/user-attachments/assets/74e48679-f6cb-4ecb-9dea-e920cad41619" />



### Useful Repo

[FDE-course](https://github.com/priyankavergadia/fde-cookbook)

[FDE-couse-II](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap)



