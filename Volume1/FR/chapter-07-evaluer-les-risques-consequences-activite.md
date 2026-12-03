**Volume 1 — Évaluer et concevoir une infrastructure sécurisée**

# Chapitre 7 — Apprécier la criticité et les risques

## Objectifs du chapitre

À la fin de ce chapitre, vous saurez :
- partir d’une activité métier pour décrire un événement redouté ;
- distinguer les conséquences d’un événement de ses causes possibles ;
- examiner les impacts sur l’activité, les clients, les données et les finances ;
- exprimer les incertitudes sans fabriquer de probabilité ou de score ;
- comprendre la différence entre une première appréciation qualitative et une analyse formelle telle qu’EBIOS Risk Manager.

## 7.1 Partir de l’activité, pas de la menace

Après l’inventaire et la cartographie, nous savons mieux quelles activités dépendent de quels services numériques. La prochaine question est : quelles conséquences l’entreprise subirait-elle si un de ces services ne fonctionnait plus, si des informations étaient modifiées ou si elles devenaient accessibles à la mauvaise personne ?

Commencer par l’activité aide à éviter une erreur fréquente : établir une longue liste de menaces sans savoir pourquoi elles sont importantes pour l’entreprise.

L’ANSSI recommande avec la méthode EBIOS Risk Manager de commencer par cadrer l’étude, identifier les missions et les valeurs métier à protéger, puis décrire les événements redoutés et estimer la gravité de leurs conséquences. Les scénarios de menace sont étudiés ensuite. 

Dans ce chapitre, nous allons préparer cette réflexion. L’exercice proposé est une appréciation qualitative pédagogique. Il ne constitue pas une analyse complète EBIOS Risk Manager.

## 7.2 Qu’est-ce qu’un événement redouté ?

Un événement redouté décrit ce qui pourrait arriver à une activité, à un service ou à une information et compromettre son fonctionnement ou sa valeur pour l’entreprise.

Exemples :
- les salariés ne peuvent plus consulter le planning des interventions ;
- les commandes reçues sont perdues ou deviennent inaccessibles ;
- des coordonnées bancaires de fournisseur sont modifiées sans autorisation ;
- des données clients sont communiquées à une personne qui ne devrait pas y accéder ;
- l’entreprise ne peut plus produire ses factures pendant une période importante.
Un événement redouté n’est pas encore une cause. « Le logiciel métier est indisponible » décrit ce qui se passe pour le service. « Un compte a été compromis » est une cause ou un événement technique possible. « Un salarié a supprimé le mauvais dossier » décrit un autre chemin possible vers une perte de données.

Cette distinction permettra, plus tard, de relier un impact métier à plusieurs causes ou scénarios sans confondre le problème et son origine.

## 7.3 Examiner les impacts de plusieurs points de vue

Un même événement peut avoir plusieurs conséquences. Il est utile de les examiner séparément, puis de les discuter avec les personnes qui connaissent l’activité.
Continuité de l’activité
- Quelles tâches seraient interrompues ou ralenties ?
- Les salariés pourraient-ils travailler temporairement autrement ?
- Combien de temps l’entreprise pourrait-elle maintenir une procédure de secours ?
- Quelles tâches dépendraient directement du service indisponible ?
Clients et partenaires
- Des clients attendraient-ils une réponse ou une livraison ?
- Des commandes, rendez-vous ou interventions seraient-ils retardés ?
- Un fournisseur ou partenaire dépend-il de l’information concernée ?
- Faudrait-il avertir certaines personnes ?
Finances et ressources
- Des ventes, paiements ou factures pourraient-ils être retardés ?
- Faudrait-il mobiliser des salariés ou prestataires pour rétablir le service ?
- Des frais de remplacement, d’enquête ou de reconstitution pourraient-ils apparaître ?
N’inventez pas un montant financier si vous n’avez pas de données. Vous pouvez noter les coûts connus, demander une estimation aux personnes concernées ou marquer la valeur « à déterminer ».
Informations et données personnelles
- Des informations pourraient-elles être perdues, divulguées ou modifiées ?
- L’entreprise pourrait-elle les reconstruire ?
- Des données concernant des personnes seraient-elles touchées ?
- Un traitement ou une obligation spécifique doit-il être examiné ?
La CNIL distingue les atteintes à la confidentialité, à l’intégrité et à la disponibilité des données personnelles. Elle recommande d’évaluer les conséquences et la vraisemblance dans le contexte du traitement concerné. Une analyse d’impact relative à la protection des données (AIPD) peut être obligatoire pour certains traitements présentant un risque élevé pour les droits et libertés des personnes ; ce n’est pas une méthode générale obligatoire pour tous les risques d’infrastructure. 
Confiance et réputation
- L’événement pourrait-il réduire la confiance des clients ou des salariés ?
- La réputation de l’entreprise pourrait-elle être affectée ?
- Les conséquences seraient-elles limitées à une situation précise ou durables ?
Ne concluez pas automatiquement qu’un incident entraîne une perte de clients ou une crise médiatique. Notez les hypothèses et identifiez les personnes capables de les vérifier.
Obligations et contrats
- Des données personnelles sont-elles concernées ?
- Un contrat prévoit-il une obligation d’information ou un délai de notification ?
- Une réglementation sectorielle particulière s’applique-t-elle à cette activité ?
Ces questions doivent être examinées dans le cadre correspondant. La présence d’un incident ne suffit pas à déterminer automatiquement quelle obligation s’applique.

