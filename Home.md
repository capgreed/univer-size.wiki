# Bienvenue sur le wiki de univerSize!

# I) Installation de l'environnement de développement sur mac :

## a) Installation de git sur sa machine

Il faut aller sur ;

https://git-scm.com/downloads

Puis cliquer sur la version pour MacOsx et démarrer le téléchargement .

Cliquer sur git_____.dmg dans le dossier de téléchargement afin de l'exécuter .

Git est maintenant installé sur votre machine !

Ouvrez maintenant votre terminal , pour verifier si git a bien été installé dans votre machine ,
taper les commandes suivantes dans votre shell ;

> git which 

( le terminal vous donne le chemin ou est installé votre version de git )

> git --version 

( le terminal vous donne le numero de la version de git installée )

> git config -l

( vous permet de visualiser le nom et l'email attachés aux merge requests et aux uploads , 

on va donc reconfigurer cela si les informations sont incorrectes ) 

Pour reconfigurer le nom ;

> git config --global user.name "Paul_dubilier" par exemple

Pour reconfigurer l'email ;

> git config --global user.email "Paul_dubilier@gmail.com" par exemple

Voila la configuration est faite ...

Il ne reste plus qu'a creer un dossier git a l'endroit que vous souhaitez , 

puis naviguez dans le terminal jusqu'a l'adresse de ce dossier git et tapez ;

> git init 

Ce dossier sera maintenant votre repository git central pour le projet !

Maintenant il ne reste plus qu'a downloader le projet a travers git , pour cela taper ;

> git clone https://github.com/capgreed/univer-size.git


Exit du terminal après mon push.

SebXelius-MacBookPro:Workspace Seb$ git push origin master
remote: Invalid username or password.
fatal: Authentication failed for 'https://github.com/capgreed/univer-size.git/'
SebXelius-MacBookPro:Workspace Seb$ 

