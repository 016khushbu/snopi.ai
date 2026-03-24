# SNOPI.ai — Organizational Intelligence Platform

> An intelligent knowledge management and decision-support platform built on Snowflake, designed for professional services organizations managing 500+ client engagements.

![Snowflake](https://img.shields.io/badge/Snowflake-Native-29B5E8?logo=snowflake&logoColor=white)
![Cortex AI](https://img.shields.io/badge/Cortex-AI%20Powered-4CAF50)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?logo=streamlit&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## What It Does

SNOPI.ai solves the "reinventing the wheel" problem in consulting organizations by:

| Capability | How |
|---|---|
| **Project Similarity Detection** | Vector embeddings + cosine similarity find past projects matching new requirements |
| **Resource Recommendation** | Skill-to-project scoring maps the best-fit people to each engagement |
| **Solution Recommendation** | Cortex Search surfaces reusable architectures and proven approaches |
| **Sentiment Intelligence** | AI_SENTIMENT on meeting notes detects client risk and declining trends |
| **Opportunity Identification** | AI_COMPLETE extracts upsell, scope expansion, and escalation signals from discussions |
| **Unified Decision Engine** | Combines all signals into persona-specific actionable dashboards |

---


**Key Design Decisions:**
- **3-database separation** — RAW (by source), TRANSFORM (by client), CONSUME (by persona)
- **Schema-per-client** in TRANSFORM with zero-copy cloning for < 1 second onboarding
- **Views-only** in CONSUME persona schemas — no data duplication
- **Snowflake-native AI** — Cortex AI functions (AI_EMBED, AI_SENTIMENT, AI_COMPLETE, AI_PARSE_DOCUMENT)
- **13-role RBAC** with MANAGED ACCESS schemas and FUTURE GRANTS for auto-scaling

---

## Tech Stack

| Component | Technology |
|---|---|
| Data Platform | Snowflake |
| AI/ML | Snowflake Cortex AI (AI_EMBED, AI_SENTIMENT, AI_COMPLETE, AI_PARSE_DOCUMENT) |
| Vector Search | VECTOR(FLOAT, 1024) + VECTOR_COSINE_SIMILARITY |
| Hybrid Search | Cortex Search Service |
| Embedding Model | snowflake-arctic-embed-l-v2.0 (1024d), snowflake-arctic-embed-m (768d) |
| LLM | Claude 3.5 Sonnet (via Cortex) |
| Dashboard | Streamlit in Snowflake |
| Orchestration | Snowflake Tasks + Streams |
| File Ingestion | Internal Stages + Snowpipe + AI_PARSE_DOCUMENT |

---


---

## Quick Start

### Prerequisites
- Snowflake account with ACCOUNTADMIN access
- Snowflake Cortex AI enabled in your region

### Setup (Run in Order)

```bash
# Step 1: Platform infrastructure (roles, warehouses, databases, schemas, tables, RBAC)
# Run setup/01-snopi-platform-setup.sql as ACCOUNTADMIN

# Step 2: Onboard initial clients
# Run each file in projects/ folder

# Step 3: Migrate data from legacy database (if applicable)
# Run setup/02-data-migration.sql

# Step 4: Deploy Streamlit dashboard
# Run streamlit/upload-streamlit.sql

# Step 5: Initialize AI pipelines
# Run pipelines/ml-enrichment-pipeline.sql

