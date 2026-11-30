# Chapitre 12 — Faire un premier contrôle des mesures de base

## Objectifs du chapitre

À la fin de ce chapitre, vous saurez :

- préparer un contrôle initial des mises à jour, comptes, sauvegardes et accès externes ;
- recueillir des preuves sans modifier le système ni dépasser votre autorisation ;
- distinguer un contrôle réalisé, un contrôle impossible et une information inconnue ;
- consigner les limites et les actions de suivi ;
- transmettre les constats à la personne qui peut décider des suites.

## 12.1 Situation de départ : « Tout est à jour » ne suffit pas

La direction d’Atelier Martin demande si l’infrastructure est sécurisée. Le prestataire indique que les mises à jour sont suivies, que les sauvegardes fonctionnent et que seuls les utilisateurs autorisés disposent d’un accès distant. L’entreprise n’a cependant aucun compte rendu récent, ne connaît pas la date du dernier test de restauration et ignore si les comptes d’anciens intervenants sont encore actifs.

La première étape n’est pas d’affirmer que l’entreprise est protégée ou en danger. Il faut préciser ce qui a été vérifié, par qui, à quelle date et avec quelle preuve.

Ce chapitre propose un état des lieux initial sur quatre familles de mesures. Il aide à repérer les questions à traiter et à compléter le plan d’action. Il ne remplace pas une revue technique approfondie, un audit, un test d’intrusion ou une analyse de conformité.

## 12.2 Préparer le contrôle

Avant de consulter une console ou un équipement, déterminez le périmètre et les autorisations.

### Définir le périmètre

Listez les services, systèmes, catégories de comptes, sauvegardes et accès distants à examiner. Utilisez l’inventaire et la cartographie des chapitres précédents. Si un élément important n’y figure pas, ajoutez-le comme information à vérifier plutôt que de prétendre que l’échantillon est complet.

### Obtenir l’accord des personnes responsables

Un contrôle en lecture seule reste une activité sur le système d’information. Faites confirmer les accès, les personnes autorisées et le moment de l’intervention par l’entreprise. Pour un service exploité par un prestataire, coordonnez-vous avec lui.

Ce chapitre ne demande ni balayage réseau, ni tentative de connexion, ni modification de compte ou de configuration. Ne désactivez pas un compte, ne redémarrez pas un serveur et ne lancez pas de restauration sans autorisation explicite et préparation adaptée.

### Préparer la grille et les preuves

Pour chaque vérification, consignez le périmètre, la source d’information, la date, la personne qui a réalisé le contrôle, le résultat, les limites et le suivi recommandé. Les preuves doivent être utiles sans contenir de mots de passe, de clés privées ou de données personnelles inutiles.

## 12.3 Comprendre les statuts de contrôle

Un contrôle initial peut utiliser les statuts suivants, proposés comme vocabulaire pédagogique :

- **Vérifié** : une preuve adaptée a été consultée dans le périmètre défini.
- **À corriger** : un écart a été observé et doit être qualifié.
- **À confirmer** : les informations sont incomplètes ou contradictoires.
- **Non vérifié** : le contrôle n’a pas été réalisé.
- **Non applicable** : l’élément ne concerne pas le périmètre, avec une justification.

Ces statuts ne sont ni une échelle de maturité ni une certification. « Vérifié » ne signifie pas que toute l’entreprise est sécurisée. Il signifie seulement que le contrôle décrit a été réalisé dans les limites consignées.

## 12.4 Vérifier les mises à jour et le maintien en condition

Le contrôle commence par les systèmes et logiciels recensés comme importants : postes, serveurs, équipements réseau, applications métier et services exposés. Les éléments examinés dépendent de l’environnement réel.

Pour chaque catégorie, cherchez à déterminer :

- si l’élément est encore maintenu par son éditeur ou fabricant ;
- quelle version ou quel état de mise à jour est déclaré ;
- quelle source permet de confirmer cette information ;
- si un processus existe pour recevoir, évaluer et appliquer les mises à jour ;
- comment les mises à jour importantes sont planifiées et vérifiées ;
- si un équipement ne peut pas être mis à jour et quelles mesures compensatoires sont envisagées.

Ne concluez pas qu’un système est à jour parce qu’une personne le pense ou parce qu’une tâche automatique est activée. Examinez une preuve adaptée, comme l’état indiqué par l’outil de gestion, un rapport de l’éditeur ou une confirmation du prestataire.

Une mise à jour peut présenter un risque d’incompatibilité ou nécessiter une interruption. La procédure doit être adaptée à la criticité et aux possibilités de test et de retour arrière. Ce chapitre ne fixe pas de délai universel d’application : les échéances dépendent notamment de l’exposition, de la gravité de la vulnérabilité, des exigences applicables et du contexte opérationnel.