## 7.4 Décrire les impacts avec des faits et des hypothèses visibles

Une appréciation utile sépare :
- le fait confirmé : le service est utilisé chaque jour pour planifier les interventions ;
- l’information à vérifier : aucune procédure manuelle de remplacement n’a encore été identifiée ;
- l’hypothèse : une interruption pourrait retarder les rendez-vous ;
- la conséquence à évaluer : combien d’interventions seraient affectées et pendant combien de temps ?
Cette séparation évite de transformer une impression en certitude. Elle facilite aussi les échanges entre la direction, les métiers et l’équipe technique.

## 7.5 Évaluer la gravité de manière contextualisée

La gravité désigne l’importance des conséquences possibles pour l’activité ou les personnes touchées.

Il n’existe pas une échelle universelle adaptée à chaque entreprise et à chaque service. Une PME peut définir des niveaux descriptifs pour faciliter les discussions, à condition d’expliquer leur sens et de les utiliser de façon cohérente.

Exemple d’échelle pédagogique :

| Niveau descriptif | Exemple d’interprétation à adapter |
| --- | --- |
| Limité | L’activité continue avec une gêne locale et une solution de remplacement simple |
| Important | Une équipe ou un service connaît un ralentissement notable ; une intervention est nécessaire |
| Majeur | Une activité importante est interrompue, des clients sont touchés ou la reprise demande une coordination particulière |
| Critique | Plusieurs activités essentielles sont interrompues ou les conséquences menacent sérieusement la capacité de l’entreprise à fonctionner |

Cette échelle n’est pas une échelle officielle ANSSI, CNIL ou EBIOS RM. C’est un support de discussion. L’entreprise doit adapter ses descriptions à ses activités et éviter d’attribuer le même sens à « majeur » ou « critique » sans explication.

EBIOS Risk Manager prévoit de définir le cadre de l’étude, les valeurs métier, les événements redoutés et une échelle de gravité adaptée au contexte. Il s’agit d’une méthode structurée, collaborative et composée de cinq ateliers ; notre tableau simplifié ne permet pas de déclarer qu’une analyse EBIOS complète a été réalisée. 

## 7.6 Distinguer gravité et vraisemblance

La gravité concerne les conséquences si l’événement se produit.

La vraisemblance concerne la possibilité que le scénario se réalise dans le contexte étudié, compte tenu des informations disponibles.

Ces deux notions ne doivent pas être fusionnées trop tôt. Un événement très grave peut être peu vraisemblable selon les éléments connus ; un événement plus courant peut produire un impact limité. L’entreprise doit toutefois éviter de déclarer un scénario « impossible » simplement parce qu’aucun incident semblable n’a encore été observé.

La CNIL recommande, pour son analyse des risques relative aux données personnelles, d’évaluer la gravité et la vraisemblance en tenant compte du contexte et d’ajuster les échelles pendant l’analyse si nécessaire. Cette recommandation concerne les risques liés aux traitements de données personnelles ; elle ne fournit pas à elle seule une cotation universelle des risques d’infrastructure. 

Dans cet ouvrage, nous n’attribuons pas de probabilité numérique sans méthode et données adaptées. Si les faits manquent, consignez l’incertitude plutôt que de lui donner une fausse précision.

## 7.7 Une première appréciation qualitative pour préparer la décision

