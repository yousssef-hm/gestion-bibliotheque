# Gestion de bibliothèque

Projet fil rouge du module d'ingénierie logicielle.

Application Python permettant de gérer un catalogue de livres.
Prérequis : Python 3.9 ou supérieur.

## Auteurs

- Hmama Youssef

## Installation (développement)

## Développement
Les commandes courantes passent par `make` (`make` seul affiche l'aide) :

  make install   # crée .venv et installe pytest, pytest-cov
  make test      # lance les tests
  make cov       # tests + couverture (rapport HTML dans htmlcov/)
  make check     # tests + seuil de couverture (80 % par défaut)
  make run       # lance le programme
  make clean     # supprime les fichiers générés

Tester sur plusieurs versions de Python : `tox` (ou `nox`).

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
