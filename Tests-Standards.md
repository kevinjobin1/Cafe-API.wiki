# Conventions pour les _tests_

Il y aura 2 types de tests à effectuer:
- tests unitaires (_unit test_)
- tests

## Tests unitaires

Afin d'assurer un bon fonctionnement de chaque partie du code, il est **OBLIGATOIRE** de tester **toutes les méthodes de toutes les classes**. Par contre, en pratique, on ne test souvent pas les éléments suivants :

- Les constructeurs (**sauf** si pertinents)
- Les classes de ressources qui sont déjà testés dans les _e2e_ (Postman)
- Le "contexte" (`Main`, préparation et enregistrement des resources, etc.)

Dans tous les cas, s'il y a un doute mieux vaut tester :) 

## Tests manuels (Postman)

Afin de vérifier que l'application répond aux exigences fonctionnelles, il est **OBLIGATOIRE** de tester le système en entier ; c'est-à-dire **sans aucun mock** et **tel qu'un utilisateur l'utiliserait**.

### Succès

Exemples de tests de succès à effectuer (CRUD):

1. CREATE
3. GET
4. GET (WITH FILTERS)
5. UPDATE
6. DELETE

### Échec

Pour chaque route, on DEVRAIT tester:

- Les payloads aux champs manquants (rappel : utiliser des `null` en Java pour mimer un champ manquant)
    - 1 test par champ manquant
- Les payloads aux erreurs logiques:
    - Champs invalide (ex: âge invalide)
    - Élément non trouvé
    - etc..

### Détails additionnels

Pour chacun des tests fonctionnels, on DOIT vérifier ces éléments de la réponse :

- Le code de statut
- Le body
- Les headers

## _Clean code_

L'ensemble des tests **DOIVENT** respecter les meilleures pratiques en matière de Clean Code. C'est-à-dire :

> - Avoir un naming représentant clairement les 3 étapes du test (arrange / act / assert)
>- Avoir un contenu qui représente clairement ces 3 étapes (given / when / then)
>- Avoir un contenu clair et précis, sans trop de préparation qui viendrait bruité le test
>- Découper le code en sous-fonction et sous-classes lorsque nécessaire
>- Éviter les "valeurs magiques"
> 
> Exemple:
> 
> givenStack_whenCreated_thenEmpty()