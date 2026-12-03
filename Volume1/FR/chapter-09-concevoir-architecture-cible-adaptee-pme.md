**Volume 1 — Évaluer et concevoir une infrastructure sécurisée**

# Chapitre 9 — Définir une architecture cible proportionnée

## Objectifs du chapitre

À la fin de ce chapitre, vous saurez :
- partir des besoins métier pour dessiner une architecture cible ;
- séparer les grandes zones de confiance du système d’information ;
- décider quels flux doivent être autorisés entre ces zones ;
- intégrer les accès d’administration, les accès distants et les prestataires ;
- prévoir la sécurité dans l’exploitation quotidienne et les évolutions futures.

## 9.1 De l’existant à une architecture cible

L’inventaire et la cartographie des chapitres précédents décrivent la situation actuelle. L’architecture cible représente une situation future souhaitée : les services nécessaires à l’activité y restent accessibles, tandis que les accès inutiles ou trop larges sont réduits.

Elle ne doit pas être dessinée uniquement à partir des équipements déjà achetés. Elle part d’abord des besoins métier :
- quels services doivent fonctionner pour que l’entreprise travaille ?
- quelles données ces services utilisent-ils ?
- qui doit y accéder, depuis où et pour quelle raison ?
- que se passe-t-il si un service devient indisponible ou est compromis ?
- quels prestataires interviennent, et par quels accès ?
L’ANSSI présente l’architecture sécurisée comme un ensemble de choix de conception, notamment autour du cloisonnement réseau, système et stockage. Ces principes doivent être adaptés au système étudié et à son niveau de sensibilité. MesServicesCyber

Une architecture cible n’est donc pas nécessairement un grand schéma complexe. Pour une petite entreprise, un diagramme simple accompagné d’une liste de flux peut suffire à clarifier les décisions.

## 9.2 Définir les besoins avant de choisir les solutions

Avant de choisir des équipements, des services cloud ou une configuration réseau, écrivez les besoins auxquels l’architecture doit répondre.

Par exemple :

| Besoin métier | Question de conception |
| --- | --- |
| Utiliser le logiciel de gestion | Quels postes et comptes doivent pouvoir y accéder ? |
| Administrer les serveurs | Depuis quels postes ou comptes l’administration sera-t-elle permise ? |
| Accueillir des visiteurs | Leur accès Internet doit-il être séparé du réseau interne ? |
| Travailler à distance | Quels services doivent être accessibles à distance et selon quelles protections ? |
| Restaurer l’activité après une panne | Quelles données et dépendances doivent être disponibles en premier ? |

Cette étape évite de confondre un produit avec un objectif. Acheter un pare-feu, un antivirus ou une solution cloud ne constitue pas, à lui seul, une architecture.

## 9.3 Organiser le système en zones

Une zone est un ensemble de systèmes ou d’équipements dont les besoins de sécurité et les usages sont suffisamment proches pour être gérés de manière cohérente. Les zones ne sont pas obligatoirement des réseaux physiques distincts : elles peuvent être séparées logiquement, à condition que les contrôles soient correctement configurés et maintenus.

Selon l’entreprise, on peut envisager des zones telles que :
- postes des utilisateurs ;
- serveurs et applications ;
- administration informatique ;
- équipements techniques ou industriels ;
- réseau sans fil interne ;
- accès visiteurs ;
- services exposés vers Internet ;
- sauvegardes ou environnements de reprise.
Cette liste est un point de départ, pas un modèle obligatoire. Certaines PME n’auront pas besoin de toutes ces zones. D’autres devront en distinguer davantage, par exemple à cause de données sensibles, d’équipements industriels ou d’exigences contractuelles.

L’ANSSI recommande le cloisonnement pour limiter les communications et réduire la propagation d’une compromission. Son guide destiné aux TPE et PME indique notamment que l’interdiction par défaut des connexions directes entre postes utilisateurs peut limiter la propagation d’un code malveillant. messervices.cyber.gouv.fr

La CNIL recommande également de cloisonner le réseau afin de réduire l’impact d’une compromission, dans le cadre de la protection des données personnelles. CNIL

