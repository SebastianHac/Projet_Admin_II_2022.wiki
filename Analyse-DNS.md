# Besoin technique : 

“Au niveau des employés, il est intéressant que vous proposiez un plan d’adressage IP, mais il ne vous est pas demandé de gérer la configuration IP des postes fixes et du réseau Wifi. Vous pourrez utiliser des IPs fixes pour implémenter l’adressage. Il faut cependant vous assurer que les postes puissent bénéficier d’un accès aux services internes et externes (résolution DNS, services web). Il vous est demandé de ne pas vous reposer sur les services de résolution de noms ni du fournisseur d’accès, ni d’autres fournisseurs extérieurs. Un contrôle du traffic Web généré par les employés est souhaitable. Il peut en outre être intéressant de réfléchir à la gestion des identités des employés pour l’utilisation des services internes. “

source : cahier des charges

## Solution technique

Nous aurons besoin d'un SOA externe, afin de répondre aux requêtes des clients, ainsi qu'on SOA interne pour les employés au sein de l'entreprise. Nous aurons également besoin d'un résolveur DNS pour les besoins internes de l'entreprise. Il existe [de nombreuses solutions](https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/) à cela:

- Dnsmasq : Il possède un cache qui lui permet de garder en mémoire toute les requêtes, il est donc ultra rapide. Il peut faire du DHCP ainsi que du DNS, sur des petits réseaux. Il n'est pas configurable difficilement. Disponible que sur linux

- Unbound : Cette solution a l'avantage d'être multiplateforme. Il est très sécurisé ainsi que rapide. Bien que sa configuration soit très simple, ce dernier ne peut pas être un SOA.

- Bind9 : le système DNS le plus utilisé (70%). Il est extrêmement flexible. Ce dernier possède un code lourd, ce qui le rend peut être un peu moins rapide que ses opposents. La documentation est disponible, ainsi que beaucoup d'exemple de cette technologie sur internet. Ce dernier est multiplateforme. Il possède l'énorme avantage de couvrir toute les fonctionnalités DNS de base

- PowerDNS : Propose des solutions rapides (Résolveur DNS et SOA). Ce dernier peut stocké les records sur une base de données. Il fonctionne sur de nombreux dérivé de Unix, il possède une grande documentation ainsi qu'un configuration simple. Il supporte bon nombre de base de données, tel que MySQL ou encore PostgreSQL. Il est multiplateforme car accessible depuis un navigateur.

- CoreDNS : Il peut être écrit dans de nombreux environements en fonction de sa flexibilité. Il est sous la license Apache License Version 2. Il est très rapide et efficace. Grâce à ses plugins, cela le rend encore plus flexible.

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

La  réputation de Bind n'est plus à prouver, en plus d'être stable, il est multiplateforme, gratuit, supportant DNSSEC ainsi que gratuit. Il supporte l'IPv6, standart à l'heure actuel. Il est également open source.


Bind permet aussi d'assurer le rôle de SOA et de Resolver