## 12.5 Examiner les comptes et les accès à privilèges

À partir des listes autorisées et des responsables désignés, vérifiez si l’entreprise sait :

- quels comptes existent pour les services importants ;
- lesquels sont individuels, administratifs, techniques ou partagés ;
- qui peut valider un nouvel accès ou une évolution de droits ;
- comment les arrivées, changements de fonction et départs sont transmis à l’informatique ;
- si les accès d’anciens salariés ou prestataires sont confirmés, retirés ou encore à vérifier ;
- si l’authentification renforcée est activée là où elle est prévue ;
- qui surveille les comptes techniques et les comptes de secours.

La CNIL recommande des identifiants propres aux utilisateurs dans le contexte de la sécurité des données personnelles. La portée de cette recommandation doit être décrite correctement ; le chapitre ne transforme pas une recommandation ou une obligation applicable à un contexte donné en règle universelle de droit du travail ou d’administration.

Ne testez pas un mot de passe et ne demandez pas aux utilisateurs de vous le communiquer. Ne notez jamais les secrets dans la grille. Si l’entreprise ne peut pas confirmer le propriétaire ou l’utilité d’un compte, inscrivez le point comme « à confirmer » et désignez la personne chargée de vérifier avant toute désactivation.

## 12.6 Vérifier les sauvegardes par des preuves adaptées

Un rapport de sauvegarde réussi indique que certaines opérations ont été signalées comme terminées. Il ne démontre pas à lui seul que les données pourront être restaurées et utilisées.

Pour le périmètre choisi, demandez à consulter :

- la liste des données et services couverts ;
- l’état récent des tâches, avec les erreurs éventuelles ;
- les responsables et prestataires associés ;
- les contrôles d’accès au système de sauvegarde ;
- l’existence et la localisation des copies utiles à la stratégie ;
- la date et le périmètre d’un test de restauration ;
- le résultat du test et les limites constatées.

Un test de restauration peut modifier des données ou solliciter des systèmes. Il doit être planifié avec le responsable du service et réalisé dans un environnement approprié, avec une procédure documentée. La personne qui demande un contrôle ne doit pas déclencher seule une restauration en production.

La CNIL recommande des sauvegardes régulières et des tests de restauration pour la protection des données personnelles. La fréquence et les modalités doivent être déterminées à partir des besoins réels de reprise, des données et des obligations de l’organisme.

## 12.7 Examiner les accès externes

Les accès externes peuvent concerner un VPN, un portail d’administration, un service cloud, un outil de support à distance ou un accès temporaire de prestataire. Pour les systèmes du périmètre, vérifiez :

- si la liste des accès connus est disponible ;
- quelles personnes et quels prestataires sont autorisés ;
- quels services sont accessibles et pour quelle raison ;
- comment les comptes sont protégés et attribués ;
- si les accès qui ne sont plus nécessaires sont identifiés ;
- qui peut les approuver, les suspendre ou les révoquer ;
- si les contrats et procédures décrivent les rôles pertinents.

Une liste fournie par un prestataire peut être utile, mais elle doit être datée et rapprochée du besoin métier. Ne concluez pas qu’il n’existe aucun accès externe parce qu’un document n’en mentionne pas. Une information absente est un point à vérifier.

## 12.8 Consigner les constats dans une grille

Le tableau suivant est un modèle éditorial et peut être ajusté :

| Domaine | Vérification | Résultat | Preuve consultée | Limite | Action ou responsable |
| --- | --- | --- | --- | --- | --- |
| Mises à jour | État et support des systèmes recensés |  |  |  |  |
| Comptes | Comptes sensibles et processus de départ |  |  |  |  |
| Sauvegardes | État des tâches et preuve d’une restauration |  |  |  |  |
| Accès externes | Comptes, services, prestataires et besoin |  |  |  |  |

Rédigez les constats de façon factuelle. Par exemple : « Le rapport consulté indique une sauvegarde achevée hier ; aucun compte rendu de restauration n’a été fourni pour le périmètre examiné » est plus précis que « Les sauvegardes sont bonnes ».

Si un contrôle n’a pas pu être effectué, expliquez pourquoi et notez la prochaine étape. N’utilisez pas « conforme » sans préciser le référentiel, le périmètre, la version et les critères qui justifient ce jugement.

## 12.9 Exemple pédagogique : le premier contrôle d’Atelier Martin

Atelier Martin examine un serveur de fichiers, les comptes d’administration du service de gestion, les rapports de sauvegarde et les accès à distance déclarés. Le contrôle est réalisé en lecture seule par les personnes autorisées, avec le prestataire.

Le rapport montre que les mises à jour du serveur sont suivies dans l’outil du prestataire, mais qu’une version d’application reste à confirmer auprès de l’éditeur. Les tâches de sauvegarde sont visibles et récentes ; aucun test de restauration n’a été documenté. Deux comptes de prestataires figurent sur la liste, mais leur besoin actuel n’est pas validé.

