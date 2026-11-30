# Projet final — Construire le dossier de sécurisation d’Atelier Martin

## Objectif

Ce projet final réunit les acquis des douze chapitres. Vous allez produire, pour une PME fictive :

- un inventaire initial des actifs et services ;
- une cartographie simplifiée des dépendances ;
- une clarification des rôles et des responsabilités ;
- une appréciation qualitative des conséquences et des incertitudes ;
- une architecture cible proportionnée ;
- une feuille de route priorisée ;
- un premier contrôle documenté des mises à jour, comptes, sauvegardes et accès externes.

L’exercice ne consiste pas à certifier l’entreprise ni à prouver qu’elle est sécurisée. Il s’agit de montrer que vous savez transformer des informations disponibles, des hypothèses et des points à vérifier en décisions compréhensibles.

## Règles de travail

- Toutes les données propres à Atelier Martin ci-dessous sont **fictives et pédagogiques**.
- N’inventez pas les informations manquantes. Marquez-les « à vérifier » et proposez une façon de les obtenir.
- Distinguez les faits de l’énoncé, les informations à confirmer et les décisions proposées.
- Ne calculez pas de score de risque. Justifiez les priorités à partir des conséquences, de l’exposition connue, des dépendances et des éléments encore inconnus.
- Les modèles de tableau et les horizons proposés sont des outils éditoriaux, pas des formulaires officiels.
- Le cas ne demande aucune modification réelle d’un équipement, aucun scan et aucune tentative de connexion.
- Adaptez les recommandations au système réel si vous réutilisez la démarche dans votre entreprise. Vérifiez les sources et les obligations applicables à cette entreprise.

## 1. Présentation du cas

Atelier Martin est une entreprise fictive de réparation et de maintenance comptant vingt salariés sur un site. Les équipes planifient des interventions, consultent des informations clients et rédigent des comptes rendus.

L’entreprise utilise :

- un logiciel de gestion hébergé par un fournisseur, pour les clients, plannings et interventions ;
- une messagerie hébergée ;
- un serveur de fichiers dans les locaux ;
- des postes de travail professionnels ;
- un réseau filaire et un Wi-Fi interne ;
- un accès Wi-Fi destiné aux visiteurs ;
- un prestataire informatique chargé de certaines opérations de maintenance ;
- une solution de sauvegarde dont l’état et la capacité de restauration doivent être confirmés.

L’activité dépend du logiciel de gestion, de la messagerie et des dossiers nécessaires aux interventions. L’entreprise sait que plusieurs comptes disposent de droits étendus. Elle n’a pas documenté de test récent de restauration ni de procédure complète en cas d’indisponibilité du logiciel de gestion.

### Informations établies par l’énoncé

- L’entreprise compte vingt salariés et travaille depuis un site.
- Elle dépend d’un logiciel de gestion hébergé, d’une messagerie hébergée et d’un serveur de fichiers local.
- Un prestataire informatique réalise certaines opérations de maintenance.
- Des comptes disposent de droits étendus.
- La capacité de restauration n’a pas été vérifiée récemment.
- La procédure de fonctionnement en cas d’indisponibilité du logiciel de gestion est incomplète.

### Informations à vérifier avant toute décision technique

- La liste exacte des serveurs, postes, applications et versions.
- Le détail des comptes d’administration, comptes techniques et comptes de prestataires.
- Les mécanismes d’authentification et les responsables de validation des accès.
- Les conditions contractuelles et les modalités de support des fournisseurs.
- Les données couvertes par les sauvegardes, leurs emplacements, leurs protections et leurs résultats récents.
- Les flux réellement nécessaires entre postes, serveur, services hébergés et prestataire.
- L’état de support des systèmes et les processus de mise à jour.
- Les objectifs de reprise définis par la direction et les responsables métier.

## 2. Livrable A — Résumer les activités et leurs dépendances

Choisissez trois activités : planifier une intervention, communiquer avec un client et consulter un dossier technique. Pour chacune, reliez l’activité aux personnes, données, services, équipements et fournisseurs concernés.

