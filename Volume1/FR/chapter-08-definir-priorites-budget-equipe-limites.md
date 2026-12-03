**Volume 1 — Évaluer et concevoir une infrastructure sécurisée**

# Chapitre 8 — Prioriser avec des moyens limités

## Objectifs du chapitre

À la fin de ce chapitre, vous saurez :
- transformer les risques recensés en actions concrètes ;
- distinguer une action urgente d’une action simplement utile ;
- tenir compte des dépendances, des compétences, du budget et du temps ;
- attribuer chaque action à une personne et suivre son résultat ;
- présenter à la direction les risques qui nécessitent une décision.

## 8.1 Pourquoi faut-il prioriser ?

Une PME ne peut généralement pas traiter toutes ses faiblesses en même temps. Le budget est limité, l’équipe informatique est souvent réduite et certaines actions nécessitent l’intervention d’un prestataire. La question n’est donc pas seulement : « Que faudrait-il améliorer ? », mais aussi : « Que faut-il traiter en premier pour réduire les risques qui menacent le plus l’activité ? »

Les chapitres précédents ont permis d’identifier les actifs essentiels, de cartographier leurs dépendances et d’évaluer les conséquences possibles d’un incident. Il faut maintenant convertir ces constats en décisions opérationnelles.

Cybermalveillance.gouv.fr recommande de prioriser les actions en tenant compte notamment de leur criticité, de leur coût et de leur efficacité. Cette approche aide à comparer les actions, mais elle ne fournit pas une formule universelle à appliquer mécaniquement à toutes les entreprises. Assistance aux victimes de cybermalveillance

Prioriser ne signifie pas ignorer les autres risques. Cela signifie organiser leur traitement dans un ordre compréhensible, avec un responsable, une échéance et une justification.

## 8.2 Repartir des risques documentés

Une action doit répondre à un problème identifié. Avant de la planifier, reliez-la à un risque et à une conséquence pour l’entreprise.

Par exemple :

| Risque observé | Conséquence possible | Exemple d’action |
| --- | --- | --- |
| Comptes administrateurs insuffisamment protégés | Prise de contrôle de services essentiels | Renforcer l’authentification et limiter les privilèges |
| Sauvegardes accessibles depuis le réseau courant | Destruction ou chiffrement simultané des données et des sauvegardes | Mettre en place une copie protégée et vérifier les restaurations |
| Service critique sans solution de secours | Arrêt prolongé de l’activité | Documenter la procédure de reprise et tester une solution de contournement |

Ces exemples ne remplacent pas l’analyse propre à l’entreprise. Une même mesure peut être prioritaire dans une PME et secondaire dans une autre, selon les services utilisés, les protections déjà en place et les conséquences d’un arrêt.

Évitez aussi de traiter toutes les actions comme si elles avaient le même statut. Une exigence réglementaire qui s’applique à l’entreprise doit être identifiée séparément d’une recommandation de sécurité ou d’une amélioration issue de l’analyse de risques. L’applicabilité dépend du contexte, des activités et des données traitées.

## 8.3 Examiner plusieurs critères

Pour comparer des actions, examinez ensemble plusieurs éléments. Aucun critère isolé ne suffit.

### Conséquences pour l’activité

Demandez ce qui pourrait être interrompu, perdu ou rendu indisponible si le risque se réalise : ventes, production, paie, facturation, service client, accès aux données ou obligations contractuelles.

Plus les conséquences sont fortes et difficiles à compenser, plus le risque mérite une attention rapide.

### Vraisemblance et exposition

Tenez compte des éléments connus : exposition à Internet, nombre de comptes concernés, accès à privilèges, historique d’incidents, protections manquantes et dépendance à un prestataire.

Ne présentez pas une estimation incertaine comme une certitude. Si l’entreprise manque d’informations, l’action prioritaire peut être de faire vérifier la situation ou de collecter les données manquantes.

### Efficacité attendue

Formulez le résultat recherché. « Améliorer la sécurité » est trop vague. « Activer une authentification renforcée pour les comptes d’administration » décrit une mesure vérifiable.

