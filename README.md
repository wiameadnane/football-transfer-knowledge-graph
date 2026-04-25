# PitchCypher

AI-powered football transfer analytics platform that combines a Neo4j Knowledge Graph with GraphRAG to deliver intelligent scouting recommendations.

## Overview

PitchCypher scrapes real football data from TransferMarkt, structures it into a Neo4j graph database (players, teams, managers, leagues, contracts, injuries, achievements), and exposes it through a FastAPI backend powered by Claude AI. Users can search players, compare them side-by-side, get AI-driven transfer recommendations, and chat with the knowledge graph using natural language.

## Features

### Team Squad Analysis
Manage and analyze your team's squad with detailed player cards, stats, and positional breakdowns.

![Squad Overview](screenshots/squad-overview.png)

### Player Search & Filtering
Find players by position, nationality, age range, and market value across all leagues in the database.

![Scout Players](screenshots/scout-players.png)

### AI Player Comparison & Transfer Market
Compare players side-by-side with AI-powered statistical analysis, value assessment, and transfer recommendations.

![Player Comparison](screenshots/player-comparison.png)

### GraphRAG Chat
Ask any football question in natural language. The system converts it to Cypher queries on the knowledge graph and returns AI-augmented answers.

![AI Chat](screenshots/ai-chat.png)

## Architecture

```
TransferMarkt ──scrape──> CSV files ──load──> Neo4j Knowledge Graph
                                                      │
                                          GraphRAG (LangChain)
                                                      │
                                             FastAPI REST API
                                                      │
                                            Browser SPA (Frontend)
```

### Knowledge Graph Schema

![Knowledge Graph](screenshots/knowledge-graph.png)

**Nodes:** Player, Team, Manager, League, Country, Stats, Achievement, Contract, Injury

**Key Relationships:**
- `(Player)-[:PLAYS_FOR]->(Team)`
- `(Player)-[:HAS_STATS]->(Stats)`
- `(Player)-[:HAS_CONTRACT]->(Contract)`
- `(Player)-[:HAS_INJURY]->(Injury)`
- `(Team)-[:PARTICIPATES_IN]->(League)`
- `(Manager)-[:MANAGES]->(Team)`

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | FastAPI, Uvicorn |
| Database | Neo4j (Graph DB) |
| AI/LLM | Claude (Anthropic) via OpenRouter |
| GraphRAG | LangChain (Neo4jGraph, GraphCypherQAChain) |
| Scraping | BeautifulSoup 4, Requests |
| Frontend | Vanilla JS/HTML/CSS (Single Page App) |
| Data | Pandas, CSV |

## Getting Started

### Prerequisites

- Python 3.8+
- Neo4j Desktop or Neo4j Aura (cloud)
- OpenRouter API key (for Claude access)

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/PitchCypher.git
cd PitchCypher

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your Neo4j credentials and API key
```

### Usage

```bash
# 1. Scrape data from TransferMarkt (optional -- CSVs are included)
python data_tm.py

# 2. Load data into Neo4j
python load_to_neo4j.py

# 3. Start the application
python app.py
```

Open your browser at `http://127.0.0.1:8000`

## Data

The dataset covers **477 players**, **16 teams** from the **Botola Pro** (Moroccan first division) with:
- Player profiles (age, position, market value, preferred foot)
- Career statistics (goals, assists, matches, cards)
- Contract details and transfer history
- Injury records
- Achievements and trophies

## Project Structure

```
PitchCypher/
├── app.py                  # FastAPI backend server
├── Agent.py                # LangChain GraphRAG agent
├── data_tm.py              # TransferMarkt web scraper
├── load_to_neo4j.py        # Neo4j data loader
├── templates/
│   └── index.html          # Frontend SPA
├── tm_nodes/               # Node CSV data (players, teams, etc.)
├── tm_relationships/       # Relationship CSV data
├── tm_sofascore_mapping.csv
├── tm_sofascore_team_mapping.csv
├── requirements.txt
├── .env.example
└── Logo.png
```