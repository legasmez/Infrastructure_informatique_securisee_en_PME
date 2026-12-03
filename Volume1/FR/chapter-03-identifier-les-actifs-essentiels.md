**Volume 1 — Évaluer et concevoir une infrastructure sécurisée**

# Chapitre 3 — Identifier les actifs essentiels et les informations associées

## Objectifs du chapitre

À la fin de ce chapitre, vous saurez :
- reconnaître les principaux actifs numériques d’une PME ;
- distinguer les actifs métier des composants techniques qui les soutiennent ;
- repérer les données, équipements, logiciels, comptes et services externalisés à inclure dans l’inventaire ;
- noter les informations inconnues sans les remplacer par des suppositions ;
- préparer un inventaire exploitable pour la cartographie et l’évaluation des risques.

## 3.1 Qu’est-ce qu’un actif ?

Un actif est un élément auquel l’entreprise attache une valeur parce qu’il contribue à son activité, contient des informations utiles ou permet de fournir un service.

Dans le contexte informatique, cela peut être :
- une activité ou un service métier ;
- une base de données ou un ensemble de fichiers ;
- un ordinateur, un serveur, un téléphone ou un équipement réseau ;
- un logiciel ou une application ;
- un compte utilisateur ou administrateur ;
- un service cloud ;
- une connexion ou une interface entre systèmes ;
- une sauvegarde ;
- un service fourni par un prestataire.
Cette définition large est utile parce que protéger uniquement les machines ne suffit pas. Une entreprise peut perdre l’accès à un service essentiel sans que son matériel soit endommagé : par exemple, si un compte administrateur est bloqué, si le fournisseur d’un logiciel métier est indisponible ou si les données nécessaires sont supprimées.

Le guide de l’ANSSI destiné aux TPE-PME recommande de recenser le parc informatique, les actifs métier, les équipements, les logiciels, les données et les services utilisés. Cybermalveillance.gouv.fr recommande également de prendre en compte les actifs numériques internes et externalisés, ainsi que leurs responsables. 

## 3.2 Partir du métier, puis descendre vers la technique

L’inventaire doit commencer par les activités que l’entreprise doit assurer. Cette approche évite de produire une liste de matériel sans comprendre son importance.

On peut représenter le lien ainsi :
Activité métier
    ↓
Service numérique
    ↓
Données, comptes, logiciels, équipements et fournisseurs

Prenons une activité fictive : préparer une intervention chez un client.

Elle peut dépendre :
- d’un logiciel de gestion des interventions ;
- d’un compte utilisateur ;
- d’un téléphone ou d’un ordinateur ;
- des coordonnées et de l’historique du client ;
- d’un accès réseau ou à Internet ;
- d’un fournisseur qui héberge l’application.
Si l’un de ces éléments tombe en panne, l’effet sur l’activité dépend de la manière dont l’entreprise travaille et des solutions de secours disponibles. Il faudra donc relever les dépendances, sans décider trop tôt qu’un élément est « critique » ou « sans importance ».

## 3.3 Les grandes familles d’actifs à recenser

3.3.1 Activités et services métier
Commencez par lister les activités et services que l’entreprise doit fournir. Par exemple :
- vendre un produit ou un service ;
- recevoir et traiter les commandes ;
- planifier et réaliser les interventions ;
- produire ou livrer ;
- répondre aux demandes des clients ;
- facturer et suivre les paiements ;
- gérer les salariés et la paie.
Cette liste fournit le contexte de l’inventaire technique. Le Référentiel Cyber France de l’ANSSI demande, pour les entités entrant dans son champ, de lier les activités et services aux systèmes d’information qui les soutiennent. Le référentiel étant actuellement publié comme document de travail, il doit être présenté comme une référence en cours d’élaboration et non comme une obligation générale applicable à toutes les PME. 
3.3.2 Données et informations
Les données peuvent se trouver dans des bases de données, des fichiers, des courriels, des applications ou des documents papier.

