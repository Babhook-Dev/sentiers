# Backlog --- Sentiers

# Yochann (Lot C et D)

## Lot C

### US01 --- B4

**Titre :** Consulter la fiche détaillée d'un sentier

En tant que randonneur, je veux consulter les informations détaillées d'un sentier afin de préparer ma randonnée sans consulter plusieurs sites.

**Critères d'acceptation**

- Cas normal : Étant donné un sentier référencé, quand je consulte sa fiche, alors sa description, ses étapes, les équipements, les accès et la galerie s'affichent.
- Cas d'erreur ou limite : Étant donné un sentier sans photo, quand je consulte sa fiche, alors une mention « Photos indisponibles » apparaît et les autres informations restent accessibles.

**Estimation :** 5 points\
**Priorité :** Must
**Maquette liée :** À compléter\
**Assigné à :** Yochann

---

### US02 --- B5

**Titre :** Localiser le point de départ

En tant que randonneur, je veux visualiser le point de départ sur une carte afin de savoir où me rendre.

**Critères d'acceptation**

- Cas normal : Étant donné un sentier avec des coordonnées, quand je consulte sa fiche, alors un marqueur indique le point de départ.
- Cas d'erreur ou limite : Étant donné un sentier sans coordonnées, quand je consulte sa fiche, alors un message « Localisation indisponible » apparaît.

**Estimation :** 3 points\
**Priorité :** Should\
**Maquette liée :** À compléter\
**Assigné à :** Yochann

---

### US03 --- B6

**Titre :** Consulter la météo du jour

En tant que randonneur sportif, je veux consulter la météo du jour au point de départ afin de adapter mon équipement aux conditions.

**Critères d'acceptation**

- Cas normal : Étant donné des données météo disponibles, quand je consulte la fiche, alors la température, les conditions et le risque de précipitations du jour s'affichent.
- Cas d'erreur ou limite : Étant donné un service météo indisponible, quand je consulte la fiche, alors un message signale cette indisponibilité sans bloquer la fiche.

**Estimation :** 5 points\
**Priorité :** Should
**Maquette liée :** À compléter\
**Assigné à :** Yochann

---

### US04 --- B7

**Titre :** Vérifier l'état du sentier

En tant que randonneur, je veux connaître l'état du sentier et sa date de mise à jour afin de éviter un déplacement vers un sentier fermé ou déconseillé.

**Critères d'acceptation**

- Cas normal : Étant donné un état connu, quand je consulte la fiche, alors le statut ouvert, fermé ou déconseillé et sa date de mise à jour s'affichent.
- Cas d'erreur ou limite : Étant donné un état inconnu, quand je consulte la fiche, alors la mention « État non vérifié » apparaît.

**Estimation :** 3 points\
**Priorité :** Should
**Maquette liée :** À compléter\
**Assigné à :** Yochann

---

### US05 --- B12

**Titre :** Consulter une fiche hors connexion

En tant que randonneur, je veux consulter hors connexion une fiche déjà ouverte et enregistrée sur mon appareil afin de retrouver les informations en randonnée sans réseau.

**Critères d'acceptation**

- Cas normal : Étant donné une fiche précédemment ouverte et disponible localement, quand je la consulte sans connexion, alors les informations enregistrées s'affichent.
- Cas d'erreur ou limite : Étant donné une fiche non enregistrée, quand je tente de la consulter hors connexion, alors un message indique qu'elle est indisponible.

**Estimation :** 8 points\
**Priorité :** Won't
**Maquette liée :** À compléter\
**Assigné à :** Yochann

---

## Lot D

### US06 --- B8

**Titre :** Enregistrer un sentier favori

En tant que randonneur, je veux enregistrer mes sentiers favoris sur mon appareil afin de retrouver mes itinéraires préférés.

**Critères d'acceptation**

- Cas normal : Étant donné un sentier non favori, quand je l'ajoute aux favoris, alors il apparaît dans mes favoris et y reste après rechargement.
- Cas d'erreur ou limite : Étant donné un sentier déjà favori, quand je le retire des favoris, alors il disparaît de la liste.

**Estimation :** 3 points\
**Priorité :** Could\
**Maquette liée :** À compléter\
**Assigné à :** Yochann

---

### US07 --- B9

**Titre :** S'inscrire à une sortie

En tant que randonneur, je veux m'inscrire à une sortie via un formulaire afin de participer à une randonnée organisée.

**Critères d'acceptation**

- Cas normal : Étant donné une sortie ouverte aux inscriptions, quand je soumets un formulaire valide, alors une confirmation d'inscription s'affiche.
- Cas d'erreur ou limite : Étant donné un formulaire avec un champ obligatoire vide ou un courriel invalide, quand je le soumets, alors un message identifie le champ incorrect et aucune inscription n'est validée.

**Estimation :** 5 points\
**Priorité :** Must\
**Maquette liée :** À compléter\
**Assigné à :** Yochann

---

### US09 --- B11

// à revoir avec le client

**Titre :** Consulter les modalités d'adhésion

