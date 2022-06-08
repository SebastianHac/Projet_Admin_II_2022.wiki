# Schéma Réseaux de l'entreprise "Woody Toys"

![285907749_596237498292633_3799293044837727984_n](https://user-images.githubusercontent.com/64102236/172628660-969ac106-ecf6-4a84-922e-5c396dfc926a.png)


Cette image montre la manière dont sera organiser le réseaux interne de l'entreprise Woody Toys. Chaque zone est bien définie et protéger de firewall en fonction de leur importance.

Un premier firewall protège tous l'accès d'intrusion extérieur au sein du réseau interne

## La partie DMZ :

La partie DMZ est la partie de l'entreprise dans laquelle on retrouve tous les services devant être accessible de l'extérieur. Dedans, nous retrouvons : 
- Le MAIL et la VOIP :  essentiel pour les employés travaillant à domicile, ou en déplacement.
- Le DNS et le serveur Web : Ceux ci sont obligatoire pour les clients.

## La partie interne : 

Appelée Trusted zone, cette dernière est la zone la plus sécurisée du réseau. En effet, c'est la que se trouve les postes client qui devront pouvoir accéder aux services internes (Base de données par exemple).

Chaque section de l'entreprise possèdent son propre sous réseaux (/27), permettant de pouvoir ajouter 32 terminaux afin de compléter le réseaux.

Chaque section peut avoir accès aux serveurs internes de l'entreprise en passant par un nouveau pare-feu, ajoutant une sécurité à la zone critique du réseaux.

Dans cette zone de serveurs internes, nous retrouvons le SOA interne, résolveur ainsi que la base de données.


