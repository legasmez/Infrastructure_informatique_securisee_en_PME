# Chapitre 10 — Documenter l’existant et les décisions

## Objectifs du chapitre

À la fin de ce chapitre, vous saurez :

- constituer un dossier documentaire utile à l’exploitation et à la sécurité ;
- relier les documents aux actifs, services et responsables recensés ;
- consigner les décisions, leurs raisons, leurs hypothèses et leurs limites ;
- protéger les documents qui révèlent l’organisation du système d’information ;
- définir comment et quand les informations seront mises à jour.

## 10.1 Situation de départ : le prestataire doit intervenir

La PME fictive Atelier Martin change de prestataire informatique. Le nouveau technicien demande quels serveurs hébergent le logiciel métier, comment les sauvegardes fonctionnent et quels accès doivent être utilisés pour la maintenance. La responsable d’Atelier Martin sait que ces informations existent peut-être dans d’anciens courriels, mais ne sait pas si elles sont à jour.

Ce manque de documentation ne signifie pas automatiquement que l’entreprise est en situation d’incident. Il rend toutefois plus difficile la maintenance, la préparation d’un changement et la réaction en cas de panne ou de compromission.

Dans les chapitres précédents, vous avez construit un inventaire, une cartographie, une appréciation des risques et une première architecture cible. Il faut maintenant rendre ces éléments compréhensibles, consultables par les personnes autorisées et assez faciles à maintenir.

## 10.2 À quoi sert la documentation ?

La documentation sert à transmettre une connaissance opérationnelle. Elle aide une PME à répondre à des questions comme :

- quels services soutiennent une activité essentielle ?
- quels systèmes et fournisseurs participent à leur fonctionnement ?
- qui connaît et valide les informations ?
- quelles décisions ont été prises et pourquoi ?
- quelles dépendances faut-il vérifier avant un changement ?
- que doit-on consulter si un service devient indisponible ?

Elle ne garantit pas que les informations sont exactes. Un schéma ancien peut être plus risqué qu’une absence de schéma s’il est pris pour une représentation actuelle. Chaque document doit donc indiquer son périmètre, sa date de mise à jour, son responsable et, lorsque c’est utile, son état de vérification.

La documentation n’a pas besoin d’être volumineuse pour être utile. Une petite entreprise peut commencer avec quelques tableaux, schémas et procédures clairement nommés. La qualité dépend surtout de leur pertinence, de leur exactitude et de leur maintien à jour.

## 10.3 Constituer un dossier documentaire minimal

Le dossier documentaire du volume 1 rassemble les éléments produits dans les chapitres précédents et leurs décisions associées. Il peut contenir plusieurs documents reliés entre eux.

### Inventaire et informations de référence

Conservez les listes des services, applications, équipements, données, comptes fonctionnels, fournisseurs et responsables. Indiquez la source de chaque information ou la personne qui l’a confirmée.

Ne cherchez pas à recopier toutes les informations dans un seul fichier. Plusieurs registres peuvent être reliés par des identifiants cohérents : par exemple, un identifiant de service utilisé à la fois dans l’inventaire, la cartographie et le plan d’action.

### Cartographie et vues de l’infrastructure

Conservez la cartographie des principales dépendances et les vues nécessaires aux destinataires. Le guide de cartographie de l’ANSSI recommande une démarche organisée, avec des objectifs, un modèle de représentation, des outils et un processus de mise à jour.

Une carte destinée à la direction peut montrer les activités et services, tandis qu’une vue d’exploitation peut détailler les composants et connexions utiles à une intervention. Les deux peuvent être correctes si leur périmètre est explicite. Les conventions graphiques utilisées dans ce livre sont pédagogiques : elles ne sont pas une notation officielle.

### Décisions et hypothèses

Pour une décision importante, notez au minimum :

| Champ | Question à renseigner |
| --- | --- |
| Identifiant | Comment retrouver la décision ? |
| Date et statut | Quand a-t-elle été prise ? Est-elle en vigueur, remplacée ou à réexaminer ? |
| Sujet | Quel service, actif ou risque est concerné ? |
| Décision | Qu’est-ce qui a été retenu ? |
| Motif | Quel besoin ou quel risque a motivé le choix ? |
| Hypothèses | Quelles informations ont été considérées comme vraies ? |
| Options examinées | Quelles solutions ou variantes ont été comparées ? |
| Responsable et validation | Qui a préparé, validé ou accepté le choix ? |
| Limites et réexamen | Qu’est-ce qui pourrait conduire à revoir cette décision ? |

