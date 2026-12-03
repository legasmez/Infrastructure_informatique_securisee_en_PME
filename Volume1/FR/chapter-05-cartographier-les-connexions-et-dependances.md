**Volume 1 — Évaluer et concevoir une infrastructure sécurisée**

# Chapitre 5 — Cartographier les connexions et dépendances

## Objectifs du chapitre

À la fin de ce chapitre, vous saurez :
- expliquer à quoi sert une cartographie du système d’information ;
- représenter les liens entre activités, services numériques, équipements, données et fournisseurs ;
- distinguer une cartographie métier d’un schéma technique détaillé ;
- produire une première vue compréhensible de l’infrastructure d’une PME ;
- noter les informations incertaines et mettre la cartographie à jour au fil des changements.

## 5.1 Pourquoi faire une cartographie ?

L’inventaire du chapitre précédent répond à la question : quels éléments composent ou soutiennent le système d’information ?

La cartographie répond à une autre question : comment ces éléments sont-ils reliés ?

Cette différence est importante. Une liste peut indiquer qu’une entreprise utilise une messagerie, un logiciel métier, un réseau Wi-Fi et un prestataire informatique. Une cartographie peut montrer que les salariés accèdent au logiciel métier par Internet, que le prestataire intervient à distance et que les dossiers clients sont stockés dans le service cloud.

Connaître ces relations aide à :
- comprendre ce qui dépend d’un service donné ;
- estimer quelles activités peuvent être touchées par une panne ;
- repérer les connexions vers des fournisseurs ou des systèmes externes ;
- préparer une intervention technique ;
- identifier les informations à vérifier avant de modifier l’infrastructure ;
- faciliter l’analyse d’un incident.
Le guide de l’ANSSI présente la cartographie comme une démarche progressive, participative et itérative. Il recommande de définir le périmètre et le niveau de détail, puis d’enrichir et d’affiner les vues au fil du temps. La cartographie n’a donc pas besoin d’être parfaite dès sa première version. 

## 5.2 Une cartographie n’est pas un simple dessin du réseau

Le mot cartographie peut faire penser à un schéma montrant uniquement les câbles, les équipements et les adresses IP. Cette vue technique peut être utile, mais elle ne montre pas toujours pourquoi les systèmes existent ni quelles activités en dépendent.

Pour une PME, il est souvent préférable de distinguer plusieurs vues complémentaires :
1. Vue métier : activités et services fournis.
2. Vue des services numériques : applications et services qui soutiennent les activités.
3. Vue des dépendances : données, équipements, fournisseurs et connexions nécessaires.
4. Vue technique : principaux réseaux, serveurs, postes et interconnexions.
Toutes les vues ne sont pas nécessaires dans chaque situation. Le niveau de détail dépend de l’objectif : expliquer l’infrastructure à la direction, préparer une évolution, répondre à un incident ou aider un prestataire à comprendre les dépendances.

L’ANSSI souligne que les vues et leur niveau de granularité doivent être choisis selon le périmètre, les objectifs, les enjeux de sécurité et la maturité de l’organisation. 

## 5.3 Définir le périmètre avant de dessiner

Une cartographie trop vaste peut devenir difficile à produire et à maintenir. Commencez par préciser ce que vous voulez représenter.

Questions utiles :
- Quel service métier veut-on comprendre ?
- Quels systèmes numériques le soutiennent ?
- Faut-il inclure les appareils des salariés, les systèmes hébergés et les prestataires ?
- La carte servira-t-elle à une discussion métier, à la préparation d’un incident ou à une intervention technique ?
- Qui pourra confirmer les informations ?
- Quel niveau de détail sera utile aux destinataires ?
Exemple de périmètre restreint
Au lieu de cartographier toute l’entreprise, on peut commencer par le parcours d’une commande :
Commande reçue
    ↓
Messagerie ou formulaire Web
    ↓
Logiciel métier
    ↓
Préparation et suivi
    ↓
Facturation

Cette vue n’indique pas encore les adresses réseau, les ports ou les configurations. Elle expose le chemin général d’une activité et les services numériques qui la soutiennent.

## 5.4 Les types de relations à représenter

Une carte utile doit distinguer les relations. Une simple ligne sans explication peut laisser plusieurs interprétations.
Dépendance métier
Une activité s’appuie sur un service numérique.

