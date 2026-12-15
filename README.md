# Exercices Python – Héritage et Polymorphisme

## Objectif
Mettre en pratique la programmation orientée objet (POO) en Python à travers l'héritage, la spécialisation des classes, la redéfinition des méthodes et le polymorphisme.

## Exercice 1 – Gestion des employés
- `Employe` : classe de base avec `nom`, `salaire_base`, `salaire_total()` et `__str__()`.
- `Manager` : hérite de `Employe` et ajoute une `prime`.
- `Developpeur` : hérite de `Employe` et calcule un bonus selon la technologie utilisée.

## Exercice 2 – Gestion d'une bibliothèque
- `Document` : classe de base avec `titre`, `annee` et `afficher()`.
- `Livre` : ajoute l'attribut `auteur`.
- `Magazine` : ajoute l'attribut `numero`.
- Chaque sous-classe redéfinit `afficher()` selon ses spécificités.

## Concepts abordés
- Héritage et spécialisation des classes.
- Réutilisation des constructeurs avec `super()`.
- Redéfinition de méthodes.
- Polymorphisme à travers des collections d'objets différents.
- Représentation des objets avec `__str__()`.

## Exécution
```bash
python3 exercice1.py
python3 exercice2.py
```
Auteur 
Haytam JOUNDI