Exemples :
- coordonnées de clients ou de prospects ;
- dossiers du personnel ;
- factures, devis et informations comptables ;
- contrats ;
- plannings et comptes rendus d’intervention ;
- plans, recettes, paramètres ou documents propres au métier ;
- identifiants, clés ou autres informations permettant d’accéder à des systèmes.
À ce stade, il n’est pas nécessaire de copier les données dans l’inventaire. Il faut surtout repérer quelles catégories d’informations existent, à quoi elles servent, où elles sont utilisées et qui en a besoin.

Lorsque des données personnelles sont traitées, le registre des activités de traitement prévu par le RGPD répond à un objectif particulier : décrire les traitements de données personnelles, leurs finalités, les catégories de données et de personnes, les destinataires et d’autres éléments réglementaires. Il ne remplace pas l’inventaire général de l’infrastructure. La CNIL précise que le registre doit être actualisé lorsque les traitements évoluent. 
3.3.3 Équipements
Les équipements comprennent notamment :
- ordinateurs fixes et portables ;
- téléphones et tablettes ;
- serveurs physiques ;
- équipements réseau : routeurs, pare-feu, commutateurs et points d’accès Wi-Fi ;
- imprimantes et scanners ;
- systèmes de stockage réseau ;
- équipements spécialisés ou industriels connectés ;
- équipements utilisés pour le télétravail ou la maintenance à distance.
L’inventaire ne doit pas se limiter aux appareils achetés récemment ou installés par le service informatique. Un appareil ancien, oublié ou utilisé par un prestataire peut encore être connecté et représenter une dépendance.

Le guide ANSSI pour les TPE-PME cite aussi des éléments parfois oubliés, comme les box, commutateurs, imprimantes et clés de connexion mobile. 
3.3.4 Logiciels et applications
Pour chaque logiciel ou application, relevez au minimum :
- son nom ou son usage ;
- l’activité qu’il soutient ;
- l’endroit où il fonctionne : poste, serveur interne ou service en ligne ;
- les personnes ou équipes qui l’utilisent ;
- l’identité du fournisseur ou de l’éditeur ;
- les informations de licence disponibles ;
- le contact chargé de son support ou de son administration.
L’objectif n’est pas de documenter immédiatement toutes les versions et tous les paramètres. Ces détails seront ajoutés dans les chapitres ou volumes qui traitent de l’exploitation et de la sécurisation technique.
3.3.5 Comptes et identités
Les comptes donnent accès aux appareils, aux logiciels et aux données. Il faut donc repérer les grandes catégories de comptes :
- comptes individuels des salariés ;
- comptes administrateurs ;
- comptes de service utilisés par des applications ;
- comptes partagés ;
- comptes d’accès à des services cloud ;
- comptes détenus ou administrés par des prestataires.
Ne notez pas les mots de passe dans l’inventaire. Celui-ci peut indiquer qu’un compte ou un type de compte existe, qui en est responsable et à quel service il donne accès. Les moyens de sécuriser ces comptes seront étudiés dans un chapitre consacré aux identités et aux postes.
3.3.6 Services externalisés et prestataires
Un service externalisé demeure un actif à recenser, même si l’entreprise ne possède ni le serveur ni le logiciel.

Exemples :
- messagerie hébergée ;
- stockage ou sauvegarde dans le cloud ;
- logiciel de comptabilité en ligne ;
- site web et nom de domaine ;
- service de paie ;
- hébergement d’une application métier ;
- maintenance informatique ou télémaintenance ;
- connexion Internet et téléphonie.
Relevez le service fourni, son usage, le fournisseur, le contact connu et les dépendances qu’il entraîne. Évitez d’inscrire des renseignements contractuels ou techniques sensibles dans un document accessible à tous.

Le ReCyF comporte des dispositions sur la maîtrise de l’écosystème pour les entités auxquelles il s’applique, notamment le recensement des fournisseurs et des interconnexions. Là encore, il faudra vérifier l’applicabilité réglementaire avant d’en faire une exigence pour une entreprise donnée. 

