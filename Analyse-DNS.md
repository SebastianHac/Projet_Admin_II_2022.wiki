Besoin technique : 

“Au niveau des employés, il est intéressant que vous proposiez un plan d’adressage IP, mais il ne vous est pas demandé de gérer la configuration IP des postes fixes et du réseau Wifi. Vous pourrez utiliser des IPs fixes pour implémenter l’adressage. Il faut cependant vous assurer que les postes puissent bénéficier d’un accès aux services internes et externes (résolution DNS, services web). Il vous est demandé de ne pas vous reposer sur les services de résolution de noms ni du fournisseur d’accès, ni d’autres fournisseurs extérieurs. Un contrôle du traffic Web généré par les employés est souhaitable. Il peut en outre être intéressant de réfléchir à la gestion des identités des employés pour l’utilisation des services internes. “

source : cahier des charges

Solution technique

Nous aurons besoin d'un SOA externe, afin de répondre aux requêtes des clients, ainsi qu'on SOA interne pour les employés au sein de l'entreprise. Nous aurons également besoin d'un résolveur DNS pour les besoins internes de l'entreprise. Il existe de nombreuses solutions à cela:

- Dnsmasq
- Unboud
- Bind9
- PowerDNS

Le tableau suivant regroupe tout les avantages de ces solutions :

Solution| Documentation| DNSSEC? | | | #5 | #6 | #7 | #8 | #9 | #10 | #11
--- | --- | --- | --- |--- |--- |--- |--- |--- |--- |--- |---
Dnsmasq | Faible documentation | V |
Unbound | Faible documentation | V |
Bind9  | Grosse documentation | V |
PowerDNS | Documentation correcte | V |