Vérifiez aussi que l’action réduit effectivement le risque considéré. Une mesure facile à mettre en place n’est pas nécessairement celle qui apporte le plus de protection.

### Dépendances

Certaines actions ne peuvent commencer qu’après d’autres travaux : inventorier les comptes avant de les supprimer, tester la compatibilité avant une mise à jour importante, ou identifier les services concernés avant de modifier une règle réseau.

Repérez ces dépendances pour éviter de planifier une action à une date irréaliste.

### Moyens nécessaires

Évaluez ce que l’action demande en budget, en temps, en compétences et en disponibilité des équipes. Distinguez les coûts connus des estimations à confirmer. Si un devis ou une expertise est nécessaire, inscrivez-le comme une étape du plan.

## 8.4 Utiliser des horizons de traitement

L’organisation proposée ici est un outil pédagogique, et non une classification officielle. Elle aide à rendre le plan lisible et doit être adaptée à la situation de la PME.

| Horizon de travail | Type de situation | Exemple de décision |
| --- | --- | --- |
| À traiter rapidement | Risque élevé, exposition importante ou protection de base absente | Réduire l’exposition et décider immédiatement des mesures temporaires |
| À planifier au prochain cycle | Action importante nécessitant préparation, coordination ou achat | Définir un responsable, vérifier les dépendances et obtenir les ressources |
| À programmer dans la feuille de route | Amélioration utile mais moins urgente ou dépendant d’un projet plus large | Fixer une période de réexamen et éviter qu’elle disparaisse du suivi |
| À instruire | Informations insuffisantes pour décider correctement | Commander une analyse, consulter le prestataire ou réaliser un test contrôlé |

Une mesure coûteuse ne doit pas être automatiquement repoussée si le risque qu’elle traite menace un service indispensable. Dans ce cas, la PME peut rechercher une réduction temporaire du risque, un accompagnement externe ou une décision explicite de la direction.

## 8.5 Commencer par les mesures de base sans en faire une checklist universelle

L’ANSSI met en avant des mesures préventives prioritaires telles que le renforcement de l’authentification, l’amélioration de la surveillance de sécurité, la sauvegarde hors ligne des données et applications critiques, l’identification des services numériques critiques et la préparation à la gestion de crise. MesServicesCyber

Ces mesures constituent des points de départ utiles. Elles ne signifient pas qu’une entreprise est sécurisée dès qu’elle les a cochées : leur mise en œuvre doit être adaptée à l’architecture réelle, testée et entretenue.

Le parcours Cyberdépart de l’ANSSI propose également des actions destinées aux structures qui ne disposent pas nécessairement d’une équipe spécialisée. Il peut aider une PME à commencer, tout en laissant place à une analyse plus adaptée à ses risques et à ses obligations. MesServicesCyber

## 8.6 Attribuer chaque action

Une action sans responsable risque de rester une intention. Pour chaque ligne du plan, identifiez :
- un pilote, chargé de faire avancer l’action et de rendre compte ;
- les intervenants, qui réalisent tout ou partie du travail ;
- un décideur, lorsqu’un arbitrage de budget, d’organisation ou de risque est nécessaire.
Dans une petite entreprise, une même personne peut remplir plusieurs rôles. Il reste utile de les nommer séparément dans le suivi afin de savoir qui exécute et qui décide.

Le responsable de l’action ne doit pas être supposé pouvoir engager seul l’entreprise. Si la mesure implique un coût, une interruption de service ou une acceptation temporaire du risque, la décision doit être prise au niveau approprié.

## 8.7 Définir une échéance et une preuve de résultat

Une échéance doit être réaliste et compréhensible. « Dès que possible » ne permet pas de suivre le travail. Utilisez une date ou une période, et indiquez ce qui pourrait la faire évoluer.

Définissez également la preuve qui montrera que l’action est terminée. Selon le cas, il peut s’agir d’un paramétrage documenté, d’un compte rendu de test, d’une procédure mise à jour, d’une restauration réussie ou d’une validation du prestataire.

Une action n’est pas achevée simplement parce qu’un achat a été effectué ou qu’une option a été activée. Il faut vérifier que la mesure fonctionne comme prévu.