## 3.4 Séparer l’inventaire métier et l’inventaire technique

Il peut être tentant de tout mettre dans une seule longue liste. Cela devient vite difficile à lire, car les activités, les données et les appareils ne répondent pas aux mêmes questions.

Une approche pratique consiste à maintenir des listes liées entre elles :
1. Liste des activités et services métier : ce que l’entreprise doit pouvoir faire.
2. Liste des données : quelles catégories d’informations soutiennent ces activités.
3. Liste des applications et services numériques : quels outils sont utilisés.
4. Liste des équipements : sur quels appareils ou systèmes ces outils reposent.
5. Liste des comptes et accès : qui peut utiliser ou administrer ces éléments.
6. Liste des fournisseurs et prestataires : quelles dépendances sont externalisées.
Cette organisation est une proposition pédagogique pour rendre l’inventaire plus facile à maintenir. Ce n’est pas un modèle imposé par l’ANSSI ou la CNIL. L’ANSSI recommande bien de recenser plusieurs catégories d’actifs, mais l’entreprise doit adapter la forme de ses documents à son contexte. 

## 3.5 Quelles informations noter ?

Un inventaire initial peut contenir les champs suivants :

| Champ proposé | À quoi il sert |
| --- | --- |
| Identifiant | Distinguer l’élément des autres entrées |
| Nom ou description | Comprendre ce qui est recensé |
| Catégorie | Activité, donnée, équipement, application, compte ou fournisseur |
| Usage métier | Relier l’élément au travail de l’entreprise |
| Responsable métier | Identifier qui connaît le besoin opérationnel |
| Responsable technique ou fournisseur | Savoir qui peut apporter des renseignements ou intervenir |
| Emplacement ou mode d’hébergement | Repérer où se trouve l’élément ou qui l’héberge |
| Dépendances connues | Relier l’élément à d’autres services ou composants |
| Données concernées | Indiquer les catégories d’informations utilisées |
| Source de l’information | Distinguer une information confirmée d’une déclaration à vérifier |
| Date de vérification | Savoir si l’information est récente |
| État | Confirmé, incomplet, à vérifier ou retiré |

Ces champs sont un outil éditorial de travail, pas une liste normative. Une petite structure peut commencer avec moins de champs, puis enrichir l’inventaire lorsque les besoins deviennent plus clairs.

Évitez de collecter des détails qui n’aident pas à comprendre ou à sécuriser le système. Par exemple, les mots de passe, clés privées, secrets d’API et codes de récupération ne doivent pas figurer dans une feuille d’inventaire ordinaire. Leur gestion relève de moyens de stockage et de contrôle spécifiques.

## 3.6 Comment découvrir les actifs oubliés ?

L’inventaire initial est rarement complet. On peut croiser plusieurs sources d’information :
- entretiens avec les personnes qui utilisent les outils ;
- factures et contrats de services numériques ;
- listes d’équipements ou dossiers d’achat ;
- consoles d’administration disponibles ;
- informations détenues par le prestataire informatique ;
- dossiers de licences et de renouvellement ;
- registres internes déjà existants ;
- observation des usages réels dans les équipes.
Chaque source a ses limites. Une facture peut prouver qu’un service a été acheté sans indiquer s’il est encore utilisé. Une console d’administration peut montrer des comptes actifs, mais pas expliquer à quelle activité ils correspondent. Un salarié peut connaître un outil utile qui n’a jamais été déclaré à l’informatique.

Il faut donc comparer les informations au lieu de considérer une source unique comme complète.
Questions à poser aux utilisateurs
- Quels outils utilisez-vous pour réaliser votre travail ?
- Où enregistrez-vous les documents nécessaires ?
- Utilisez-vous des applications accessibles depuis un navigateur ?
- Envoyez-vous des fichiers à un prestataire ou à un client par un service particulier ?
- Avez-vous accès à un outil avec un compte qui n’est pas nominatif ?
- Existe-t-il un outil utilisé par l’équipe mais absent de la liste officielle ?
Ces questions servent à découvrir les usages ; elles ne constituent pas un audit de conformité.

