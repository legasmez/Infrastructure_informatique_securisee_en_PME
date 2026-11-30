**Volume 1 — Évaluer et concevoir une infrastructure sécurisée**

# Chapitre 2 — Menaces, incidents et conséquences métier

## Objectifs du chapitre

À la fin de ce chapitre, vous saurez :
- distinguer une menace, une vulnérabilité, un incident, un impact et un risque ;
- comprendre comment un événement informatique peut affecter l’activité d’une PME ;
- décrire les conséquences possibles sans exagérer ni inventer de probabilités ;
- commencer à relier les scénarios de sécurité aux services métier identifiés au chapitre 1.
Les exemples de ce chapitre sont pédagogiques. Ils ne décrivent pas des entreprises réelles et ne constituent pas une évaluation du niveau de sécurité d’une organisation.

## 2.1 Pourquoi parler des conséquences avant des outils ?

Face à une menace, il est tentant de chercher immédiatement un produit : antivirus, pare-feu, sauvegarde ou service de surveillance. Mais un outil ne se choisit correctement que si l’on sait quel problème il doit réduire et quelles activités il doit protéger.

Une même panne technique peut avoir des effets très différents selon le contexte. L’indisponibilité d’une messagerie pendant une heure peut gêner une entreprise qui utilise aussi le téléphone ; elle peut fortement ralentir une entreprise qui reçoit et traite toutes ses commandes par courriel. Le problème technique peut être similaire, mais ses conséquences métier ne le sont pas.

Cybermalveillance.gouv.fr recommande aux organisations de recenser leurs actifs numériques, d’évaluer leur importance pour le fonctionnement de l’activité et d’utiliser cet état des lieux pour définir un plan d’action. C’est le lien entre l’informatique et le métier qui permet de fixer les priorités. 

## 2.2 Cinq notions à ne pas confondre

Dans les conversations courantes, les mots menace, attaque, incident et risque sont parfois utilisés comme s’ils désignaient la même chose. Ils correspondent pourtant à des étapes différentes de l’analyse.
La menace
Une menace est une situation, un événement ou un acteur susceptible de causer un dommage.

Exemples :
- une personne malveillante tente d’accéder à une boîte de messagerie ;
- un logiciel malveillant se propage après l’ouverture d’une pièce jointe ;
- un disque tombe en panne ;
- un salarié supprime accidentellement un dossier partagé ;
- un prestataire rencontre une panne qui affecte un service utilisé par l’entreprise.
Une menace ne signifie pas qu’un dommage s’est déjà produit. Elle représente une possibilité à examiner.
La vulnérabilité
Une vulnérabilité est une faiblesse qui peut faciliter un incident ou en aggraver les effets.

Exemples :
- un système n’a pas reçu un correctif de sécurité disponible ;
- un compte est protégé par un mot de passe compromis ;
- une interface d’administration est accessible depuis Internet sans protection adaptée ;
- les sauvegardes sont accessibles avec les mêmes comptes que les systèmes qu’elles doivent protéger ;
- une procédure de départ des salariés ne prévoit pas la fermeture de leurs accès.
La présence d’une vulnérabilité n’implique pas automatiquement qu’elle sera exploitée. Elle augmente toutefois le besoin de comprendre l’exposition et de décider d’une réponse appropriée.
L’incident
Un incident de sécurité est un événement qui compromet ou menace de compromettre le fonctionnement, la maîtrise ou la sécurité d’un système ou de données.

Exemples :
- un compte de messagerie est utilisé par une personne non autorisée ;
- un serveur devient indisponible après une panne ;
- des fichiers sont chiffrés par un rançongiciel ;
- un ordinateur portable contenant des données est perdu ;
- un courriel frauduleux provoque un changement de coordonnées bancaires.
Un incident peut être malveillant ou accidentel. Il peut aussi toucher des données personnelles, des données commerciales ou uniquement la disponibilité d’un service.
L’impact
Un impact désigne les conséquences de l’incident pour l’entreprise, ses salariés, ses clients, ses fournisseurs ou les personnes dont elle traite les données.

Les impacts possibles comprennent :
- une interruption ou un ralentissement de l’activité ;
- la perte, l’altération ou l’indisponibilité de données ;
- une perte financière directe ou des coûts de remise en état ;
- des retards de livraison ou de facturation ;
- une atteinte à la confiance des clients et partenaires ;
- des démarches juridiques ou réglementaires, selon les faits et le cadre applicable.
L’impact ne se résume donc pas au coût d’un ordinateur ou au temps nécessaire pour réinstaller un logiciel.
Le risque
Dans ce livre, le risque désigne la possibilité qu’une menace exploite une vulnérabilité ou une faiblesse et entraîne des conséquences pour l’activité.

