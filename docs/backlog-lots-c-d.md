# Backlog --- Sentiers --- Lots C et D

Projet de tickets : estimations et priorités à valider en équipe (Planning Poker et MoSCoW). Maquettes à compléter. Les modalités de contact et d'adhésion, la date de mise à jour et les comportements proposés sont à confirmer avec le Product Owner. B12 est un bonus, susceptible d'être classé Won't.

Les trois stories B4, B6 et B7 sont proposées pour la production individuelle ; les autres complètent la couverture des lots.

## Lot C

### US01 --- B4

**Titre :** Consulter la fiche détaillée d'un sentier

En tant que randonneur, je veux consulter les informations détaillées d'un sentier afin de préparer ma randonnée sans consulter plusieurs sites.

**Critères d'acceptation**

-   Cas normal : Étant donné un sentier référencé, quand je consulte sa fiche, alors sa description, ses étapes, les équipements, les accès et la galerie s'affichent.
-   Cas d'erreur ou limite : Étant donné un sentier sans photo, quand je consulte sa fiche, alors une mention « Photos indisponibles » apparaît et les autres informations restent accessibles.

**Estimation :** 5 points\
**Priorité :** Must\
**Maquette liée :** À compléter\
**Assigné à :** À confirmer en équipe

------------------------------------------------------------------------

### US02 --- B5

**Titre :** Localiser le point de départ

En tant que randonneur, je veux visualiser le point de départ sur une carte afin de savoir où me rendre.

**Critères d'acceptation**

-   Cas normal : Étant donné un sentier avec des coordonnées, quand je consulte sa fiche, alors un marqueur indique le point de départ.
-   Cas d'erreur ou limite : Étant donné un sentier sans coordonnées, quand je consulte sa fiche, alors un message « Localisation indisponible » apparaît.

**Estimation :** 3 points\
**Priorité :** Should\
**Maquette liée :** À compléter\
**Assigné à :** À confirmer en équipe

------------------------------------------------------------------------

### US03 --- B6

**Titre :** Consulter la météo du jour

En tant que randonneur sportif, je veux consulter la météo du jour au point de départ afin de adapter mon équipement aux conditions.

**Critères d'acceptation**

-   Cas normal : Étant donné des données météo disponibles, quand je consulte la fiche, alors la température, les conditions et le risque de précipitations du jour s'affichent.
-   Cas d'erreur ou limite : Étant donné un service météo indisponible, quand je consulte la fiche, alors un message signale cette indisponibilité sans bloquer la fiche.

**Estimation :** 5 points\
**Priorité :** Should\
**Maquette liée :** À compléter\
**Assigné à :** À confirmer en équipe

------------------------------------------------------------------------

### US04 --- B7

**Titre :** Vérifier l'état du sentier

En tant que randonneur, je veux connaître l'état du sentier et sa date de mise à jour afin de éviter un déplacement vers un sentier fermé ou déconseillé.

**Critères d'acceptation**

-   Cas normal : Étant donné un état connu, quand je consulte la fiche, alors le statut ouvert, fermé ou déconseillé et sa date de mise à jour s'affichent.
-   Cas d'erreur ou limite : Étant donné un état inconnu, quand je consulte la fiche, alors la mention « État non vérifié » apparaît.

**Estimation :** 3 points\
**Priorité :** Should\
**Maquette liée :** À compléter\
**Assigné à :** À confirmer en équipe

------------------------------------------------------------------------

### US05 --- B12

**Titre :** Consulter une fiche hors connexion

En tant que randonneur, je veux consulter hors connexion une fiche déjà ouverte et enregistrée sur mon appareil afin de retrouver les informations en randonnée sans réseau.

**Critères d'acceptation**

-   Cas normal : Étant donné une fiche précédemment ouverte et disponible localement, quand je la consulte sans connexion, alors les informations enregistrées s'affichent.
-   Cas d'erreur ou limite : Étant donné une fiche non enregistrée, quand je tente de la consulter hors connexion, alors un message indique qu'elle est indisponible.

**Estimation :** 8 points\
**Priorité :** Could\
**Maquette liée :** À compléter\
**Assigné à :** À confirmer en équipe

------------------------------------------------------------------------

## Lot D

### US06 --- B8

**Titre :** Enregistrer un sentier favori

En tant que randonneur, je veux enregistrer mes sentiers favoris sur mon appareil afin de retrouver mes itinéraires préférés.

**Critères d'acceptation**

-   Cas normal : Étant donné un sentier non favori, quand je l'ajoute aux favoris, alors il apparaît dans mes favoris et y reste après rechargement.
-   Cas d'erreur ou limite : Étant donné un sentier déjà favori, quand je le retire des favoris, alors il disparaît de la liste.

**Estimation :** 3 points\
**Priorité :** Could\
**Maquette liée :** À compléter\
**Assigné à :** À confirmer en équipe

------------------------------------------------------------------------

### US07 --- B9

**Titre :** S'inscrire à une sortie

En tant que randonneur, je veux m'inscrire à une sortie via un formulaire afin de participer à une randonnée organisée.

**Critères d'acceptation**

-   Cas normal : Étant donné une sortie ouverte aux inscriptions, quand je soumets un formulaire valide, alors une confirmation d'inscription s'affiche.
-   Cas d'erreur ou limite : Étant donné un formulaire avec un champ obligatoire vide ou un courriel invalide, quand je le soumets, alors un message identifie le champ incorrect et aucune inscription n'est validée.

**Estimation :** 5 points\
**Priorité :** Must\
**Maquette liée :** À compléter\
**Assigné à :** À confirmer en équipe

------------------------------------------------------------------------

### US08 --- B11

**Titre :** Contacter l'association

En tant que visiteur, je veux envoyer un message à l'association afin de obtenir des renseignements.

**Critères d'acceptation**

-   Cas normal : Étant donné un formulaire de contact valide, quand je l'envoie, alors une confirmation d'envoi s'affiche après réussite.
-   Cas d'erreur ou limite : Étant donné un formulaire avec un courriel invalide, quand je l'envoie, alors un message d'erreur apparaît et l'envoi est bloqué.

**Estimation :** 3 points\
**Priorité :** Must\
**Maquette liée :** À compléter\
**Assigné à :** À confirmer en équipe

------------------------------------------------------------------------

### US09 --- B11

**Titre :** Consulter les modalités d'adhésion

En tant que visiteur, je veux consulter les modalités d'adhésion afin de savoir comment rejoindre l'association.

**Critères d'acceptation**

-   Cas normal : Étant donné des modalités renseignées, quand je consulte la rubrique adhésion, alors les conditions et la démarche à suivre s'affichent.
-   Cas d'erreur ou limite : Étant donné des modalités indisponibles, quand je consulte la rubrique, alors un message m'invite à contacter l'association.

**Estimation :** 2 points\
**Priorité :** Must\
**Maquette liée :** À compléter\
**Assigné à :** À confirmer en équipe

------------------------------------------------------------------------
