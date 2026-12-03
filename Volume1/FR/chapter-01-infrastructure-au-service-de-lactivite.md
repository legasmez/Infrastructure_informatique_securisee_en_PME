**Volume 1 — Évaluer et concevoir une infrastructure sécurisée**

# Chapitre 1 — L’infrastructure au service de l’activité

## Objectifs du chapitre

À la fin de ce chapitre, vous saurez :
- expliquer ce que recouvre l’infrastructure informatique d’une PME ;
- distinguer une activité métier, un service numérique et les éléments techniques qui le soutiennent ;
- repérer les dépendances entre personnes, données, équipements, logiciels et prestataires ;
- commencer à décrire ces dépendances sans supposer que l’entreprise dispose d’une équipe informatique dédiée.

## 1.1 Pourquoi commencer par l’activité de l’entreprise ?

Lorsqu’une entreprise souhaite améliorer sa sécurité informatique, la première réaction consiste souvent à parler de matériel ou de logiciels : remplacer le pare-feu, installer un antivirus, changer de serveur ou ajouter un outil de sauvegarde.

Ces actions peuvent être utiles, mais il est difficile de savoir lesquelles traiter en premier sans comprendre ce que l’entreprise doit pouvoir continuer à faire. Une panne qui bloque l’impression d’un document interne n’a pas forcément le même effet qu’une panne qui empêche de recevoir les commandes, de préparer les livraisons ou de facturer les clients.

La sécurité de l’infrastructure doit donc être reliée à l’activité réelle de l’entreprise. Il faut d’abord répondre à une question simple :
Quels services numériques sont nécessaires pour que l’entreprise puisse travailler et servir ses clients ?

Cette question n’est pas une formule de calcul ni une méthode officielle en elle-même. C’est le point de départ pédagogique du livre. Il correspond à l’approche recommandée par Cybermalveillance.gouv.fr : établir un état des lieux, recenser les actifs numériques, comprendre leur importance pour l’organisation, puis définir les actions à mener. 

## 1.2 Que désigne le mot « infrastructure » ?

Dans ce livre, le mot infrastructure désigne les éléments techniques et organisationnels qui permettent aux utilisateurs d’accéder aux outils numériques de l’entreprise.

Elle peut comprendre :
- les ordinateurs, serveurs, téléphones et équipements réseau ;
- les systèmes d’exploitation et logiciels ;
- les réseaux filaires et Wi-Fi ;
- les comptes et moyens d’authentification ;
- les données et les espaces où elles sont stockées ;
- les services hébergés chez un fournisseur, comme la messagerie ou le stockage cloud ;
- les sauvegardes ;
- les accès distants utilisés par les salariés ou les prestataires ;
- les contrats, procédures et responsabilités qui encadrent ces éléments.
La frontière de l’infrastructure ne s’arrête donc pas nécessairement à la porte des locaux. Une entreprise peut dépendre d’un service cloud, d’un prestataire informatique, d’un opérateur télécom ou d’un logiciel métier hébergé par un fournisseur. Ces dépendances comptent même si l’entreprise ne possède pas les serveurs concernés.

L’ANSSI distingue notamment le recensement des systèmes d’information et la maîtrise de l’écosystème dans son Référentiel Cyber France. Ce référentiel est actuellement diffusé comme document de travail ; il ne doit pas être présenté ici comme une obligation générale pour toutes les PME. 

## 1.3 Activité, service numérique et composant technique

Pour éviter de commencer par une liste décousue d’équipements, utilisons trois niveaux.
L’activité métier
Une activité métier est une tâche ou un ensemble de tâches qui contribue directement au fonctionnement de l’entreprise.

Exemples :
- recevoir et traiter une commande ;
- préparer une livraison ;
- prendre un rendez-vous ;
- assurer le suivi d’un client ;
- établir une facture ;
- gérer la paie.
Le service numérique
Un service numérique est une fonction informatique utilisée pour soutenir une activité métier.

Exemples :
- messagerie professionnelle ;
- logiciel de gestion commerciale ;
- application de prise de rendez-vous ;
- service de stockage et de partage de fichiers ;
- système de paiement ;
- application de comptabilité.
Les composants techniques
Les composants techniques sont les éléments sur lesquels le service numérique repose : comptes, appareils, logiciels, réseaux, connexions Internet, données et services fournis par des tiers.

Voici une représentation simple :
Activité métier
   ↓
Service numérique
   ↓
Comptes, appareils, logiciels, réseau, données et fournisseurs

Cette représentation sert à réfléchir et à organiser l’inventaire. Elle ne constitue pas à elle seule une cartographie technique complète.

## 1.4 Exemple pédagogique : une petite entreprise de réparation

L’exemple suivant est fictif. Il sert uniquement à illustrer la démarche et ne décrit pas une entreprise réelle.

