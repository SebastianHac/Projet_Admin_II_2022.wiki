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

- Exim : Possède une énorme communauté, ce qui donne accès à pas mal d'aide. Il possède une belle évolutivité. La configuration est très flexible. En effet, il possède une langage pour pouvoir "coder" des scripts de traitement d'e-mails, un peu comme un langage de script). La vitesse de mise en file d'attente peut être plus lente que prévu, et malgré la grosse communauté, la documentation est tout de même compliquée

- Postfix : élégant, performant, simple à configurer, idéal dans la plupart des cas. Documentation riche et et la conception est axé sur la sécurité.
L'un de ses points faibles est la personnalisation compliquée. ce dernier est cross plateforme. Le point fort de Postfix est vraiment la sécurité. On retrouve énormement de documentation sur ce dernier à propos de cela. La vitesse de mise en file d'attente est élevée avec Postfix


- Sendmail : possède une configuration impressionnante, est très portable et flexible. Les inconvénients de cette solution sont plus nombreuses, mais la plus problématique est la sécurité relativement faible. Il était très populaire dans le passé (80%) à 4% actuellement. Sendmail est également crossplateforme, comme postfix. Il sagit du MTA le plus connu



Nous avons également trouver d'autres altérnatives, ils en existent énormément, mais ces dernières ne valent pas vraiment le détour (Un exemple: [Axigen](https://download.cnet.com/Axigen-Mail-Server/3000-2369_4-10879853.html), [surgemail](https://surgemail.com), [Cyrus](https://www.cyrusimap.org))




## Le tableau suivant résume toutes ces solutions en détail:

Solution| Documentation| POP3/IMAP | Multiplateforme? | Supporte IPv6 | Gratuit | SSL | SMTP
--- | --- | --- | --- |--- |--- | --- | --- 
Exim | Moyenne documentation | V | Linux | V | V | V | V | 
Postfix | Moyenne documentation | V | V | V | V | V | V
Sendmail | A prioris petite documentation | V | V | V | V | V | 

SSL : Permet de créer un canal sécurisé entre deux plateforme
SMTP : Protocole standart de communication
POP3/IMAP : IMAP et POP3 sont des protocoles Internet standard pour les e-mails


## Solution choisie




Postfix permet aussi d'assurer le rôle de SOA et de Resolver : 

Ce dernier possède énormément de documentation sur internet. De plus, sa configuration est relativement simple, ce qui en fait un excellent choix. Postfix ne supportant pas les protocoles POP3/IMAP, nous devrons intégrer Dovecot pour réaliser cela. La sécurisation est relativement simple à implémenter.


- source : https://alternativeto.net/software/postfix/
- https://fr.wikipedia.org/wiki/Postfix
- https://fr.comp.mail.narkive.com/bpb1TZnr/avantages-inconvenients-postfix-sendmail-qmail
- https://www.plesk.com/blog/various/postfix-vs-sendmail-vs-exim/
- https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwil9vvAvc32AhXG_qQKHUG3BS8QFnoECAoQAQ&url=https%3A%2F%2Fwww.plesk.com%2Fblog%2Fvarious%2Fpostfix-vs-sendmail-vs-exim%2F&usg=AOvVaw3o_PiqtACPc_AwvgWWdLkT
- https://mailtrap.io/blog/postfix-sendmail-exim/
- https://hoststud.com/resources/comparison-between-mtas-postfix-vs-exim-vs-sendmail.158/
- https://www.slant.co/versus/4995/4996/~exim_vs_postfix
- https://linuxhint.com/postfix_vs_sendmail/
