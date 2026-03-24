# avant de commencer : 
## A faire en fin d'ex : 
n'oublier pas de commit les branche main a la fin de chaque ex et de les push.  
Ex : 
```sh
#Exercice 3
git switch ex3-merge/main
git commit -m "ex 3" # parfois il n'y a pas besoin de commit car on l'a fait dans l'ex mais sa ne coute rien de le faire.
git push
```

***
## Fork
### faire un fork
faut aller sur le git du prof : [lien ici](https://github.com/xavierdubruille/git-exercises)  
ensuite faut faire un fork (faire une copie du repository)
<img width="1587" height="717" alt="image" src="https://github.com/user-attachments/assets/eb2aac0d-4bec-4ba8-933b-13e141ce0221" />
**!!! Attention !!!**, penser bien a décocher *copy the main branch only*  
<img width="1207" height="669" alt="image" src="https://github.com/user-attachments/assets/96d4b1a4-c877-4352-a637-49eea3d2d7fe" />

### clone du fork
ensuite, nous pouvons ouvrir wls pour avoir un terminal linux `wsl -d ubuntu` et cree un dossier de travail `mkdir devoir2` -> `cd devoir2`.  
une fois dans le dossier, on peut cloner notre fork (si on a une clef ssh on prend par ssh sinon on peut faire via http) : 
<img width="1587" height="717" alt="image" src="https://github.com/user-attachments/assets/6f1f9a54-b8ea-4aae-b989-26ffd71b733a" />

une fois le lien copier, on peux faire `git clone <le lien qu'on a copier>` dans notre dossier **devoir2**.

***

## Ex1 : 
initier les branche main et feature avec `git switch ex1-rebase/main` puis `git switch ex1-rebase/feature` ensuite faites `git rebase ex1-rebase/main`

***

## Ex2 : 
d'abord on se rend sur la branche de l'ex 2 (`git switch ex2-interactive-rebase`). ensuite, on peux regarder l'hostorique des commit acutel (pas obligatoir) -> `git log --oneline`.  

pour ensuiste les remettre bien comme il faut, nous allons nous rendre dans `git rebase -i --root`. dedans, nous voyons touts les commits a modifier : 
```
pick 805ccf9 root: point de depart commun # empty
pick b61738e init: README
pick 5bf9683 add: style.css
pick 69665e4 WIP: page accueil en cours
pick 8d12ecc WIP: encore en cours
pick f9ca5f8 oops: corriger les fautes dans le titre
pick 5030c8a add: page accueil FINAL
pick b95d770 add: page accueil FINAL v2
pick 25e1493 fix: mettre a jour le titre de la page
```
le premier truc a changer est de supprimer le commit root (il est en trop). on peux ensuite remplacer les **pick** (garder le commit) avec des **reword** (modifier le message) et **fixup** (fusionner et supprimer), pour obtenir ce resultats : 
```
pick b61738e init: README

pick 5bf9683 add: style.css

reword 69665e4 WIP: page accueil en cours
fixup 8d12ecc WIP: encore en cours
fixup f9ca5f8 oops: corriger les fautes dans le titre
fixup 5030c8a add: page accueil FINAL
fixup b95d770 add: page accueil FINAL v2
fixup 25e1493 fix: mettre a jour le titre de la page
```
en ferment, il vas demander le nom du dernier commit. il faudra juste le remplacer par `feat: page d'accueil`
<img width="1103" height="618" alt="Capture d’écran du 2026-03-24 00-58-34" src="https://github.com/user-attachments/assets/3b53e7e3-2799-4fc9-8a05-783a0357a3bd" />  

et pour finir, on fait `git log --oneline` pour verifier qu'on ai bien plus que 3 commit.

***

## Ex3 : 
on initialise les deux branche `git switch ex3-merge/feature` puis `git switch ex3-merge/main`.  
ensuite on essaye le merge avec `git merge ex3-merge/feature`. normalement, il est censé nous retourné cette erreur : 
```
Fusion automatique de menu.html
CONFLIT (contenu) : Conflit de fusion dans menu.html
La fusion automatique a échoué ; réglez les conflits et validez le résultat.
```
pour plus de détail, on peut faire `git status` (pas obligatoir). ensuite, on vois que le conflict vient du fichier menu.html donc on vas dans le fichier (`nano menu.html`) et on supprime les **<<<<<<< HEAD**, **=======** et **>>>>>>> ex3-merge/feature**. on nous demande aussi de supprimer la ligne avec les pate a 15€.  
et pour finir, on peux commit. 
```
git add .
git commit -m "ex3"
```
et il est senser nous retourner `[ex3-merge/main ea9e705] Ex3`

***

## Ex4 : 
`git switch ex4-squash/main` puis `git switch ex4-squash/feature` puis `git rebase -i ex4-squash/main`. on est sensé avoir ceci : 
<img width="1049" height="563" alt="image" src="https://github.com/user-attachments/assets/2814b517-52b4-4f4d-b7ae-37429e826132" />  
on laisse juste le premier pick et on remplace tout les autres par des **squash** (laisse choisir le message final -> permet de renommer le commit)
```
```
ensuite quand on ferme, on supprime tout dans ce fichier pour ne laisser que `feat: ajouter le footer complet`.  
<img width="1049" height="563" alt="image" src="https://github.com/user-attachments/assets/bd217a8b-2317-4207-8f13-9ccac2a37a61" />  
ensuite on fait un `git log --oneline` pour s'assurer qu'il n'y ai bien plus qu'un commit dans la branche feature
<img width="840" height="130" alt="image" src="https://github.com/user-attachments/assets/ed3d2068-8de0-4afd-84d8-af6e5050e630" />  
et pour finit, on fait `git switch ex4-squash/main` puis `git merge ex4-squash/feature` et c'est good.

***

## Ex5 : 
`git switch ex5-cherrypick/main` puis `git switch ex5-cherrypick/feature`. ensuite, on peux faire `git log --oneline ex5-cherrypick/feature` pour voir les hach des commit a recuperer  
<img width="1081" height="142" alt="image" src="https://github.com/user-attachments/assets/1c6ca6eb-8412-4c0a-b290-82eb81752bea" />

ensuite on peux retourner sur `git switch ex5-cherrypick/main` et faire un **cherry-pick** avec les haches qui nous interesse : 
```
git cherry-pick a9144ae
git cherry-pick 7545bd5
```
ensiute, on peut faire un `git log --oneline` pour voir si les cherry-pick ont bien mis les commits dans le main.
<img width="862" height="152" alt="image" src="https://github.com/user-attachments/assets/38e9eb8a-8c3c-4a44-89c9-e8aeb3b49a1d" />