Ce tableau est un modèle éditorial. Il ne s’agit pas d’un formulaire officiel ni d’une obligation réglementaire générale. Il aide à distinguer un fait vérifié, une hypothèse et un choix organisationnel.

### Procédures utiles

Une procédure décrit une action reproductible : par exemple, demander un nouvel accès, signaler une panne, contacter le prestataire ou vérifier la réussite d’une sauvegarde. Elle doit préciser son objectif, son périmètre, les rôles concernés, les étapes utiles et le point de contact.

Une procédure trop détaillée, rapidement périmée ou impossible à appliquer n’aide pas l’équipe. Commencez par celles qui soutiennent les services importants ou qui sont nécessaires lorsqu’une personne habituelle est absente.

## 10.4 Faire la différence entre faits, hypothèses et décisions

Ces catégories ne doivent pas être confondues :

- **Fait vérifié** : information confirmée par une source adaptée, par exemple un contrat actuel ou une console consultée par une personne autorisée.
- **Information déclarée** : renseignement donné par un utilisateur ou un prestataire et qui n’a pas encore été recoupé.
- **Hypothèse** : proposition provisoire utilisée pour avancer, avec une vérification à effectuer.
- **Décision** : choix effectué par une personne ou une instance disposant de l’autorité nécessaire.
- **Point inconnu** : information manquante qui doit rester visible jusqu’à sa vérification.

Exemple : « Les sauvegardes sont quotidiennes » peut être une déclaration. La consultation des rapports de sauvegarde peut confirmer que des tâches se terminent, mais pas que l’entreprise sait restaurer les données. Un test de restauration fournit une preuve différente, limitée aux données et au scénario testés.

Décrire le niveau de preuve évite de tirer une conclusion plus large que ce que les vérifications permettent réellement.

## 10.5 Protéger la documentation

Un inventaire ou une cartographie peut révéler des noms de systèmes, des fournisseurs, des dépendances, des points d’accès ou des responsables. Ces informations peuvent être utiles à un intervenant autorisé, mais elles ne doivent pas être diffusées sans raison.

Définissez :

- qui peut consulter chaque document ;
- qui peut le modifier et valider une nouvelle version ;
- où il est conservé et comment il est sauvegardé ;
- comment les versions remplacées sont identifiées ;
- comment un prestataire reçoit uniquement les informations nécessaires à sa mission.

Une documentation ordinaire ne doit pas contenir de mots de passe, de clés privées, de codes de récupération ou de secrets techniques. Les secrets nécessitent un moyen de stockage et de partage approprié, avec des droits d’accès contrôlés.

La documentation concernant des données personnelles peut elle-même contenir des informations sensibles. Appliquez des protections adaptées à son contenu et à ses destinataires. Les règles relatives à la protection des données personnelles doivent être analysées selon la situation réelle de l’entreprise.

## 10.6 Organiser les mises à jour sans créer une usine à gaz

Un document reste fiable si quelqu’un sait qu’il doit le revoir et si les changements importants entraînent sa mise à jour.

Pour chaque document, choisissez :

- un propriétaire chargé de sa mise à jour ;
- les événements qui déclenchent une révision ;
- les personnes qui apportent ou confirment l’information ;
- une date de dernière vérification ;
- un emplacement de référence évitant les copies contradictoires.

Une modification de fournisseur, de logiciel métier, de réseau, de responsable ou d’accès distant peut rendre plusieurs documents obsolètes. Le processus de changement doit donc permettre d’identifier les documents à revoir. Un contrôle périodique peut aussi révéler qu’un document n’a pas évolué alors que le système, lui, a changé.

L’ANSSI indique, dans ses ressources de gouvernance, l’intérêt de formaliser et maintenir à jour un dossier d’architecture. Les mesures du ReCyF doivent être citées avec leur version, leur statut et leur champ d’application ; le référentiel ne constitue pas par lui-même une obligation générale pour toutes les PME.

## 10.7 Exemple pédagogique : le dossier d’Atelier Martin

Atelier Martin crée un dossier de référence pour son logiciel de gestion. Il y relie :

1. l’activité métier concernée et les conséquences d’une indisponibilité ;
2. les données et postes nécessaires ;
3. le fournisseur du logiciel et le prestataire de maintenance ;
4. les accès et responsables à contacter ;
5. les dépendances identifiées dans la cartographie ;
6. les décisions retenues pour la future architecture ;
7. les questions restant à vérifier avant une modification.

La responsable remarque qu’un ancien schéma montre un serveur qui n’est plus utilisé. Elle ne le supprime pas immédiatement : elle le marque comme remplacé, vérifie l’information auprès du prestataire et conserve la date de la nouvelle version. Une copie de la décision évite qu’un autre intervenant rétablisse par erreur l’ancienne configuration.