## 9.4 Décrire les flux autorisés

Une fois les zones identifiées, décrivez les communications nécessaires entre elles. Pour chaque flux, précisez :
- la zone de départ ;
- la zone de destination ;
- le service ou l’application concernée ;
- la raison métier ;
- les personnes ou systèmes autorisés ;
- le contrôle prévu ;
- la personne qui valide et maintient cette règle.
La règle de conception à retenir est simple : n’autoriser que les communications nécessaires au fonctionnement prévu, puis documenter les exceptions.

Cela ne signifie pas que toute communication doit être bloquée sans analyse. Un blocage mal préparé peut interrompre un service métier ou empêcher une sauvegarde. Les règles doivent être établies à partir de la cartographie, vérifiées avec les responsables concernés et testées lors de leur mise en œuvre.

Une matrice de flux peut ressembler à ceci :

| Source | Destination | Usage | Décision |
| --- | --- | --- | --- |
| Postes utilisateurs | Application métier | Utilisation quotidienne | Autoriser selon le besoin identifié |
| Postes utilisateurs | Interface d’administration des serveurs | Administration | Ne pas autoriser par défaut ; définir un accès réservé |
| Réseau visiteurs | Internet | Accès des invités | Séparer du réseau interne |
| Serveurs | Dépôt de sauvegarde | Protection des données | Autoriser les flux strictement requis et les surveiller |

Ce tableau reste volontairement générique. Les protocoles, ports et règles précises dépendent des applications et de l’architecture réellement utilisées.

## 9.5 Protéger l’administration

Les comptes et postes d’administration peuvent donner accès à une grande partie du système d’information. Leur usage doit donc être limité aux personnes et opérations qui le nécessitent.

Dans la conception, prévoyez notamment :
- des comptes nominatifs pour les personnes ;
- des droits distincts selon les tâches ;
- une protection renforcée de l’authentification ;
- un accès d’administration séparé des usages courants lorsque cela est réalisable ;
- une procédure pour les interventions de prestataires ;
- la journalisation adaptée aux systèmes concernés ;
- la révocation des accès lorsqu’ils ne sont plus nécessaires.
L’ANSSI publie des recommandations détaillées pour l’administration sécurisée des systèmes d’information. Elles soulignent l’importance des principes d’architecture et de cloisonnement, mais les mesures applicables dépendent de la taille et de la sensibilité du SI. MesServicesCyber

Pour une architecture reposant sur Active Directory, l’ANSSI publie des recommandations spécifiques : une mauvaise administration et un cloisonnement insuffisant figurent parmi les causes observées de compromission. Ces recommandations sont particulièrement pertinentes si l’entreprise s’appuie sur cet annuaire, mais elles ne sont pas un guide général pour tous les environnements. MesServicesCyber

## 9.6 Encadrer les accès distants et les prestataires

L’accès distant est parfois indispensable : télétravail, maintenance, support ou administration d’un service hébergé. Chaque accès doit avoir un objectif identifié, un utilisateur ou prestataire responsable et une méthode de protection adaptée.

Pour chaque accès distant, documentez :
- les systèmes accessibles ;
- les personnes et comptes autorisés ;
- le besoin justifiant l’accès ;
- le mécanisme d’authentification ;
- la période de validité, si elle peut être limitée ;
- les traces conservées et leur suivi ;
- la procédure de suspension ou de révocation.
Ne donnez pas à un prestataire un accès permanent et général « au cas où ». Limitez-le aux équipements nécessaires et prévoyez une procédure de contrôle. Les détails techniques doivent être définis avec le prestataire et vérifiés sur les équipements concernés.

L’ANSSI dispose d’un guide consacré à l’interconnexion d’un système d’information à Internet. Il présente des principes de conception d’une passerelle sécurisée ; son niveau technique nécessite de l’adapter à l’architecture de la PME. MesServicesCyber

## 9.7 Séparer les visiteurs et les systèmes moins maîtrisés

Les visiteurs, équipements personnels ou matériels de prestataires ne doivent pas bénéficier automatiquement des mêmes accès que les postes professionnels gérés par l’entreprise.