Atelier Martin ne supprime pas immédiatement les comptes et ne modifie pas le serveur. Elle inscrit trois actions : confirmer la version de l’application, planifier un test de restauration avec le responsable du service, et faire valider les comptes par les responsables concernés. Ces résultats rejoignent la feuille de route du chapitre 11.

## 12.10 Erreurs fréquentes

- Confondre une déclaration orale avec une preuve.
- Modifier ou désactiver un accès pendant le contrôle sans validation.
- Considérer une tâche de sauvegarde réussie comme preuve d’une restauration possible.
- Oublier de vérifier le périmètre et la date des rapports consultés.
- Présenter une information inconnue comme « non applicable ».
- Conserver des mots de passe, secrets ou données personnelles dans les preuves.
- Déclencher une restauration ou un redémarrage sans préparation.
- Affirmer qu’une entreprise est « sécurisée » parce que quelques mesures de base sont vérifiées.

## Exercice — Réaliser le contrôle initial du cas d’étude

À partir de la PME fictive et de son inventaire :

1. choisissez un périmètre restreint et faites préciser les autorisations nécessaires ;
2. sélectionnez un élément à examiner pour chacune des quatre familles : mises à jour, comptes, sauvegardes et accès externes ;
3. définissez la preuve que vous chercherez et la personne autorisée à la fournir ;
4. remplissez la grille avec un statut, une date, un périmètre et une limite ;
5. consignez toute information inconnue sans la remplacer par une supposition ;
6. transformez chaque écart ou incertitude en action de suivi ;
7. identifiez les décisions qui nécessitent l’arbitrage de la direction.

L’exercice porte sur la collecte et l’analyse documentaire. N’effectuez pas de modification, de scan ou de restauration sur un système réel dans le cadre de cet exercice.

## Questions de compréhension

1. Que signifie « vérifié » dans la grille de ce chapitre ?
2. Pourquoi un rapport de sauvegarde réussi ne suffit-il pas à confirmer la capacité de reprise ?
3. Que faire si l’utilité d’un ancien compte prestataire n’est pas connue ?
4. Pourquoi faut-il éviter de modifier le système pendant le contrôle initial ?
5. Peut-on déclarer une entreprise sécurisée après vérification de ces quatre familles ?

## Réponses attendues

1. Cela signifie que le contrôle décrit a été réalisé dans le périmètre indiqué avec une preuve adaptée ; cela ne certifie pas toute l’infrastructure.
2. Le rapport peut indiquer que la tâche est terminée sans démontrer que les données sont restaurables et exploitables.
3. Le noter comme point à confirmer, identifier le responsable qui peut valider le besoin et ne pas le supprimer sans décision et vérification adaptées.
4. Pour éviter une interruption, une perte d’accès ou une modification non autorisée ; les changements doivent suivre un processus validé.
5. Non. Le contrôle est limité aux éléments examinés et ne remplace ni un audit complet ni l’analyse des risques propres à l’entreprise.

## À retenir

- Le contrôle initial vérifie des éléments précis et ne certifie pas l’ensemble du SI.
- Définissez le périmètre, les autorisations et les preuves avant de commencer.
- Vérifiez les mises à jour, comptes, sauvegardes et accès externes avec les responsables concernés.
- N’effectuez pas de changements pendant une revue documentaire sans autorisation et préparation.
- Un test de restauration doit être organisé et documenté ; un rapport de sauvegarde ne le remplace pas.
- Documentez les inconnues, les limites et les actions de suivi.

## Sources et repères

- ANSSI, [Diagnostic Cyberdépart](https://messervices.cyber.gouv.fr/cyberdepart) ; parcours de première évaluation pour les TPE-PME éligibles.
- ANSSI, [ReCyF v2.5, document de travail du 17 mars 2026](https://messervices.cyber.gouv.fr/documents-ressources/20260317_NIS_V2_ReCyF_v2.5.pdf) ; vérifier le statut et le champ d’application avant d’en tirer une obligation.
- CNIL, [Sécurité : authentifier les utilisateurs](https://www.cnil.fr/fr/securite-authentifier-les-utilisateurs).
- CNIL, [Sécurité : sauvegarder](https://www.cnil.fr/fr/securite-sauvegarder).
- CNIL, [Guide de la sécurité des données personnelles, édition 2024](https://www.cnil.fr/fr/guide-de-la-securite-des-donnees-personnelles).
- ANSSI, [Parcours Cyberdépart : 12 mesures](https://messervices.cyber.gouv.fr/parcours-cyberdepart).

## Carte mentale — Chapitre 12

![Carte mentale du chapitre 12](mindmaps/chapter-12-controle-mesures-base.svg)