Exemple : la planification des interventions dépend d’un logiciel métier.
Hébergement
Un service ou une application fonctionne sur un équipement interne ou est hébergé par un fournisseur.

Exemple : l’application de comptabilité est accessible en ligne et gérée par son éditeur.
Accès
Une personne, une équipe ou un prestataire accède à un système ou à des données.

Exemple : le prestataire informatique dispose d’un accès distant pour effectuer la maintenance.
Échange ou flux d’informations
Des informations circulent entre deux éléments.

Exemple : le logiciel métier transmet des données au service de facturation.
Connexion technique
Deux systèmes sont reliés par un réseau, une connexion Internet, un VPN ou une autre interconnexion.

Exemple : les postes de travail accèdent à un serveur de fichiers sur le réseau local.

Pour chaque lien, indiquez ce qui est connu. Si le type de connexion ou la direction de l’échange ne sont pas confirmés, notez-le comme inconnu plutôt que de le deviner.

## 5.5 Représenter les dépendances externes

Une entreprise peut dépendre d’éléments qui ne se trouvent pas dans ses locaux :
- opérateur Internet ;
- service de messagerie hébergée ;
- logiciel métier en ligne ;
- prestataire de maintenance ;
- service de sauvegarde externalisé ;
- hébergeur du site Web ;
- fournisseur de téléphonie ou de paiement.
Ces dépendances doivent apparaître sur la carte lorsqu’elles jouent un rôle dans l’activité étudiée.

Le ReCyF de l’ANSSI prévoit, pour les entités concernées, une cartographie de l’écosystème indiquant notamment les prestataires et fournisseurs informatiques et les interconnexions avec leurs systèmes d’information. Le référentiel étant publié comme document de travail et son applicabilité dépendant du périmètre de chaque entité, cette exigence ne doit pas être présentée comme une obligation générale pour toutes les PME. 

## 5.6 Créer une première cartographie par étapes

Le guide de l’ANSSI propose une démarche en cinq étapes. Pour notre travail, nous l’adaptons à une première cartographie de PME en conservant le principe : définir le besoin, choisir le périmètre, recueillir l’information, produire des vues, puis les faire vivre. 
Étape 1 — Définir l’objectif et les destinataires
Écrivez en une phrase pourquoi la carte est créée.

Exemples :
- « Comprendre de quoi dépend le traitement d’une commande client. »
- « Aider le prestataire informatique à repérer les principaux systèmes concernés par la facturation. »
- « Préparer une vue simplifiée des services utilisés par l’équipe commerciale. »
Le destinataire influence le niveau de détail. Une carte destinée à une réunion de direction doit rester lisible sans connaissance technique approfondie. Une carte destinée à l’équipe informatique peut contenir davantage d’informations techniques, sous réserve de protéger sa diffusion.
Étape 2 — Délimiter le périmètre
Choisissez une activité, un service ou un système pour la première version. Fixez aussi ce qui est hors périmètre.

Exemple :
- inclus : réception, traitement et facturation des commandes ;
- inclus : messagerie, logiciel métier, postes concernés et fournisseur du logiciel ;
- hors périmètre : configuration détaillée des postes et règles du pare-feu, qui seront traitées dans les volumes spécialisés.
Étape 3 — Réunir les informations existantes
Réutilisez les éléments de l’inventaire du chapitre 4. Consultez les personnes qui connaissent l’activité, les équipes informatiques ou les prestataires concernés.

Pour chaque information, notez :
- sa source ;
- sa date de confirmation ;
- son degré de certitude ;
- la personne à contacter si elle doit être précisée.
Ne supposez pas que l’inventaire existant est complet. Une carte peut commencer avec des zones « à vérifier ».
Étape 4 — Dessiner les composants et les relations
Placez les activités métier d’un côté et les services numériques et dépendances de l’autre. Reliez-les avec des flèches ou des lignes accompagnées d’une légende.

Une légende simple peut différencier :
- dépendance métier ;
- accès utilisateur ou prestataire ;
- échange de données ;
- connexion réseau ;
- information inconnue.
Les formes et couleurs utilisées dans les exemples de ce livre sont des conventions pédagogiques. Elles ne constituent pas une notation officielle de l’ANSSI.
Étape 5 — Faire relire et maintenir la carte
Faites vérifier la carte par au moins une personne qui connaît le métier et, si possible, par une personne qui connaît la technique.

