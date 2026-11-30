# Chapitre 11 — Construire et piloter une feuille de route

## Objectifs du chapitre

À la fin de ce chapitre, vous saurez :

- transformer les actions prioritaires en un plan de travail ordonné ;
- décrire, pour chaque action, un résultat attendu, un responsable, une échéance et une preuve ;
- repérer les dépendances et les contraintes de ressources ;
- organiser les décisions et les revues de suivi ;
- ajuster la feuille de route lorsque le contexte ou les risques évoluent.

## 11.1 Situation de départ : des priorités, mais pas encore de plan

La PME fictive Atelier Martin a identifié plusieurs sujets : revoir les accès d’administration, tester la restauration des sauvegardes et mettre à jour la cartographie de son logiciel métier. La direction est d’accord sur leur importance, mais l’équipe ne sait pas par quoi commencer. Le prestataire a besoin d’informations avant de chiffrer certains travaux, et l’entreprise ne peut pas interrompre son activité à n’importe quel moment.

Une liste de bonnes intentions ne suffit donc pas. Une feuille de route doit rendre visible ce qui sera fait, pourquoi, par qui, dans quel ordre et comment le résultat sera vérifié.

Le chapitre précédent a expliqué comment conserver les informations et les décisions. Vous allez maintenant relier le plan d’action à ces documents.

## 11.2 Une feuille de route est un outil de pilotage

Une feuille de route traduit des décisions en actions organisées dans le temps. Elle relie chaque action à un risque, un écart ou un objectif identifié. Elle permet à la direction et à l’équipe technique de discuter du travail à engager avec une compréhension commune.

Elle n’est pas une garantie que tous les risques seront supprimés. Certains restent présents après une action, certains choix dépendent d’un fournisseur ou d’une compatibilité à confirmer, et de nouveaux besoins peuvent apparaître.

L’ANSSI décrit des démarches de structuration des mesures et de plan d’amélioration. Le niveau d’organisation doit être adapté à l’entreprise. Les référentiels réglementaires ne doivent pas être transformés en obligations universelles : la PME doit déterminer les textes, contrats et exigences qui lui sont effectivement applicables.

## 11.3 Décrire chaque action de façon vérifiable

Une action doit être assez précise pour que deux personnes comprennent le résultat attendu de la même façon. « Renforcer les sauvegardes » est une intention, pas encore une action pilotable.

On peut la préciser ainsi : « Sélectionner avec le responsable métier un jeu de données représentatif, réaliser une restauration dans un environnement adapté, vérifier avec le responsable que les fichiers restaurés sont exploitables, puis consigner le résultat et les limites du test. »

Pour chaque action, décrivez :

| Élément | Question de travail |
| --- | --- |
| Objectif | Quel résultat concret cherche-t-on à obtenir ? |
| Risque ou écart | À quel constat l’action répond-elle ? |
| Périmètre | Quels services, données, personnes ou équipements sont concernés ? |
| Responsable | Qui pilote l’action et qui doit la réaliser ? |
| Décision requise | Qui valide un coût, une interruption ou un risque résiduel ? |
| Dépendances | Quelles informations, validations ou actions doivent précéder le travail ? |
| Ressources | Quel temps, budget, compétence ou accompagnement faut-il prévoir ? |
| Échéance | À quelle date ou période l’action est-elle visée ? |
| Preuve | Quel élément démontrera que le résultat a été obtenu et vérifié ? |
| Limite ou risque restant | Qu’est-ce qui ne sera pas couvert par l’action ? |

Ces champs sont un modèle de travail proposé dans ce livre, pas un formulaire officiel. Une petite entreprise peut utiliser une feuille de calcul, un outil de tickets ou un tableau simple si l’information reste accessible et maintenue.

## 11.4 Organiser l’ordre et les dépendances

L’ordre des actions doit tenir compte des dépendances réelles. Par exemple :

- il faut identifier les comptes avant de décider lesquels peuvent être désactivés ;
- il faut connaître les services utilisés avant de supprimer une règle d’accès ;
- il faut vérifier les compatibilités et les possibilités de retour arrière avant une mise à jour importante ;
- il faut déterminer les données prioritaires avant de choisir un test de restauration ;
- il faut recueillir les informations du prestataire avant de planifier une modification qu’il réalise.