Lorsque l’entreprise propose un accès Wi-Fi aux invités, sa conception doit empêcher les communications non nécessaires avec le réseau interne. Le cloisonnement peut être physique ou logique, selon les moyens disponibles et l’architecture retenue.

L’ANSSI rappelle que les systèmes non maîtrisés ou tiers doivent être isolés du système d’information selon les besoins de sécurité. MonServiceSécurisé

Il faut aussi considérer les appareils connectés dont la fonction première n’est pas l’informatique : imprimantes, caméras, systèmes de contrôle d’accès ou équipements de production. Leur présence dans le réseau doit être connue et leurs communications limitées au besoin réel.

## 9.8 Intégrer les sauvegardes, la supervision et l’évolution

L’architecture cible doit prévoir les moyens d’exploiter et de maintenir le système, pas seulement son fonctionnement initial.

### Sauvegardes

Identifiez les données et services à sauvegarder, les systèmes qui y accèdent et les protections contre la suppression ou le chiffrement simultané des données et des copies. La conception doit rendre possibles des tests de restauration.

### Supervision et journaux

Déterminez quels événements doivent être visibles, où ils sont collectés et qui réagit aux alertes. Une collecte de journaux qui n’est jamais consultée ne garantit pas qu’un incident sera détecté.

### Mises à jour et maintenance

Prévoyez comment les équipements et logiciels seront mis à jour, comment les changements seront testés et qui intervient lorsqu’un composant n’est plus maintenu.

### Évolutivité

Documentez les choix qui devront être revus si l’entreprise grandit, déménage, adopte de nouveaux services ou modifie ses activités. Une architecture cible doit aider aux décisions futures plutôt que figer des choix arbitraires.

## 9.9 Éviter la complexité inutile

Une architecture plus complexe n’est pas automatiquement plus sûre. Chaque zone, équipement et règle supplémentaire doit pouvoir être exploité et maintenu.

Pour une PME, il est préférable de commencer par une représentation compréhensible :
1. les services essentiels ;
2. les zones principales ;
3. les flux indispensables ;
4. les accès d’administration et d’accès distant ;
5. les protections et responsables ;
6. les points restant à vérifier.
Si l’entreprise ne possède pas les compétences nécessaires pour concevoir ou configurer correctement ces éléments, elle peut se faire accompagner. Cybermalveillance.gouv.fr propose une mise en relation avec des prestataires labellisés ExpertCyber pour aider les professionnels à sécuriser leur système d’information. Assistance aux victimes de cybermalveillance

## 9.10 Exemple fictif : Atelier Martin

Atelier Martin utilise un logiciel de gestion, un serveur de fichiers, des postes de travail, du Wi-Fi interne et un accès invité. Un prestataire assure la maintenance de certains serveurs.

L’architecture cible de l’entreprise prévoit des zones distinctes pour les postes utilisateurs, les serveurs, l’administration et les visiteurs. Les postes utilisateurs accèdent aux applications nécessaires, mais ne peuvent pas initier librement des connexions vers les autres postes. L’administration passe par des comptes dédiés et un chemin d’accès documenté. Le réseau invité permet l’accès à Internet sans donner accès aux ressources internes.

Avant de déployer ces changements, l’entreprise doit confirmer les flux réellement nécessaires, notamment ceux du logiciel métier, des sauvegardes et des outils de maintenance. Elle valide les changements avec son prestataire et prévoit une vérification après mise en œuvre.

Cet exemple illustre une démarche de conception. Il ne fournit pas de configuration technique prête à appliquer : celle-ci dépend des équipements, des logiciels et des besoins propres à l’entreprise.

## Exercice — Dessiner une architecture cible simple

À partir de l’inventaire et de la cartographie réalisés dans les chapitres précédents :
1. listez les services essentiels à l’activité ;
2. regroupez les systèmes selon leurs usages et leurs besoins de sécurité ;
3. repérez les équipements ou utilisateurs moins maîtrisés ;
4. décrivez les flux nécessaires entre les groupes ;
5. notez les accès d’administration, distants et prestataires ;
6. identifiez les sauvegardes et moyens de supervision ;
7. relevez les flux inconnus à faire vérifier ;
8. associez à chaque changement un responsable et une étape de test.
Ne définissez pas de règles techniques détaillées sans vérifier les besoins des applications concernées. Une règle incorrecte peut interrompre le fonctionnement métier.