Pour une PME qui débute, une première fiche par activité peut servir à rassembler les informations avant de choisir une méthode plus formelle.

| Élément | Question de travail |
| --- | --- |
| Activité | Quelle activité doit être protégée ? |
| Service numérique | Quels outils soutiennent cette activité ? |
| Événement redouté | Qu’est-ce qui pourrait empêcher l’activité de fonctionner ou compromettre les informations ? |
| Conséquences métier | Qui serait touché et comment ? |
| Mesures déjà en place | Quelles protections ou solutions de secours sont confirmées ? |
| Inconnues | Quelles informations manquent ? |
| Gravité descriptive | Quelle échelle locale permet de décrire les conséquences ? |
| Vraisemblance | Quels éléments permettent d’apprécier le scénario, et quelles incertitudes restent ? |
| Décision à prendre | Qui doit décider de la suite ? |

Cette fiche est un outil éditorial d’aide à la discussion, non une méthode normative. Elle ne doit pas recevoir un score calculé à partir de valeurs inventées.

## 7.8 Quand envisager une analyse formelle ?

Une réflexion qualitative peut aider à repérer les activités sensibles et les informations manquantes. Une analyse plus formelle peut être nécessaire lorsque :
- l’entreprise doit arbitrer des mesures de sécurité importantes ;
- plusieurs systèmes et fournisseurs sont interdépendants ;
- l’activité est soumise à des exigences réglementaires ou sectorielles ;
- le projet transforme fortement l’infrastructure ;
- les conséquences potentielles touchent fortement les clients, les salariés ou la continuité de l’entreprise ;
- la direction doit accepter formellement un risque résiduel.
L’ANSSI présente EBIOS Risk Manager comme sa méthode de référence pour apprécier et traiter le risque numérique. La méthode s’applique aux organisations publiques et privées, quelle que soit leur taille, et articule un socle de sécurité avec l’étude de scénarios. Elle comprend cinq ateliers allant du cadrage et du socle de sécurité au traitement du risque. 

Une petite entreprise peut être concernée par l’analyse des risques sans devoir appliquer mécaniquement les cinq ateliers dans leur intégralité à chaque question. Le choix du niveau d’étude doit être adapté à l’objectif, aux enjeux, aux compétences disponibles et aux obligations applicables. Si l’entreprise affirme avoir réalisé une analyse EBIOS RM, elle doit suivre la méthode et ses livrables, pas seulement reprendre quelques mots de vocabulaire.

## 7.9 Le rôle de la direction et des métiers

L’analyse ne peut pas reposer uniquement sur l’informaticien. Celui-ci connaît les composants et les configurations, mais les personnes qui réalisent le travail quotidien connaissent les conséquences opérationnelles.

Pour décrire un événement redouté, il peut être nécessaire de réunir :
- un représentant de la direction ou une personne ayant le pouvoir de décider ;
- un responsable métier ;
- la personne qui gère l’informatique ou le prestataire ;
- selon le sujet, un interlocuteur juridique ou chargé de la protection des données.
L’ANSSI inclut la direction, les métiers et les responsables informatiques parmi les participants types des ateliers EBIOS RM. L’objectif est de construire une compréhension partagée des risques et des choix de traitement. 

## 7.10 Exemple pédagogique : indisponibilité du logiciel de gestion

Reprenons l’exemple fictif d’Atelier Martin. Le logiciel de gestion contient les plannings et les dossiers d’intervention. Les techniciens le consultent avant leurs déplacements.
Activité concernée
Planifier et réaliser les interventions chez les clients.
Événement redouté
Les utilisateurs ne peuvent plus consulter le planning et les informations nécessaires aux interventions.
Conséquences à examiner
- Les rendez-vous pourraient être retardés ou mal préparés.
- Les techniciens pourraient manquer des informations sur les demandes.
- L’accueil pourrait devoir contacter les clients pour confirmer les horaires.
- Les comptes rendus pourraient être saisis plus tard, si une procédure temporaire existe.
- La facturation pourrait être retardée si les informations d’intervention ne sont pas disponibles.
Informations confirmées ou à vérifier

| Élément | État |
| --- | --- |
| Les techniciens consultent le logiciel avant leurs déplacements | Confirmé dans l’exemple |
| Une copie locale du planning existe | À vérifier |
| Le fournisseur fournit un numéro d’assistance en cas de panne | À vérifier |
| Les interventions peuvent être notées sur un support temporaire | À discuter avec l’équipe |
| La durée maximale acceptable d’interruption est connue | À déterminer avec la direction et le métier |