## 8.8 Construire un registre de suivi

Le tableau suivant est un modèle de travail pédagogique, pas un formulaire officiel. Il peut être simplifié pour une petite équipe.

| Champ | Question à renseigner |
| --- | --- |
| Identifiant | Comment retrouver cette action ? |
| Risque traité | Quel risque et quelle conséquence métier sont concernés ? |
| Action | Quel changement concret doit être réalisé ? |
| Source ou statut | Exigence applicable, recommandation, décision interne ou mesure issue de l’analyse ? |
| Dépendances | Qu’est-ce qui doit être fait ou vérifié avant ? |
| Responsable | Qui pilote l’action ? Qui la réalise ? |
| Échéance | Quand le résultat est-il attendu ? |
| Ressources | Quel budget, temps ou savoir-faire faut-il prévoir ? |
| Résultat attendu | Quel état concret vise-t-on ? |
| Preuve | Comment vérifier que l’action fonctionne ? |
| État | À instruire, planifiée, en cours, bloquée ou terminée |
| Risque restant | Que reste-t-il à traiter après l’action ? |
| Décision | Une validation ou un arbitrage de la direction est-il nécessaire ? |

Les estimations financières doivent être identifiées comme telles tant qu’elles ne sont pas confirmées. Il vaut mieux noter « devis à obtenir » que d’inscrire un montant inventé.

## 8.9 Exemple fictif : Atelier Martin

Atelier Martin est une PME fictive de vingt salariés. Son activité dépend d’un logiciel de gestion, de la messagerie, des postes de travail et des données de production. L’entreprise dispose de peu de temps informatique interne.

L’analyse montre que plusieurs comptes disposent de privilèges étendus, que les sauvegardes n’ont pas été restaurées récemment et que personne n’a documenté la procédure à suivre si le logiciel de gestion devient indisponible.

La direction ne commence pas par acheter plusieurs outils sans vérifier les besoins. Elle organise les travaux ainsi :
1. Vérifier les comptes et les accès : identifier les comptes privilégiés, leur usage et leur protection.
2. Vérifier la capacité de restauration : choisir des données représentatives et tester leur restauration selon une procédure contrôlée.
3. Documenter le service critique : noter les contacts, les dépendances, les solutions temporaires et les décisions à prendre en cas d’arrêt.
4. Chiffrer les améliorations restantes : demander des propositions adaptées aux besoins confirmés, puis arbitrer selon le risque réduit et les moyens disponibles.
Ce scénario illustre une façon de séquencer les décisions. Il ne fixe ni budget, ni délai universel : ceux-ci doivent être établis à partir de la situation réelle de l’entreprise.

## 8.10 Faire remonter les décisions qui dépassent l’équipe technique

Certaines mesures ne peuvent pas être décidées uniquement par la personne chargée de l’informatique. C’est le cas lorsqu’il faut accepter temporairement un risque, arrêter un service, engager une dépense importante ou modifier une organisation métier.

La fiche de décision devrait exposer clairement :
- le service et les activités concernés ;
- les conséquences possibles ;
- les options étudiées ;
- les mesures temporaires possibles ;
- les ressources nécessaires ;
- le risque résiduel si l’action est différée ;
- la personne habilitée à décider.
Si la direction accepte de différer une action, consignez la décision, sa justification et la date de réexamen. Une acceptation temporaire n’est pas une suppression du risque.

## 8.11 Réexaminer le plan

Le plan doit évoluer lorsque l’entreprise change : nouveau logiciel, déménagement, arrivée d’un prestataire, modification des données traitées, incident ou évolution des obligations applicables.

À chaque revue, vérifiez :
- si le risque existe toujours ;
- si les conséquences ou les dépendances ont changé ;
- si l’action a produit le résultat attendu ;
- si des blocages nécessitent un arbitrage ;
- si le risque restant est acceptable pour la direction ;
- si l’échéance ou les ressources doivent être revues.
La CNIL recommande, dans le cadre de la sécurité des traitements de données personnelles, de piloter et superviser le plan de sécurité et d’allouer les ressources nécessaires. Ces recommandations concernent la protection des données personnelles ; elles ne constituent pas à elles seules un calendrier universel de revue pour toute l’infrastructure. CNIL