L’entreprise fictive « Atelier Martin » répare des équipements électroménagers. Elle compte vingt salariés, comme dans le cas d’étude repris dans les chapitres suivants. Les demandes des clients arrivent par téléphone ou par courriel. Une personne enregistre les demandes dans un logiciel de gestion. Les techniciens consultent les interventions prévues, saisissent leurs comptes rendus et indiquent les pièces utilisées. La responsable prépare les factures à partir des dossiers d’intervention.

On peut décrire une partie de son fonctionnement ainsi :

| Activité | Service numérique utilisé | Éléments dont le service dépend |
| --- | --- | --- |
| Recevoir une demande client | Messagerie et téléphonie | Comptes utilisateurs, connexion Internet, postes ou téléphones |
| Planifier une intervention | Logiciel de gestion | Comptes, application, données clients, réseau ou accès Internet |
| Rédiger le compte rendu | Application de gestion | Poste ou téléphone, compte, logiciel, dossier d’intervention |
| Préparer la facture | Logiciel de gestion ou comptabilité | Données de l’intervention, compte autorisé, service de comptabilité |

Ce tableau ne permet pas encore de conclure que l’entreprise est sécurisée ou non. Il montre plutôt qu’une activité peut dépendre de plusieurs éléments, dont certains sont fournis par des tiers.

Si la messagerie devient indisponible, les demandes de nouveaux clients peuvent ne pas être traitées. Si le logiciel de gestion ne fonctionne plus, les techniciens peuvent ne plus accéder aux plannings ou aux dossiers d’intervention. Si une personne perd l’accès à son compte, le service peut être temporairement bloqué même si les serveurs et le réseau fonctionnent correctement.

L’objectif à ce stade n’est pas de prédire tous les incidents. Il s’agit de rendre visibles les liens entre le travail quotidien et les moyens numériques qui le soutiennent.

## 1.5 Les dépendances qu’il faut repérer

Un service numérique peut dépendre de plusieurs catégories d’éléments.
Les personnes et les comptes
Qui utilise le service ? Qui l’administre ? Un prestataire dispose-t-il d’un accès ? Existe-t-il un compte partagé ou un compte dont le responsable n’est pas clairement identifié ?
Les équipements et logiciels
Le service fonctionne-t-il sur des ordinateurs, des téléphones, un serveur local ou une infrastructure hébergée ? Un logiciel particulier doit-il être installé ou maintenu à jour ?
Le réseau et les connexions
Le service dépend-il du réseau local, du Wi-Fi, d’un accès Internet ou d’un VPN ? Une panne de connexion peut-elle empêcher tout accès, même si le service hébergé fonctionne normalement ?
Les données
Quelles informations sont utilisées ou créées par le service ? Où sont-elles stockées ? Certaines sont-elles personnelles, confidentielles ou nécessaires à la continuité de l’activité ?

Lorsque des données personnelles sont concernées, les exigences du RGPD et les recommandations de la CNIL doivent être examinées dans leur champ propre. Le guide de sécurité de la CNIL couvre notamment la sécurité des traitements et les mesures adaptées aux risques pesant sur les personnes. Il ne remplace pas une analyse globale de toute l’infrastructure. 
Les fournisseurs et prestataires
Un fournisseur peut héberger la messagerie, maintenir le logiciel métier, gérer les sauvegardes ou administrer à distance les serveurs. L’entreprise doit au minimum savoir quel service est fourni, qui est le contact et quelles dépendances sont importantes.

La CNIL rappelle que lorsqu’un prestataire traite des données personnelles pour le compte d’une entreprise, le contrat doit encadrer les obligations des parties, notamment en matière de sécurité. Ce point concerne les traitements de données personnelles et doit être traité avec cette précision. 

## 1.6 Ne pas confondre propriété et dépendance

Une erreur fréquente consiste à ne recenser que les équipements achetés et présents dans les locaux.

Pourtant, l’entreprise peut dépendre d’un service qu’elle ne possède pas. Par exemple :
- la messagerie peut être hébergée par un fournisseur ;
- le logiciel métier peut être accessible uniquement en ligne ;
- les sauvegardes peuvent être confiées à un prestataire ;
- les accès Internet ou téléphoniques peuvent dépendre d’un opérateur ;
- la maintenance informatique peut être assurée à distance.
Ces services restent importants pour l’activité. Le fait qu’un fournisseur gère la technique ne signifie pas que l’entreprise peut ignorer le service, ses données, ses accès ou les conditions de sa restauration.

Dans sa méthode destinée aux dirigeants, Cybermalveillance.gouv.fr recommande justement d’inclure dans l’état des lieux les actifs numériques internes et externalisés ainsi que leurs responsables. 

## 1.7 Ce que ce premier état des lieux ne permet pas encore d’affirmer

