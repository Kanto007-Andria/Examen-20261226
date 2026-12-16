# Journal de travail – TP Préparation Examen (sujet B : coopérative de tracteurs)

> Fichier à remplir **en parallèle** du travail et à rendre avec le projet.
> Renseigner chaque section au fur et à mesure, sans attendre la fin. Les heures sont notées au moment réel de l'action.

---

## 1. Identification du groupe

| Champ | Valeur |
|---|---|
| Promotion | dsp6|
| Groupe (numéro ou nom) |Henintsoa-Anja |
| Lien du dépôt Git |https://github.com/Kanto007-Andria/5074.git |
| SGBD choisi (MySQL ou PostgreSQL) | sqlite|
| Heure de début du TP |08:30|
| Heure de fin du TP | |

### Membres du binôme

| Nom et prénom | Numéro d'étudiant | Adresse e-mail | Compte Git |
|---|---|---|---|
| RAVAOARISOA Ranjanoro|ETU4803 |ranjaravaoarisoa@gmail.com |Anja4803 |
| ANDRIANADRASANA Henintsoa Kanto Maeva|ETU5074 |kantomaeva42@gmail.com |Kanto007-Andria|

---

## 2. Répartition du travail

Indiquer pour chaque étape le responsable principal, l'heure de début et l'heure de fin.

| Étape | Responsable (E1, E2 ou les deux) | Début | Fin | Terminée (oui, non, partielle) |
|---|---|---|---|---|
| 1. Conception et base de données |E2 |10:11 |10:48 | oui|
| 2. Requêtes SQL : activité et bénéfices |E2 |11:10 |11:30 |oui |
| 3. Pannes et disponibilité | E1|11:30 |12 | oui|
| 4. Salaire et pourcentages modifiables |E1 |12 |12:39 | oui|
| 5. Application web (3 pages) | | | | |
| Bonus : interventions les plus rentables | | | | |
| Bonus : taux de pannes mensuel | | | | |

### Commits principaux

| Heure | Auteur | Message du commit | Étape concernée |
|---|---|---|---|
|11 |E2 |Test-bebefice-activite |etape1 -etape3:3|
| | | | |
| | | | |

---

## 3. Étape 1 – Conception et base de données

### 3.1 Tables identifiées


| Table | Rôle | Colonnes principales |
|---|---|---|
| tracteur | Enregistre les tracteurs de la coopérative | id, immatriculation, modele |
| chauffeur | Enregistre les chauffeurs de la coopérative | id, nom, telephone |
| parcelle | Répertorie les parcelles des clients connues à l'avance et leur superficie | id, nom, client, surface_ha |
| affectation | Associe un tracteur et un chauffeur fixes pour toute une journée | id, date_jour, id_tracteur, id_chauffeur |
| intervention | Enregistre chaque travail réalisé sur une parcelle durant une affectation | id, id_affectation, id_parcelle, date_heure_debut, date_heure_fin, montant_recette, montant_gasoil |

### 3.2 Schéma (MCD ou MLD)

Coller ici le schéma (image ou texte) :

```text
tracteur (id PK, immatriculation, modele)
chauffeur (id PK, nom, telephone)
parcelle (id PK, nom, client, surface_ha)
affectation (id PK, date_jour, #id_tracteur FK, #id_chauffeur FK)
intervention (id PK, #id_affectation FK, #id_parcelle FK, date_heure_debut, date_heure_fin, montant_recette, montant_gasoil)

Relations :
- tracteur (1,n) ---- (1,1) affectation
- chauffeur (1,n) ---- (1,1) affectation
- affectation (1,n) ---- (1,1) intervention
- parcelle (1,n) ---- (1,1) intervention

```

### 3.3 Choix de conception à justifier

- Où est enregistré le couple chauffeur et tracteur pour une journée ?
  Réponse :Où est enregistré le couple chauffeur et tracteur pour une journée ?
  Réponse : Dans la table `affectation` (`date_jour`, `id_tracteur`, `id_chauffeur`).
- Comment est modélisée la panne (période avec date de début et date de fin) ?
  Réponse :
- Où est stocké le montant de recette minimum par tracteur ?
  Réponse :
- Où sont stockés les pourcentages de salaire (6 % et 20 %) ?
  Réponse :
  

### 3.4 Script de création et données de test

