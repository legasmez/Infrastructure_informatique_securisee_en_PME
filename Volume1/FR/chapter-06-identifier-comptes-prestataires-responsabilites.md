**Volume 1 — Évaluer et concevoir une infrastructure sécurisée**

# Chapitre 6 — Définir les rôles et les responsabilités

## Objectifs du chapitre

À la fin de ce chapitre, vous saurez :
- distinguer les principaux types de comptes utilisés dans une PME ;
- identifier qui utilise, administre ou valide les accès ;
- recenser les services et les accès confiés à des prestataires ;
- clarifier les responsabilités métier, techniques et contractuelles ;
- suivre les changements de rôle, les arrivées et les départs ;
- repérer les situations où un compte partagé ou un accès prestataire doit être examiné.
Ce chapitre donne une méthode d’organisation. Il ne constitue pas un avis juridique et ne transfère pas les obligations de l’entreprise à son prestataire.

## 6.1 Pourquoi identifier les comptes et les responsables ?

Les chapitres précédents ont permis de recenser les activités, les actifs et certaines dépendances. Il faut maintenant répondre à des questions complémentaires :
- Qui utilise chaque service ?
- Qui peut modifier sa configuration ?
- Qui autorise les accès ?
- Qui intervient si le service tombe en panne ou si un incident survient ?
- Qui est responsable de vérifier que les accès restent nécessaires ?
Sans réponses claires, une entreprise peut conserver des comptes inutilisés, ne pas savoir qui détient un accès administrateur ou découvrir trop tard qu’un ancien prestataire peut encore se connecter.

L’identification des comptes et des responsabilités ne consiste pas seulement à établir une liste de noms. Elle sert à relier les accès aux besoins métier et à faire apparaître les décisions qui doivent être prises.

## 6.2 Les principales catégories de comptes

Un compte est une identité numérique utilisée pour accéder à un appareil, une application, un service ou une ressource. Les comptes ne donnent pas tous les mêmes droits.

### Compte utilisateur individuel

Il est associé à une personne. Il permet de reconnaître l’utilisateur et de définir ses accès.

La CNIL recommande que chaque utilisateur dispose d’un identifiant qui lui est propre. Cela facilite la maîtrise des accès et l’attribution des actions. La CNIL déconseille les comptes partagés entre plusieurs personnes, sauf exception encadrée et tracée. 

### Compte d’administration

Il permet d’effectuer des opérations qui modifient le fonctionnement ou la configuration d’un système : gérer des utilisateurs, installer un logiciel, changer des paramètres ou administrer un serveur.

Ces comptes doivent être recensés séparément des comptes d’usage courant, car leurs droits peuvent avoir des conséquences plus importantes. Le ReCyF prévoit des mesures relatives aux comptes d’administration pour les entités auxquelles il s’applique. Le référentiel est actuellement publié comme document de travail ; ces mesures ne doivent donc pas être présentées comme des obligations générales pour toutes les PME. 

### Compte de service

Il est utilisé par une application ou un processus automatique plutôt que par une personne qui se connecte manuellement.

Exemple : une application peut utiliser un compte technique pour échanger des données avec un autre service. Le compte doit être recensé avec son objectif, le système qui l’utilise et la personne ou l’équipe chargée de le suivre. Il ne faut pas lui attribuer un propriétaire humain fictif ; il faut identifier un responsable de gestion.

### Compte prestataire

Il est utilisé par un intervenant extérieur pour accéder à un système ou fournir un service.

Le registre doit indiquer :
- le prestataire concerné ;
- le service ou les systèmes accessibles ;
- le motif de l’accès ;
- l’interlocuteur interne qui le suit ;
- les conditions d’activation et de retrait connues ;
- la source d’information, par exemple le contrat ou le responsable technique.
Compte partagé ou générique
Un même identifiant peut parfois être utilisé par plusieurs personnes ou plusieurs systèmes. Cela complique l’identification de l’auteur d’une action.

La CNIL recommande d’éviter les comptes partagés entre utilisateurs. Lorsqu’un identifiant générique ou partagé est incontournable, elle recommande que l’exception soit validée et que les actions puissent être tracées. Le ReCyF mentionne également la nécessité de réduire les risques et d’assurer la traçabilité lorsque des comptes partagés ne peuvent pas être évités, pour les entités couvertes par ces mesures. 

Un compte partagé ne doit donc pas être considéré comme anodin. Il faut documenter pourquoi il existe, qui l’utilise, qui l’autorise et comment son usage est contrôlé.

## 6.3 Distinguer utilisateur, responsable métier et administrateur