Ce dossier ne prouve pas à lui seul que le service est sécurisé. Il donne aux personnes autorisées une base commune pour vérifier, exploiter et faire évoluer le service.

## 10.8 Erreurs fréquentes

- Conserver des procédures uniquement dans la boîte mail d’une personne.
- Présenter une hypothèse comme un fait confirmé.
- Multiplier les copies locales sans indiquer laquelle est la version de référence.
- Inclure des mots de passe ou des secrets dans un inventaire.
- Partager une cartographie détaillée à des personnes qui n’en ont pas besoin.
- Mettre à jour un schéma sans noter sa date, son périmètre ou sa source.
- Documenter des procédures longues que personne n’a testées ou ne sait appliquer.
- Croire qu’un dossier bien présenté remplace la vérification technique.

## Exercice — Constituer le dossier documentaire minimal

Reprenez la PME fictive utilisée dans les chapitres précédents. Constituez un dossier documentaire comprenant :

1. une liste de ses services essentiels et de leurs responsables ;
2. l’inventaire et la cartographie simplifiée ;
3. trois décisions d’architecture ou d’organisation, avec leurs motifs ;
4. les faits vérifiés, hypothèses et informations inconnues ;
5. une procédure courte pour contacter les personnes utiles en cas d’indisponibilité ;
6. les personnes autorisées à consulter et modifier chaque document ;
7. les événements qui déclencheront une mise à jour.

Pour chaque document, ajoutez une date, un propriétaire et son périmètre. N’inscrivez aucun secret d’authentification. Si une information n’est pas connue, conservez-la comme point à vérifier.

## Questions de compréhension

1. Pourquoi faut-il indiquer le périmètre et la date d’un document ?
2. Quelle différence y a-t-il entre une information déclarée et un fait vérifié ?
3. Pourquoi une cartographie peut-elle devoir être protégée ?
4. Quels éléments faut-il éviter d’inscrire dans un inventaire ordinaire ?
5. Que doit-on faire lorsqu’un changement rend un schéma obsolète ?

## Réponses attendues

1. Pour que le lecteur sache ce que le document couvre, à quelle date il correspond et s’il peut être utilisé pour une décision actuelle.
2. Une information déclarée a été communiquée mais pas encore confirmée par une source adaptée ; un fait vérifié a été contrôlé dans un périmètre donné.
3. Parce qu’elle peut révéler des systèmes, dépendances, accès ou fournisseurs et ne doit être partagée qu’avec les personnes qui en ont besoin.
4. Les mots de passe, clés privées, codes de récupération et autres secrets d’authentification.
5. Il faut vérifier les changements, mettre à jour la version de référence, dater la modification et signaler ou archiver clairement la version remplacée.

## À retenir

- La documentation aide à exploiter, maintenir et faire évoluer l’infrastructure.
- Chaque document doit préciser son périmètre, sa date, son propriétaire et son état de vérification.
- Les faits, déclarations, hypothèses, inconnues et décisions doivent rester distinguables.
- Les inventaires et cartes peuvent révéler des informations sur le SI : contrôlez leur accès et leur diffusion.
- Ne stockez pas de secrets d’authentification dans une documentation ordinaire.
- Définissez qui met à jour les documents et quels changements déclenchent une révision.

## Sources et repères

- ANSSI, [Cartographie du système d’information — guide d’élaboration en cinq étapes](https://messervices.cyber.gouv.fr/documents-guides/20181213_anssi_guide_cartographie_v1b.pdf).
- ANSSI, [Architecture sécurisée de SI (publié le 8 août 2025)](https://messervices.cyber.gouv.fr/guides/architecture-securisee-de-si).
- ANSSI, [Structurer ses mesures de sécurité](https://cyber.gouv.fr/securisation/gestion-de-crise/anticiper-gerer-une-crise-cyber/structurer-ses-mesures-de-securite/).
- ANSSI, [ReCyF v2.5, document de travail du 17 mars 2026](https://messervices.cyber.gouv.fr/documents-ressources/20260317_NIS_V2_ReCyF_v2.5.pdf) ; vérifier le statut et le champ d’application avant d’en tirer une obligation.
- CNIL, [Guide de la sécurité des données personnelles](https://www.cnil.fr/fr/guide-de-la-securite-des-donnees-personnelles).

## Carte mentale — Chapitre 10

![Carte mentale du chapitre 10](mindmaps/chapter-10-documentation-decisions.svg)
