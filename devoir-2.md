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

## création des branche 
maintenant, nous pouvons créé les branche comme dans l'ex. on nous damnde une branche **ex1-rebase/feature** et **ex1-rebase/main**. pour les créé nous pouvons faire 
```git
git checkout -b ex1-rebase/feature
git checkout -b ex1-rebase/main
```

# ex1 : 
nous pouvons dommencer par cree un dossier pour l'ex 1 (`mkdir Ex1` -> `cd Ex1`).  
ensuite, on peux commencer par créé un premier fichier : 
Exemple : `nano menu.txt`
```md
#menu
```
on peut ensuite faire notre premier commit : 
```git 
git add .
git commit -m "add : création du menu"
```

