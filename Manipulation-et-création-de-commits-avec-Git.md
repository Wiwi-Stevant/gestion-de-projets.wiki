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
cette étape est relativement semblable à celle du **README**. nous allons créé un fichier ***maths.py*** (`touch maths.py`) et y mettre le contenu présent dans les logs grace a `nano maths.py`.  
**Attention**, quand on copie colle depuis le pdf, il remplace les tabs par un symple espace. il faut donc rajouter 3 espace avant les ligne concerné.
```py
def add(a, b):
    """Compute the sum of two numbers"""
    return a + b
```

apres avoir finit **maths.py**, on peut faire les :  
```sh
git add maths.py
git status 
git commit -m "feat (maths): addition function

The addition [1] is a mathematic operation where two numbers are added together.

Closes: #25

[1]: https://en.wikipedia.org/wiki/Addition"
```
<img width="1904" height="500" alt="image" src="https://github.com/user-attachments/assets/ba067195-2a13-4ddf-9328-405068941f53" />

***

### modification de maths.py : 
pour modifier **maths.py**, c'est comme avant, `nano maths.py`. et nous allons changer l'ancienne ligne de commentaires par la nouvelle et ajouter le code a la fin, en se référant au logs fourni.
```diff
def add(a, b):
-    """Compute the sum of two numbers"""
+    """Compute the sum of two numbers"""
   return a + b
+
+if __name__ == ’__main__’:
+    assert add(1,2)==3
+    assert add(1,0)==1
+    assert add(-2,1)==-1
+    print("ok")
```