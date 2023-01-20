# Conventions pour les _pull requests_
La structure d'une _pull request_ (PR) se divise en deux parties:
- `Titre`: un court résumé général de la PR
- `Description`: une explication détaillée de la PR pour le réviseur

## [SRP](https://github.com/GLO4002UL/projet2022-eq12/wiki/Coding-Standards#single-responsability-principle) 
Tout comme les classes et les modules, les _pull requests_ ne **DOIVENT** faire qu'une seule chose (SRP).

Suivre le SRP réduit les frais généraux causés par la révision d'un code qui tente de résoudre plusieurs problèmes.

Avant de soumettre une PR pour examen, essayez d'appliquer le principe de responsabilité unique. Si le code fait plus d'une chose, décomposez-le en d'autres demandes d'extraction.

De plus, les _pull requests_ **NE DEVRAIENT PAS** excéder **250 lignes de code** et idéalement leur portée **NE DEVRAIT PAS** excéder plus d'une _issue_.

Cela vise à optimiser le temps des _peer review_ et améliorer la détection d'erreur. (voir [l'article suivant](https://opensource.com/article/18/6/anatomy-perfect-pull-request))

## Titre
- DOIT être court et descriptif
- DOIT indiquer le ticket ou la story ou l'issue correspondant 
- DEVRAIT être écrit au présent de l'impératif
- NE DOIT PAS terminé par un point

Format suggéré:
```
[Ticket/Story/Issue] <PR-description>
```
Exemple:
```
#Issue-42 Ajout/Modification du bouton Github sur les pages
```

## Description
- DOIT être séparé par une ligne vierge du titre
- DOIT expliqué le quoi, le pourquoi, etc...
- NE DOIT PAS dépassé plus de 255 charactères


Exemple:
```
Cette pull request sert à faciliter la contribution de chacun au guide de conventions. 

Pour y parvenir, nous devions:
- Trouver le meilleur plugin Github qui répondait à nos besoins 
- L'intégrer sous forme de bouton pour que l'utilisateur soit redirigé sur la bonne page
- Le rendre attrayant et visible 
```
## Tag de version (Sementic Versioning)

Formats suggérés:
- avec préfixe `v`
- sans préfxe
```
{vX.Y.Z}
{X.Y.Z}
```
Exemples:
```
git tag -a v1.0.2 
git tag -a 1.0.2 
```