En tant que visiteur, je veux consulter les modalités d'adhésion afin de savoir comment rejoindre l'association.

**Critères d'acceptation**

- Cas normal : Étant donné des modalités renseignées, quand je consulte la rubrique adhésion, alors les conditions et la démarche à suivre s'affichent.
- Cas d'erreur ou limite : Étant donné des modalités indisponibles, quand je consulte la rubrique, alors un message m'invite à contacter l'association.

**Estimation :** 2 points\
**Priorité :** Must (à voir avec le client)
**Maquette liée :** À compléter\
**Assigné à :** Yochann

---

# Muriel (Lot A)

---

### US010 --- B11

**Titre :** Contacter l'association

En tant qu'utilisateur senior, je veux contacter l'association afin de pouvoir poser mes questions plus facilement.

**Critères d'acceptation**

- Cas normal : Étant donné que j'ouvre la page sur mon navigateur, quand je descends en bas de page, alors les informations de contact sont toujours correctement visibles.
- Cas limite : Etant donné que j'utilise mon téléphone avec un affichage en plus gros caractères, les informations de contact sont toujours visibles, non coupées et intelligibles.

**Estimation :** 2 points\
**Priorité :** Must\
**Maquette liée :** À compléter\
**Assigné à :** Muriel

---

### US11 --- B10, B4

**Titre :** Voir les sorties proposées par l'association.

En tant que bénévole, je veux voir les sorties organisées par l'association dès la page d'accueil dans un calendrier afin de renseigner efficacement les randonneurs intéressés.

**Critères d'acceptation**

- Cas normal : Étant donné le calendrier des sorties, quand je clique sur une sortie, alors la page de cette sortie et toutes ses informations s'affichent.
- Cas limite : Etant donné que la sortie est complète, quand je clique sur "s'inscrire", un message indiquant que la sortie est complète s'affiche.
- Cas limite : Etant donné que des sorties sont complètes, quand je regarde le calendrier, une étiquette "complet" s'affiche sous les sorties correspondantes.

**Estimation :** 3 points\
**Priorité :** Must\
**Maquette liée :** À compléter\
**Assigné à :** Muriel

---

### US010 --- B11

**Titre :** Consulter les actualités

En tant qu'utilisateur, je veux consulter les actualités de l'association afin d'en savoir plus sur les dernières nouvelles de l'association.

**Critères d'acceptation**

- Cas normal : Étant donné la page d'accueil, quand je clique sur le titre d'une actualité, les informations et photos concernant cette actualité s'affiche.
- Cas limite : Etant donné une page d'actualité, quand l'actualité ne comporte pas de photos, la page de l'actualité indique "Pas de photos disponibles".

**Estimation :** 2 points\
**Priorité :** Should\
**Maquette liée :** À compléter\
**Assigné à :** Muriel

---

# Romain (Lots B)

## Lot B

### US13 --- B1

**Titre :** Consulter la liste des sentiers avec photo, difficulté, durée, dénivelé, secteur
En tant que randonneur, je veux consulter la liste des sentier avec leur photo, difficulté, durée, dénivelé, secteur afin de pouvoir choisir une randonnée adapté .

**Critères d'acceptation**

- Cas normal : Etant donné que des sentiers sont enregistrés, quand j'accede a la liste des sentier, alors chaque sentier affiche une photo, sa difficulté, sa durée, son dénivelé et son secteur.
- Cas d'erreur : Etant donné qu'un sentier ne possede pas de photo, quand il apparait dans la liste, alors une image par defaut est affichée.

**Estimation :** 2 points  
**Priorité :** Must  
**Maquette liée :**  
**Assigné à :** Romain

---

### US14 --- B2

**Titre :** Filtrer par difficulté, durée, secteur, et trier
En tant que randonneur, je veux filtrer les sentier par critere afin de pouvoir trouver plus facilement les randonnée qui me corresponde.

**Critères d'acceptation**

- Cas normal : Etant donné que je consulte la liste des sentier, quand je selectionne une difficulté, une durée et un secteur, alors seuls les sentier correspondant a tous les critère selectionnés apparaissent.
- Cas D'erreur : Etant donné qu'aucun sentier ne correspond aux filtre selectionnés, quand je les applique, alors un message m'indique qu'aucun resultat n'a ete trouver.

**Estimation :** 3 points  
**Priorité :** Must  
**Maquette liée :**  
**Assigné à :** Romain

---

### US15 --- B3

**Titre :** Rechercher un sentier par nom
En tant que randonneur, je veux rechercher un sentier par son nom afin de pouvoir retrouver rapidement un parcours précis.

**Critères d'acceptation**

- Cas normal : Étant donné Etant donné que je suis sur la liste des sentiers, quand je saisis le nom d'un sentier dans la barre de recherche, alors les sentiers correspondant s'affichent.
- Cas d'erreur : Etant donné qu'aucun sentier correspondants au nom recherché, quand je valide ma recherche, alors un message m'indique qu'aucun resultat n'a ete trouver.

**Estimation :** 1 points  
**Priorité :** Must  
**Maquette liée :**  
**Assigné à :** Romain

---