| Activité | Service numérique | Données utilisées | Dépendances connues | Informations à vérifier |
| --- | --- | --- | --- | --- |
| Planifier une intervention | Logiciel de gestion hébergé | Clients, planning, compte rendu | Connexion Internet, fournisseur, comptes salariés | Procédure hors ligne, disponibilité contractuelle |
| Communiquer avec un client | Messagerie hébergée | Messages ; pièces jointes éventuelles | Comptes, accès Internet, fournisseur de messagerie | authentification multifacteur (MFA), comptes partagés, procédure de récupération |
| Consulter un dossier technique | Serveur de fichiers local | Documents d’intervention | Poste, réseau local, serveur, sauvegarde | Droits, emplacement des copies, restauration |

Cette table est une première représentation pédagogique. Elle ne constitue pas un inventaire exhaustif ni une validation des contrats ou configurations.

## 3. Livrable B — Créer un inventaire initial

Attribuez un identifiant à chaque entrée afin de relier inventaire, cartographie et feuille de route. Dans la colonne « état », indiquez si l’information vient de l’énoncé, si elle est confirmée par une source du cas ou si elle reste à vérifier.

| Identifiant (ID) | Actif ou service | Usage métier | Responsable à identifier | État de l’information |
| --- | --- | --- | --- | --- |
| ACT-01 | Logiciel de gestion hébergé | Clients, planning, interventions | Responsable métier et contact fournisseur | Service connu ; contrat et accès à vérifier |
| ACT-02 | Messagerie hébergée | Échanges internes et clients | Responsable métier et administrateur | Service connu ; comptes et MFA à vérifier |
| ACT-03 | Serveur de fichiers | Dossiers et documents internes | Responsable technique et métier | Présence connue ; version et droits à vérifier |
| ACT-04 | Postes de travail | Accès aux outils et aux documents | Responsable du parc à identifier | Catégorie connue ; liste et versions à vérifier |
| ACT-05 | Réseau local et Wi-Fi interne | Connectivité des équipements | Prestataire et référent interne | Présence connue ; configuration à vérifier |
| ACT-06 | Wi-Fi visiteurs | Accès Internet des visiteurs | Responsable du site à identifier | Usage connu ; séparation du réseau à vérifier |
| ACT-07 | Comptes à privilèges | Administration de systèmes et services | Chaque responsable de système | Existence signalée ; liste et besoin à confirmer |
| ACT-08 | Accès du prestataire | Maintenance de certains systèmes | Responsable de contrat à identifier | Intervention connue ; périmètre et comptes à vérifier |
| ACT-09 | Sauvegardes | Protection des données et reprise | Responsable interne et prestataire | Solution signalée ; contenu et restauration à vérifier |

Ajoutez des lignes si la vérification révèle d’autres services, comptes ou dépendances. N’inscrivez aucun mot de passe, clé privée ou code de récupération dans ce registre.

## 4. Livrable C — Dessiner une cartographie simplifiée

Le schéma ci-dessous décrit des **dépendances à confirmer**. Il ne représente pas les règles de pare-feu, les autorisations d’accès ni une configuration réseau vérifiée.

```mermaid
flowchart TB
  Activite["Planification des interventions"] --> App["ACT-01 Logiciel de gestion hébergé"]
  Salaries["Salariés"] --> Postes["ACT-04 Postes de travail"]
  Postes --> Reseau["ACT-05 Réseau interne"]
  Reseau --> App
  Reseau --> Mail["ACT-02 Messagerie hébergée"]
  Reseau --> Fichiers["ACT-03 Serveur de fichiers local"]
  Fichiers -. "Périmètre à confirmer" .-> Sauvegardes["ACT-09 Sauvegardes"]
  Prestataire["ACT-08 Prestataire informatique"] -. "Accès et périmètre à confirmer" .-> Admin["ACT-07 Comptes à privilèges"]
  Visiteurs["Visiteurs"] --> Invite["ACT-06 Wi-Fi visiteurs"]
  Invite -. "Sortie Internet à confirmer" .-> Internet["Accès Internet"]
  App -. "Fournisseur, contrat et flux à vérifier" .-> Fournisseur["Fournisseur du logiciel"]
```

Pour chaque relation, notez :