À ce stade, nous ne déclarons pas que le risque est « élevé » ou « faible ». Il manque des informations sur la durée d’interruption, les solutions de secours, les engagements du fournisseur et l’impact réel sur les clients.

## 7.11 Exercice — Décrire un événement redouté

Choisissez une activité de votre entreprise ou utilisez l’exemple fictif du logiciel de gestion.

| Élément | Réponse |
| --- | --- |
| Activité métier concernée |  |
| Service ou actif dont elle dépend |  |
| Événement redouté |  |
| Conséquences possibles pour les salariés |  |
| Conséquences possibles pour les clients ou partenaires |  |
| Conséquences possibles sur les données |  |
| Conséquences financières ou opérationnelles connues |  |
| Mesures ou solutions de secours confirmées |  |
| Informations manquantes |  |
| Personnes à consulter |  |

Ensuite, discutez de la gravité à l’aide d’une échelle descriptive définie pour votre contexte. N’attribuez pas de pourcentage de probabilité si vous ne disposez ni d’une méthode ni de données pertinentes.

## 7.12 Résumé du chapitre

- Évaluer les risques selon les conséquences commence par comprendre l’activité métier.
- Un événement redouté décrit ce qui pourrait arriver à l’activité ou aux informations ; il ne décrit pas nécessairement sa cause.
- Les conséquences peuvent toucher la continuité, les clients, les finances, les données, la confiance ou les obligations.
- La gravité et la vraisemblance sont deux notions distinctes.
- Les échelles doivent être expliquées et adaptées au contexte ; une échelle pédagogique ne doit pas être présentée comme une norme.
- Une première fiche qualitative aide à structurer la réflexion, mais ne constitue pas une analyse formelle EBIOS RM.
- EBIOS Risk Manager est la méthode de référence publiée par l’ANSSI pour apprécier et traiter les risques numériques.
- Les personnes métier et la direction doivent participer aux décisions, avec l’appui technique de l’informatique ou du prestataire.

## Vérification des acquis

1. Quelle différence y a-t-il entre un événement redouté et sa cause technique ?
2. Pourquoi faut-il distinguer la gravité de la vraisemblance ?
3. Une échelle qualitative créée pour une PME devient-elle une échelle officielle ?
4. Une fiche d’appréciation simplifiée suffit-elle pour affirmer qu’une analyse EBIOS RM a été menée ?
5. Pourquoi les responsables métier doivent-ils participer à l’analyse ?
6. Que faut-il faire lorsque des informations nécessaires à l’évaluation manquent ?

## Réponses attendues

1. L’événement redouté décrit l’effet sur l’activité ou les informations ; la cause explique comment cet effet pourrait se produire.
2. Parce qu’un scénario peut avoir des conséquences graves sans être estimé très vraisemblable, et inversement.
3. Non. Elle doit être présentée comme une échelle locale adaptée à un usage donné.
4. Non. EBIOS RM est une méthode structurée en cinq ateliers ; une fiche simplifiée n’en remplace pas le processus.
5. Ils connaissent les effets réels d’une interruption sur le travail, les clients et les services fournis.
6. Les consigner comme inconnues et identifier qui peut les vérifier avant de prendre une décision.

## Sources du chapitre

- ANSSI, **EBIOS Risk Manager**, [présentation de la méthode](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/). Le chapitre propose un premier atelier qualitatif et ne prétend pas appliquer la méthode complète.
- ANSSI, **Référentiel Cyber France (ReCyF), version 2.5 du 17 mars 2026**, [document de travail](https://messervices.cyber.gouv.fr/documents-ressources/20260317_NIS_V2_ReCyF_v2.5.pdf). Cette référence ne constitue pas une méthode universelle de cotation et n’est pas une obligation générale pour toutes les PME.
- CNIL, **Guide de la sécurité des données personnelles**, édition 2024, [guide officiel](https://www.cnil.fr/fr/guide-de-la-securite-des-donnees-personnelles). Les exigences d’analyse de risque évoquées à son propos concernent les traitements de données personnelles et leur contexte.

Documents consultés le 30 novembre 2026. Les catégories et exemples d’analyse du chapitre sont des supports pédagogiques, pas une échelle normative.
## Carte mentale — Chapitre 7

![Carte mentale du chapitre 7](mindmaps/chapter-07-evaluation-risques.png)
