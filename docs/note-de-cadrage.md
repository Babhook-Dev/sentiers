# Note de cadrage — Sentiers

**Babhook Dev** · Projet Sentiers  
**Version :** 1.0 — Brouillon · **Date :** [03/12/2026]

---

## 1. Contexte et commanditaire

**Commanditaire :** [Nom de l’association] / Josiane NATHALIE, secrétaire de l'association

**Contexte et problématique :** Vous êtes une association de randonnée souhaitant renouveler son site internet et avoir une application web, pour vos adhérents et non-adhérents, recensant les sentiers de la Réunion et les actualités de l'association.

## 2. Objectifs

| Objectif     | Critère mesurable                                                                                                   |
| ------------ | ------------------------------------------------------------------------------------------------------------------- |
| Objectif 1 | Avoir toutes les informations necessaires à l'organisation de sa randonnée dans les meilleures conditions en 1 page             |
| Objectif 2 | Permettre de s'inscrire à une sorties organisées par l'association en moins de 15 minutes sur téléphone           | 
| Objectif 3 | Trouver une randonnée adaptée à ses besoins grâce aux filtres en moins de 5 minutes                                 |

## 3. Utilisateurs

| Persona | Profil et besoin principal                                          |
| ------- | ------------------------------------------------------------------- |
| Thomas  | Randonneur sportif recherchant un itinéraire adapté à ses critères. |
| Marie   | Personnage âgée et malvoyante, a besoin d'un site adapté            |
| Manon   | Bénévole à l'association, faciliter le partage des informations     |

## 4. Périmètre

**Inclus :**

- Indispensable : Liste des sentiers / Fiches détaillées des sentiers / Filtres / Coordonnées de l'association / Formulaire d'inscription aux sorties / Calendrier / Recherche d'après nom du sentier /
- Important : Actualités de l'association / Etat des sentiers / Météo / Localisation du point de départ /
- Souhaitable : Favoris

**Exclus :** Cartes accessibles hors connexion

## 5. Contraintes

| Domaine        | Contrainte retenue                     |
| -------------- | -------------------------------------- |
| Délais         | V1 mise en ligne mi-janvier, application complète le 01/03/2027         |
| Technique      | Mobile d'abord ; Optimisé réseau faible ; choix techniques proposés : HTML5, CSS3, JavaScript moderne, framework front (React, Vite, Vue), Wordpress, Hébergement statique gratuit |
| Accessibilité  | Niveau AA du RGAA sur les pages principales                  |
| RGPD           | Formulaire d'inscription = données personnelles ; consentement, finalité, durée de conservation, mentions légales  |
| Éco-conception | Pages légères (moins de 1Mo par page, images optimisées)                    |
| Charte graphique | Logo existant, charte à proposer                  |

## 6. Risques et parades

| Risque     | Parade (action préventive ou corrective) |
| ---------- | ---------------------------------------- |
| Données incorrectes | Validation des saisies                                 |
| Vols de données | Pas d'injection de code dans les pages                                 |
| Exploitation des failles de sécurité | Dépendances à jour                                 |

## 7. Organisation

| Membre                     | Lot(s) | Rôle du sprint 0     |
| -------------------------- | ------ | ------------------ |
| Muriel GOVINDARETTY        | A      | Scrum Master       |
| Romain AMOILEOLE           | B      | Référent livraison |
| Yochann FAVRE PETIT MERMET | C et D | Référent qualité   |

**Rituels :** Daily : lundi à 8h / mardi à jeudi à 15h45 / vendredi à 11h  
**Outils :** GitHub, VS Code, Trello, Whatsapp  
**Fonctionnement :** Répartition des tâches, relecture et validation

## 8. Planning

| Jalon | Date de livraison  | Livrable attendu |
| ----- | ------ | ---------------- |
| J1    | 10/12/2026 | Compte rendu du kick-off, note de cadrage, personas, backlog priorisé et estimé, planning des jalons, dépôt et tableau en place |
| J2    | [Date] | Arborescence, zonings et wireframes mobile et ordinateur, charte graphique, système de design, maquettes, prototype cliquable, note de conformité (accessibilité, RGPD, éco-conception)       |
| J3    | [Date] | Site statique adaptatif, conforme aux maquettes, publié sur un hébergement de test, README      |
| J4    | [Date] | Site vitrine WordPress (thème enfant ou thème de blocs personnalisé), contenus, mentions légales, sauvegarde, audit SEO et performance, guide d'utilisation pour le client       |
| J5    | [Date] | Liste générée depuis les données, filtres, recherche, tri, menu mobile, formulaire validé, favoris     |
| J6    | [Date] | Données chargées par requête asynchrone, météo, carte, gestion des erreurs et de l'attente    |
| J7    | [Date] | Application monopage : composants, routage, état, appels d'API      |
| J8    | [Date] | Plan de tests, tests automatisés, rapport d'audit (sécurité, accessibilité, performance), cahier de recette rempli, PV de recette, note de version, documentation, soutenance de 20 min      |

## 9. Charge de travail

| Lot                             | Must | Should | Could | Won’t\* | Total retenu |
| ------------------------------- | ---: | -----: | ----: | ------: | -----------: |
| A — Accueil et navigation       |    2 |      1 |     — |       — |            3 |
| B — Liste et filtres            |    3 |      — |     — |       — |            3 |
| C — Fiche, carte et météo ; Sorties, favoris et contact       |   3  |      3 |     1 |       1 |            7 |
| **Total (points)**              |    8 |      4 |     1 |       1 |            13 |

**Charge totale du backlog :** 14 points  
**Charge retenue pour cette version :** 13 points 
**Part des Must :** [8 / 13 × 100] = 62%.

---
