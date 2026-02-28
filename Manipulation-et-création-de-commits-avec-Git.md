# Manipulation et création de commits avec Git
## Objectif :

***
  
## étapes :  
### préparation de l'environnement Git :  
tout d'abord, nous allons créé le dossier ou nous allons travailler. j'ai appelé le dossier *tp1_git*, en faisant `mkdir tp1_git`. une fois le dossier créé, nous pouvons ouvrire celui ci avec `cd tp1_git`.
ensuite, nous devons initialisé notre projet git grace a la commande `git init`
<img width="993" height="327" alt="image" src="https://github.com/user-attachments/assets/016ecf1a-2dc3-4b92-9a68-c8b0741e0c96" />

***

### premier commit :  
maintenant que tout est prêt, nous pouvons créé le fichier **README.md** avec la commade `touche README.md`. apres cela, nous pouvons écrire dedans grace a un éditeur de texte (nano ou vim). pour ma part, je vais utiliser nano (`nano README.md`) et y écrire cela :  
```md
teaching-git
======

Un projet qui sert de bac à sable pour s’entrainer à manipuler git et Github.
```
une fois le fichier **README.md** finit, on peux passer au commit.  
avant de commit, nous devons mettre les fichers dans "l'enveloppe" grace a ***git add***. donc on peux faire `git add README.md` ou `git add .` car il n'y a que le **README** pour le moment.

il est conseilé de faire un `git status` pour verifier l'état du commit mais je l'ai oublier.  
et pour finaliser le commit, nous devons faire `git commit -m "doc (README): title and summary"`.
<img width="942" height="439" alt="image" src="https://github.com/user-attachments/assets/2b57ff11-1df0-4a23-9868-84d1d88f1e59" />

apres le premier commit, les logs ressemblent à ça :  
<img width="981" height="421" alt="image" src="https://github.com/user-attachments/assets/7b236844-be18-42f9-ae75-65576074a3ed" />

***

### maths.py
