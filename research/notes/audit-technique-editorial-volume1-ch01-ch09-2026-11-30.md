# Batterie de contrôle — Volume 1, chapitres 1 à 9

**Date de contrôle :** 30 novembre 2026  
**Périmètre :** chapitres 1 à 9 du volume 1, « Évaluer et concevoir une infrastructure sécurisée », ainsi que leurs cartes mentales associées.  
**État :** contrôle effectué sur les versions récupérées et intégrées au dépôt. Aucun chapitre n’a été modifié pendant cet audit.

## Méthode de contrôle

La revue a porté sur quatre axes :

1. **Pédagogie et structure** : progression, objectifs, synthèses, questions, exercices et cartes mentales.
2. **Cohérence éditoriale** : continuité entre chapitres, répétitions, vocabulaire et exemples.
3. **Exactitude métier** : pratiques d’inventaire, cartographie, gestion des accès, appréciation des risques et conception d’architecture.
4. **Sources et cadre français** : confrontation des affirmations vérifiables avec les publications officielles ANSSI, CNIL, Cybermalveillance.gouv.fr et les informations officielles sur NIS2.

Le contrôle constitue une revue documentaire et éditoriale. Il ne remplace ni une expertise juridique, ni un audit de sécurité d’un système réel.

## Résultat par chapitre

| Chapitre | Résultat | Points relevés |
|---|---|---|
| 1 — L’infrastructure au service de l’activité | Conforme, avec travail de présentation à prévoir | Bonne entrée par les besoins métier et les dépendances numériques. La progression vers les actifs et l’inventaire est logique. |
| 2 — Menaces, incidents et conséquences métier | Conforme, avec vigilance sur les chiffres | Les notions de menace, vulnérabilité, incident et impact sont pédagogiquement séparées. Les statistiques doivent rester accompagnées de leur date, de leur population et de leur méthode ; elles ne prédisent pas le risque d’une PME particulière. La notification CNIL sous 72 heures ne concerne que les violations de données personnelles susceptibles d’engendrer un risque pour les personnes. |
| 3 — Identifier les actifs essentiels | Conforme | Le passage des activités aux données, équipements et services est cohérent. Veiller à distinguer l’inventaire de sécurité des obligations distinctes liées au registre des traitements de données personnelles. |
| 4 — Réaliser un inventaire exploitable | Conforme | Les champs proposés et l’usage opérationnel de l’inventaire sont adaptés à une PME. Les modèles sont à présenter comme des supports pédagogiques, pas comme un format réglementaire obligatoire. |
| 5 — Cartographier les connexions et dépendances | Conforme | La distinction entre inventaire et cartographie est utile. La démarche correspond aux principes du guide de cartographie de l’ANSSI. |
| 6 — Identifier comptes, prestataires et responsabilités | Conforme, avec précision de portée | Les principes de comptes individuels, de moindre privilège, de retrait des droits et de revue des habilitations concordent avec les recommandations CNIL. Les exemples de RACI décrivent une organisation possible, pas une exigence universelle. |
| 7 — Évaluer les risques selon les conséquences sur l’activité | Conforme | L’approche qualitative convient à un premier cadrage PME. Le chapitre distingue correctement son atelier simplifié d’une analyse formelle EBIOS Risk Manager et évite de présenter une note arbitraire comme une mesure scientifique. |
| 8 — Définir les priorités avec budget et équipe limités | Conforme, cohérence pédagogique à compléter | Les critères de priorité sont adaptés à une petite structure et les horizons proposés sont bien des repères de planification. Les questions de révision ne disposent pas du corrigé présent dans les chapitres précédents. |
| 9 — Concevoir une architecture cible adaptée à la PME | Conforme, cohérence pédagogique à compléter | Le raisonnement par zones, flux, administration, accès distant et services essentiels est pertinent pour une architecture cible. Les questions de révision ne disposent pas du corrigé présent dans les chapitres précédents. |

### Progression et répétitions

La progression générale est bien construite : comprendre l’activité, identifier les actifs, les inventorier, cartographier leurs relations, clarifier les responsabilités, apprécier les risques, prioriser les actions, puis concevoir une cible.

Quelques rappels entre les chapitres 1, 3 et 4 sont utiles à l’apprentissage, mais une relecture d’ensemble pourra raccourcir les définitions répétées et ajouter des renvois explicites. Les chapitres 4 et 5 distinguent correctement inventaire et cartographie ; les chapitres 6 et 7 approfondissent des éléments introduits auparavant.

## Points à traiter avant la mise en page

### 1. Structure Markdown — priorité bloquante pour une conversion fiable