## 3.7 Gérer les inconnues et les contradictions

Une information inconnue ne doit pas être remplacée par une supposition. Il est préférable de noter :
- à vérifier si la réponse n’est pas connue ;
- à confirmer si une information existe mais n’a pas été validée ;
- contradictoire si deux sources donnent des réponses différentes ;
- retiré si l’élément n’est plus utilisé, après confirmation.
Exemple :

| Élément | Information connue | État | Action de suivi |
| --- | --- | --- | --- |
| Logiciel de facturation | Application en ligne utilisée par la comptabilité | Confirmé par l’équipe | Identifier le fournisseur et les modalités de sauvegarde |
| Ancien serveur | Mentionné dans un document d’achat | À confirmer | Demander au prestataire s’il est toujours connecté |
| Service de partage de fichiers | Certains salariés l’utilisent | Incomplet | Identifier les équipes, les données et le responsable |

Cette manière de travailler rend visibles les limites de l’inventaire et aide à transformer les questions non résolues en actions.

## 3.8 Exemple pédagogique : premier inventaire d’Atelier Martin

L’exemple d’« Atelier Martin » est fictif et poursuit le cas présenté dans les chapitres précédents.

| Identifiant | Élément | Catégorie | Usage métier | Responsable ou source à vérifier |
| --- | --- | --- | --- | --- |
| ACT-01 | Traitement des demandes clients | Activité | Recevoir et organiser les demandes | Responsable administrative |
| DATA-01 | Coordonnées des clients | Données | Contacter les clients et organiser les interventions | Responsable métier ; registre RGPD à consulter |
| APP-01 | Logiciel de gestion des interventions | Application | Planifier et suivre le travail des techniciens | Fournisseur et administrateur à confirmer |
| EQ-01 | Ordinateurs du bureau | Équipements | Accéder à la messagerie et à l’application métier | Prestataire informatique |
| EQ-02 | Téléphones des techniciens | Équipements | Consulter les interventions et contacter les clients | Responsable opérationnel |
| SVC-01 | Messagerie professionnelle | Service externalisé | Recevoir les demandes et échanger avec clients et fournisseurs | Fournisseur à confirmer |
| DEP-01 | Connexion Internet du site | Dépendance | Accéder aux services en ligne | Opérateur et solution de secours à vérifier |

Cet extrait n’affirme pas que les actifs sont sécurisés. Il fournit un point de départ pour les relier, vérifier les informations et repérer les éléments manquants.

## 3.9 Quand mettre à jour l’inventaire ?

Un inventaire perd rapidement sa valeur s’il n’est jamais revu. Il doit être mis à jour lorsqu’un changement important survient : arrivée d’un nouveau service, remplacement d’un système, changement de prestataire, évolution d’une activité ou retrait d’un équipement.

Pour les entités concernées par les exigences correspondantes, le ReCyF prévoit la validation et le réexamen périodique du recensement des systèmes d’information, notamment après une évolution des activités ou la mise en service d’un nouveau système. Les entreprises qui ne sont pas assujetties peuvent néanmoins s’inspirer de cette logique, sans confondre recommandation et obligation applicable. 

Pour une PME, la règle pratique peut être simple : lorsqu’un changement touche un service métier ou un outil numérique, mettre à jour les entrées concernées et noter qui a confirmé la modification.

## 3.10 Exercice — Recenser les actifs d’une activité

Choisissez une activité métier de votre entreprise, ou utilisez l’exemple fictif « préparer une intervention client ».

Complétez le tableau :

