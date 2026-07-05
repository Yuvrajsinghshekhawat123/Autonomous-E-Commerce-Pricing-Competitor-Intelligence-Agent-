# Autonomous E-Commerce Competitive Intelligence & Dynamic Pricing Agent

An autonomous AI-powered competitive intelligence and dynamic pricing system. This application monitors competitor pricing on e-commerce platforms using Playwright browser automation, gathers social sentiment (Reddit/reviews) using the Google Gemini API, makes optimal pricing recommendations via a LangGraph multi-agent flow, filters decisions through deterministic safety rules, updates product catalogs, indexes outcomes to vector storage (ChromaDB), and fires Slack notification reports.

## System Architecture

```mermaid
graph TD
    subgraph Frontend [React Hub Dashboard]
        F[Control Panel UI] -->|Manual Run/Override| B
    end

    subgraph Backend [Express API Server]
        B[Node Express Server] -->|MongoDB CRUD| DB[(MongoDB)]
        B -->|Scheduler Job| B
        B -->|Slack API Client| Slack[Slack Webhooks]
        B -->|Axios Agent Client| A[FastAPI AI Service]
    end

    subgraph AIService [Python AI Service]
        A -->|LangGraph Execution| LG{LangGraph Workflow}
        LG -->|1. Monitoring Node| Scraper[Playwright Scraper]
        LG -->|2. Sentiment Node| GeminiSent[Gemini Sentiment API]
        LG -->|3. Memory Retrieval| ChromaClient[ChromaDB Client]
        LG -->|4. Pricing Node| GeminiPricing[Gemini Pricing API]
        LG -->|5. Execution Node| DirectDB[MongoDB Direct Updates]
        
        ChromaClient <--> VectorDB[(ChromaDB Persistent Store)]
    end

    Scraper -->|Scrapes Web Targets| TargetSites[Competitor E-Commerce Sites]
```

## LangGraph Multi-Agent Workflow Sequence

1. **Monitoring Agent**: Extracts competitor pricing, stock status, ratings, and active discounts from competitor links using Playwright browser tasks, saving results directly to MongoDB.
2. **Sentiment Agent**: Gathers social media mentions and reviews, query-submitting them to Gemini API to extract sentiment score (-1 to +1), demand indicators (1-10), and market summary trends.
3. **Memory Agent**: Generates semantic embeddings of current trends and queries ChromaDB vector storage for context from past runs.
4. **Pricing Agent**: Feeds competitor data, historical pricing decisions, sentiment score, cost boundaries, and stock levels to Gemini to propose a recommended selling price.
5. **Business Rule Engine**: Intercepts the LLM recommendation, validating it against deterministic business boundaries:
   - Price must never fall below the Cost Price.
   - Price must maintain at least a 20% profit margin above Cost.
   - Price increases must not exceed 10% from the current price.
   - Discount updates must not exceed 15% from the current price.
   - Excludes extreme competitor prices (i.e. those < 50% or > 200% of our cost price).
6. **Execution Agent**: Deploys the validated final price, updates dynamic product badges ("Trending", "Limited Stock", "Best Value"), and indexes the run metadata back to ChromaDB vector memory.

---

## Technical Stack

* **Frontend**: React (Vite), Tailwind CSS, TanStack React Query, Axios, Recharts, Lucide Icons
* **Backend API**: Node.js, Express.js, MongoDB (Mongoose), Redis (ioredis), node-cron
* **AI Service**: Python, FastAPI, LangGraph, Google Gemini API, ChromaDB Vector DB, Playwright browser automation
* **DevOps**: Docker, Docker Compose, GitHub Actions (CI/CD)

---

## Directory Structure

```
ROOT/
├── .github/workflows/       # GitHub Actions automated workflows
│   ├── ci.yml               # Lint and build tests
│   └── deploy.yml           # AWS EC2 CD Deployments
├── Frontend/                # React Dashboard UI
│   ├── src/                 # React source code files
│   │   ├── 00-app/          # Router routes setup
│   │   ├── 01-api/          # Axios instance configurations
│   │   ├── 02-components/   # Modular dashboard components
│   │   ├── 04-layout/       # Sidebar base layout
│   │   └── 05-pages/        # Full panel views
│   ├── Dockerfile
│   └── nginx.conf
├── Server/                  # Express API Backend
│   ├── src/
│   │   ├── 01-config/       # Database & cache configurations
│   │   ├── 02-models/       # Mongoose Schemas (Product, Log, Sentiment)
│   │   ├── 03-controllers/  # API route controllers
│   │   ├── 04-routes/       # Express route definitions
│   │   ├── 05-middlewares/  # Security / Error captures
│   │   └── 06-services/     # FastApiClient, Slack client, Scheduler
│   └── Dockerfile
├── AI-Service/              # FastAPI Python LangGraph service
│   ├── app/
│   │   ├── agents/          # StateGraph agent nodes
│   │   ├── graph/           # Compiled StateGraph workflow configurations
│   │   ├── tools/           # Scrapers, Gemini API wrappers, vector memory
│   │   └── main.py          # FastAPI Entry point routing
│   └── Dockerfile
└── docker-compose.yml       # Production orchestration
```

---

## Express Backend Endpoints

* **Products**:
  - `GET /api/products` (list with pagination and search filters)
  - `POST /api/products` (creates product)
  - `DELETE /api/products/:id` (removes product)
* **Competitors**:
  - `GET /api/competitors` (lists tracked competitor URLs)
  - `POST /api/competitors` (tracks competitor URL for a product)
  - `DELETE /api/competitors/:id` (untracks competitor)
* **Pricing & Agent**:
  - `POST /api/pricing/run` (manual trigger to run the LangGraph pipeline for a product)
  - `POST /api/pricing/override` (manually override price; enforces cost floor protection)
  - `GET /api/pricing/logs` (retrieves agent execution logs from DB)
  - `GET /api/pricing/memory` (retrieves stored pricing decisions from ChromaDB)
* **Dashboard**:
  - `GET /api/dashboard/stats` (retrieves aggregate stats: products, avg sentiment, etc.)
  - `GET /api/dashboard/charts` (retrieves timeseries metrics for line/bar charts)

---

## Python AI Service Endpoints

* `POST /run-agent` (triggers LangGraph pricing pipeline in background)
* `POST /analyze-product` (synchronously runs dynamic pricing evaluations for a product)
* `POST /scrape` (triggers Playwright browser extraction directly)
* `GET /agent-status` (verifies Gemini configurations and DB links)
* `GET /logs` (retrieves active Python execution step logs)
* `GET /memory` (inspects ChromaDB vector contents)