On peut représenter la chaîne de raisonnement ainsi :
Menace → faiblesse ou exposition → incident possible → conséquences pour l’activité

Cette représentation aide à organiser l’analyse, mais elle ne constitue pas une formule officielle de calcul. Nous ne lui attribuerons pas de score numérique inventé. Une méthode d’évaluation détaillée sera présentée au chapitre consacré à l’analyse des risques, avec ses sources, son champ d’application et ses limites.

## 2.3 Exemple : un compte de messagerie compromis

Voici un scénario fictif, utilisé pour illustrer les cinq notions.

Une salariée reçoit un message qui semble provenir d’un fournisseur habituel. Le message l’invite à ouvrir une page et à se connecter à la messagerie de l’entreprise.
- Menace : une personne cherche à obtenir les identifiants de la salariée.
- Vulnérabilité ou faiblesse possible : la page frauduleuse ressemble à la page de connexion habituelle et le compte ne dispose pas d’une protection supplémentaire suffisante.
- Incident : les identifiants sont utilisés par une personne non autorisée.
- Conséquences possibles : lecture de messages, envoi de courriels frauduleux, demandes de paiement trompeuses, perte temporaire d’accès ou exposition de données personnelles présentes dans les échanges.
Ce scénario ne permet pas de conclure qu’une entreprise est vulnérable simplement parce qu’elle utilise la messagerie. Il montre quelles questions poser : quels comptes existent, comment sont-ils protégés, qui peut réagir et quelles données sont présentes dans les boîtes de réception ?

Cybermalveillance.gouv.fr indique que l’hameçonnage est une cause fréquente d’incidents déclarés par les TPE-PME dans son baromètre 2025. Ces chiffres décrivent les réponses des entreprises interrogées ; ils ne permettent pas de prédire la probabilité d’une attaque pour une entreprise donnée. 

## 2.4 Exemple : un rançongiciel

Un rançongiciel est un logiciel malveillant qui peut bloquer l’accès à un équipement ou à des données, les chiffrer ou les copier, puis exercer une pression financière sur la victime. Cybermalveillance.gouv.fr indique que l’intrusion peut être liée, entre autres, à l’exploitation de failles, à des accès distants insuffisamment sécurisés, à la compromission d’un compte ou à l’infection d’un appareil. Les sauvegardes peuvent également être visées. 

Pour une PME, les conséquences dépendront des systèmes touchés et des solutions de secours disponibles. Par exemple, l’indisponibilité du logiciel de gestion peut empêcher de consulter les commandes, de planifier les interventions ou de produire les factures. Si les sauvegardes sont également inaccessibles ou inutilisables, le retour à un fonctionnement normal peut prendre plus de temps.

Le terme rançongiciel décrit un type d’attaque ; il ne suffit pas à mesurer l’impact. Pour cela, il faut examiner les activités dépendantes, les données concernées, la durée d’indisponibilité et les moyens de reprise.

## 2.5 Exemple : une panne sans attaque

Tous les incidents ayant un impact sur l’activité ne sont pas des cyberattaques.

Imaginons qu’un équipement réseau tombe en panne et coupe l’accès au logiciel métier hébergé dans le cloud. Les serveurs du fournisseur peuvent fonctionner normalement, mais les salariés de l’entreprise ne peuvent plus s’y connecter depuis leurs locaux.

Dans ce cas :
- la panne de l’équipement constitue un incident ;
- l’absence de connexion de secours peut être une faiblesse de résilience ;
- l’indisponibilité du logiciel est une conséquence technique ;
- les commandes ou interventions peuvent être retardées : c’est un impact métier.
Cet exemple rappelle que la sécurité et la continuité de l’activité doivent aussi tenir compte des pannes, des erreurs humaines et des défaillances de fournisseurs.

## 2.6 Trois propriétés utiles pour décrire les dommages

Pour décrire ce qui peut être affecté, la CNIL emploie notamment les notions de confidentialité, d’intégrité et de disponibilité dans le contexte de la sécurité des données personnelles. Ces notions sont également utiles pour réfléchir plus largement à la protection de l’information, à condition de ne pas confondre leur usage général avec les obligations spécifiques du RGPD. 
Confidentialité
La confidentialité signifie que les informations ne sont accessibles qu’aux personnes ou systèmes autorisés.

Une atteinte à la confidentialité peut se produire lorsqu’un compte est compromis, qu’un fichier est partagé publiquement par erreur ou qu’un appareil contenant des données est perdu sans protection appropriée.
Intégrité
L’intégrité concerne l’exactitude et la fiabilité des informations et des systèmes.

Une atteinte à l’intégrité peut être la modification non autorisée d’un RIB fournisseur, la suppression de données ou la modification frauduleuse d’une commande.
Disponibilité
La disponibilité signifie que les informations et services sont accessibles lorsqu’ils sont nécessaires aux utilisateurs autorisés.

