# Besoin technique : 

L’entreprise souhaite fournir une adresse mail à chacun de ses employés,
au format nom.prenom@woodytoys.be. Elle dispose également d’adresses 3 mail génériques, dont actuellement :
— contact@woodytoys.be, redirigée chez la secrétaire
— b2b@woodytoys.be, redirigée sur les commerciaux
Les employés doivent pouvoir consulter leur courrier électronique et en
envoyer à l’aide d’un client mail classique (lourd) (pas de webmail) depuis les postes de l’entreprise. Ils doivent également être en mesure d’utiliser
leur mail en déplacement ou à domicile.

source : cahier des charges

## Solution technique

Nous aurons besoin d'un serveur SMTP ainsi qu'une méthode pour récupérer nos emails (POP ou IMAP)

- Exim : Possède une énorme communauté très solidaire, ce qui donne accès à pas mal d'aide. Il possède une belle évolutivité. La configuration est très flexible. En effet, il possède une langage pour pouvoir "coder" des scripts de traitement d'e-mails (un peu comme un langage de script). La vitesse de mise en file d'attente peut être plus lente que prévu, et malgré la grosse communauté, la documentation reste tout de même compliquée à trouvé. Il existe depuis 1995. Son niveau de sécurité est relativement bon, ainsi que son bon niveau de performance. [Source Exim](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/MAIL#exim-)

- Postfix : élégant, performant, simple à configurer, idéal dans la plupart des cas. Documentation riche et et la conception est axé sur la sécurité.
L'un de ses points faibles est sa personnalisation compliquée pour les besoins utilisateurs. Ce dernier est multi plateforme. Le point fort de Postfix est vraiment la sécurité et on retrouve énormément de documentation sur ce dernier à propos de cela. La vitesse de mise en file d'attente est élevée avec Postfix. Il existe depuis 1997. Un point positif de ce MTA est qu'il est Open Source. [Source PostFix](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/MAIL#postfix-)


- Sendmail : possède une configuration impressionnante, est très portable et flexible. Les inconvénients de cette solution sont plus nombreuses, mais la plus problématique est la sécurité relativement faible. Il était très populaire dans le passé (80%) à 4% actuellement. Sendmail est également crossplateforme, comme postfix. Il sagit du MTA le plus connu. [Source SendMail](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/MAIL#sendmail-)



Nous avons également trouver d'autres altérnatives, ils en existent énormément, mais ces dernières ne valent pas vraiment le détour (Un exemple: [Axigen](https://download.cnet.com/Axigen-Mail-Server/3000-2369_4-10879853.html), [surgemail](https://surgemail.com), [Cyrus](https://www.cyrusimap.org))




## Le tableau suivant résume toutes ces solutions en détail:

Solution| Documentation| POP3/IMAP | Multiplateforme? | Supporte IPv6 | Gratuit | SSL | SMTP
--- | --- | --- | --- |--- |--- | --- | --- 
Exim | Moyenne documentation | V | Linux | V | V | V | V | 
Postfix | Moyenne documentation | V | V | V | V | V | V
Sendmail | A prioris petite documentation | V | V | V | V | V | V

SSL : Permet de créer un canal sécurisé entre deux plateforme


SMTP : Protocole standart de communication


POP3/IMAP : IMAP et POP3 sont des protocoles Internet standard pour les e-mails


## Solution choisie




Dans le cadre de ce projet, nous avons choisis PostFix pour ce qui concerne le mail, et ce pour les raisons suivantes : 

Ce dernier possède énormément de documentation sur internet, tout en étant gratuit. Sa configuration étant relativement simple et supportant IPv6, cela en fait un excellent choix. 

Postfix ne supportant pas les protocoles POP3/IMAP, nous devrons intégrer Dovecot pour réaliser cela. La sécurisation est relativement simple à implémenter. 

# Configuration 

- Disposer d'un DNS fonctionnel
- Inclure dans le fichier de zone du DNS le MX pour le service mail
- Installation de Postfix
- Installation de Dovecot
- Configuration de PostFix
- configuration de Dovecot 
- définir le nom de domaine de notre service mail
- création des différentes adresses email pour les employés
- tester l'envois de mails (vérification que l'envoie et la réception des mails est fonctionnels)


[source](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/MAIL)
