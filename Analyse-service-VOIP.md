# Besoins fonctionnels 

Notre client souhaite également que les employés puissent communiquer entre eux au sein de l’entreprise (mais aussi avec l’extérieur pour les commerciaux en déplacement). Il y aura un total de 5 postes différents :

* « Les ouvriers » : il sera divisé en 2 postes et nécessitera 2 numéros 
* « La secrétaire » : elle disposera d’un **softphone**.
* « Le service comptable » : il ne pourra pas joindre « la direction ».
* « Les commerciaux » : il ne pourra pas joindre « la direction » (les commerciaux devront disposer d’une **application** sur leur smartphone lorsqu’ils sont en déplacement).
* « La direction » : les appels **transitent** d’abord vers le poste de « La secrétaire ».

Notre client souhaite aussi que chaque employé profite d’une **boite vocale**.

# Besoins techniques

* Un serveur VoIP
* Un plan d'adressage pour la téléphonie IP
* Permettre l'enregistrement de messages vocaux
* Permettre la communication en interne ET en externe par ordinateur, smartphone, ...
* (plan d'adressage après fusion avec entreprise concurrente)
* (vidéoconférences, communication à partir de téléphone, passerelle SIP, ...)


# Identification et comparaison des solutions possibles

Il existe beaucoup de solutions qui permettent de mettre en place un service de VoIP. J'ai décidé d'en retenir quelques-unes qui sont parmi les plus utilisées, les plus documentées et les plus stables du marché.

## Solutions possibles
### Asterisk
* N°1 mondial
* Open Source
* Documentation abondante
* Simple à implémenter et configurer
* Stable et rapide
* Nombreuses fonctionnalités (surtout pour une solution gratuite)
* FreePBX, GUI depuis lequel on a accès à : un module « trunks » qui permet de se connecter entre réseaux, un module « Follow Me » qui permet en cas d’indisponibilité de rediriger l’appel vers un autre poste, de quoi surveiller l’état des lignes, l’état des utilisateurs enregistrés, …
### 3CX
* Facile à déployer et à administrer
* Formule gratuite (mais limitée à la fois au niveau des fonctionnalités et dans le temps)
* Possibilité de faire des visioconférences
* Application mobile
* N’est pas Open Source
### Elastix
* Fonctionne sous 3CX
* Devenu payant depuis 2016

Plus globalement, Asterisk est une solution Open source, gratuite qui nous permet de mettre en place un serveur VoIP qui dispose des fonctionnalités demandées par WoodyToys. C'est aussi la solution numéro 1 mondiale, on retrouve beaucoup d'informations sur le site d'Asterisk mais aussi beaucoup de retour positif et constructif sur le web concernant l'installation et la configuration du serveur.

## Descriptif des solutions possibles

### Asterisk

C'est la solution la plus utilisée, il est le numéro 1 mondial et profite d'une documentation abondante. C'est un framework gratuit et open source qui permet de mettre en place et de configurer simplement un service VoIP. Via Asterisk, on utilise les hôtes comme serveurs de communication et cette dernière se fera par l'intermédiaire du protocole IP PBX.

## Tableau comparatif des solutions

|        VoIP        | OS | Flux | SIP | Open Source |
|-------------------|---------|--------|---------------|--------------|
| Asterisk          |Linux/Mac OS| Audio, vidéo    | Oui             | Oui            | 
| Elastix           | Linux     | Audio, vidéo    | Oui             | Oui            |
| 3CX               | Linux, Windows     | Audio, vidéo      | Oui             | Non            | 
| Avaya             | Windows      | Audio, vidéo    | Oui             | Non            |
| Cisco IP Communicator| Windows     | Audio, vidéo      | Oui             | Non            |

Ci-dessus se trouve un tableau non-exhaustif des solutions existantes mais tout de même les solutions les plus courantes. Il est évident que nous ne choisirons ni Avaya, ni Cisco car ils ne sont pas Open Source et peuvent être seulement mis en place sur une machine Windows.

NB : SIP (Session initiative protocol) permet de passer des appels PC/Mobile via internet (VoIP). La partie vraiment intéressante du protocole SIP est qu’il permet de réduire le coût des communications car les appels entre utilisateurs de ce protocole sont gratuits (et pas de lois restrictives, ni charges).Le protocole permet de passer aussi bien des appels en internes que des appels externes.

## Solution Choisie
Nous avons décidé d’opter pour astérisk comme solution pour mettre en place un serveur VoIP. Nous avons fait ce choix basé sur les fonctionnalités requises pour la mise en place du prototype demandé, puisque Asterisk met à disposition :
* Call transfer, la possibilité de rediriger les appels vers certains postes
* Voicemail, une boite vocale
* Conference Bridges, une application qui autorise la visioconférence
* Asterisk Mobile, une application pour smartphone

# Bibliographie

Informations concernant Asterisk : _Site Officiel_, https://www.asterisk.org/, _consulté le 31/03/2022_

Informations concernant 3CX : _Site Officiel_, https://www.3cx.com/phone-system/, _consulté le 31/03/2022_

Informations concernant Elastix : _Site Officiel_, https://www.elastix.org/, _consulté le 31/03/2022_

Listing des solutions : https://en.wikipedia.org/wiki/Comparison_of_VoIP_software, _consulté le 29/03/2022_