- si elle est confirmée, déclarée ou seulement supposée ;
- la personne ou le document qui permettra de la vérifier ;
- les conséquences possibles si la relation ne fonctionne pas ;
- les destinataires autorisés à consulter la vue détaillée.

**Question de contrôle :** le schéma ne prouve pas que le Wi-Fi visiteurs est séparé du réseau interne. Il indique que cette propriété doit être vérifiée auprès d’une source appropriée.

## 5. Livrable D — Clarifier les rôles

Utilisez les rôles existants dans l’entreprise. Les noms ci-dessous sont des fonctions à attribuer, pas des personnes inventées.

| Sujet | Prépare ou réalise | Valide le besoin métier | Décide ou arbitre |
| --- | --- | --- | --- |
| Liste des services essentiels | Référent informatique avec les équipes | Responsable de chaque activité | Direction si les priorités sont contestées |
| Comptes et droits | Administrateur ou prestataire | Responsable du service concerné | Responsable autorisé selon les règles de l’entreprise |
| Test de restauration | Prestataire ou équipe informatique | Responsable des données ou du service | Direction si un arrêt ou une dépense est nécessaire |
| Accès du prestataire | Prestataire fournit la liste ; référent la tient à jour | Responsable interne du contrat | Direction ou délégataire pour les exceptions |
| Feuille de route | Référent informatique consolide | Responsables métier concernés | Direction pour budget, calendrier et risque restant |

Dans une petite structure, une personne peut tenir plusieurs rôles. Le tableau sert à rendre les décisions visibles ; il ne transfère pas les obligations juridiques de l’entreprise à son prestataire.

## 6. Livrable E — Décrire les événements redoutés et leurs conséquences

N’attribuez pas de probabilité ou de note chiffrée. Décrivez les conséquences possibles et les informations manquantes.

| Événement redouté | Conséquence métier possible | Éléments connus | Inconnues à examiner |
| --- | --- | --- | --- |
| ACT-01 — Logiciel de gestion indisponible | Difficulté à planifier, retrouver les dossiers et coordonner les interventions | L’activité dépend du logiciel | Délais de support, export des données, fonctionnement dégradé |
| ACT-07 — Compte à privilèges compromis ou utilisé à tort | Modification de paramètres ou accès étendu aux services | Des comptes à droits étendus existent | Nombre de comptes, authentification, journalisation, usage |
| ACT-03 — Fichiers perdus ou serveur indisponible | Dossiers d’intervention inaccessibles | Un serveur local est utilisé | Périmètre de sauvegarde, copies disponibles, restauration |
| ACT-08 — Compte prestataire devenu inutile toujours actif | Accès non nécessaire à un système de l’entreprise | Un prestataire intervient | Liste des comptes, date de fin, validation du besoin |
| ACT-01/03 — Compromission d’un système essentiel par une vulnérabilité non corrigée ou un défaut de support | Interruption ou altération d’un service utilisé par l’entreprise | Versions inconnues | Inventaire logiciel, support éditeur, processus de mise à jour |

Pour chaque événement, l’exercice de risque doit laisser visibles les hypothèses. Par exemple, ne concluez pas que la perte du serveur bloque toute l’activité avant d’avoir vérifié quelles données sont réellement stockées ailleurs et si elles sont exploitables.

## 7. Livrable F — Proposer une architecture cible proportionnée

Proposez des zones de conception, puis justifiez les communications nécessaires. Les noms ci-dessous sont des catégories possibles, pas une architecture obligatoire.

- postes des salariés ;
- serveurs et applications internes ;
- administration ;
- réseau visiteurs ;
- services hébergés chez les fournisseurs ;
- sauvegardes.

| Origine | Destination | Besoin à confirmer | Décision de conception |
| --- | --- | --- | --- |
| Postes salariés | Logiciel de gestion | Accès nécessaire aux personnes concernées | Décrire le service, les comptes autorisés et l’authentification |
| Postes salariés | Serveur de fichiers | Accès aux dossiers selon l’activité | Définir des droits adaptés et vérifier les besoins |
| Administration | Serveurs et équipements | Maintenance nécessaire | Réserver l’administration aux comptes et personnes autorisés |
| Wi-Fi visiteurs | Internet | Accès invité | Vérifier qu’il ne donne pas accès aux ressources internes |
| Systèmes sauvegardés | Dépôt de sauvegarde | Exécution et vérification des sauvegardes | N’autoriser que les échanges confirmés et protéger les copies |
| Prestataire | Systèmes concernés par son contrat | Maintenance identifiée | Définir le périmètre, les comptes, la validation et la révocation |

