# Mauricio Zuniga

Portland, OR 97219 | (503) 583-8697 | mauricio.zuniga.salas@gmail.com

---

Team leader, data-intensive architect, and full-stack engineer with 20+ years building information systems, data pipelines, and automation platforms. I thrive on optimization, reverse-engineering complex projects, and creating business intelligence solutions for organizations of all sizes.

---

## Experience

### Director, Digital Solutions — Western Fire Chiefs Association
**Wilsonville, OR | August 2023 - Present**

Sole engineer responsible for the WFCA's entire digital ecosystem: a real-time wildfire intelligence map (485K monthly users), a fire service news/jobs platform (627K total users, $700K+/yr revenue), and supporting infrastructure.

**WFCA Fire Map** — Transformed a basic wildfire tracking tool into a high-demand wildfire intelligence platform serving 485K monthly active users.

- Reverse-engineered the entire legacy application (Next.js, Mapbox GL JS, Redux, GeoServer, AWS RDS) with no documentation and rebuilt the engineering foundation
- Built a satellite fire detection system ingesting data from 5 NASA FIRMS sensors (MODIS, VIIRS SNPP, VIIRS NOAA-20/21, Landsat), served via GeoServer MVT vector tiles for 10x performance
- Engineered event-driven integrations with NOAA satellite SNS topics for near real-time lightning strikes and GOES fire detections — eliminating polling latency
- Unified 3 camera networks (ALERTWest, 511, Windy), built wind flow animation from HRRR/GFS models, and integrated smoke, lightning forecast, and SPC weather layers — 32 map layer toggles total
- Built auto-heal monitoring system: Lambda checks 21 pipelines every 15 min, auto-restarts containers, sends SMS/email alerts until resolved
- Implemented 4-gate CI/CD pipeline (lint/build/typecheck, config validation, security scan, E2E tests) and reduced deploy time from 20-minute Docker rebuilds to 30-second git-pull deploys
- Scaled infrastructure from t3.medium (4GB) to t3.xlarge (16GB) with CloudWatch memory monitoring and auto-restart

**Daily Dispatch** — Architected an AI-first CMS platform on Django with automated content curation before the vendor breach, then rebuilt the entire news platform from scratch after the breach took the previous vendor's site permanently offline.

- Built a complete WordPress Multisite platform from the ground up faster than the breached vendor could recover their backups — restoring $700K+/yr in jobs revenue from zero
- Engineered 500+ automated RSS data pipelines replacing a $100K/yr third-party content system, running every 6 hours with zero downtime since launch
- Built custom jobs board (57 E2E tests) with Square invoicing integration — now the fire service's primary job board at $700K+ annual revenue
- Customized MailPoet newsletter platform serving 40K subscribers across 20+ regional lists with 35 daily editions
- Developed 15+ custom WordPress plugins including Job Manager Extender, Event Submission, Feedzy Filter Helper, SEO Meta Generator, and MailPoet Ad Statistics
- Implemented daily disaster recovery via GitHub Actions — automated Cloudways server cloning to a separate Vultr data center


---

### Enterprise Applications Manager — Good Feet NW | SE | Dakotas
**Portland, OR | June 2022 - August 2023**

Engineered a serverless, event-driven data pipeline, warehousing, and automation platform to solve business problems across Salesforce, NetSuite, POS, and other digital systems.

- Built a custom Integration Platform (Python, Aurora MySQL, Talend Open Studio, AWS Lambda, AWS Glue, S3, AWS RDS) that saved $80K+/yr compared to commercial alternatives
- Won an RFP against a world-class consulting firm — our architecture and schema were selected as the model for the next generation of corporate systems
- Engineered foot traffic quantification solutions and extensive POS integrations across 30+ stores and multiple franchises
- Established marketing tracking strategy and schema using GA, GTM, and custom UTM tagging protocols
- Led data solutions and business intelligence infrastructure development, managing a small team and collaborating across departments

---

### CMD (Creative Media Development)
**Portland, OR | November 2014 - June 2022 (7 yrs 8 mos)**

**Digital Solutions Director** | June 2019 - June 2022
Architected Data Acquisition, Transformation, Visualization, and Automation projects for Marketing Intelligence serving Fortune 500 clients.

**Data Services Manager** | November 2015 - June 2019
Led the analytics department, improving processes, setting up tracking technologies, handling data infrastructure, and architecting automation solutions.

**Technical Director** | November 2014 - November 2015
Internal and external consulting, project management, and overseeing technical projects from estimate to deployment.