Ces rôles sont parfois assurés par la même personne dans une petite structure, mais ils correspondent à des besoins différents.
- Utilisateur : se sert du service pour accomplir son travail.
- Responsable métier : connaît les besoins de l’activité et peut confirmer si l’accès est nécessaire.
- Administrateur technique : configure le service ou gère les comptes et les droits.
- Responsable de validation : approuve une demande d’accès ou un changement de droits.
- Référent interne : coordonne les échanges avec les prestataires ou suit un sujet donné.
Un prestataire peut administrer techniquement une application sans décider quels salariés doivent consulter les données métier. Inversement, un responsable métier peut valider le besoin d’accès sans avoir compétence pour configurer le compte.

Séparer ces rôles aide à éviter qu’une décision technique soit prise sans validation du besoin métier, ou qu’un accès soit accordé sans qu’une personne en suive la mise en œuvre.

## 6.4 Établir un registre des comptes et des accès

Le tableau ci-dessous est un modèle pédagogique. Il n’est pas un formulaire officiel et doit être adapté aux outils de l’entreprise.

| Champ | Exemple |
| --- | --- |
| Identifiant du compte ou de l’accès | ACC-014 |
| Catégorie | Utilisateur, administrateur, service, prestataire ou partagé |
| Service concerné | Messagerie professionnelle |
| Personne, équipe ou processus concerné | Équipe d’accueil |
| Besoin métier | Recevoir et traiter les demandes clients |
| Droits ou périmètre général | Accès à la boîte d’équipe |
| Responsable métier | Responsable administrative |
| Gestionnaire technique | Prestataire informatique |
| Validation de l’accès | Responsable métier |
| Date ou événement de revue | Changement de fonction ou revue planifiée |
| État de l’information | Confirmé, à vérifier, à compléter |
| Référence de la preuve | Ticket, procédure ou contrat, selon le cas |

Ne consignez pas les mots de passe ou les secrets d’authentification dans ce registre. Il doit aider à savoir quels accès existent et qui les suit, pas à fournir directement les moyens de se connecter.

La CNIL recommande de faire valider les habilitations par un responsable et de limiter les accès aux données nécessaires à la mission de l’utilisateur. 

## 6.5 Le cycle de vie d’un accès

Un accès peut évoluer au cours de la relation entre une personne et l’entreprise. Il faut donc l’examiner à plusieurs moments.
Arrivée
Lorsqu’une personne rejoint l’entreprise, il faut identifier les outils nécessaires à sa fonction et faire valider les accès correspondants.

La demande devrait indiquer :
- la fonction ou l’activité concernée ;
- les services nécessaires ;
- les données ou ressources auxquelles l’accès est requis ;
- le responsable qui approuve la demande ;
- la personne chargée de créer l’accès.
Changement de poste ou de mission
Un changement de fonction peut rendre certains accès inutiles et en rendre d’autres nécessaires. Il faut examiner les droits existants, pas seulement ajouter les nouveaux.
Accès temporaire
Un accès accordé pour un remplacement, un projet ou une intervention doit être lié à une durée ou à un événement de fin. L’entreprise doit s’assurer qu’il est retiré lorsqu’il n’est plus nécessaire.
Départ
Au départ d’un salarié ou d’un prestataire, les accès doivent être examinés et retirés selon les procédures applicables. Il faut aussi vérifier les comptes détenus par la personne, les comptes de service qu’elle gérait et les moyens de récupération dont elle disposait.

La CNIL recommande de supprimer les permissions lorsque la personne n’est plus habilitée, notamment à la fin de son contrat ou après un changement de mission, et de réexaminer régulièrement les habilitations. Pour les données personnelles, elle recommande une revue régulière, au moins annuelle, des droits et des comptes inutilisés. Le champ exact de cette recommandation doit rester lié aux traitements concernés. 

## 6.6 Identifier les prestataires et les services fournis

Un prestataire informatique peut fournir une ou plusieurs prestations :
- assistance et dépannage ;
- gestion des postes ;
- administration des serveurs ;
- hébergement ;
- sauvegarde ;
- maintenance d’un logiciel métier ;
- télémaintenance ;
- gestion de la messagerie ;
- surveillance ou réponse à des incidents.
Pour chaque prestataire, consignez au minimum :
- le nom de l’entreprise et un contact approprié ;
- le service fourni ;
- les activités ou systèmes concernés ;
- le point de contact interne ;
- les accès ou interconnexions utilisés, si connus ;
- les documents ou contrats de référence ;
- les informations qui restent à vérifier.
Le ReCyF prévoit une cartographie des fournisseurs et prestataires informatiques ainsi que des interconnexions pour les entités auxquelles il s’applique. Là encore, il s’agit d’un référentiel de travail dont l’applicabilité dépend de la situation réglementaire de l’entité. 

