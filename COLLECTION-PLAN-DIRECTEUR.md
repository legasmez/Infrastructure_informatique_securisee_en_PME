# Plan directeur — Collection « Infrastructure informatique sécurisée en PME »

**Statut :** proposition de travail à valider avant la rédaction des volumes suivants.  
**Public principal :** techniciens et administrateurs qui gèrent l’informatique d’une PME, seuls ou avec un prestataire. Le contenu doit aussi rester compréhensible pour un dirigeant qui veut suivre les choix et les risques.  
**Prérequis :** bases informatiques générales (ordinateur, fichiers, système d’exploitation, adresse IP). Les notions de sécurité et d’administration d’infrastructure sont expliquées avant leur première utilisation.

## Titre de travail

**Infrastructure informatique sécurisée en PME**  
*Concevoir, protéger et maintenir un système d’information résilient*

## Promesse du parcours

À la fin du parcours, le lecteur doit pouvoir évaluer une infrastructure de PME, définir des priorités, sécuriser ses principaux composants, tester ses protections et préparer la reprise après incident.

Le parcours est proposé en six volumes, selon les dépendances entre les sujets. Le nombre de volumes reste une proposition éditoriale : il devra être confirmé selon le contenu nécessaire, la progression et la pagination réelle, pas fixé comme une contrainte avant d’avoir évalué les besoins.

## Parcours proposé

1. **Évaluer et concevoir** — comprendre l’existant avant de le modifier.
2. **Sécuriser le réseau** — contrôler les communications entre équipements et services.
3. **Sécuriser les comptes et les postes** — protéger les utilisateurs et leurs appareils.
4. **Sécuriser les serveurs et les services** — appliquer les protections aux systèmes hébergés et au cloud.
5. **Protéger les données et reprendre l’activité** — sauvegarder, restaurer et organiser la continuité.
6. **Surveiller et améliorer** — détecter les problèmes, réagir et maintenir le niveau de sécurité.

Chaque volume doit pouvoir servir de guide de référence tout en s’inscrivant dans le parcours complet.

## Plan de travail des volumes

### Volume 1 — Évaluer et concevoir une infrastructure sécurisée

1. Le rôle de l’infrastructure dans l’activité d’une PME.
2. Les menaces et les risques expliqués simplement.
3. Identifier les actifs essentiels : données, postes, serveurs et services.
4. Réaliser un inventaire exploitable.
5. Cartographier les connexions et les dépendances.
6. Identifier les comptes, les prestataires et les responsabilités.
7. Évaluer les risques selon leurs conséquences sur l’activité.
8. Définir les priorités avec un budget et une équipe limités.
9. Construire une architecture cible adaptée à la taille de l’entreprise.
10. Documenter l’existant et les décisions.
11. Construire une feuille de route de sécurisation.
12. Vérifier les bases : mises à jour, comptes, sauvegardes et accès.

**Projet final :** produire l’inventaire, la cartographie simplifiée et un plan d’action priorisé pour une PME fictive. Le détail pédagogique est dans [le plan détaillé du volume 1](Volume1/PLAN-DETAILLE.md).

### Volume 2 — Sécuriser le réseau de l’entreprise

1. Rappels utiles : adresse IP, sous-réseau, passerelle, DNS et ports.
2. Rôle du routeur, du commutateur et du pare-feu.
3. Lire les flux réseau d’une PME.
4. Préparer une politique de filtrage compréhensible.
5. Configurer les règles entrantes et sortantes selon le besoin.
6. Séparer les postes, serveurs, invités et équipements sensibles.
7. Comprendre les VLAN et leur rôle dans la segmentation.
8. Sécuriser le Wi-Fi professionnel et le réseau invité.
9. Encadrer les accès distants et le VPN.
10. Protéger les interfaces d’administration réseau.
11. Journaliser et vérifier les changements.
12. Tester la segmentation et corriger les erreurs courantes.

**Projet final :** concevoir et vérifier une segmentation simple comprenant utilisateurs, serveurs, invités et administration.

### Volume 3 — Sécuriser les identités et les postes de travail

1. Identité numérique, compte et privilège : notions de base.
2. Organiser les comptes utilisateurs et administrateurs.
3. Appliquer le principe du moindre privilège.
4. Mettre en place l’authentification multifacteur.
5. Gérer les mots de passe et les gestionnaires de mots de passe.
6. Gérer l’arrivée, le changement de rôle et le départ d’un salarié.
7. Configurer les postes de travail de façon cohérente.
8. Gérer mises à jour, logiciels et périphériques.
9. Protéger les postes contre les logiciels malveillants.
10. Chiffrer les appareils mobiles et les ordinateurs portables.
11. Sécuriser les accès administratifs et les comptes de secours.
12. Vérifier les paramètres et conserver une preuve de contrôle interne.