| Catégorie | Éléments à recenser | Responsable ou source | État de l’information |
| --- | --- | --- | --- |
| Activité métier |  |  |  |
| Données utilisées |  |  |  |
| Applications ou services numériques |  |  |  |
| Équipements |  |  |  |
| Comptes ou types d’accès |  |  |  |
| Fournisseurs et prestataires |  |  |  |
| Dépendances réseau ou Internet |  |  |  |
| Informations manquantes |  |  |  |

Consigne : n’incluez aucun mot de passe ni secret technique dans ce tableau. Si vous n’avez pas pu confirmer une information, indiquez-le explicitement.

## 3.11 Résumé du chapitre

- Un actif est un élément qui contribue à l’activité, contient de l’information utile ou soutient un service.
- L’inventaire doit couvrir le métier et les éléments techniques : activités, données, équipements, logiciels, comptes, services externalisés et fournisseurs.
- Il est préférable de partir des activités de l’entreprise et de relier les outils à leur usage réel.
- Le registre RGPD porte sur les traitements de données personnelles ; il ne remplace pas l’inventaire général de l’infrastructure.
- Les informations inconnues ou contradictoires doivent être signalées, puis vérifiées.
- Le format proposé dans ce chapitre est pédagogique et adaptable, pas un formulaire officiel.
- L’inventaire décrit ce qui existe ; il ne prouve pas que les éléments sont bien protégés.

## Vérification des acquis

1. Pourquoi un service cloud doit-il figurer dans l’inventaire même si l’entreprise ne possède pas le serveur ?
2. Quelle différence y a-t-il entre l’inventaire de l’infrastructure et le registre des traitements de données personnelles ?
3. Pourquoi faut-il relier un équipement ou une application à une activité métier ?
4. Que faire si l’on ne sait pas si un ancien serveur est encore utilisé ?
5. Pourquoi ne faut-il pas inscrire de mots de passe dans une feuille d’inventaire ?

## Réponses attendues

1. Parce que l’entreprise peut dépendre du service pour ses activités, ses données ou ses communications.
2. L’inventaire décrit les éléments numériques qui soutiennent l’activité ; le registre RGPD décrit les traitements de données personnelles et les informations requises à leur sujet.
3. Pour comprendre son utilité et l’effet potentiel de son indisponibilité ou de sa perte.
4. Le marquer comme « à confirmer » et désigner une source ou une personne chargée de vérifier.
5. Parce qu’une feuille d’inventaire n’est pas un coffre sécurisé pour les secrets d’authentification.

## Sources du chapitre

- ANSSI, **Guide de cybersécurité pour les TPE-PME**, question 1, « Connaissez-vous bien votre parc informatique et vos actifs métier ? », version 2.5 (décembre 2024), [PDF officiel](https://messervices.cyber.gouv.fr/documents-guides/20241212_np_anssi_guide_tpe-pme_v2.pdf).
- Cybermalveillance.gouv.fr, **Comment piloter sa cybersécurité ?**, [guide pour les dirigeants](https://www.cybermalveillance.gouv.fr/tous-nos-contenus/bonnes-pratiques/gestion-cybersecurite-dirigeants), pour le recensement des actifs internes et externalisés.
- ANSSI, **Référentiel Cyber France (ReCyF), version 2.5 du 17 mars 2026**, [document de travail](https://messervices.cyber.gouv.fr/documents-ressources/20260317_NIS_V2_ReCyF_v2.5.pdf). À utiliser comme repère de sécurisation et non comme obligation générale applicable à toute PME.
- CNIL, **Guide de la sécurité des données personnelles**, édition 2024, [guide officiel](https://www.cnil.fr/fr/guide-de-la-securite-des-donnees-personnelles). La distinction entre actifs de sécurité et registre des traitements ne remplace pas les obligations RGPD propres à l’organisme.

Documents consultés le 30 novembre 2026 ; vérifier leur version et le cadre applicable avant publication.
## Carte mentale — Chapitre 3

![Carte mentale du chapitre 3](mindmaps/chapter-03-actifs-essentiels.png)
