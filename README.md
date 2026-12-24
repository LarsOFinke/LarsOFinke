# Hi, I'm Lars 👋

**Junior Software Developer | Backend · Automation · Linux**

📍 Hamburg, Germany · [Portfolio](https://portfolio-finke.de/)

I'm a junior software developer who recently completed a two-year retraining program in software development.

I enjoy building practical tools and applications, but I'm equally interested in how software fits together, gets deployed, and stays maintainable over time.

Many of my projects started with questions I couldn't answer yet. I wanted to understand the software lifecycle beyond writing application code — from APIs and databases to Linux servers, CI/CD, automated deployments, and long-term maintenance.

That curiosity led me to explore different technologies, identify knowledge gaps, and work through problems beyond the scope of my formal training.

It also shaped a broader interest: understanding how AI-assisted development can be used effectively, critically, and responsibly — an interest that eventually led to my independent research project, **VERITAS**.

## 🧰 Featured projects

My projects cover different aspects of software development — from building full-stack applications and automating Linux systems to deploying services and exploring more reliable human–AI workflows.

### 1. [WoSB – Royal Blackwater Fleet](https://github.com/LarsOFinke/WoSB-Website)

**Java 21 · Spring Boot 4 · Vue 3 · PostgreSQL · Flyway · OpenAPI · Docker · NGINX**

A full-stack fleet operations portal for *World of Sea Battle*, developed with a focus on maintainable backend architecture, API design, and reliable deployment.

The application combines a Vue 3 frontend with a Java/Spring Boot backend and PostgreSQL persistence. Its backend follows a clearly separated architecture: controllers handle HTTP endpoints, services encapsulate business logic and transactions, repositories manage database access, and mappers provide explicit conversion boundaries.

Key areas of implementation include:

- REST API design and contract management using OpenAPI.
- Spring Security and structured backend architecture.
- Database schema management and versioned migrations with Flyway.
- Separation of frontend, backend, and infrastructure concerns.
- Automated Java, frontend, integration, and infrastructure tests.
- CI/CD workflows and reproducible release builds.
- Checksum-protected release artifacts and automated deployment.
- Separate test and production environments.
- Deployment and recovery workflows designed for maintainability.

This project represents my main practical focus in application development, particularly backend engineering, system architecture, and the complete lifecycle of a web application.

### 2. [Linux-Utilities](https://github.com/LarsOFinke/Linux-Utilities)

**Python · Bash · Linux · SSH · CLI · Automation**

A modular collection of Linux administration and automation tools designed to simplify recurring system tasks and provide reusable, maintainable utilities.

The project has evolved beyond individual shell scripts into a centralized management environment for installing, updating, and removing independent tools and system components.

Key areas of implementation include:

- Modular architecture with clearly separated functional components.
- Interactive CLI and explicit command-line operation.
- Centralized setup, update, and uninstall workflows.
- Independent module installation and removal.
- Local and remote execution via SSH.
- User-level and system-wide installation modes.
- Registry-based tracking of installed components.
- File-integrity checks before replacing existing installations.
- Build dependency detection and controlled installation handling.
- Packaging of commands into standalone Linux executables.

The project explores practical automation, safe system modifications, software distribution, and the challenges of maintaining tools across different Linux environments.

### 3. [Cooking-Planner](https://github.com/LarsOFinke/Cooking-Planner)

**Python · Kivy · SQLAlchemy · SQLite · GitHub Actions · Pytest**

A local-first desktop application for browsing recipes, planning meals, estimating ingredient costs, and preparing shopping lists.

The application targets Windows and Linux and supports both English and German recipes. It uses a Kivy-based graphical interface connected to local Python services, with SQLAlchemy and SQLite handling persistent data.

Key areas of implementation include:

- Separation of frontend, backend services, and data access.
- Local database persistence and structured data management.
- Recipe browsing, filtering, and detailed cooking instructions.
- Meal planning with days, meal slots, and serving quantities.
- Ingredient management and cost estimation.
- Automated frontend and backend testing.
- Code quality checks and test coverage requirements.
- Cross-platform packaging for Linux and Windows.
- Automated quality checks and package builds through GitHub Actions.

This project focuses on translating a practical everyday problem into a usable desktop application, while exploring application architecture, data persistence, testing, and distribution.

**Project status:** Active development / Alpha testing.

### 4. [PI-Server-Infrastructure](https://github.com/LarsOFinke/PI-Server-Infrastructure)

**Linux · Docker Compose · NGINX · PostgreSQL · Bash · Uptime Kuma**

A modular infrastructure setup for Raspberry Pi and Debian-based hosts, designed to make server provisioning and service management reproducible and maintainable.

The project provides an automated foundation for running containerized services, including reverse proxying, database services, monitoring, and backup workflows.

Key areas of implementation include:

- Modular host provisioning and configuration.
- Docker Compose-based service orchestration.
- NGINX reverse proxy configuration.
- PostgreSQL deployment and initialization.
- Monitoring with Uptime Kuma.
- SSH hardening and firewall configuration.
- Environment-based configuration management.
- Reusable shell libraries for logging, validation, and error handling.
- Automated service management and health checks.
- Database and data backup and restore workflows.
- Separate Raspberry Pi and VPS deployment configurations.

The project also integrates with Linux-Utilities through a shared VPS gateway component, demonstrating how independently developed tools can be combined into a larger infrastructure setup.

### 5. [VERITAS](https://github.com/LarsOFinke/VERITAS)

**LLMs · Research Methodology · Requirements Engineering · AI Quality Assurance**

*Verification, Epistemic Research, Inquiry, Transparency and Self-Correction.*

An independently initiated research and development project that emerged from practical experience with AI-assisted work in professional contexts.

Recurring observations about limitations, failure modes, and opportunities in human–AI collaboration led to the idea of systematizing these experiences into a structured methodological framework.

VERITAS explores evidence-based reasoning, critical inquiry, bias mitigation, transparent verification, and responsible human–AI collaboration.

Its development includes documented research workflows, case studies, decision records, testable hypotheses, and an evaluation protocol intended to support future independent validation.

The project represents a methodological extension of my practical work with AI: not merely using AI to accelerate development, but examining how its contributions can be critically evaluated and integrated into reliable workflows.

**Project status:** Ongoing methodological development. Its practical effectiveness has not yet been systematically validated.

## 🧭 How I approach development

I value KISS, pragmatic design, maintainable project structures, and a good developer experience. I prefer solutions that are understandable and practical over unnecessary complexity.

My approach is driven by curiosity, a willingness to question assumptions, and an interest in understanding how individual components interact within a larger system.

I try to balance practical implementation with clear requirements, appropriate testing, and an awareness of potential failure points.

Not everything works on the first attempt. I've spent plenty of time troubleshooting API performance, refactoring deployment scripts, and testing configurations until they behaved as intended. Those problems have been some of my most valuable learning experiences.

I'm continuously strengthening my technical foundations, particularly in backend development, Linux infrastructure, security, and system reliability.

## 🤖 AI-assisted development & critical thinking

I use AI-assisted development tools and coding agents extensively for implementation, debugging, exploring unfamiliar technologies, and improving development workflows.

For me, AI is a development tool — not a substitute for technical understanding or responsibility.

I don't consider generated output inherently correct. I focus on understanding the systems I'm building, reviewing proposed changes, and verifying their behavior through appropriate tests and practical validation.

The level of scrutiny should match the potential impact of a change. Security-sensitive logic, database migrations, networking, and infrastructure configuration deserve particular attention.

My interest in this topic goes beyond day-to-day productivity.

Through practical experience with AI-assisted work, I became increasingly interested in recurring challenges in human–AI collaboration:

- Confirmation bias and uncritical agreement (sycophancy)
- Ambiguous requirements and differing interpretations
- Unsupported claims and insufficient evidence
- Systematic verification and quality assurance
- Recognizing uncertainty and correcting incorrect assumptions
- Constructive discourse and collaborative knowledge development
- Transparency and reproducibility in research processes

These observations became the starting point for **[VERITAS](https://github.com/LarsOFinke/VERITAS)**.

The project explores how AI can support critical thinking rather than merely reinforce existing beliefs. Its development itself involves documented human–AI collaboration, with an emphasis on transparency, self-correction, and future empirical evaluation.

The principles explored in VERITAS also influence my software development approach: questioning assumptions, investigating unexpected behavior, and being willing to revise a solution when new evidence challenges the original approach.

> We seek understanding, not victory.
>
> We gather knowledge, not ammunition.

I believe the value of AI-assisted development lies not simply in generating code faster, but in combining its capabilities with human judgment, technical understanding, and responsibility for the results.

## 🔧 Technologies & methods I've worked with

### Technical skills

| Area | Technologies |
|---|---|
| Backend & databases | Java, Spring Boot, REST APIs, SQL, PostgreSQL, Flyway |
| Scripting & automation | Python, Bash, Linux, SSH |
| Frontend & desktop | Vue 3, JavaScript, Kivy |
| Infrastructure & delivery | Docker, Docker Compose, NGINX, GitHub Actions, CI/CD |

### Development practices

| Area | Methods & practices |
|---|---|
| Software quality | Automated testing, debugging, refactoring |
| Software design | Requirements clarification, pragmatic architecture, maintainability |
| Infrastructure | Deployment automation, system administration, backup and recovery |
| AI-assisted development | Coding agents, prompt engineering, structured AI workflows |
| Quality assurance | Verification, evidence evaluation, bias mitigation, quality gates |
| Research & evaluation | Hypothesis development, decision documentation, evaluation design, research transparency |

## 🤝 What I'm looking for

I'm interested in junior backend development, application development, internal tools, Linux automation, and infrastructure-adjacent development.

I enjoy understanding how different parts of a system work together, while continuing to strengthen my technical fundamentals and learn from more experienced developers.

I'm particularly interested in environments that value maintainable software, pragmatic engineering, knowledge sharing, and thoughtful use of modern development tools.

I'm eager to contribute to real-world projects, learn from experienced colleagues, and grow into a developer who builds software that is not only functional, but also understandable, reliable, and maintainable.

Feel free to explore my repositories or visit my [portfolio](https://portfolio-finke.de/).