**Projet final :** définir une procédure d’arrivée et de départ, puis appliquer une configuration de sécurité de référence à un poste type.

### Volume 4 — Sécuriser les serveurs, la virtualisation et le cloud

1. Rôle des serveurs et des services dans une PME.
2. Réduire les services exposés et les composants inutiles.
3. Appliquer une configuration de base sécurisée à un serveur.
4. Séparer comptes d’administration et comptes d’usage.
5. Sécuriser les accès d’administration à distance.
6. Organiser les mises à jour et la gestion des vulnérabilités.
7. Sécuriser les environnements virtualisés.
8. Protéger les consoles, hyperviseurs et interfaces de gestion.
9. Sécuriser les services de fichiers et les permissions.
10. Évaluer les services cloud et les responsabilités du fournisseur.
11. Protéger les comptes cloud et les accès aux données.
12. Documenter les configurations et vérifier les changements.

**Projet final :** établir une configuration de référence pour un serveur ou une machine virtuelle, puis vérifier ses accès, mises à jour et services actifs.

### Volume 5 — Protéger les données et préparer la reprise

1. Identifier les données et services prioritaires.
2. Comprendre sauvegarde, réplication, disponibilité et archivage.
3. Définir les objectifs de perte de données et de reprise.
4. Construire une stratégie de sauvegarde adaptée à la PME.
5. Appliquer la règle 3-2-1 en tenant compte de ses limites.
6. Protéger les sauvegardes contre l’effacement et le rançongiciel.
7. Chiffrer et contrôler les accès aux sauvegardes.
8. Planifier les sauvegardes et surveiller leur résultat.
9. Tester la restauration de fichiers, de serveurs et de services.
10. Préparer un plan de continuité et un plan de reprise.
11. Organiser la réponse immédiate à un incident majeur.
12. Reprendre l’activité par ordre de priorité et tirer les leçons.

**Projet final :** définir une stratégie de sauvegarde et réaliser un scénario documenté de restauration après incident.

### Volume 6 — Surveiller, réagir et améliorer la sécurité

1. Ce que la supervision peut — et ne peut pas — détecter.
2. Choisir les événements à journaliser.
3. Centraliser les journaux selon les moyens disponibles.
4. Définir des alertes utiles sans noyer l’équipe.
5. Surveiller les sauvegardes, mises à jour et comptes sensibles.
6. Reconnaître les signes d’un incident de sécurité.
7. Construire une procédure de qualification et d’escalade.
8. Isoler un équipement sans aggraver la situation.
9. Préserver les informations utiles à l’analyse.
10. Communiquer avec la direction, les utilisateurs et les prestataires.
11. Réaliser des contrôles périodiques et des exercices.
12. Mettre à jour le plan d’action et mesurer les progrès.

**Projet final :** organiser un exercice de réponse à incident, du premier signal jusqu’au retour d’expérience.

## Méthode pédagogique commune

Chaque chapitre suivra le même cycle :

1. Situation concrète rencontrée dans une PME.
2. Notions nécessaires, expliquées simplement avant leur emploi.
3. Risque et objectif de la mesure étudiée.
4. Méthode de mise en œuvre, avec prérequis et limites.
5. Vérification : comment savoir si la mesure fonctionne.
6. Erreurs fréquentes et dépannage.
7. Exercice pratique ou décision à prendre.
8. Récapitulatif et contrôle des acquis.

Chaque terme technique est expliqué lors de sa première apparition. Les commandes et réglages sont contextualisés, avec leurs effets, leurs prérequis et un moyen de vérifier le résultat. Les recommandations qui dépendent d’un produit ou d’une version sont signalées comme telles.

## Règles de rigueur documentaire

- Les méthodes et prescriptions doivent être rattachées à des sources fiables et datées.
- Distinguer explicitement obligations juridiques, recommandations officielles, exigences contractuelles et modèles pédagogiques.
- Ne pas inventer de méthode normative, de seuil, de score ou d’obligation.
- Indiquer la version et le statut des référentiels utilisés, notamment lorsqu’un document est un projet ou un document de travail.
- Revalider les sources et le droit applicable avant publication.
- Présenter les exercices et entreprises fictives comme tels.
- Signaler les limites et les hypothèses des recommandations.
