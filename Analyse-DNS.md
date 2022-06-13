# Besoin technique : 

### Demande : 

Les employés doivent avoir accès à internet, mais également aux services internes et externes. Tout ceci ce fera via un adressage IP.
Il faut créer un service de résolution de nom pour l'entreprise, afin que cette dernière ne dépende pas d'un service extérieur.


source : cahier des charges

## Solution technique

### Analyse : 
Nous aurons besoin d'un SOA externe, afin de répondre aux requêtes des clients, ainsi qu'on SOA interne pour les employés au sein de l'entreprise. Nous aurons également besoin d'un résolveur DNS pour les besoins internes de l'entreprise. Il existe [de nombreuses solutions](https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/) à cela:

- Dnsmasq : Il possède un cache qui lui permet de garder en mémoire toute les requêtes ([1](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/Analyse-DNS#article-1-)), il est donc ultra rapide. Il peut faire du DHCP ainsi que du DNS, sur des petits réseaux ([1](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/Analyse-DNS#article-1-)). Il est pas configurable facilement ([2](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/Analyse-DNS#article-1-)). Disponible que sur linux ([3](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/Analyse-DNS#article-3-)). [source Dnsmasq](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/DNS#dnsmasq-2-)

- Unbound : Cette solution a l'avantage d'être multiplateforme ([1](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/Analyse-DNS#article-1--1)) . Il est très sécurisé ainsi que rapide ([2](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/Analyse-DNS#article-1--2)). Bien que sa configuration soit très simple, ce dernier ne peut pas être un SOA. [source Unbound](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/DNS#unbound)

- Bind9 : le système DNS le plus utilisé (70%). Il est extrêmement flexible. Ce dernier possède un code lourd, ce qui le rend peut être un peu moins rapide que ses opposents. La documentation est disponible, ainsi que beaucoup d'exemple de cette technologie sur internet. Ce dernier est multiplateforme. Il possède l'énorme avantage de couvrir toute les fonctionnalités DNS de base. [source Bind9](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/DNS#bind-)

- PowerDNS : Propose des solutions rapides (Résolveur DNS et SOA). Ce dernier peut stocké les records sur une base de données. Plusieurs bases de données sont compatible, tel que MySQL ou encore PostgreSQL.  Il fonctionne sur de nombreux dérivé de Unix, il possède une grande documentation ainsi qu'un configuration simple. Il est multiplateforme. [Source Unbound](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/DNS#unbound)

- CoreDNS : Il peut être écrit dans de nombreux environements en fonction de sa flexibilité. Il est sous la license Apache License Version 2. Il est très rapide et efficace. Grâce à ses plugins, cela le rend encore plus flexible. [Source CoreDNS](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/DNS#coredns-)

Il existe d'autres solutions moins connues ou payante, tel que [DNS Made Easy](https://dnsmadeeasy.com) par exemple 

## Le tableau suivant résume toutes ces solutions en détail:

Solution| Documentation| DNSSEC? | Multiplateforme? | Supporte IPv6 | Rapide | Gratuit? 
--- | --- | --- | --- |--- |--- | ---
Dnsmasq | Faible documentation | V | Linux | V | V | V
Unbound | Faible documentation | V | V | V | V | V
Bind9  | Grosse documentation | V | V | V | X | V
PowerDNS | Documentation correcte | V | V | V | ? | V
CoreDNS | petit documentation | V | V | V | V | V

[source](https://github.com/SebastianHac/Projet_Admin_II_2022/wiki/DNS)

## Solution choisie

Nous avons décider d'opter pour Bind9. Les raisons derrières cela est la popularité de ce dernier, qui démontre ces performances ainsi que de sa communautés qui se trouve derrière. 

La  réputation de Bind n'est plus à prouver, en plus d'être stable, il est multiplateforme, gratuit ainsi que supportant DNSSEC. Il supporte l'IPv6, standart à l'heure actuel. Il est également open source.


Bind permet aussi d'assurer le rôle de SOA et de Resolver

# Configuration 

- Installer docker sur notre VPS
- Créer le fichier de zone et le named.conf lié à la zone en question (l1-5.ephec-ti.be.)
- Créer le dockerfile sur base d'une image Ubuntu:latest
- Lancer le container sur base de l'image créée
- Tester le DNS à l'aide de DIG


# Source

## DNSmasq

### Article 1 :

Consulté le : 13/06/2022

https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html

### Article 2 :

Consulté le : 13/06/2022

https://doc.ubuntu-fr.org/configuration_serveur_dns_dhcp

### Article 3 :

Consulté le 13/06/2022

https://alternativeto.net/software/dnsmasq/?platform=windows

## Unbound : 

### Article 1 : 

consulté le 13/06/2022

https://unbound.docs.nlnetlabs.nl/en/latest/

### Article 2 : 

consulté le 13/06/2022

https://unbound-docs-nlnetlabs-nl.translate.goog/en/latest/?_x_tr_sl=en&_x_tr_tl=fr&_x_tr_hl=fr&_x_tr_pto=wapp