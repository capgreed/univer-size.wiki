# Bienvenue sur le wiki de univerSize!

Bon Sébastien tu es "mon" premier développeur alors tu vas inaugurer l'implémentation 
De la page wiki en markdown ( c'est un langage tres simplifié qui ressemble a du html mais sans balises ! )
tu verra c'est simple ..
Tu devras consigner ici la méthodologie précise d'installation de l'environment de développement !
-Comment installer git sur toutes sortes d'Os 
-Configuration de ta clef ssh 
-éventuellement des precision sur les version JRE qu'on va utiliser etc ...
Je pense que tu connais la manip , si tu veux des exemples j'en ai ;-)

Hop me voilà connecté.

cool !

# installation de l'environnement de développement sur mac 

## Installation de git sur sa machine
Il faut aller sur ;

https://git-scm.com/downloads

Puis cliquer sur la version pour MacOsx et démarrer le téléchargement.
Cliquer sur git_____.dmg dans le dossier de téléchargement afin de l'exécuter .
Git est maintenant installé sur votre machine !

Ouvrez maintenant votre terminal , pour verifier si git a bien été installé dans votre machine ,
taper les commandes suivantes dans votre shell ;

> git which 
( le terminal vous donne le chemin ou est installé votre version de git )
> git --version 
( le terminal vous donne le numero de la version de git installée )
> git config -l
( vous permet de visualiser le nom et l'email attachés aux merge requests et aux uploads , on va donc reconfigurer cela si les informations sont incorrectes ) 
Pour reconfigurer le nom ;
> git config --global user.name "Paul_dubilier" par exemple
Pour reconfigurer l'email ;
> git config --global user.email "Paul_dubilier@gmail.com" par exemple

Voila la configuration est faite ...
Il ne reste plus qu'a creer un dossier git a l'endroit que vous souhaitez , puis naviguez dans le terminal jusqu'a l'adresse de ce dossier git et tapez ;
> git init 

Ce dossier sera maintenant votre repository git central pour le projet !