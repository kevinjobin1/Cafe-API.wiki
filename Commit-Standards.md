# Convention pour les _commits_

## Structure
Le _commit_ contient les éléments structurels suivants :
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```
Précisions sur les types:

#### 1. `fix`: un _commit_ indiquant un bug réglé dans le code
#### 2. `feat`: un _commit_ indiquant une nouvelle fonctionnalité dans le code
#### 3. ` ! et/ou BREAKING CHANGE ` : indique un changement majeur dans le code; le ! est après le type, le BREAKING CHANGE dans le footer
#### 4. Autres types : `build`, `chore`, `ci`, `docs`, `style`, `refactor`, `perf`, `test`, ...

## Exemples
### Commit avec une description et changements majeurs en footer seulement
``` 
feat: permet à l'objet config d'avoir des extensions 

BREAKING CHANGE: la clé `extends` dans le config file permet d'intégrer des configurations externes.
```
### Commit avec un scope et un changement majeur, sans footer
``` 
feat(api)!: envoie de courriel au client quand le produit est expédié.
``` 
### Commit avec ! et BREAKING CHANGE 
``` 
chore!: retirer le support de Node 6

BREAKING CHANGE: les fonctionnalités de Javascript ne sont pas supportés par Node 6
``` 
### Commit simple sans body
``` 
docs: correction d'orthographe dans CHANGELOG
``` 
### Commit avec un scope
``` 
feat(lang): ajout du langage Polonais
``` 
### Commit avec paragraphes (body) et footers
``` 
fix: prévenir la concurrence des requêtes 

Introduit un id de requête et une référence à la dernière requête.
Ignorer les réponses qui ne sont pas adressés à la dernière requête.

Review-by: John Doe
Ref: #123
``` 
## Spécifications 
### Conventional Commits 1.0.0

> #### 1. Les commits DOIVENT être précédés d'un type suivi des deux-points et d'un espace. 
> #### 2. Une description brève DOIT suivre immédiatement les deux-points et l'espace après le préfixe type/portée. 
> Exemple:
>
>``` 
> fix(parsing): problème lorsque plusieurs espaces étaient contenus dans la string
> ``` 
> #### 3. Le type `'feat'` DOIT être utilisé lorsqu'un commit ajoute une nouvelle fonctionnalité. 
> #### 4. Le type `'fix'` DOIT être utilisé lorsqu'un commit représente un correctif de bogue.
> #### 5. Un scope (portée) PEUT être fournie après un type. 
> #### 6. Un scope (portée) DOIT consister en un nom décrivant une section du code entourée de parenthèses (ex: `fix(parser):` )
> #### 6. Un body (corps) plus long PEUT être fourni après la description, fournissant des informations supplémentaires sur les changements.
> #### 7. Le body (corps) DOIT commencer une ligne vierge après la description. 
> #### 8. Le body (corps) du commit est de forme libre et PEUT consister en n'importe quel nombre de paragraphes séparés par des retours de ligne. 
> #### 9. Un ou plusieurs footer(s) (pieds de page) PEUVENT être fournis une ligne vierge après le corps.
> #### 10. Chaque footer (pied de page) DOIT consister en un tag (jeton), suivi soit d'un séparateur `:` ou `#`, suivi d'une valeur de chaîne (ceci est inspiré de la convention [git trailer](https://git-scm.com/docs/git-interpret-trailers)). 
> #### 11. Un tag de footer DOIT utiliser le tiret `-` au lieu des espaces (sert à différencier la section footer du body).
> Exemple:
> 
> ``` 
> (...)
> 
> Review-by: John Doe 
> ```
> Une exception est faite pour BREAKING CHANGE, qui PEUT également être utilisé comme jeton.
> 
> #### 12. La valeur d'un footer PEUT contenir des espaces et des retours à la ligne et DOIT se terminer avant le prochain tag observé.  
> #### 13. Les changements majeurs (causant une rupture) DOIVENT être indiqués soit dans le préfixe de type/portée d'un commit ou dans le footer ou les deux.
> #### 14. S'il est inclus en tant que pied de page, un changement majeur DOIT être composé du texte en majuscule BREAKING CHANGE, suivi de deux-points, d'un espace et d'une description.
> Exemple:
> 
> ``` 
> BREAKING CHANGE : les variables d'environnement ont désormais priorité sur les fichiers config. 
> ```
> #### 15. S'ils sont inclus dans le préfixe de type/portée, les changements majeurs DOIVENT être indiqués par un `!` juste avant le `:`
> Si `!` est utilisé, `BREAKING CHANGE: ` PEUT être omis de la section de pied de page, et la description DOIT alors être utilisée pour décrire le changement majeur. 
> #### 16. Des types autres que `feat` et `fix` PEUVENT être utilisés dans vos commits.
> Exemple:
> 
> ```
> docs : docs de référence mis à jour. 
> ```
> #### 17. Les commits NE DOIVENT PAS être traitées comme sensibles à la casse, à l'exception de `BREAKING CHANGE` qui DOIT être en majuscule. 
