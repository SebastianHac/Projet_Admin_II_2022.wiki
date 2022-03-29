# Objectif
L’objectif de ce service est de mettre en place un réseau de communication téléphonique par internet. Ce réseau doit être utilisable par les différents postes de l’entreprise (aussi bien en interne qu’en externe pour les commerciaux en déplacement).
# Besoins techniques
1. l'entreprise est accessible en VoIP depuis Internet (rediriger ces appels vers le poste de la secrétaire)
2. permettre les communications en interne entre chaque poste et en externe (avec les commerciaux en déplacement)
3. redirection des appels vers certains postes
4. application sur smartphone pour communiquer
5. mettre a disposition une boite vocale pour chaque poste
6. le plan d'adressage doit être clair et simple à faire évoluer
7. permettre la visioconférence
8. pouvoir utiliser la téléphonie classique à l'aide de passerelles SIP

# Comparaison des différentes solutions
|        VoIP        | OS | Flux | SIP | Open Source |
|-------------------|---------|--------|---------------|--------------|
| Asterisk          |Linux/Mac OS| Audio, vidéo    | Oui             | Oui            | 
| Elastix           | Linux     | Audio, vidéo    | Oui             | Oui            |
| 3CX               | Linux, Windows     | Audio, vidéo      | Oui             | Non            | 
| Avaya             | Windows      | Audio, vidéo    | Oui             | Non            |
| Cisco IP Communicator| Windows     | Audio, vidéo      | Oui             | Non            |

Ci-dessus se trouve un tableau non-exhaustif des solutions existantes mais tout de même les solutions les plus courantes. Il est évident que nous ne choisirons ni Avaya, ni Cisco car ils ne sont pas Open Source et peuvent être seulement mis en place sur une machine Windows.

NB : SIP (Session initiative protocol) permet de passer des appels PC/Mobile via internet (VoIP). La partie vraiment intéressante du protocole SIP est qu’il permet de réduire le coût des communications car les appels entre utilisateurs de ce protocole sont gratuits (et pas de lois restrictives, ni charges).Le protocole permet de passer aussi bien des appels en internes que des appels externes.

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
## Solution Choisie
Nous avons décidé d’opter pour astérisk comme solution pour mettre en place un serveur VoIP. Nous avons fait ce choix basé sur les fonctionnalités requises pour la mise en place du prototype demandé, puisque Asterisk met à disposition :
* Call transfer, la possibilité de rediriger les appels vers certains postes
* Voicemail, une boite vocale
* Conference Bridges, une application qui autorise la visioconférence
* Asterisk Mobile, une application pour smartphone

Plus globalement, Asterisk est une solution Open source, gratuite qui nous permet de mettre en place un serveur VoIP qui dispose des fonctionnalités demandées par WoodyToys. C'est aussi la solution numéro 1 mondiale, on retrouve beaucoup d'informations sur le site d'Asterisk mais aussi beaucoup de retour positif et constructif sur le web concernant l'installation et la configuration du serveur.

# Bibliographie

Informations concernant Asterisk : https://www.asterisk.org/

Informations concernant 3CX : https://www.3cx.com/phone-system/

Informations concernant Elastix : https://www.elastix.org/

Listing des solutions : https://en.wikipedia.org/wiki/Comparison_of_VoIP_software