## 6.7 Clarifier les responsabilités dans la relation avec un prestataire

Un contrat peut préciser qui fournit un service, qui assure la maintenance et qui doit être contacté en cas d’incident. Il ne suffit toutefois pas de supposer qu’un prestataire « s’occupe de tout ».

Pour chaque service, clarifiez les questions suivantes :
- Qui décide de l’usage métier du service ?
- Qui gère techniquement les comptes ?
- Qui valide la création ou la modification d’un accès ?
- Qui surveille les alertes et informe l’entreprise ?
- Qui peut intervenir en urgence ?
- Qui garde les informations de contact et de contrat à jour ?
- Comment le service et les données sont-ils récupérés à la fin de la prestation ?
Lorsqu’un prestataire traite des données personnelles pour le compte de l’entreprise, le RGPD prévoit un cadre spécifique entre responsable du traitement et sous-traitant. La CNIL rappelle notamment que les garanties et les obligations de sécurité doivent être encadrées par un contrat conforme à l’article 28. La qualification des rôles dépend de la réalité du traitement ; elle ne découle pas simplement du titre commercial de la prestation. 

La relation contractuelle et la gestion technique sont liées, mais elles ne sont pas identiques. Ce chapitre vise à repérer les interlocuteurs et les documents à examiner ; l’interprétation juridique d’un contrat doit être confiée à une personne compétente lorsque nécessaire.

## 6.8 Une matrice de responsabilités simple

Une matrice de responsabilités peut aider une PME à éviter les zones floues. Le modèle RACI est une convention souvent utilisée pour décrire les rôles :
- R — Réalise : exécute l’action ;
- A — Approuve ou assume la décision : valide le résultat ou porte la décision ;
- C — Consulté : donne un avis ou une information ;
- I — Informé : reçoit l’information.
Cette matrice est un outil d’organisation, pas une obligation universelle. Le ReCyF cite le RACI parmi les exemples possibles d’organisation pour les entités concernées par ses mesures de gouvernance. 

Exemple fictif :

| Action | Direction | Responsable métier | Prestataire informatique | Salarié concerné |
| --- | --- | --- | --- | --- |
| Demander un nouvel accès | I | A | R | C |
| Définir le besoin métier | I | A/R | C | C |
| Créer le compte | I | C | R | I |
| Vérifier que l’accès est adapté | I | A/R | C | C |
| Retirer un accès après un départ | A | C | R | I |

Cette table n’est qu’un exemple. Dans l’entreprise réelle, les rôles doivent être validés avec les personnes concernées. Une personne peut remplir plusieurs cases dans une petite équipe.

La matrice ne doit pas servir à masquer une responsabilité. Elle doit rendre les décisions et les actions plus claires.

## 6.9 Exemple pédagogique : accès d’un prestataire à l’application métier

Atelier Martin utilise une application de gestion hébergée par un fournisseur. Un prestataire informatique local aide les salariés et intervient parfois à distance.

L’entreprise découvre qu’un compte prestataire a été créé dans le passé, mais ne sait pas :
- si le compte est encore utilisé ;
- quels systèmes il peut atteindre ;
- qui a demandé sa création ;
- s’il est administré par le fournisseur de l’application ou par le prestataire local.
La démarche consiste à :
1. noter le compte dans l’inventaire comme à vérifier ;
2. identifier le responsable métier de l’application ;
3. demander au fournisseur qui gère le compte et quel est son périmètre ;
4. consulter le contrat et les échanges d’assistance disponibles ;
5. confirmer si l’accès est encore nécessaire ;
6. faire approuver toute décision de maintien, de modification ou de retrait ;
7. consigner la décision et la date de vérification.
Cette démarche ne présume pas que le prestataire a commis une erreur. Elle vise à rétablir une connaissance vérifiée de l’accès.

## 6.10 Protéger les informations sur les comptes et les prestataires

Les listes de comptes et d’intervenants peuvent être sensibles. Elles peuvent révéler les personnes ayant des droits élevés, les coordonnées de contacts ou les systèmes accessibles par les prestataires.

Pour réduire les risques :
- limitez l’accès aux registres aux personnes qui en ont besoin ;
- ne stockez pas les secrets d’authentification dans ces documents ;
- conservez les coordonnées personnelles conformément aux règles internes et au cadre applicable ;
- contrôlez les copies envoyées par courriel ou déposées dans des espaces partagés ;
- séparez les informations générales des détails d’accès techniques.
Le registre doit aider à gouverner les accès, sans devenir une liste de connexion directement exploitable.