## À retenir

- Reliez chaque action à un risque et à une conséquence métier.
- Comparez les conséquences, l’efficacité attendue, les dépendances et les moyens nécessaires.
- Ne confondez pas exigence applicable, recommandation et choix interne.
- Attribuez un responsable, une échéance et une preuve de résultat.
- Faites décider la direction lorsqu’un arbitrage ou une acceptation de risque est nécessaire.
- Réexaminez le plan lorsque le contexte change.

## Exercice — Prioriser trois actions

Reprenez trois risques de l’exercice du chapitre 7. Pour chacun, renseignez :
1. le service ou l’actif concerné ;
2. la conséquence pour l’activité ;
3. l’action envisagée ;
4. les dépendances et informations manquantes ;
5. les compétences, le temps et le budget à confirmer ;
6. le responsable et le décideur ;
7. l’échéance proposée ;
8. la preuve qui permettra de vérifier le résultat ;
9. le risque restant si l’action est différée.
Classez ensuite les actions par horizon de traitement. Justifiez l’ordre retenu en quelques phrases. Si deux actions semblent équivalentes, indiquez quelle information permettrait de trancher.

## Questions de compréhension

1. Pourquoi le coût ne suffit-il pas à déterminer la priorité d’une action ?
2. Quelle différence faites-vous entre une action « à instruire » et une action « planifiée » ?
3. Pourquoi faut-il préciser une preuve de résultat ?
4. Qui doit décider si l’entreprise accepte temporairement un risque important ?
5. Pourquoi les mesures de base de l’ANSSI ne remplacent-elles pas l’analyse de la PME ?

## Réponses attendues

1. Le coût ne suffit pas : il faut aussi considérer les conséquences métier, l’exposition, l’efficacité attendue, les dépendances, les ressources et les obligations applicables.
2. « À instruire » signifie que des informations manquent encore pour choisir ou définir l’action. « Planifiée » signifie que l’action est définie, attribuée et programmée, même si elle n’a pas encore commencé.
3. Une preuve permet de vérifier que l’action a été réalisée et qu’elle produit l’effet attendu, par exemple un compte rendu de test, une configuration contrôlée ou une restauration réussie.
4. La direction ou la personne disposant de la délégation et de l’autorité nécessaires doit décider, après avoir reçu une description des conséquences, options et risques restants.
5. Les mesures de base donnent des points de départ ; elles ne démontrent pas à elles seules que les risques propres à l’entreprise sont maîtrisés. Il faut les adapter, les vérifier et les maintenir.

## Sources et repères

- Cybermalveillance.gouv.fr, **Comment piloter sa cybersécurité ?**, [guide pour les dirigeants](https://www.cybermalveillance.gouv.fr/tous-nos-contenus/bonnes-pratiques/gestion-cybersecurite-dirigeants), pour l’organisation et la priorisation des actions.
- ANSSI, **Mesures Cyber Préventives Prioritaires**, [ressource officielle MesServicesCyber](https://messervices.cyber.gouv.fr/guides/les-mesures-cyber-preventives-prioritaires). Ces mesures constituent des repères de prévention et ne remplacent pas l’analyse du contexte de l’entreprise.
- ANSSI, **Cyberdépart**, [parcours officiel](https://messervices.cyber.gouv.fr/cyberdepart), pour des premières mesures de sécurisation.
- CNIL, **Guide de la sécurité des données personnelles**, édition 2024, [guide officiel](https://www.cnil.fr/fr/guide-de-la-securite-des-donnees-personnelles). Sa portée concerne la sécurité des traitements de données personnelles.
- Les horizons, catégories de statut et tableaux de priorisation de ce chapitre sont des outils éditoriaux ; ils ne constituent ni un barème ANSSI ni une méthode de scoring normative.

Documents consultés le 30 novembre 2026 ; revalider les pages et le cadre applicable avant publication.
## Carte mentale — Chapitre 8

![Carte mentale du chapitre 8](mindmaps/chapter-08-prioriser-actions.png)