Avant d’appliquer une règle technique, demandez au responsable du service ou au prestataire de confirmer les flux indispensables. Une matrice de conception ne doit pas être copiée directement dans un équipement sans validation et test.

## 8. Livrable G — Construire une feuille de route

La séquence A1 à A8 propose un ordre de travail pour ce cas : collecte initiale, vérifications, décisions ou changements après validation, puis mise à jour documentaire. Certaines tâches peuvent être menées en parallèle si leurs prérequis sont réunis. Cette séquence ne fixe ni délai réglementaire ni échéance universelle ; la direction confirme le calendrier, le budget et les interruptions acceptables.

| ID | Action proposée | Dépendance | Responsable à désigner | Preuve attendue |
| --- | --- | --- | --- | --- |
| A1 | ACT-07/08 — Obtenir la liste datée des comptes à privilèges et des accès prestataires | Accès aux consoles ou rapport du prestataire | Référent informatique et prestataire | Liste examinée et validation des responsables |
| A2 | ACT-01 à ACT-06 — Confirmer les services, versions et état de support | Inventaire et informations fournisseurs | Référent informatique | Registre mis à jour avec sources et inconnues |
| A3 | ACT-09 — Vérifier le périmètre et les résultats des sauvegardes | Documentation du service et accord du responsable | Prestataire et responsable du service | Rapport consulté et limites notées |
| A4 | ACT-09 — Planifier un test de restauration sûr et représentatif | Validation du périmètre, environnement et fenêtre de test | Responsable du service et prestataire | Compte rendu du test, données restaurées et limites |
| A5 | ACT-07/08 — Faire confirmer les comptes et droits par les responsables | Liste vérifiée et processus de validation | Responsables des services | Décisions consignées ; changements planifiés selon le processus interne |
| A6 | ACT-05/06 — Vérifier la séparation du Wi-Fi visiteurs et les dépendances réseau | Cartographie et intervention autorisée | Prestataire et référent interne | Résultat de vérification avec périmètre précis |
| A7 | ACT-01 — Documenter le fonctionnement dégradé du logiciel de gestion | Informations du fournisseur et choix métier | Responsable métier | Procédure validée et contacts utiles |
| A8 | Dossier — Mettre à jour la cartographie, les décisions et le dossier documentaire | Résultats des vérifications précédentes | Référent documentaire désigné | Versions datées, propriétaires et diffusion définis |

Découpez une action si elle mélange vérification, décision et changement technique. Ne marquez pas un achat comme preuve que la mesure fonctionne. Si une action est différée, notez qui accepte le risque restant, pourquoi et quand la décision sera réexaminée.

## 9. Livrable H — Réaliser un premier contrôle documentaire

N’effectuez aucune modification. Pour chaque ligne, consignez le périmètre examiné, la source consultée, la date et la limite du contrôle.

| Domaine | Contrôle demandé | Statut initial | Information ou preuve à demander |
| --- | --- | --- | --- |
| Mises à jour | Liste des systèmes et versions ; état de support | À confirmer | Inventaire vérifié, rapports de gestion ou confirmation du prestataire |
| Comptes | Comptes individuels, administratifs et prestataires | À confirmer | Liste datée, responsables métier et preuve de revue |
| Sauvegardes | État des tâches et test de restauration | Restauration non vérifiée récemment dans l’énoncé | Rapports de sauvegarde et compte rendu d’un test autorisé |
| Accès externes | Services, comptes, prestataires et besoin actuel | À confirmer | Liste des accès, contrat et validation du responsable interne |

Un statut « vérifié » ne signifierait ici que le contrôle précis réalisé dans son périmètre ; il ne démontrerait pas que l’infrastructure entière est sécurisée.

## 10. Livrable I — Tenir un registre de décisions