Demandez :
- L’activité est-elle représentée correctement ?
- Manque-t-il un outil ou un fournisseur ?
- Les flèches représentent-elles bien les relations ?
- Un élément est-il seulement supposé ?
- La carte reste-t-elle lisible pour son destinataire ?
Mettez ensuite à jour les éléments touchés lorsqu’un service, un fournisseur, une activité ou une connexion change. L’ANSSI recommande une démarche itérative et incrémentale : enrichir les vues au fur et à mesure plutôt que viser un dessin exhaustif en une seule fois. 

## 5.7 Exemple pédagogique : traitement d’une commande

L’exemple suivant est fictif et prolonge le cas d’Atelier Martin.
Client
  │
  ├── envoie une demande par courriel
  ▼
Messagerie professionnelle ──► Équipe d’accueil
                                   │
                                   ├── saisit la demande
                                   ▼
                           Logiciel de gestion
                              │           │
                 planification            └── données client
                              │
                              ▼
                    Téléphone du technicien

Logiciel de gestion ──► Préparation de la facture
              │
              └── hébergement : fournisseur à confirmer

Prestataire informatique ──► maintenance à distance
                             périmètre d’accès à vérifier

Cette représentation fait apparaître plusieurs points à confirmer :
- le logiciel est-il hébergé par son éditeur ou sur un serveur interne ?
- les techniciens accèdent-ils à l’application par le réseau mobile, Internet ou un VPN ?
- le prestataire intervient-il sur les postes, le serveur ou directement dans l’application ?
- quelles données sont synchronisées entre le logiciel métier et la comptabilité ?
- existe-t-il une procédure manuelle en cas d’indisponibilité ?
Le schéma ne constitue pas une analyse technique complète. Il sert à guider les vérifications suivantes.

## 5.8 Ne pas confondre une flèche avec une preuve

Une flèche représente une relation que l’on pense connaître. Elle ne prouve pas que cette relation fonctionne comme prévu ou qu’elle est sécurisée.

Par exemple, tracer une flèche entre un prestataire et un serveur ne dit pas :
- si l’accès est permanent ou temporaire ;
- comment l’identité du prestataire est vérifiée ;
- quels systèmes sont accessibles ;
- si l’activité est journalisée ;
- si le contrat encadre cette intervention.
La cartographie peut révéler les questions à poser, mais elle ne remplace ni une vérification de configuration ni une analyse contractuelle.

## 5.9 Limiter les détails sensibles

Une cartographie peut révéler des informations utiles à un attaquant si elle est diffusée sans contrôle. Selon son objectif, vous pouvez produire plusieurs versions :
- une vue simplifiée pour la direction ou les métiers ;
- une vue de travail pour les équipes informatiques ;
- une vue plus détaillée, distribuée uniquement aux personnes qui en ont besoin.
Évitez d’inscrire dans une carte largement partagée des mots de passe, secrets, clés privées ou détails d’accès permettant une connexion directe. Les informations opérationnelles sensibles doivent être conservées dans des outils prévus à cet effet et accessibles de manière contrôlée.

Cette séparation des vues est une précaution pratique ; elle ne signifie pas qu’il existe une forme unique ou obligatoire de cartographie.

## 5.10 Quand une vue technique plus détaillée est-elle nécessaire ?

Une cartographie métier n’est pas suffisante pour configurer un pare-feu, analyser un trafic ou intervenir sur une architecture complexe. Pour ces tâches, il peut être nécessaire de disposer de vues techniques spécifiques :
- réseau logique et équipements ;
- sous-réseaux ou zones ;
- serveurs et applications hébergées ;
- interfaces entre systèmes ;
- flux et protocoles ;
- accès distants ;
- dépendances d’hébergement et de sauvegarde.
Le niveau de détail doit correspondre à l’objectif et aux compétences disponibles. Si la cartographie doit servir à une intervention technique, faites vérifier les informations par le prestataire ou l’équipe qui connaît réellement l’environnement.

L’ANSSI indique qu’une cartographie peut soutenir la protection, la défense et la résilience du système d’information. Son guide de gestion de crise souligne également l’intérêt de connaître les systèmes qui soutiennent les services critiques et leurs interdépendances afin d’évaluer le périmètre et les impacts d’un incident. 

## 5.11 Exercice — Cartographier une activité de PME

