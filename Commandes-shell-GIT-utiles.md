> git add *

Cette commande vous permettra d'ajouter Tous les fichiers visibles ou invisibles du repository git , sauf ceux qui commencent par un point .

> git status

Permet de savoir sur quelle branche on est et donne une preview des modifications non commitées sur la branche .

> git branch

Permet de savoir sur quelle branche de l'arborescence GIT on se trouve .

> git commit -a -m 'First Commit' 

Permet d'effectuer le premier commit quand on démarre un projet annexe .

> git remote add origin https://github.com/capgreed/univer-size.git

Permet d'indiquer au repository git local l'adresse distante du repository central GitHub choisi pour poster le projet ( univer-size ici )

> git push -u origin master

Permet de "pousser" ( uploader sur le repository distant ) le projet qu'on a commencé en local .

> git push -u origin issue#23   

De la même façon permet de pousser sur le repository distant la branche issu#23 .

> git diff

Pour voir les changements effectués a l'index avant de commiter 

> git commit -a -m ' added the User.java class' 

Permet de commiter un changement en spécifiant les modifications faites a la branche sur laquelle on se trouve .

> git checkout -b changes#1 

Permet de créer la nouvelle branche changes#1 et de switcher de la branche sur laquelle on est sur sur la branche changes#1 .

> git checkout master

Permet de revenir sur la branche principale .

> git branch -D changes#1

Permet d'effacer la branche changes#1 .

> gitk 

Permet de démarrer le Visualiseur/Editeur  graphique des branches .

> git pull 

Permet d'envoyer sur le repository distant tous les changements qui ont été fait en local ( elle fait la meme chose que git fetch + git merge ) .

> git reset --hard HEAD 

Fait revenir le projet au moment du plus récent commit .