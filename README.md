# Hi, I'm Hirdesh Kumar 👋
### Senior IT Manager & Enterprise Cloud / Full-Stack Architect
*Noida, India • [LinkedIn](https://linkedin.com/in/hirdeshv48) • [Email](mailto:hirdeshv48@gmail.com)*

---

### 👨‍💻 About Me
Experienced IT leader and enterprise software engineer overseeing web architectures, high-availability database engines, scalable backend workflows, and cloud-first infrastructure.

* 🏢 **Current Role:** Senior IT Manager at **Triveni Almirah Pvt. Ltd.**
* 🛠️ **Core Focus:** Enterprise Infrastructure, Scalable Microservices, Cloud Automation, and Database Reliability.
* 🚀 **Passionate About:** Building fault-tolerant transactional systems, automated pipelines, and cloud migrations.

---

### 🛠️ Core Competencies & Tech Stack

| Category | Technologies & Tools |
| :--- | :--- |
| **Cloud & DevOps** | ![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat&logo=microsoft-azure&logoColor=white) ![Linux](https://img.shields.io/badge/Linux_Ubuntu-FCC624?style=flat&logo=linux&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white) |
| **Backend & APIs** | ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![REST APIs](https://img.shields.io/badge/RESTful_APIs-005571?style=flat) |
| **Databases** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white) |
| **Enterprise Ops** | High-Availability Clustering, Payment Gateway Integrations, Network Monitoring, CI/CD |

---

### 📊 GitHub Activity & Metrics

* 🎯 **Contributions:** Maintaining Laravel packages, infrastructure examples and portfolio projects
* ⚡ **Workflows:** CI/CD Automation, High-Availability DB Clustered Backups, API Integrations
* 🔒 **Focus:** Enterprise Security, Zero-Downtime Deployments & Cloud Architecture

---

### 📬 Connect With Me
* **LinkedIn:** [linkedin.com/in/hirdeshv48](https://linkedin.com/in/hirdeshv48)
* **Email:** [hirdeshv48@gmail.com](mailto:hirdeshv48@gmail.com)
* **Organization:** [@VashishthaCorporation](https://github.com/VashishthaCorporation)


---

## Featured Projects

| Project | Focus |
| --- | --- |
| [Local LLM Workbench](https://github.com/hirdeshvashishtha/local-llm-workbench) | Ollama chat, structured extraction and embeddable website chatbot |
| [Job Hunt Workspace](https://github.com/hirdeshvashishtha/job-hunt-workspace) | Application tracking, Claude agents and skills, cloud deployment guide |
| [Laravel Vue Full-stack Starter](https://github.com/hirdeshvashishtha/laravel-vue-fullstack-starter) | Vue, Pinia, Vue Router, Vite and Laravel API with tests | 
| [Enterprise Laravel Docker](https://github.com/hirdeshvashishtha/enterprise-laravel-docker) | Laravel infrastructure with Docker, Nginx, MySQL and Redis |
| [Laravel Audit Vault](https://github.com/hirdeshvashishtha/laravel-audit-vault) | Eloquent audit logging and change tracking |
| [Laravel WebP Turbo](https://github.com/hirdeshvashishtha/laravel-webp-turbo) | Image conversion and responsive delivery |
| [Omni-Pay Webhook Shield](https://github.com/hirdeshvashishtha/omni-pay-webhook-shield) | Payment webhook verification and idempotency |
| [Laravel Deployment Preflight](https://github.com/hirdeshvashishtha/laravel-deployment-preflight) | Read-only CLI checks before deployment |
| [Laravel Runtime Health](https://github.com/hirdeshvashishtha/laravel-runtime-health) | Container liveness and readiness endpoints |
| [Azure Cost Report](https://github.com/hirdeshvashishtha/azure-cost-report) | Offline Azure cost export analysis |
| [Portfolio](https://hirdeshvashishtha.github.io/) | Professional experience and projects |

## Engineering Interests

- Laravel application architecture and automated testing
- Azure and container infrastructure
- CI/CD and database reliability
- Secure payment integrations and audit trails

## Ecosystem Tools

Exploring [Laravel Sail](https://github.com/laravel/sail), [Pest](https://github.com/pestphp/pest), [Larastan](https://github.com/larastan/larastan), [Filament](https://github.com/filamentphp/filament) and [Coolify](https://github.com/coollabsio/coolify).

## Use these projects

These repositories are available for reuse. Review each project's README and license before adopting it.

### Deployment checks

Requires PHP 8.2+ and Composer.

```bash
git clone https://github.com/hirdeshvashishtha/laravel-deployment-preflight.git
cd laravel-deployment-preflight
composer install
composer test
php bin/preflight --path=/path/to/laravel-app --strict
```

### Laravel packages

The packages target Laravel 12 and PHP 8.2+. Check the individual README for configuration and limitations. To install directly from GitHub when a package is not on Packagist, add its VCS repository in your Laravel application's directory.

```bash
composer config repositories.audit-vault vcs https://github.com/hirdeshvashishtha/laravel-audit-vault
composer require hirdeshvashishtha/laravel-audit-vault:dev-main

composer config repositories.webp-turbo vcs https://github.com/hirdeshvashishtha/laravel-webp-turbo
composer require hirdeshvashishtha/laravel-webp-turbo:dev-main

composer config repositories.webhook-shield vcs https://github.com/hirdeshvashishtha/omni-pay-webhook-shield
composer require hirdeshvashishtha/omni-pay-webhook-shield:dev-main
```

Install only the packages you need. These commands use the development branch. Review and pin a tagged release for production when available. Audit Vault requires a database migration. WebP Turbo requires suitable PHP image extensions. Webhook Shield requires shared Redis and gateway secrets. Validate payment integrations in a sandbox and use durable business idempotency before live processing.

### Local infrastructure

Clone [Enterprise Laravel Docker](https://github.com/hirdeshvashishtha/enterprise-laravel-docker) and follow its README to generate a local Laravel application and start the Docker Compose services.

### Runtime health and Azure cost reporting

```bash
composer config repositories.runtime-health vcs https://github.com/hirdeshvashishtha/laravel-runtime-health
composer require hirdeshvashishtha/laravel-runtime-health:dev-main
```

For Azure cost exports, clone [Azure Cost Report](https://github.com/hirdeshvashishtha/azure-cost-report) and run `python src/azure_cost_report.py examples/cost.csv`. Both projects include setup instructions and tests. Review development-branch dependencies before production use.


### Full-stack starter

[Laravel Vue Full-stack Starter](https://github.com/hirdeshvashishtha/laravel-vue-fullstack-starter) includes a persistent task demo, API tests and GitHub Actions. Requires PHP 8.2+, Composer 2 and Node.js 22.12+.

```bash
git clone https://github.com/hirdeshvashishtha/laravel-vue-fullstack-starter.git
cd laravel-vue-fullstack-starter
composer install
npm ci
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate
npm run dev
```

Run `php artisan serve` in a second terminal. See the project README for Windows commands and security considerations.


### AI and job search tools

[Local LLM Workbench](https://github.com/hirdeshvashishtha/local-llm-workbench) provides a local Ollama API for chat and structured extraction. Install Ollama and pull a model separately.

[Job Hunt Workspace](https://github.com/hirdeshvashishtha/job-hunt-workspace) includes a browser dashboard, application history, skill comparison, CSV export and optional AI interview preparation.

```bash
git clone https://github.com/hirdeshvashishtha/job-hunt-workspace.git
cd job-hunt-workspace
python -m venv .venv
source .venv/bin/activate
pip install -e '.[test]'
uvicorn jobhunt.main:app --host 127.0.0.1 --port 8000
```

Open http://127.0.0.1:8000. Windows activation and optional AI configuration are documented in the project README. Both tools are intended for trusted local use.


### Chatbot and cloud guides

- [Website chatbot setup](https://github.com/hirdeshvashishtha/local-llm-workbench/blob/main/docs/website-chatbot.md) — Ollama, OpenAI or Groq configuration and embed code.
- [Job workspace cloud and Claude guide](https://github.com/hirdeshvashishtha/job-hunt-workspace/blob/main/docs/claude-and-cloud.md) — Claude Code agents, skills and authenticated Render hosting.