Une panne, un rançongiciel, une coupure réseau ou un problème chez un fournisseur peut empêcher l’accès aux données ou aux services.

Un incident peut toucher une ou plusieurs de ces propriétés à la fois. Par exemple, un rançongiciel peut rendre les fichiers indisponibles, les modifier ou les chiffrer, et parfois les copier avant de menacer de les divulguer.

## 2.7 Les conséquences à examiner dans une PME

Pour analyser un scénario, il est utile de regarder plusieurs dimensions. Cette liste est un outil pédagogique ; elle ne constitue pas une échelle officielle de gravité.
Continuité de l’activité
- Quelles tâches seraient bloquées ?
- Les salariés pourraient-ils continuer à travailler autrement ?
- Existe-t-il une procédure temporaire utilisable ?
- Combien de clients ou de commandes seraient concernés ?
Données et informations
- Les informations seraient-elles perdues, modifiées, divulguées ou simplement indisponibles ?
- Peut-on les reconstruire à partir d’une autre source ?
- Les données sont-elles personnelles, financières, commerciales ou techniques ?
Conséquences financières
- L’entreprise pourrait-elle perdre des ventes ou subir des retards de paiement ?
- Faudrait-il faire appel à des intervenants externes ?
- Des coûts de remplacement, de restauration ou de communication seraient-ils à prévoir ?
Il faut éviter de donner un montant sans données propres à l’entreprise. Une estimation chiffrée ne devrait être présentée que si les hypothèses et la méthode de calcul sont visibles.
Clients, salariés et partenaires
- Les clients pourraient-ils être affectés ou devoir être informés ?
- Les salariés seraient-ils privés des outils nécessaires ?
- Un fournisseur ou un partenaire dépend-il du service concerné ?
Obligations et réputation
- Des données personnelles sont-elles concernées ?
- Un contrat impose-t-il un délai d’information ou une mesure particulière ?
- Une communication externe pourrait-elle être nécessaire ?
En cas de violation de données personnelles, des obligations spécifiques prévues par le RGPD peuvent s’appliquer. La CNIL indique que la notification à l’autorité est requise dans les meilleurs délais et, lorsque les conditions sont réunies, au plus tard dans les 72 heures après en avoir pris connaissance. L’application de cette obligation dépend de la nature de la violation et du risque pour les personnes concernées ; le livre ne doit donc pas présenter ce délai comme applicable à tout incident informatique. 

## 2.8 Ce que montrent les données sur les TPE-PME

Le baromètre national Cybermalveillance.gouv.fr 2025 indique que 16 % des entreprises interrogées déclaraient avoir subi un ou plusieurs incidents de sécurité informatique au cours des douze mois précédents. Parmi les entreprises victimes, les conséquences déclarées comprenaient notamment des interruptions d’activité ou de service, le vol ou la destruction de données et une atteinte à l’image. 

Ces résultats doivent être lus avec prudence :
- ils proviennent d’une enquête auprès de 588 entreprises de moins de 250 salariés ;
- ils décrivent les réponses de l’échantillon interrogé ;
- ils ne mesurent pas le risque propre à chaque secteur ou à chaque entreprise ;
- ils ne garantissent pas qu’une entreprise ayant mis en place des protections ne connaîtra aucun incident.
Ils justifient toutefois de ne pas limiter l’analyse à la seule question « avons-nous un antivirus ? ». Il faut aussi comprendre les effets possibles d’une interruption, d’une perte de données ou d’une compromission de compte.

## 2.9 Relier le scénario à l’activité

Au chapitre 1, vous avez commencé à décrire les activités et les services numériques. Reprenez ces éléments et examinez chaque scénario selon la même séquence :
1. Activité concernée : quel travail quotidien pourrait être affecté ?
2. Service numérique dépendant : quel logiciel, compte ou service soutient ce travail ?
3. Événement envisagé : quelle menace ou panne pourrait survenir ?
4. Faiblesse à vérifier : quel élément pourrait faciliter l’incident ou en aggraver les effets ?
5. Conséquences possibles : qu’est-ce qui pourrait être interrompu, perdu, modifié ou divulgué ?
6. Informations manquantes : que faut-il confirmer avant de décider d’une mesure ?
Ne transformez pas une hypothèse en fait. Si vous ne savez pas si les sauvegardes du logiciel métier sont testées, notez « à vérifier » plutôt que « sauvegardes absentes ».

## 2.10 Exercice — Décrire un scénario sans inventer de score