À partir d’une activité recensée aux chapitres précédents :
1. écrivez l’activité en haut de votre feuille ;
2. placez les services numériques qui la soutiennent ;
3. ajoutez les données et équipements nécessaires ;
4. ajoutez les fournisseurs ou prestataires qui interviennent ;
5. tracez les relations connues ;
6. ajoutez une légende ;
7. marquez chaque relation inconnue « à vérifier » ;
8. faites relire la carte par une personne métier et une personne technique, si possible.
Tableau d’accompagnement

| Élément de départ | Élément lié | Type de relation | Source | État |
| --- | --- | --- | --- | --- |
| Activité de commande | Messagerie | Utilisée pour recevoir les demandes | Équipe d’accueil | Confirmé |
| Messagerie | Fournisseur cloud | Hébergement | Prestataire informatique | À confirmer |
| Logiciel métier | Données clients | Stockage et consultation | Responsable métier | Confirmé |
| Prestataire informatique | Serveur ou application | Maintenance distante | Contrat / prestataire | À vérifier |

## 5.12 Résumé du chapitre

- L’inventaire liste les éléments ; la cartographie montre les relations et les dépendances.
- Une cartographie peut comporter plusieurs vues selon l’objectif et le destinataire.
- Il faut définir un périmètre raisonnable avant de dessiner.
- Les activités, services numériques, données, équipements, connexions et fournisseurs peuvent être reliés.
- Une flèche exprime une relation connue ou supposée ; elle ne prouve pas que la configuration est sûre.
- Les informations inconnues doivent rester visibles et être vérifiées.
- Le guide de l’ANSSI recommande une démarche progressive, participative, itérative et adaptée au contexte.
- La cartographie doit être protégée et mise à jour lorsque l’environnement évolue.

## Vérification des acquis

1. Quelle différence y a-t-il entre un inventaire et une cartographie ?
2. Pourquoi faut-il définir le périmètre avant de dessiner ?
3. Une cartographie métier suffit-elle pour configurer un pare-feu ?
4. Que faut-il faire lorsqu’une relation entre deux systèmes n’est pas confirmée ?
5. Pourquoi peut-on créer des versions différentes de la cartographie ?
6. Quelle approche l’ANSSI recommande-t-elle pour construire et enrichir une cartographie ?

## Réponses attendues

1. L’inventaire recense les éléments ; la cartographie représente les liens et dépendances entre eux.
2. Pour garder un objectif clair et un niveau de détail adapté aux personnes qui utiliseront la carte.
3. Non. Une configuration de pare-feu exige des informations techniques vérifiées sur les réseaux et les flux.
4. La marquer comme « à vérifier » et identifier une source ou un interlocuteur.
5. Les destinataires n’ont pas tous besoin du même niveau de détail, et certaines informations doivent être diffusées de manière limitée.
6. Une démarche pragmatique, participative, pérenne, incrémentale et itérative.

## Sources du chapitre

- ANSSI, **Cartographie du système d’information — Guide d’élaboration en cinq étapes**, page de présentation publiée le 21 novembre 2018, [guide et PDF officiel](https://messervices.cyber.gouv.fr/guides/cartographie-du-systeme-dinformation). Le document vise d’abord les OIV mais indique que sa démarche peut être utile à toute organisation ; le chapitre en adapte les principes à un exercice simplifié de PME.
- ANSSI, **Architecture sécurisée de SI**, version 1.0 (août 2025), [document officiel](https://messervices.cyber.gouv.fr/documents-guides/anssi_essentiels_architecture_securisee_v1.0.pdf), pour les thèmes d’inventaire, de cartographie et de documentation de l’architecture.
- ANSSI, **Référentiel Cyber France (ReCyF), version 2.5 du 17 mars 2026**, [document de travail](https://messervices.cyber.gouv.fr/documents-ressources/20260317_NIS_V2_ReCyF_v2.5.pdf). Son statut et son champ lié à NIS2 doivent être explicités ; il n’est pas présenté comme une obligation générale pour toutes les PME.

Documents consultés le 30 novembre 2026. Les vues et symboles proposés dans le chapitre sont des supports pédagogiques, non des conventions officielles.
## Carte mentale — Chapitre 5

![Carte mentale du chapitre 5](mindmaps/chapter-05-cartographie-connexions.png)
