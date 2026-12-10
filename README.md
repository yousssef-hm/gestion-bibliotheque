# Gestion de bibliothèque

Projet fil rouge du module d'ingénierie logicielle.

Application Python permettant de gérer un catalogue de livres.
Prérequis : Python 3.9 ou supérieur.

## Auteurs

- Hmama Youssef

## Installation (développement)

```bash
python -m venv .venv
source .venv/Scripts/activate   # Git Bash (Windows)
pip install -r requirements-dev.txt
```

Sous Linux ou macOS, l'activation se fait avec `source .venv/bin/activate`.

## Exécution

```bash
python -m bibliotheque.main
```

## Tests

```bash
pytest
pytest --cov=bibliotheque --cov-report=term-missing
```

## Fonctionnalités

- Ajout et recherche de livres
- Recherche par titre, auteur et ISBN
- Suppression d'un livre par ISBN
- Sauvegarde et chargement du catalogue au format JSON

## Contribuer

Consultez [CONTRIBUTING.md](CONTRIBUTING.md) avant d'ouvrir une pull request.
