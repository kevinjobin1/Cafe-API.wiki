# Convention pour les _branch_ 
### Exemple de _git flow_ (dans ce projet, release n'est pas utilisée)

![branches](https://www.allinmobile.co/wp-content/uploads/2018/05/branches-746x327.png)

## 1. Branches de base
    dev
    master


 - ### dev 

La branche __*dev*__ est la principale branche de développement.
L'idée de la branche dev est d'y apporter des modifications et d'empêcher les développeurs 
d'apporter directement des modifications à la branche __*master*__.
Lorsqu'une nouvelle fonctionnalité fonctionne, ils fusionnent sa branche dans _*release*_.
Pour chaque nouvelle fonctionnalité, 
ils créent de nouvelles branches "feature" (dérivées de la branche_*dev*_) et s'y engagent.


- ### master

La branche __*master*__ est la branche par défaut disponible dans le référentiel Git.
Elle doit être toujours stable et ne permettre aucun enregistrement direct. 
On ne peut fusionner (_merge_) qu'après la révision du code et la réussite de tous les tests. 
Tous les membres de l'équipe sont responsables de maintenir cette branche stable et à jour. Le commit doit avoir un tag de version.
### 2. Branches temporaires
    <branch-type>_<branch-name>



- Exemples :

```
  fix_cube-naming-issue         // un bug dans le nom des cubes
  hot_file-name-issue           // une faute de frappe corrigée dans un livrable 
  wip_coffee-class              // construction de la classe Coffee en progres 
  feature_add-ioc-container     // ajout d'un conteneur IoC
  test_coffee-factory           // test de la classe coffee factory
```
    

Le _branch type_ peut être n'importe quel mot qui correspond à votre flux de travail.

Préférablement des mots courts comme ceux-ci :

> Fix - Un bug qui doit être corrigé bientôt
>
> Hot - Un bug facilement et rapidement corrigeable sur la branche principale (seul fork autorisable du master)
> 
> Test - Pour implémenter des test - tests unitaires, test end to end, etc...
> 
> Feature - Une fonctionnalité à ajouter (reliée à une story)
> 
> WIP - (work in progress) Le travail est en cours et ne se terminera pas bientôt, n'est pas  relié à une feature.
> 
> Exp - Sert à expérimenter (branche expérimentale)