- Architected and managed entire analytics infrastructure (databases, Linux/Windows servers, cloud services)
- Engineered CI/CD plan for analytics portal: one-button deploys via Jenkins to multiple nodes
- Built analytics portal on Laravel/Postgres serving Fortune 500 clients with API integrations (GA, Facebook, Twitter, YouTube)
- Automated server management for 20+ Linux servers; created templated machines for rapid instance deployment
- Engineered and debugged SQL Server SSIS ETL processes through various APIs and data sources
- Created automatic tracking JavaScript for deployment through Google Tag Manager and Tealium — enabling click-level behavior analysis across all client pages
- Implemented Kanban/Agile methodologies with Jira; served as SCRUM master
- Collaborated with Intel, HP, and Microsoft on SSO, security, business logic, marketing automation, and API integration projects
- Completed migration project standardizing all clients to new portal version and data schemas

---

### Technical Lead / Lead Developer — TrustCloud.com
**Portland, OR | July 2013 - November 2014**

- Created proprietary APIs integrating Lexis Nexis, Backgroundchecks.com, and PayPal with traffic offense filtering and Pass/Warning/Fail system. First client: eBay Hire
- Engineered parallel distributed computing process on AWS (Gearman framework) — reduced a weeks-long workload to 2.5 days by computing 50,000 trust scores across 42 subcalculations
- Created and managed development and support team in India; built remediation protocols for background checks
- Managed 10 separate Ubuntu LAMP stacks and MySQL Servers on AWS

---

### Earlier Roles (2000 - 2012)

**Developer / Engineer** — StellarActive.com (2011-2012) | **VP / Sr Dev** — Clear Sky Innovations (2008-2011) | **Developer / PM** — Heritage Web Solutions, IT-Workforce, Nitroprint Inc (2005-2008) | **Developer** — Chaos Existence LLC (2000-2006)

Full-stack development, project management, and technical leadership across LAMP, .NET, and hybrid architectures. Key projects included InsureAudit (workers compensation auditing with database replication across 15+ nodes), POS systems, e-commerce platforms, and distributed inventory management.

---

## Open Source / Side Projects

**Agent Memory** — Persistent cross-session memory system for AI coding agents. Captures observations from tool calls and enables semantic + full-text hybrid search via PostgreSQL, pgvector, and local embedding models. Supports Claude Code, Codex, Anvil, and custom agents via REST API and MCP server.
*Python (FastAPI), Node.js, PostgreSQL 16, pgvector, sentence-transformers* | [github.com/metazen11/agent-memory](https://github.com/metazen11/agent-memory)

**Anvil** — Local-first AI coding agent runtime with a 10-phase autonomous delivery pipeline (plan, dev, code review, test, PR). Multi-backend LLM support (local GGUF, OpenAI, Anthropic, vLLM, MLX) with agent-memory integration and sandboxed execution.
*Python 3.12+ (FastAPI, LangGraph), 1024+ tests*

**Code Review Hooks** — Cross-platform quality hooks for AI coding agents and git. Enforces security scanning (OWASP patterns), simplicity checks, naming conventions, and documentation standards. Supports Claude Code, Codex, Gemini, and Anvil.
*Python, Node.js* | [github.com/metazen11/code-review-hooks](https://github.com/metazen11/code-review-hooks)

---

## Notable Clients & Partners

Intel · Microsoft · HP · Bank of America · IBM · eBay · Jeld-Wen

---

## Education

**University of Pennsylvania** — BSE Systems Science and Engineering (1995 - 1999)
Business and Information Systems Engineering

---

## Technical Skills

**Languages:** Python, SQL (PostgreSQL, MySQL, MSSQL Server), PHP, JavaScript/TypeScript, HTML/CSS, C#, Classic ASP

**Frameworks:** Next.js, React, Django, Laravel, Tailwind CSS, jQuery, HTMX, WordPress

**Cloud/Infrastructure:** AWS (Lambda, Glue, S3, RDS, EC2, SNS, SQS, CloudWatch), Azure (DevOps, Fabric), Google Cloud, Cloudflare, Docker, Nginx, Apache, GeoServer, Mapbox GL JS, GitHub Actions CI/CD

**Data:** ETL pipelines, Tableau, Talend Open Studio, SSIS, Apache Superset, Trino, SQLAlchemy, GeoJSON/MVT vector tiles, NASA FIRMS, NOAA satellite data

**AI/ML:** Claude Code, Codex, Anvil (built), LM Studio, Hugging Face, sentence-transformers, pgvector

**Tools:** Git, Jira, Asana, Slack, Microsoft Teams, Tableau, Datorama, Google Analytics, GTM, Google APIs, Tealium, Salesforce, NetSuite, Shopify, Square, MailPoet, SendGrid, Cloudways

**Practices:** Agile/Scrum, CI/CD, event-driven architecture, serverless, infrastructure monitoring, security hardening, OAuth/SSO

**Databases:** PostgreSQL, PostGIS, PostgREST, MySQL, SQL Server, pgvector