Fichiers du dépôt : `database/init.php` (et `database/app.sqlite` généré lors de l'exécution).

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE tracteur (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    immatriculation TEXT NOT NULL UNIQUE,
    modele TEXT NOT NULL
);

CREATE TABLE chauffeur (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nom TEXT NOT NULL,
    telephone TEXT NOT NULL
);

CREATE TABLE parcelle (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nom TEXT NOT NULL,
    client TEXT NOT NULL,
    surface_ha REAL NOT NULL
);

CREATE TABLE affectation (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    date_jour DATE NOT NULL,
    id_tracteur INTEGER NOT NULL,
    id_chauffeur INTEGER NOT NULL,
    UNIQUE(date_jour, id_tracteur),
    UNIQUE(date_jour, id_chauffeur),
    FOREIGN KEY (id_tracteur) REFERENCES tracteur(id),
    FOREIGN KEY (id_chauffeur) REFERENCES chauffeur(id)
);

CREATE TABLE intervention (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    id_affectation INTEGER NOT NULL,
    id_parcelle INTEGER NOT NULL,
    date_heure_debut DATETIME NOT NULL,
    date_heure_fin DATETIME NOT NULL,
    montant_recette REAL NOT NULL,
    montant_gasoil REAL NOT NULL,
    FOREIGN KEY (id_affectation) REFERENCES affectation(id),
    FOREIGN KEY (id_parcelle) REFERENCES parcelle(id)
);
```

Jeu de données : **3 tracteurs**, **3 chauffeurs**, **6 parcelles**, **6 affectations** et **10 interventions** réparties sur **3 jours** (14, 15 et 16 décembre 2026).

---
## 4. Étape 2 – Requêtes SQL : activité et bénéfices

### Demande 1 – Liste par jour des tracteurs et du chauffeur (hectares, recette, gasoil)

```sql
SELECT 
    a.date_jour,
    t.immatriculation,
    t.modele,
    c.nom AS chauffeur,
    COALESCE(SUM(p.surface_ha), 0) AS hectares_travailles,
    COALESCE(SUM(i.montant_recette), 0) AS montant_recette,
    COALESCE(SUM(i.montant_gasoil), 0) AS montant_gasoil
FROM affectation a
JOIN tracteur t ON a.id_tracteur = t.id
JOIN chauffeur c ON a.id_chauffeur = c.id
LEFT JOIN intervention i ON i.id_affectation = a.id
LEFT JOIN parcelle p ON i.id_parcelle = p.id
GROUP BY a.id
ORDER BY a.date_jour DESC, t.immatriculation ASC;
```

Résultat obtenu (copie du tableau ou capture) :

```text
Date       | Tracteur                       | Chauffeur           | Hectares travaillés | Montant recette | Montant gasoil
-----------+--------------------------------+---------------------+---------------------+-----------------+---------------
2026-12-16 | 1904 TAF - New Holland TT75    | Rasoanaivo Mamy     | 3.5 ha              | 225000 Ar       | 52000 Ar
2026-12-16 | 7390 TAE - John Deere 5050D    | Rakotomalala Jean   | 5 ha                | 330000 Ar       | 78000 Ar
2026-12-15 | 4812 TAD - Massey Ferguson 240 | Rakotomalala Jean   | 5.5 ha              | 340000 Ar       | 80000 Ar
2026-12-15 | 7390 TAE - John Deere 5050D    | Randrianarisoa Hery | 4.2 ha              | 275000 Ar       | 65000 Ar
```

Difficultés rencontrées : Regroupe par `affectation.id` (et non uniquement par date) afin de séparer chaque binôme tracteur/chauffeur sur une même journée et éviter de fausser les sommes lors des jointures multiples.

### Demande 2 – Total du bénéfice par tracteur

```sql
SELECT 
    t.immatriculation,
    t.modele,
    COALESCE(SUM(i.montant_recette - i.montant_gasoil), 0) AS benefice
FROM tracteur t
LEFT JOIN affectation a ON t.id = a.id_tracteur
LEFT JOIN intervention i ON a.id = i.id_affectation
GROUP BY t.id
ORDER BY benefice DESC;
```

Résultat obtenu :

```text
Tracteur                       | Bénéfice
-------------------------------+----------
7390 TAE - John Deere 5050D    | 462000 Ar
4812 TAD - Massey Ferguson 240 | 260000 Ar
1904 TAF - New Holland TT75    | 173000 Ar
```

Vérification manuelle d'au moins un total (calcul à la main) :
* Pour le tracteur **`4812 TAD - Massey Ferguson 240`** (utilisé le 15/12/2026 par Rakotomalala Jean) :
  * Intervention 1 (Parcelle Antanety) : 160 000 - 38 000 = 122 000 Ar
  * Intervention 2 (Parcelle Vinaninkarena) : 180 000 - 42 000 = 138 000 Ar
  * **Total** : 122 000 + 138 000 = **260 000 Ar** (conforme au résultat SQL).

### Demande 3 – Total du bénéfice par jour

```sql
SELECT 
    a.date_jour,
    COALESCE(SUM(i.montant_recette - i.montant_gasoil), 0) AS benefice
FROM affectation a
LEFT JOIN intervention i ON a.id = i.id_affectation
GROUP BY a.date_jour
ORDER BY a.date_jour DESC;
```

Résultat obtenu :

```text
Date       | Bénéfice
-----------+----------
2026-12-16 | 425000 Ar
2026-12-15 | 470000 Ar
```


## 5. Étape 3 – Pannes et disponibilité

### Demande 4 – Tracteurs disponibles à une date donnée

Dates testées (au moins une date avec panne, une date sans panne, une date en limite de période) :

| Date testée | Tracteurs attendus | Tracteurs obtenus | Conforme |
|---|---|---|---|
| 16/12/2026 | 4812 TAD, 7390 TAE | 4812 TAD, 7390 TAE | Oui |
| 18/12/2026 | 4812 TAD, 7390 TAE, 1904 TAF | 4812 TAD, 7390 TAE, 1904 TAF | Oui |
| 17/12/2026 | 4812 TAD, 7390 TAE | 4812 TAD, 7390 TAE | Oui |

```sql
SELECT
    t.id,
    t.immatriculation,
    t.modele
FROM tracteur t
WHERE NOT EXISTS (
    SELECT 1
    FROM panne p
    WHERE p.id_tracteur = t.id
    AND DATE(p.date_debut) <= DATE('2026-12-16')
    AND DATE(p.date_fin) >= DATE('2026-12-16')
)
ORDER BY t.immatriculation;
```

---

## 6. Étape 4 – Salaire des chauffeurs

### Demande 5 – Salaire journalier de chaque chauffeur

Règle appliquée : 20 % si recette journalière ≥ recette minimum, 6 % sinon.

```sql
SELECT
    a.date_jour,
    c.nom AS chauffeur,
    t.immatriculation,
    SUM(i.montant_recette) AS recette_journaliere,
    t.recette_minimum,

    CASE
        WHEN SUM(i.montant_recette) >= t.recette_minimum
        THEN 20
        ELSE 6
    END AS pourcentage,

    ROUND(
        SUM(i.montant_recette) *
        CASE
            WHEN SUM(i.montant_recette) >= t.recette_minimum
            THEN 20
            ELSE 6
        END / 100,
        2
    ) AS salaire

FROM affectation a
JOIN chauffeur c ON a.id_chauffeur = c.id
JOIN tracteur t ON a.id_tracteur = t.id
JOIN intervention i ON i.id_affectation = a.id

GROUP BY a.id
ORDER BY a.date_jour DESC;
```

Résultat obtenu :

```text
Date        | Chauffeur            | Tracteur  | Recette journalière | Recette minimum | Pourcentage | Salaire
------------|----------------------|-----------|---------------------|-----------------|-------------|----------
2026-12-16  | Rasoanaivo Mamy      | 1904 TAF  | 225000 Ar           | 90000 Ar        | 20 %        | 45000 Ar
2026-12-16  | Rakotomalala Jean    | 7390 TAE  | 330000 Ar           | 120000 Ar       | 20 %        | 66000 Ar
2026-12-15  | Randrianarisoa Hery  | 7390 TAE  | 275000 Ar           | 120000 Ar       | 20 %        | 55000 Ar
2026-12-15  | Rakotomalala Jean    | 4812 TAD  | 340000 Ar           | 100000 Ar       | 20 %        | 68000 Ar

```

### Modification des pourcentages

Méthode choisie pour conserver les anciens salaires corrects (historique, date d'effet, autre) :

Schéma de la table des pourcentages :![alt text](<Capture d’écran du 2026-12-16 12-28-49.png>)

```sql
CREATE TABLE parametre_salaire (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    date_application DATE NOT NULL,
    pourcentage_bas REAL NOT NULL,
    pourcentage_haut REAL NOT NULL
);
```

Test réalisé (avant et après modification) :

| Chauffeur | Jour | Salaire avant modification | Salaire après modification | Identique pour les anciens jours |
|---|---|---:|---:|---|
| Rakotomalala Jean | 15/12/2026 | 68 000 Ar | 68 000 Ar | Oui |
| Randrianarisoa Hery | 15/12/2026 | 55 000 Ar | 55 000 Ar | Oui |
| Rasoanaivo Mamy | 16/12/2026 | 45 000 Ar | 45 000 Ar | Oui |
| Rakotomalala Jean | 16/12/2026 | 66 000 Ar | 66 000 Ar | Oui |

---

## 7. Étape 5 – Application web (PHP Flight MVC)

### 7.1 Structure du projet

| Élément | Fichier ou dossier |
|---|---|
| Fichier de routes |app/config/routes.php|
| Contrôleurs |app/Controllers/Cooperative.php |
| Modèles ou accès base de données |app/Models/CooperativeModel.php |
| Vues |app/views/ (cooperative.php, ajouter_intervention.php, liste_jour.php, salaire_chauffeur.php, disponibilite.php, stats.php) |
| Configuration de la base | app/config/config.php et database/init.php (database/app.sqlite)  |

### 7.2 Pages réalisées

| Page | Route | Contrôleur et méthode | Réalisée (oui, non, partielle) | Responsable |
|---|---|---|---|---|
| Saisie d'une intervention | | | | |
| Liste par jour avec filtre sur la date | | | | |
| Salaire journalier et modification des pourcentages | | | | |

### 7.3 Captures d'écran

Ajouter les images dans le dossier `captures/` du dépôt et les référencer :

- Saisie d'une intervention : `![saisie](captures/saisie.png)`
- Liste par jour : `![liste](captures/liste.png)`
- Salaire : `![salaire](captures/salaire.png)`

### 7.4 Fonctionnalités non terminées ou limites connues

- Absence de contrôle des chevauchements d'heures entre deux interventions d'un même chauffeur au cours d'une même journée lors de la saisie (seule l'unicité du couple tracteur/chauffeur par jour est vérifiée).
- Absence de formulaire web dédié pour enregistrer ou modifier directement une panne de tracteur ou ajouter de nouveaux tracteurs, chauffeurs et parcelles (gérés uniquement via la base de données).
- Interface utilisateur volontairement sobre (HTML brut sans framework CSS) et absence d
---

## 8. Bonus (si le temps le permet)

### Interventions les plus rentables par jour

```sql
SELECT 
    a.date_jour,
    p.nom AS parcelle,
    t.immatriculation,
    c.nom AS chauffeur,
    MAX(i.montant_recette - i.montant_gasoil) AS benefice
FROM intervention i
JOIN affectation a ON i.id_affectation = a.id
JOIN parcelle p ON i.id_parcelle = p.id
JOIN tracteur t ON a.id_tracteur = t.id
JOIN chauffeur c ON a.id_chauffeur = c.id
GROUP BY a.date_jour
ORDER BY a.date_jour DESC;
```

### Taux de pannes par mois (en pourcentage, 22 jours de travail par mois)

```sql
SELECT 
    t.immatriculation,
    t.modele,
    strftime('%Y-%m', p.date_debut) AS mois,
    SUM(julianday(DATE(p.date_fin)) - julianday(DATE(p.date_debut)) + 1) AS jours_panne,
    ROUND((SUM(julianday(DATE(p.date_fin)) - julianday(DATE(p.date_debut)) + 1) * 100.0) / 22, 2) AS taux_panne
FROM tracteur t
LEFT JOIN panne p ON t.id = p.id_tracteur
GROUP BY t.id, mois
ORDER BY mois DESC;
```

---

## 9. Usage de l'IA

Lister **chaque** prompt utilisé (assistant IA, moteur de recherche, forum), sans en omettre.


| N° | Heure | Étudiant | Outil | Prompt envoyé (copie intégrale) | Utilisation de la réponse (reprise telle quelle, adaptée, rejetée) |
|---|---|---|---|---|---|
| 1 | 11:10 | E2 | Google | Comment modéliser en SQLite le fait qu'un chauffeur et un tracteur restent fixes sur une journée avec plusieurs interventions sur des parcelles connues à l'avance ? | Adaptée (création de la table intermédiaire `affectation` avec contraintes `UNIQUE` dans notre fichier `database/init.php`) |
| 2 | 11:45 | E2 | Google | Requête SQL SQLite pour afficher par jour le tracteur, le chauffeur, le total des hectares travaillés, la recette et le gasoil | Adaptée (intégration de la requête dans notre méthode `getListeParJour()` de `CooperativeModel.php` en l'ajustant à nos noms de colonnes) |
| 3 | 12:25 | E2 | Google | Erreur FlightPHP : Uncaught Error: Class "App\Middlewares\AuthMiddleware" not found dans routes.php | Reprise telle quelle (suppression de l'appel au middleware dans `app/config/routes.php` car pas d'authentification requise) |
| 4 | 13:15 | E2 | Google | Comment filtrer une requête SQL GROUP BY par date en PHP PDO quand un champ input date est soumis en GET ? | Adaptée (ajout de la condition `WHERE a.date_jour = ...` dans notre fonction `getListeParDate()` et liaison avec notre vue `liste_jour.php`) |
| 5 | 14:15 | E2 | Google | Calcul SQLite du nombre de jours entre deux dates avec julianday pour calculer un taux de panne mensuel sur 22 jours ouvrables | Adaptée (utilisation de `julianday(DATE(date_fin)) - julianday(DATE(date_debut)) + 1` dans notre méthode `getTauxPannesParMois()`) |


### Exemple de réponse de l'IA corrigée ou rejetée

Décrire un cas où la réponse proposée était fausse ou inadaptée, et la correction apportée :

### Exemple de réponse de l'IA corrigée ou rejetée

Décrire un cas où la réponse proposée était fausse ou inadaptée, et la correction apportée :

- **Modélisation initiale trop simple (rejetée) :** Au début, la proposition mettait le nom de la parcelle en texte libre dans la table `intervention` et ne contenait que 5 interventions sur 2 jours. On a corrigé ça en créant une vraie table `parcelle` (avec sa surface en hectares connue à l'avance), une table `affectation` pour bloquer le binôme chauffeur/tracteur sur la journée, et on a complété les données de test pour avoir 10 interventions sur 3 jours.
- **Erreur de routes et middleware (corrigée) :** Le code proposé gardait le `AuthMiddleware` du projet de départ et mettait `app\` en minuscule, ce qui bloquait le site en erreur 500. On a supprimé le middleware inutile et corrigé le namespace en `App\`.

---

## 10. Bilan

### Fonctionnalités opérationnelles

- Création de la base SQLite (`tracteur`, `chauffeur`, `parcelle`, `affectation`, `intervention`, `panne`, `parametre_salaire`) avec jeu de données de test sur 3 jours.
- Calculs SQL et affichage des bilans : activité par jour, bénéfice par tracteur et par jour, interventions les plus rentables et taux de pannes mensuel (base 22 jours).
- Application web PHP Flight MVC complète : formulaire d'ajout d'intervention, liste journalière filtrable par date, disponibilité des tracteurs et calcul des salaires avec modification des pourcentages.

### Points bloquants restants

- Aucun point bloquant sur les fonctionnalités demandées ; seul le contrôle de chevauchement d'heures entre deux interventions d'un même chauffeur dans une même journée n'est pas encore bloqué automatiquement lors de la saisie.

### Apprentissages principaux (3 lignes maximum par étudiant)

- **Étudiant 1 :** Maîtrise des requêtes SQL avancées sous SQLite (`NOT EXISTS`, sous-requêtes corrélées pour l'historique des taux de salaire, calcul de durée avec `julianday`) et intégration dans le modèle MVC de FlightPHP.
- **Étudiant 2 :**  Structuration d'une application web complète en PHP Flight MVC avec SQLite (conception des tables, requêtes de regroupement `GROUP BY` et `SUM`, formulaires d'insertion et filtres par date).


### Déclaration

Nous déclarons que chaque membre du binôme peut expliquer l'ensemble du code et des requêtes rendus.

Signatures (noms) : 
henintsoa
anja