Une action peut avoir un résultat immédiat et une étape d’investigation préalable. Dans ce cas, inscrivez les deux. « Demander au prestataire une liste des comptes d’administration » peut être une première tâche distincte de « désactiver les comptes confirmés comme inutiles après validation ». Cette séparation rend le plan plus honnête et réduit le risque de changement mal préparé.

Ne créez pas de précision artificielle. Si une durée, un coût ou un délai n’est pas connu, inscrivez « à estimer » et planifiez la manière de le déterminer.

## 11.5 Construire un calendrier réaliste

Un calendrier réaliste reflète la capacité de l’entreprise, et pas seulement l’importance des actions. Pour le préparer :

1. repérez les actions à mener sans délai ou les mesures temporaires nécessaires ;
2. identifiez les actions qui exigent d’abord une vérification ou un devis ;
3. notez les périodes où un changement est possible sans perturber l’activité ;
4. vérifiez les disponibilités des personnes, prestataires et fournisseurs ;
5. regroupez les tâches compatibles sans rendre leur suivi opaque ;
6. fixez des dates que la direction et les responsables peuvent réexaminer.

Les catégories telles que « immédiat », « prochain cycle » ou « moyen terme » peuvent aider à organiser une discussion. Elles sont des repères pédagogiques, pas des délais prescrits par l’ANSSI ou une norme. Le délai doit dépendre du risque, des contraintes opérationnelles, des obligations réellement applicables et des ressources disponibles.

Si une action ne peut pas être réalisée rapidement, examinez les mesures temporaires possibles et faites remonter la décision à la personne compétente. Une mesure temporaire doit avoir un responsable, une limite et une date de réexamen ; elle ne doit pas devenir une exception oubliée.

## 11.6 Attribuer le travail et la décision

Dans une petite équipe, une même personne peut piloter une action, la réaliser et rendre compte de son résultat. La feuille de route doit néanmoins préciser qui fait quoi, pour éviter que chacun pense qu’une autre personne s’en charge.

Pour une action impliquant un prestataire, indiquez :

- l’interlocuteur interne qui formule et valide le besoin ;
- le travail confié au prestataire ;
- les informations et accès nécessaires ;
- la validation du changement et son test ;
- la personne qui met à jour les documents internes ;
- la personne qui accepte ou signale le risque restant.

Le prestataire peut mettre en œuvre une tâche, mais l’entreprise conserve les décisions qui relèvent de sa gouvernance et de son activité. Les responsabilités précises dépendent des contrats et de la situation juridique.

## 11.7 Prévoir des preuves et un suivi utile

Une preuve de réalisation aide à distinguer une tâche déclarée terminée d’un résultat effectivement vérifié. Elle doit être proportionnée à l’action : compte rendu, capture de configuration expurgée, ticket clos avec validation, procès-verbal de test ou procédure actualisée.

La preuve doit éviter d’exposer des secrets ou des données personnelles inutiles. Une capture d’écran contenant un mot de passe ou des données client ne constitue pas une bonne preuve à conserver dans un tableau largement partagé.

Lors d’un point de suivi, examinez :

- le résultat obtenu depuis la dernière revue ;
- les blocages et décisions attendues ;
- les changements de périmètre ;
- les dépendances qui ont évolué ;
- la preuve disponible et ce qu’elle démontre réellement ;
- le risque restant et son responsable ;
- les dates ou ressources à revoir.

Choisissez une fréquence adaptée aux décisions et aux actions en cours. L’important est que les actions prioritaires soient revues assez souvent pour qu’un blocage ou un changement ne reste pas invisible. Ne présentez pas une périodicité choisie pour l’exercice comme une obligation réglementaire.

## 11.8 Exemple pédagogique : planifier les actions d’Atelier Martin

La direction demande d’abord au prestataire la liste des comptes d’administration et l’état des sauvegardes. Ces demandes sont inscrites comme tâches d’investigation, avec un responsable interne et une date convenue.

Après examen, l’entreprise confirme les comptes nécessaires, planifie une revue des accès avec les responsables concernés, puis organise un test de restauration de fichiers. Elle attend le résultat de ce test avant de décider si une évolution de l’architecture de sauvegarde est nécessaire.

