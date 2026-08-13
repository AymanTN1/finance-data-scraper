# MarketPulse — Financial Intelligence & Sentiment Analysis Platform

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-0.110+-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/NLP-Sentiment_Analysis-F55036?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Web_Scraping-lxml_%7C_BeautifulSoup-4E9BCD?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Dashboard-Bloomberg_Terminal-22c55e?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/License-MIT-7B42BC?style=for-the-badge"/>
</p>

<p align="center">
  <b>Collecte · Classification NLP · Analyse de Sentiment · Dashboard Financier Temps Réel</b>
</p>

---

## 📌 Vue d'Ensemble

**MarketPulse** est une plateforme de veille financière et économique automatisée, conçue pour collecter, classifier et analyser le sentiment des marchés (**Bullish / Bearish / Neutre**) depuis des médias financiers internationaux de référence en **3 langues** (Français, Anglais, Arabe 🇲🇦).

Le système transforme un flux médiatique massif et non structuré en une **intelligence décisionnelle financière synthétique et exploitable** — en temps réel.

---

## ✨ Fonctionnalités Clés

### 🌐 Collecte Multi-Sources Financières
Scraping automatisé haute performance sur **17+ médias de référence** :
- **Anglophone** : Yahoo Finance, CNBC, MarketWatch, Bloomberg, Reuters, Seeking Alpha, CoinDesk
- **Francophone** : Le Monde Économie, Les Échos, BFM Business, Capital
- **Arabophone** : Hespress Économie, Médias24

### 🧠 Classification NLP Sectorielle
Catégorisation automatique des actualités en 6 secteurs :
| Secteur | Exemples |
|---|---|
| 📈 Bourse & Actions | CAC40, S&P500, NASDAQ |
| 🌍 Macroéconomie | BCE, Fed, Inflation, PIB |
| ₿ Cryptomonnaies | Bitcoin, Ethereum, DeFi |
| 🏠 Immobilier | SCPI, Marché résidentiel |
| 🏦 Banque & Fintech | Néobanques, Paiements |
| 🚀 Startups & VC | Levées de fonds, IPO |

### 📊 Analyse de Sentiment (Bullish / Bearish)
Moteur NLP détectant automatiquement les tendances de marché :
- 🟢 **Bullish** — Signaux positifs, hausse, croissance
- 🔴 **Bearish** — Signaux négatifs, baisse, récession
- ⚪ **Neutre** — Information factuelle sans biais

### ⭐ Score de Crédibilité Financière
Évaluation algorithmique des sources (1 à 5 étoiles) basée sur la fiabilité éditoriale et la réputation institutionnelle.

### 📈 Terminal Financier Dashboard
Interface web style **Bloomberg Terminal** avec :
- Ticker boursier défilant en temps réel
- Graphiques de sentiment par secteur
- Filtres avancés (secteur, sentiment, source, langue)
- Tableau de sources avec scores de crédibilité

---

## 🏗️ Architecture Système

```
┌─────────────────────────────────────────────────────────────┐
│                    MARKETPULSE SYSTEM                       │
├──────────────┬──────────────┬──────────────┬───────────────┤
│   SCRAPER    │  NLP ENGINE  │   DATABASE   │   DASHBOARD   │
│              │              │              │               │
│ lxml         │ Sentiment    │ SQLite       │ Bloomberg UI  │
│ BeautifulSoup│ Classifier   │ → PostgreSQL │ Chart.js      │
│ Requests     │ Sector NLP   │ SQLAlchemy   │ Real-time SSE │
│ RSS/XML      │ Credibility  │ Pandas CSV   │ Vanilla JS    │
│ 17+ Sources  │ Scoring      │ JSON Export  │               │
└──────────────┴──────────────┴──────────────┴───────────────┘
         │              │              │
         └──────────────┴──────────────┘
                    FastAPI REST API
              (Routers → Services → Repos)
```

---

## 🛠️ Stack Technique

| Couche | Technologie | Rôle |
|---|---|---|
| **Language** | Python 3.10+ | Runtime principal |
| **API Framework** | FastAPI + Uvicorn | REST API async, SSE streaming |
| **Data Validation** | Pydantic v2 | Schémas + validation |
| **ORM** | SQLAlchemy | Abstraction DB + modèles |
| **Scraping** | lxml, BeautifulSoup4, Requests | Parsing HTML/XML multi-sources |
| **Data Processing** | Pandas | Traitement + export données |
| **NLP** | Regex + Dictionnaires financiers | Sentiment + classification |
| **Planification** | APScheduler | Scraping auto (toutes 15 min) |
| **Frontend** | HTML5 + CSS + Vanilla JS + Chart.js | Bloomberg Terminal Dashboard |
| **Architecture** | Clean Architecture | Routers → Services → Repositories → Models |

---

## 🚀 Installation & Démarrage

```bash
# 1. Cloner le dépôt
git clone https://github.com/AymanTN1/finance-data-scraper.git
cd finance-data-scraper

# 2. Environnement virtuel
python -m venv .venv
# Windows : .venv\Scripts\activate
# Linux/macOS : source .venv/bin/activate

# 3. Dépendances
pip install -r requirements.txt

# 4. Démarrage
uvicorn backend.main:app --reload --port 8000
```

| Interface | URL |
|---|---|
| 🖥️ Dashboard Bloomberg | `http://127.0.0.1:8000/` |
| 📖 API Swagger UI | `http://127.0.0.1:8000/api/docs` |

---

## 🔌 Endpoints API

| Méthode | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/articles` | Articles paginés (filtre : secteur, sentiment, langue) |
| `GET` | `/api/v1/articles/stats` | Statistiques globales (sentiments, secteurs, sources) |
| `POST` | `/api/v1/articles/trigger-pipeline` | Déclenche le scraping immédiat |
| `GET` | `/api/v1/health` | Health check système |

---

## 🎯 Objectif

Transformer un flux médiatique massif et non structuré en une **intelligence décisionnelle financière synthétique et exploitable** — accessible via une interface web inspirée des terminaux Bloomberg professionnels.

---

## 📄 Licence

Distribué sous licence **MIT**.
