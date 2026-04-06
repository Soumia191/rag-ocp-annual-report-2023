# TP2 - RAG sur le rapport financier OCP 2023

Ce projet présente un pipeline de Retrieval Augmented Generation (RAG) appliqué au rapport financier annuel 2023 de l'OCP. Le notebook principal charge des fichiers PDF depuis le dossier `pdfs/`, les découpe en chunks, crée des embeddings OpenAI, indexe les données dans ChromaDB, puis interroge le modèle pour répondre à des questions à partir du contexte récupéré.

## Contenu du projet

- `RAGV2.ipynb` : notebook principal avec le pipeline RAG complet.
- `main.py` : point d'entrée Python minimal.
- `pdfs/` : documents PDF utilisés comme base documentaire.
- `pyproject.toml` : dépendances du projet.

## Lien GitHub

 lien du dépôt GitHub : ` https://github.com/Soumia191/rag-ocp-annual-report-2023.git`

## Fonctionnalités

- Chargement de documents PDF avec LangChain.
- Découpage du texte en chunks avec chevauchement.
- Création d'embeddings OpenAI.
- Indexation et recherche sémantique avec ChromaDB.
- Génération de réponses à partir du contexte récupéré.
- Évaluation simple des réponses générées avec une logique de groundness.

## Prérequis

- Python 3.11 ou plus.
- Une clé API OpenAI configurée dans la variable d'environnement `OPENAI_API_KEY`.
- `uv` pour gérer l'environnement et les dépendances.

## Installation

Dans PowerShell :

```powershell
$env:OPENAI_API_KEY = "votre_cle_api"
uv sync
```

Si vous préférez, vous pouvez aussi définir la variable de façon persistante avec `setx OPENAI_API_KEY "votre_cle_api"`.

## Exécution

Pour vérifier que l'environnement fonctionne :

```powershell
uv run python main.py
```

Pour exécuter le projet RAG, ouvrez `RAGV2.ipynb` dans VS Code, sélectionnez le kernel du projet, puis exécutez les cellules dans l'ordre.

## Notes techniques

- Le notebook utilise `PyPDFLoader` pour un seul document et `PyPDFDirectoryLoader` pour plusieurs PDF.
- Les embeddings sont persistés dans un dossier local `store/` créé par ChromaDB.
- Les réponses attendent un contexte issu du rapport OCP 2023 ; si l'information n'est pas présente, le notebook demande de répondre `JE NE SAIS PAS`.

## Structure attendue

```text
.
├── main.py
├── pyproject.toml
├── README.md
├── RAGV2.ipynb
└── pdfs/
```
