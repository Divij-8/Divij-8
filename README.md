<p align="center">
  <img src="assets/divij.png" width="100%" alt="Divij Mazumdar · Backend engineering and AI infrastructure · Hyderabad, India">
</p>

<p align="center">
  <strong><a href="https://www.linkedin.com/in/divij-mazumdar-b59016261/">LinkedIn ↗</a></strong>
  &nbsp; · &nbsp;
  <a href="#selected-work">Work</a>
  &nbsp; · &nbsp;
  <a href="#toolkit">Toolkit</a>
  &nbsp; · &nbsp;
  <a href="#certifications">Credentials</a>
</p>

I’m **Divij**, a B.Tech student in **Artificial Intelligence & Data Science at KL University Hyderabad**. I build backend services and the infrastructure that connects AI agents to tools and data.

My favorite problems involve timing and trust. Can a friend join a group at the exact moment an invite is revoked? Who gets to decide which tools an AI agent can use?

## Selected work

### 01 &nbsp; [Covo](https://github.com/Divij-8/Covo) &nbsp; · &nbsp; Plans for private groups

I built Covo to turn “we should go there” into a plan. Friends can save places in Hyderabad, compare schedules, vote on a route, and share photos after the outing.

<a href="https://covo-hyd.vercel.app/"><img src="https://raw.githubusercontent.com/Divij-8/Covo/main/docs/previews/discover-desktop.jpg" width="100%" alt="Covo’s discovery screen with Charminar and a selection of places in Hyderabad"></a>

**Inside the backend** · A single WhatsApp link can bring in the whole group. To handle a join and a revocation arriving together, I made both operations update the same invitation row. PostgreSQL orders the writes, and a unique constraint prevents duplicate memberships.

`Next.js` `TypeScript` `FastAPI` `PostgreSQL` `Supabase Auth` `Vercel`

[**Open Covo ↗**](https://covo-hyd.vercel.app/) &nbsp; · &nbsp; [Source](https://github.com/Divij-8/Covo) &nbsp; · &nbsp; [Invitation tests](https://github.com/Divij-8/Covo/blob/main/apps/api/tests/test_invitations_api.py) &nbsp; · &nbsp; [Photo credits](https://covo-hyd.vercel.app/credits)

---

### 02 &nbsp; [VaultCore](https://github.com/Divij-8/VaultCore) &nbsp; · &nbsp; Double-entry ledger

**What happens when a transfer is retried?** VaultCore uses idempotency keys to recognize repeated requests. It locks accounts in a consistent order and records the debit and credit in one transaction.

`Java 21` `Spring Boot` `PostgreSQL` `Redis` `Testcontainers`

### 03 &nbsp; [AegisMCP](https://github.com/Divij-8/AegisMCP) &nbsp; · &nbsp; AI tool security

**Should an agent be allowed to run this tool?** AegisMCP checks the caller, policy, and risk before a request reaches an MCP server. The gateway can allow the call, deny it, or pause for human approval. An audit trail records the decision.

`TypeScript` `Fastify` `MCP` `PostgreSQL`

### 04 &nbsp; [MarketAtlas](https://github.com/MarketAtlasX/MarketAtlas) &nbsp; · &nbsp; Geopolitical intelligence

**What evidence connects an event to a market?** I collaborate on a real-time globe where users can select an event, trace its potential effects on assets, and question an AI assistant grounded in the same evidence they see.

`React` `WebGL` `FastAPI` `Celery` `WebSockets`

## Toolkit

| Area | Technologies |
| :--- | :--- |
| Languages | Java, Python, TypeScript, JavaScript, SQL |
| Services & data | Spring Boot, FastAPI, Fastify, PostgreSQL, Redis, MySQL |
| AI systems | Tool calling, MCP, retrieval-augmented generation, knowledge graphs |
| Web | Next.js, React, Vite, Tailwind CSS |
| Infrastructure | AWS, Azure, Docker, GitHub Actions |

## Certifications

- **AWS** · Certified Cloud Practitioner
- **Microsoft** · Azure Fundamentals (AZ-900)
- **MongoDB** · Associate Developer
- **Automation Anywhere** · Certified Advanced RPA Professional

Currently preparing for **AWS Certified Solutions Architect – Associate**.

---

<p align="center">
  <strong>Working on a backend or AI infrastructure problem?</strong><br>
  <a href="https://www.linkedin.com/in/divij-mazumdar-b59016261/">Let’s connect on LinkedIn ↗</a>
  &nbsp; · &nbsp; <a href="https://github.com/Divij-8?tab=repositories">Browse all repositories</a>
</p>
