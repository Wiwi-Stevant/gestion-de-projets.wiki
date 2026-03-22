# avant de commencer : 
## faire un fork
faut aller sur le git du prof : [lien ici](https://github.com/xavierdubruille/git-exercises)  
ensuite faut faire un fork (faire une copie du repository)
<img width="1587" height="717" alt="image" src="https://github.com/user-attachments/assets/eb2aac0d-4bec-4ba8-933b-13e141ce0221" />
## clone du fork
ensuite, nous pouvons ouvrir wls pour avoir un terminal linux `wsl -d ubuntu` et cree un dossier de travail `mkdir devoir2` -> `cd devoir2`.  
une fois dans le dossier, on peut cloner notre fork (si on a une clef ssh on prend par ssh sinon on peut faire via http) : 
<img width="1587" height="717" alt="image" src="https://github.com/user-attachments/assets/6f1f9a54-b8ea-4aae-b989-26ffd71b733a" />

une fois le lien copier, on peux faire `git clone <le lien qu'on a copier>` dans notre dossier **devoir2**.

## Ex1 : 
### mise en place : 
on peux commencer par créé un dossier pour faire l'ex 1. ensuite, nous devons faire la branche **ex1-rebase/main** avec `git checkout -b ex1-rebase/main main`.  
maintenant, on peux faire le fichier qui vas nous servir pour les commit (ex : menu.txt). on peut mtn faie le comit : 
```git 
git add .
git commit -m "ce qu'on veux"
```

une fosi le premier comit fait, on peux passer à la 2eme branche en faisant `git checkout -b ex1-rebase/feature`. ici on peux remodifier le fichier et refaire un commit. apres avoir fait le comit sur la branche **feature** ont retourne sur la branche main (`git switch ex1-rebase/main`) et on fait 2 commit en rajoutant les contacte et l'horaire du resto. puis on peux revenir sur la branche feature (`git switch ex1-rebase/feature`).