| ID | Décision | Motif | Hypothèses ou éléments à confirmer | Décideur | Réexamen |
| --- | --- | --- | --- | --- | --- |
| D1 | Ne pas désactiver de compte pendant la collecte initiale | Éviter de couper un accès encore nécessaire | Liste des comptes et besoins non confirmés | Direction ou délégataire | Après validation des responsables |
| D2 | Tester la restauration avant de conclure sur la reprise | Les rapports seuls ne démontrent pas l’exploitabilité | Périmètre et environnement de test à choisir | Responsable du service | Après le test |
| D3 | Conserver une cartographie à jour et en limiter la diffusion | Aider la maintenance sans exposer inutilement le SI | Destinataires et emplacement de référence à définir | Direction et référent désigné | Après changement important |

Ce registre d’exemple est un support pédagogique. L’entreprise doit remplacer les rôles et décisions par ceux qu’elle aura réellement validés.

## 11. Présenter le dossier à la direction

Préparez une restitution courte qui répond à ces questions :

1. Quelles activités dépendent le plus des services numériques recensés ?
2. Quels faits sont vérifiés et quelles informations restent inconnues ?
3. Quelles conséquences possibles doivent guider les décisions ?
4. Quelles actions sont proposées et pourquoi dans cet ordre ?
5. Quelles décisions, ressources ou validations sont attendues de la direction ?
6. Quelles preuves permettront de vérifier les résultats ?
7. Quand les risques ou actions différés seront-ils réexaminés ?

Évitez les expressions vagues comme « tout est sécurisé » ou « risque élevé » sans expliquer le périmètre et les éléments qui motivent le constat.

## 12. Critères de réussite

Le projet est satisfaisant si le lecteur :

- relie les activités aux services, données, équipements et fournisseurs ;
- distingue information vérifiée, déclaration, hypothèse et inconnue ;
- produit un inventaire et une carte compréhensibles ;
- décrit des événements redoutés sans score inventé ;
- propose une architecture proportionnée et confirme les flux avant de les appliquer ;
- transforme les constats en actions avec responsable, dépendances et preuves ;
- fait apparaître les limites, arbitrages et risques restants ;
- protège les documents et ne stocke aucun secret dans les livrables.

## Corrigé indicatif

Il n’existe pas une unique cartographie ou feuille de route correcte. Une réponse cohérente doit notamment :

- laisser le logiciel de gestion, la messagerie et le serveur de fichiers comme dépendances majeures, tout en demandant confirmation des données réellement traitées ;
- identifier que les comptes à privilèges, la restauration, les accès du prestataire et la séparation du Wi-Fi visiteurs nécessitent des vérifications ;
- commencer par les informations qui conditionnent les décisions, puis planifier les changements après validation ;
- ne pas désactiver un compte, changer une règle réseau ou lancer une restauration sur la seule base d’une hypothèse ;
- produire un plan de suivi lisible par les responsables métier et techniques.

Si deux propositions diffèrent, comparez leurs hypothèses, preuves, conséquences et risques résiduels plutôt que de chercher une réponse universelle.

## Sources et repères

- ANSSI, [Guide de cybersécurité pour les TPE-PME](https://messervices.cyber.gouv.fr/documents-guides/20241212_np_anssi_guide_tpe-pme_v2.pdf), version 2.5, novembre 2024.
- ANSSI, [Cartographie du système d’information — guide d’élaboration en cinq étapes](https://messervices.cyber.gouv.fr/documents-guides/20181213_anssi_guide_cartographie_v1b.pdf), publié le 21 novembre 2018.
- ANSSI, [Cyberdépart : diagnostic pour les organisations éligibles](https://messervices.cyber.gouv.fr/cyberdepart), consulté le 30 novembre 2026.
- Cybermalveillance.gouv.fr, [Comment piloter sa cybersécurité ?](https://www.cybermalveillance.gouv.fr/tous-nos-contenus/bonnes-pratiques/gestion-cybersecurite-dirigeants), mise à jour le 5 octobre 2026.
- CNIL, [Guide de la sécurité des données personnelles](https://www.cnil.fr/fr/guide-de-la-securite-des-donnees-personnelles), édition 2024.

Les références servent de points de départ documentaires. Vérifiez leur version, leur statut, leur champ d’application et leur actualité avant publication ou transposition à une entreprise réelle.