Dans les fichiers examinés, les titres et sous-titres ne sont pas encodés de façon régulière avec les marqueurs Markdown (#, ##, etc.) et certaines présentations tabulaires sont du texte séparé par des tabulations. Selon l’outil de conversion, cela peut empêcher la génération correcte du sommaire, des niveaux de titres et des tableaux.

**Action recommandée :** effectuer une passe de normalisation Markdown sur les neuf chapitres avant la composition, en conservant strictement le texte et en vérifiant le rendu obtenu. Cette normalisation n’a pas été appliquée dans le cadre de cet audit.

### 2. Références bibliographiques — priorité élevée

Les chapitres citent des organismes et des documents, mais les références doivent être harmonisées pour permettre au lecteur de retrouver et dater chaque recommandation.

Pour chaque référence, ajouter autant que possible : titre exact, organisme, URL directe, date ou version, date de consultation et portée du document. Cela est particulièrement important pour les guides susceptibles d’évoluer et pour les statistiques.

### 3. ReCyF et état de la transposition NIS2 — priorité élevée

Le ReCyF v2.5, daté du 17 mars 2026, est publié par l’ANSSI comme **document de travail**. Il peut éclairer une démarche de sécurité, mais ne doit pas être présenté comme une obligation générale applicable à toutes les PME. La transposition française de NIS2 demeure un processus législatif à la date du présent contrôle ; ne pas transformer les mesures du projet ou du ReCyF en obligations légales déjà applicables.

**Action recommandée :** chaque mention du ReCyF doit indiquer sa version et son statut, avec une note claire sur son caractère non obligatoire en tant que tel. Recontrôler le droit applicable au moment de la publication du livre.

### 4. Corrigés — priorité éditoriale

Les chapitres 1 à 7 fournissent des réponses ou éléments de correction aux questions. Les chapitres 8 et 9 n’en proposent pas.

**Action recommandée :** ajouter des éléments de réponse aux deux derniers chapitres ou harmoniser explicitement le dispositif de révision de l’ensemble du volume.

### 5. Objectif de longueur — à vérifier après rédaction complète

Les neuf chapitres représentent environ **21 410 mots** dans les fichiers contrôlés, hors éléments de maquette. Trois chapitres et le projet final restent à rédiger. Le minimum visé de 350 pages au format 9 pouces ne peut pas être confirmé à partir du seul nombre de chapitres : il dépendra de la longueur finale, des illustrations, des marges, de la typographie et des exercices.

**Action recommandée :** après rédaction complète, produire une maquette test au format KDP 9 pouces et mesurer le nombre de pages réel avant de figer le volume.

## Vérifications de fond et limites

Les sources officielles consultées confortent les thèmes principaux abordés : inventaire et cartographie, gestion des habilitations, analyse des risques, protection du réseau, préparation à la gestion d’incident et priorisation des mesures. Les distinctions de portée réglementaire présentes dans les chapitres sont généralement prudentes et doivent être maintenues.

Aucune erreur technique majeure n’a été relevée dans les affirmations examinées. Ce constat ne vaut pas certification exhaustive de chaque phrase, configuration ou conseil opérationnel ; les sources et les règles devront être revalidées avant publication.

## Sources officielles de référence

- ANSSI, [Guide de cybersécurité pour les TPE/PME](https://cyber.gouv.fr/sites/default/files/document/anssi-guide-tpe_pme.pdf).
- ANSSI, [Méthode EBIOS Risk Manager](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/).
- ANSSI, [Guide de cartographie du système d’information](https://messervices.cyber.gouv.fr/documents-guides/20181213_anssi_guide_cartographie_v1b.pdf).
- ANSSI, [ReCyF v2.5 — document de travail du 17 mars 2026](https://messervices.cyber.gouv.fr/documents-ressources/20260317_NIS_V2_ReCyF_v2.5.pdf).
- ANSSI, [Informations sur NIS2 et le ReCyF](https://cyber.gouv.fr/la-directive-nis-2/).
- Assemblée nationale, [Dossier législatif relatif à la transposition de NIS2](https://www.assemblee-nationale.fr/dyn/17/dossiers/transposition_directive_nis2_cybersecurite).
- CNIL, [Guide de la sécurité des données personnelles](https://www.cnil.fr/fr/guide-de-la-securite-des-donnees-personnelles).
- CNIL, [Gérer les habilitations](https://www.cnil.fr/fr/securite-gerer-les-habilitations).
- CNIL, [Notifier une violation de données personnelles](https://www.cnil.fr/fr/notifier-une-violation-de-donnees-personnelles).
- Cybermalveillance.gouv.fr, [Comment piloter sa cybersécurité ?](https://www.cybermalveillance.gouv.fr/tous-nos-contenus/bonnes-pratiques/gestion-cybersecurite-dirigeants).
- Cybermalveillance.gouv.fr, [Baromètre 2025 de la cybersécurité des entreprises](https://www.cybermalveillance.gouv.fr/tous-nos-contenus/actualites/barometre-2025-cybersecurite-entreprises).

## Décision de contrôle

**Les chapitres 1 à 9 sont cohérents comme manuscrit pédagogique de travail. Avant la mise en page, traiter la normalisation Markdown, compléter et dater les références, harmoniser les corrigés des chapitres 8 et 9, puis vérifier le volume par une maquette 9 pouces.**

Cet audit est ajouté séparément au dépôt. Aucun passage du manuscrit n’a été corrigé ou réécrit.


## Vérification de conformité au plan pédagogique détaillé

Cette vérification compare le contenu déjà rédigé au plan directeur et au plan détaillé du volume 1 ajoutés au dépôt le 30 novembre 2026.

### Conformité du parcours

Les chapitres 1 à 9 suivent la même progression que le plan : activité et dépendances, risques, actifs, inventaire, cartographie, responsabilités, appréciation des risques, priorisation et architecture cible. Le chapitre 6 traite effectivement comptes et prestataires en plus des rôles, alors que le nouveau plan détaillé intitule ce chapitre « Définir les rôles et les responsabilités ». Le contenu reste pertinent ; le titre devra être harmonisé si ce plan est validé.

Le chapitre 9 reste généralement au niveau de la conception et précise que les configurations techniques dépendent de l’environnement. Cela correspond à la séparation prévue avec les volumes ultérieurs sur le réseau et les systèmes. Lors de la relecture, conserver cette limite et déplacer toute procédure de configuration détaillée qui dépasserait le niveau conceptuel.

### Conformité de la méthode commune

Les neuf chapitres disposent d’objectifs, d’explications, d’exemples pédagogiques ou de scénarios, d’exercices, de questions de compréhension, de résumés et de cartes mentales. Ils correspondent donc globalement au cycle pédagogique défini.

La méthode commune devra toutefois être appliquée plus explicitement et de façon régulière à la rédaction des chapitres 10 à 12 : situation concrète d’ouverture, notions expliquées avant emploi, risque et objectif, méthode avec prérequis et limites, moyen de vérification, erreurs fréquentes, exercice, récapitulatif et contrôle des acquis. Les chapitres existants abordent plusieurs de ces éléments dans le texte, mais la structure n’est pas encore uniforme. Les chapitres 8 et 9 ne présentent pas de corrigé des questions, contrairement aux chapitres précédents.

### Réserves éditoriales

- La normalisation Markdown signalée dans cet audit reste nécessaire avant toute conversion fiable en livre.
- Le titre du chapitre 6 varie entre le plan détaillé et la table des matières/manuscrit ; décider du libellé définitif avant la passe éditoriale.
- Le contenu détaillé de chaque chapitre doit être contrôlé contre les acquis et la limite de périmètre écrits dans le plan, pas seulement contre son titre.
- Les six volumes sont un parcours proposé, explicitement non contraignant. Leur nombre doit rester à confirmer après estimation de la matière à traiter.

**Conclusion de conformité :** le plan du volume 1 est globalement conforme à la structure déjà rédigée des chapitres 1 à 9 et conserve le même ordre pédagogique. Les écarts actuels concernent surtout l’harmonisation du titre du chapitre 6, l’application plus régulière du cycle pédagogique, les corrigés des chapitres 8 et 9 et la mise en forme technique. Aucune modification des chapitres n’a été effectuée pendant cette vérification.


## Mise en œuvre des corrections éditoriales — 30 novembre 2026

À la suite de l’audit, les fichiers des chapitres 1 à 9 ont été normalisés pour le rendu Markdown : titres structurés, sections hiérarchisées et contenus tabulaires convertis en tableaux lisibles. Les cartes mentales intégrées sont conservées. Les intitulés des chapitres 3 à 9 ont été alignés sur le plan pédagogique détaillé.

Les chapitres 8 et 9 disposent désormais d’éléments de réponse aux questions de compréhension, cohérents avec le format des chapitres précédents. Ces réponses sont indicatives et doivent rester adaptées aux hypothèses des exercices.

Ces corrections portent sur la structure Markdown et les intitulés, sans réécriture du contenu pédagogique existant. Les seuls ajouts de contenu sont les réponses attendues des chapitres 8 et 9.

**Points encore ouverts :** rédaction des chapitres 10 à 12 et du projet final ; harmonisation et datation des références ; vérification de la longueur par une maquette 6 × 9 pouces ; relecture éditoriale complète après finalisation du volume.


## Avancement après rédaction des chapitres 10 à 12 — 30 novembre 2026

Les chapitres 10 à 12 et leurs cartes mentales sont maintenant présents dans le dépôt. Les fichiers comprennent objectifs, situation d’ouverture, démarche, précautions et limites, exemple, exercice, questions avec réponses attendues, récapitulatif et sources officielles.

Le contrôle éditorial et technique décrit dans le présent rapport portait initialement sur les chapitres 1 à 9. Les nouveaux chapitres n’ont pas encore reçu cette batterie de contrôle complète. Le projet final reste également à rédiger ; une relecture complète du volume et une vérification de la pagination 6 × 9 pouces seront à effectuer une fois ce projet terminé.