La mise à jour de la cartographie suit ces vérifications. Elle est confiée à la personne qui connaît les dépendances, puis relue par le prestataire. Chaque action possède une preuve et indique les éléments qui restent à confirmer.

Ce séquencement ne constitue pas un calendrier universel. Dans une autre entreprise, un accès externe exposé ou une sauvegarde manifestement inutilisable pourrait justifier une priorité différente.

## 11.9 Erreurs fréquentes

- Transformer le plan en liste d’achats sans relier les outils aux risques.
- Choisir des échéances sans consulter les personnes qui effectueront le travail.
- Oublier les tâches de vérification et les dépendances.
- Déclarer une action terminée dès qu’un produit a été acheté ou installé.
- Confondre « en cours », « bloquée » et « terminée ».
- Garder une action différée sans décision, responsable ni date de réexamen.
- Utiliser un indicateur chiffré sans définition ni preuve de mesure.
- Modifier le système sans mettre à jour les documents correspondants.

## Exercice — Construire la feuille de route de la PME fictive

Reprenez les risques et priorités établis dans les chapitres 7 et 8. Choisissez cinq actions et complétez pour chacune :

1. le risque ou l’écart traité ;
2. le résultat attendu ;
3. le périmètre concerné ;
4. la personne qui pilote, les intervenants et le décideur ;
5. les dépendances ou vérifications préalables ;
6. les ressources à prévoir ou à estimer ;
7. l’échéance proposée et sa justification ;
8. la preuve qui permettra de vérifier le résultat ;
9. le risque restant après l’action ;
10. la date ou l’événement de réexamen.

Organisez les actions dans un ordre cohérent. Signalez celles qui sont bloquées par une information manquante et planifiez l’obtention de cette information. Expliquez à la direction pourquoi vous avez retenu cet ordre.

## Questions de compréhension

1. Pourquoi « renforcer la sécurité » n’est-il pas une description suffisante d’une action ?
2. Que faire si le coût ou la durée d’une action ne sont pas connus ?
3. Pourquoi peut-il être utile de séparer une investigation de la mise en œuvre technique ?
4. Quel rôle joue la preuve de réalisation ?
5. Pourquoi une action différée doit-elle être réexaminée ?

## Réponses attendues

1. Parce que le résultat n’est pas assez précis pour attribuer le travail ni vérifier qu’il est terminé.
2. L’indiquer comme une estimation à obtenir et créer une tâche qui permettra de confirmer le coût ou la durée.
3. Pour éviter d’agir sur la base d’une supposition et pour vérifier le périmètre, les comptes, les dépendances ou les effets avant le changement.
4. Elle permet de vérifier ce qui a été fait et ce que le test ou le contrôle démontre, dans les limites de son périmètre.
5. Parce que le contexte, le risque, les dépendances ou les ressources peuvent évoluer ; la décision doit rester visible et ne pas devenir un oubli permanent.

## À retenir

- Une feuille de route relie les risques et écarts à des actions ordonnées.
- Décrivez chaque action par son résultat attendu, son responsable, ses dépendances, son échéance et sa preuve.
- Une investigation peut être une étape nécessaire avant une modification technique.
- Le calendrier doit refléter les risques et les moyens réellement disponibles.
- Une preuve montre un résultat dans un périmètre donné, pas une sécurité absolue.
- Les actions différées et les risques restants doivent avoir un décideur et une date de réexamen.

## Sources et repères

- ANSSI, [Structurer ses mesures de sécurité](https://cyber.gouv.fr/securisation/gestion-de-crise/anticiper-gerer-une-crise-cyber/structurer-ses-mesures-de-securite/).
- Cybermalveillance.gouv.fr, [Comment piloter sa cybersécurité ?](https://www.cybermalveillance.gouv.fr/tous-nos-contenus/bonnes-pratiques/gestion-cybersecurite-dirigeants), mise à jour le 5 octobre 2026.
- ANSSI, [ReCyF v2.5, document de travail du 17 mars 2026](https://messervices.cyber.gouv.fr/documents-ressources/20260317_NIS_V2_ReCyF_v2.5.pdf) ; vérifier le statut et le champ d’application avant d’en tirer une obligation.

## Carte mentale — Chapitre 11

![Carte mentale du chapitre 11](mindmaps/chapter-11-feuille-route.svg)
