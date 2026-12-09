# 🚗 Tayara Vehicle Scraper

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Mistral](https://img.shields.io/badge/LLM-Mistral-FF7000)
![Python](https://img.shields.io/badge/Python-requests%20%2B%20BeautifulSoup-3776AB?logo=python&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

> **EN:** Scrapes car listings from Tayara.tn and turns them into a clean table (brand, model, year, price,
> fuel, gearbox, location). Two versions: an **n8n workflow** where a Mistral agent extracts the fields
> into a structured schema and writes a Google Sheet, and a **Python script** (requests + BeautifulSoup) that writes a CSV.

Solution complète pour extraire et structurer les annonces de véhicules depuis Tayara.tn, avec deux méthodes complémentaires.

## 🔀 Workflow n8n

```mermaid
flowchart LR
    A[Message de chat<br/>nombre de pages] --> B[Code JS<br/>liste des URLs]
    B --> C[HTTP Request<br/>via Jina.ai]
    C --> D[Code JS<br/>découpage des annonces]
    D --> E[Agent IA Mistral<br/>+ parseur structuré]
    E --> F[(Google Sheets)]
```

- Automatisation totale, sans code, exécutions planifiables
- Boucles et pauses entre les requêtes, reprise automatique en cas d'erreur
- L'agent Mistral renvoie chaque annonce dans un schéma fixe (parseur de sortie structuré)

## 🐍 Script Python

- `requests` + `BeautifulSoup`, export CSV prêt pour Excel / Google Sheets
- Pour les développeurs qui préfèrent le code : filtres, autre format d'export, intégration dans un pipeline data
- Convient à une exécution ponctuelle

## ✨ Fonctionnalités

- Scraping multi-pages : de 1 à 30+ pages
- Nettoyage des champs clés : marque, modèle, année, prix, carburant, boîte, localisation…
- Délais entre requêtes et retry automatique pour ménager le serveur

## 📁 Contenu

| Fichier | Rôle |
|---|---|
| `My workflow.json` | Workflow n8n à importer |
| `webScraping.ipynb` | Version Python (requests + BeautifulSoup → CSV) |

## 🚀 Installation rapide

**n8n :** importer `My workflow.json`, configurer les identifiants Jina.ai, Mistral et Google Sheets, indiquer le nombre de pages dans le chat et lancer.

**Python :**

```bash
pip install requests beautifulsoup4
jupyter notebook webScraping.ipynb
```

## 📈 Performances observées

- ~20 pages traitées en 2–3 minutes
- Taux de réussite > 95 %

## 🎯 Cas d'usage

- Analyse du marché automobile tunisien
- Veille concurrentielle (prix et disponibilité)
- Études statistiques du parc automobile
- Base de données pour revendeurs
- Recherche académique en mobilité urbaine

## ⚠️ Usage responsable

Scraping de données strictement publiques, avec des délais entre les requêtes. Respecter les conditions d'utilisation de Tayara.tn.

## 📝 Licence

MIT, voir [`LICENSE`](LICENSE).