## 6.11 Exercice — Cartographier les responsabilités d’un service

Choisissez un service numérique recensé précédemment.

| Question | Réponse |
| --- | --- |
| Quel service ou application est concerné ? |  |
| Quelles personnes ou équipes l’utilisent ? |  |
| Existe-t-il des comptes administrateurs ou prestataires ? |  |
| Qui connaît le besoin métier ? |  |
| Qui peut créer ou modifier les comptes ? |  |
| Qui valide les accès ? |  |
| Quel prestataire intervient, et pour quelle prestation ? |  |
| Existe-t-il un contrat ou une procédure à consulter ? |  |
| Quelles informations restent à vérifier ? |  |

Ensuite, choisissez trois actions — par exemple créer un compte, modifier un droit et retirer un accès — puis attribuez les rôles de réalisation, validation, consultation et information.

## 6.12 Résumé du chapitre

- Les comptes doivent être identifiés selon leur usage : utilisateur, administrateur, service, prestataire ou partagé.
- Un compte individuel facilite l’identification des actions ; les comptes partagés doivent être évités ou encadrés lorsqu’ils sont indispensables.
- Les rôles métier, techniques, de validation et de suivi peuvent être différents.
- Les accès doivent être examinés lors d’une arrivée, d’un changement de fonction, d’un accès temporaire et d’un départ.
- Les prestataires, services fournis, contacts et accès associés doivent être recensés.
- Une matrice RACI est un outil de clarification, pas une obligation universelle ni un transfert de responsabilité.
- Pour les données personnelles, le contrat de sous-traitance doit être examiné dans le cadre du RGPD.
- Les registres de comptes et de prestataires doivent être protégés et ne doivent pas contenir de mots de passe.

## Vérification des acquis

1. Pourquoi un compte utilisateur individuel est-il préférable à un compte partagé ?
2. Qui doit définir le besoin métier d’un accès : le prestataire ou le responsable de l’activité ?
3. Quels moments du parcours d’une personne doivent déclencher une revue de ses accès ?
4. Une matrice RACI transfère-t-elle les obligations légales de l’entreprise au prestataire ?
5. Pourquoi faut-il recenser les accès des prestataires ?
6. Que faut-il faire si l’on ne sait pas si un ancien compte prestataire est encore utilisé ?

## Réponses attendues

1. Parce qu’il permet d’identifier l’utilisateur et de mieux tracer les actions.
2. Le responsable de l’activité doit pouvoir confirmer le besoin métier ; le prestataire peut ensuite mettre en œuvre l’accès selon les règles convenues.
3. L’arrivée, le changement de mission ou de poste, l’accès temporaire et le départ.
4. Non. Elle clarifie les rôles opérationnels, mais ne remplace pas l’analyse des obligations juridiques.
5. Pour connaître les systèmes accessibles, le service fourni, le contact interne et les modalités de gestion de l’accès.
6. Le marquer comme « à vérifier », identifier les interlocuteurs et faire confirmer son usage avant de décider de le maintenir ou de le retirer.

## Sources du chapitre

- CNIL, **Sécurité : gérer les habilitations**, fiche du 13 mars 2024, [fiche officielle](https://www.cnil.fr/fr/securite-gerer-les-habilitations).
- CNIL, **Sécurité : authentifier les utilisateurs**, fiche du 14 mars 2024, [fiche officielle](https://www.cnil.fr/fr/securite-authentifier-les-utilisateurs).
- CNIL, **Sécurité : gérer la sous-traitance**, [fiche officielle](https://www.cnil.fr/fr/securite-gerer-la-sous-traitance). Ces recommandations s’inscrivent dans la protection des données personnelles et ne déterminent pas à elles seules toutes les responsabilités contractuelles ou légales d’un prestataire informatique.
- ANSSI, **Référentiel Cyber France (ReCyF), version 2.5 du 17 mars 2026**, [document de travail](https://messervices.cyber.gouv.fr/documents-ressources/20260317_NIS_V2_ReCyF_v2.5.pdf), repère de gouvernance pour les entités relevant de son champ. Le tableau de responsabilités du chapitre est un outil pédagogique, non un modèle obligatoire.

Pages et documents consultés le 30 novembre 2026 ; vérifier le cadre juridique et contractuel propre à chaque situation.
## Carte mentale — Chapitre 6

![Carte mentale du chapitre 6](mindmaps/chapter-06-comptes-responsabilites.png)