## Questions de compréhension

1. Pourquoi l’architecture cible doit-elle partir des besoins métier ?
2. Qu’appelle-t-on une zone dans un système d’information ?
3. Pourquoi documenter les flux entre les zones ?
4. Pourquoi l’accès invité doit-il être séparé des ressources internes ?
5. Que faut-il vérifier avant de restreindre une communication réseau ?
6. Pourquoi l’administration nécessite-t-elle une attention particulière ?

## Réponses attendues

1. L’architecture doit répondre aux activités, services, données et contraintes de l’entreprise. Partir des besoins évite de choisir un produit avant de savoir quel problème résoudre.
2. Une zone regroupe des systèmes ayant des usages et besoins de sécurité suffisamment proches pour être gérés de façon cohérente. La séparation peut être logique ou physique selon l’architecture.
3. Documenter les flux aide à confirmer qu’ils répondent à un besoin, à limiter les communications inutiles et à comprendre les dépendances lors d’un changement ou d’un incident.
4. Un réseau invité doit donner l’accès prévu aux visiteurs sans ouvrir inutilement les ressources et systèmes internes de l’entreprise.
5. Il faut confirmer les besoins des applications et services, vérifier la cartographie et les dépendances, coordonner les parties concernées, puis tester la règle et prévoir une correction en cas de blocage.
6. Un compte d’administration peut permettre des changements étendus. Limiter et distinguer ces accès, protéger leur authentification et garder des traces réduit les conséquences d’une erreur ou d’une compromission.

## À retenir

- L’architecture cible décrit l’organisation souhaitée du SI en fonction des risques et des besoins.
- Le cloisonnement peut limiter la propagation d’une compromission.
- Les communications entre zones doivent répondre à un besoin identifié et être documentées.
- Les comptes d’administration, accès distants et interventions de prestataires doivent être encadrés.
- Une architecture doit pouvoir être exploitée, testée et maintenue par l’entreprise ou son prestataire.
- Les exemples de zones ne constituent pas un modèle obligatoire pour toutes les PME.

## Sources et repères

- ANSSI, **Architecture sécurisée de SI**, version 1.0 (août 2025), [document officiel](https://messervices.cyber.gouv.fr/documents-guides/anssi_essentiels_architecture_securisee_v1.0.pdf), pour les principes de cloisonnement selon les besoins métier et les risques, la maîtrise des flux et la documentation.
- ANSSI, **Recommandations relatives à l’administration sécurisée des SI**, version 3.0 (version en vigueur signalée sur la page officielle), [guide officiel](https://messervices.cyber.gouv.fr/guides/recommandations-relatives-ladministration-securisee-des-si). La page de présentation est publiée le 11 mai 2021 ; adapter les recommandations au contexte du SI. Les recommandations doivent être adaptées au contexte du SI.
- ANSSI, **Recommandations relatives à l’interconnexion d’un SI à Internet**, version 3.0, [page officielle](https://messervices.cyber.gouv.fr/guides/recommandations-relatives-linterconnexion-dun-si-internet). Ce guide technique s’adresse principalement aux architectes et administrateurs réseau ; le présent chapitre n’en reprend que des principes de conception.
- ANSSI, **Guide de cybersécurité pour les TPE-PME**, version 2.5 (décembre 2024), [PDF officiel](https://messervices.cyber.gouv.fr/documents-guides/20241212_np_anssi_guide_tpe-pme_v2.pdf).
- Les regroupements en zones et le schéma d’architecture présentés dans ce chapitre sont des exemples pédagogiques, pas une architecture imposée à toutes les PME.

Documents consultés le 30 novembre 2026 ; vérifier les versions en vigueur et le contexte de l’entreprise avant toute mise en œuvre.
## Carte mentale — Chapitre 9

![Carte mentale du chapitre 9](mindmaps/chapter-09-architecture-cible.png)