À la fin de ce chapitre, vous aurez commencé à décrire les activités et les services numériques. Vous ne pourrez pas encore conclure :
- que les données sont correctement sauvegardées ;
- que les droits d’accès sont adaptés ;
- que le réseau est segmenté ;
- que les contrats des prestataires sont suffisants ;
- que le niveau de risque est acceptable ;
- que l’entreprise respecte toutes ses obligations réglementaires.
Ces conclusions nécessitent des informations et des vérifications qui seront abordées dans les chapitres suivants. Une liste d’actifs ou un schéma de dépendances est un support de travail ; ce n’est ni un audit technique ni une certification.

## 1.8 Exercice — Décrire une activité et ses dépendances

Choisissez une activité numérique de votre entreprise ou utilisez l’activité fictive « traiter une commande client ».

Complétez les lignes suivantes :

| Question | Réponse |
| --- | --- |
| Quelle activité doit être réalisée ? |  |
| Quel service numérique l’aide à fonctionner ? |  |
| Quelles personnes ou quels comptes l’utilisent ? |  |
| Quels appareils et logiciels sont nécessaires ? |  |
| De quelles connexions ou quels réseaux dépend-il ? |  |
| Quelles données utilise-t-il ou produit-il ? |  |
| Un fournisseur ou prestataire intervient-il ? |  |
| Que pourrait empêcher une interruption de ce service ? |  |
| Quelles informations restent à vérifier ? |  |

Ne cherchez pas à deviner les réponses. Inscrivez « à vérifier » lorsque l’information n’est pas connue. Cette mention est utile : elle transforme une supposition invisible en tâche de vérification.

## 1.9 Résumé du chapitre

- L’infrastructure comprend les éléments internes et externalisés qui soutiennent les services numériques.
- Pour la comprendre, partez des activités de l’entreprise, puis identifiez les services numériques et leurs dépendances.
- Les équipements, les comptes, les données, les connexions et les prestataires peuvent tous contribuer au fonctionnement d’un service.
- Un inventaire initial aide à préparer l’analyse, mais ne prouve pas à lui seul que l’infrastructure est sécurisée.
- Les hypothèses doivent être visibles et les informations inconnues doivent être vérifiées.
- Les obligations réglementaires ne s’appliquent pas automatiquement de la même façon à toutes les entreprises.

## Vérification des acquis

1. Quelle différence faites-vous entre une activité métier et un service numérique ?
2. Pourquoi un service cloud doit-il figurer dans l’état des lieux d’une PME ?
3. Une liste des équipements suffit-elle à décrire toutes les dépendances ? Pourquoi ?
4. Que faut-il inscrire lorsqu’une information importante n’est pas encore connue ?
5. Pourquoi l’inventaire ne permet-il pas, à lui seul, de conclure que l’entreprise est sécurisée ?
Réponses attendues :
1. L’activité décrit le travail à accomplir ; le service numérique est une fonction informatique qui le soutient.
2. Parce que l’entreprise peut en dépendre même si le service et les serveurs appartiennent au fournisseur.
3. Non : il faut aussi considérer les comptes, logiciels, données, connexions, services externalisés et responsabilités.
4. « À vérifier », puis définir qui recherchera l’information.
5. Parce qu’il décrit ce qui existe, mais ne vérifie pas les configurations, protections et pratiques en place.

## Sources du chapitre

- ANSSI, **Guide de cybersécurité pour les TPE-PME**, question 1, « Connaissez-vous bien votre parc informatique et vos actifs métier ? », version 2.5 (décembre 2024), [PDF officiel](https://messervices.cyber.gouv.fr/documents-guides/20241212_np_anssi_guide_tpe-pme_v2.pdf). Source pratique pour l’inventaire ; les exemples du chapitre restent pédagogiques.
- Cybermalveillance.gouv.fr, **Comment piloter sa cybersécurité ?**, [guide pour les dirigeants](https://www.cybermalveillance.gouv.fr/tous-nos-contenus/bonnes-pratiques/gestion-cybersecurite-dirigeants). Repère pour relier l’état des lieux aux actions de sécurité.
- ANSSI, **Référentiel Cyber France (ReCyF), version 2.5 du 17 mars 2026**, [document de travail](https://messervices.cyber.gouv.fr/documents-ressources/20260317_NIS_V2_ReCyF_v2.5.pdf). Référence de contexte pour le recensement et la maîtrise du SI ; ce document de travail lié à NIS2 n’est pas présenté comme une obligation générale applicable à toutes les PME.

Pages et documents consultés le 30 novembre 2026. Vérifier à nouveau leur version, leur statut et le droit applicable avant publication.
## Carte mentale — Chapitre 1

![Carte mentale du chapitre 1](mindmaps/chapter-01-infrastructure-pme.png)