Choisissez un service numérique de votre entreprise ou reprenez le logiciel de gestion de l’exemple fictif.
| Élément | Réponse |
| --- | --- |
| Activité métier soutenue |  |
| Service numérique utilisé |  |
| Événement possible : panne, erreur ou attaque |  |
| Menace ou cause envisageable |  |
| Faiblesse éventuelle à vérifier |  |
| Effet technique immédiat |  |
| Conséquences possibles pour les salariés |  |
| Conséquences possibles pour les clients ou fournisseurs |  |
| Données éventuellement concernées |  |
| Informations inconnues à vérifier |  |

Consigne : n’attribuez pas de note de risque dans cet exercice. L’objectif est de décrire le scénario et ses conséquences possibles de façon compréhensible et vérifiable. La méthode de priorisation sera traitée plus loin, après l’inventaire et la collecte des informations nécessaires.

## 2.11 Résumé du chapitre

- Une menace est une situation susceptible de causer un dommage ; une vulnérabilité est une faiblesse qui peut faciliter ce dommage.
- Un incident est un événement survenu ou en cours ; un impact correspond aux conséquences pour l’activité et les personnes concernées.
- Le risque relie une menace, une exposition ou faiblesse, et des conséquences possibles. Il ne se résume pas à un score inventé.
- Les incidents peuvent être malveillants, accidentels ou liés à une panne.
- Confidentialité, intégrité et disponibilité aident à décrire ce qui peut être compromis.
- Les conséquences dépendent des activités réellement soutenues par les systèmes et des moyens de secours disponibles.
- Les statistiques d’enquête donnent un contexte ; elles ne prédisent pas le risque individuel d’une PME.
- Les obligations réglementaires, notamment celles portant sur les données personnelles, ne s’appliquent qu’en fonction des faits et de leur cadre juridique précis.

## Vérification des acquis

1. Quelle différence faites-vous entre une menace et une vulnérabilité ?
2. Une panne de réseau est-elle nécessairement une cyberattaque ?
3. Comment distinguer un effet technique d’un impact métier ?
4. Quelles sont les trois propriétés utilisées pour décrire la sécurité des données ?
5. Pourquoi le chiffre d’un baromètre ne permet-il pas de calculer directement le risque d’une entreprise précise ?
6. Un incident informatique déclenche-t-il automatiquement une notification à la CNIL ?

## Réponses attendues

1. La menace est une situation susceptible de causer un dommage ; la vulnérabilité est une faiblesse qui peut faciliter l’incident ou en aggraver les conséquences.
2. Non. Une panne peut être accidentelle ou matérielle.
3. L’effet technique touche un composant ou un service ; l’impact métier décrit ce que cela change pour le travail, les clients, les finances ou les obligations de l’entreprise.
4. Confidentialité, intégrité et disponibilité.
5. Le baromètre décrit un échantillon et une période d’enquête ; il ne reflète pas automatiquement la situation, le secteur et les protections de chaque entreprise.
6. Non. La notification dépend notamment de l’existence d’une violation de données personnelles et de l’évaluation du risque pour les personnes concernées.

## Carte mentale — Chapitre 2

La carte mentale radiale du chapitre a été créée avec « Risques cyber en PME » au centre et les branches consacrées à la menace, la vulnérabilité, l’incident, l’impact métier et au risque.

## Sources du chapitre

- Cybermalveillance.gouv.fr, **2e édition du baromètre national de la maturité cyber des TPE-PME**, résultats publiés en octobre 2025, [présentation et périmètre de l’étude](https://www.cybermalveillance.gouv.fr/tous-nos-contenus/actualites/etude-maturite-cyber-tpe-pme-2025). Les chiffres décrivent l’échantillon et la période de l’enquête ; ils ne prédisent pas le risque d’une PME particulière.
- Cybermalveillance.gouv.fr, **Comment piloter sa cybersécurité ?**, [guide pour les dirigeants](https://www.cybermalveillance.gouv.fr/tous-nos-contenus/bonnes-pratiques/gestion-cybersecurite-dirigeants), pour l’approche par les conséquences et les priorités.
- CNIL, **Sécurité : gérer les incidents et les violations**, [fiche pratique](https://www.cnil.fr/fr/securite-gerer-les-incidents-et-les-violations) ; et **Notifier une violation de données personnelles**, [règles et téléservice](https://www.cnil.fr/fr/services-en-ligne/notifier-une-violation-de-donnees-personnelles). Les délais et obligations cités concernent les violations de données personnelles et s’appliquent selon les critères prévus par le RGPD ; ils ne s’étendent pas automatiquement à tout incident informatique.

Pages consultées le 30 novembre 2026. Les statistiques et contenus dynamiques devront être revalidés avant publication.
## Carte mentale — Chapitre 2

![Carte mentale du chapitre 2](mindmaps/chapter-02-risques-cyber-pme.png)
