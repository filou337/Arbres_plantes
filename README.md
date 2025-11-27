# 🌳 Arbres plantés par projet – Analyse & Dashboard Power BI

Ce dépôt présente une analyse des **arbres plantés par projet** (programmes de reforestation, actions RSE, projets municipaux, etc.), accompagnée d’un **dashboard interactif Power BI** permettant de suivre l’impact des différentes initiatives.

---

## 🎯 Objectifs du projet

- Centraliser les données d’arbres plantés par projet dans un fichier unique.
- Suivre le **volume d’arbres plantés** dans le temps et par périmètre (projet, localisation, type d’essence, etc.).
- Mettre à disposition un **rapport Power BI** simple à utiliser pour :
  - piloter les engagements environnementaux,
  - communiquer auprès des parties prenantes (équipe, direction, partenaires),
  - identifier les projets les plus impactants.

---

## 🗂 Contenu du dépôt

- `arbres-plantes-par-projet.xlsx`  
  Fichier Excel contenant les données sources sur les arbres plantés.

- `arbres-plantes-par-projet.pbix`  
  Fichier Power BI Desktop avec le **dashboard interactif** construit à partir du fichier Excel.

> Tu peux ajouter plus tard un `README_en.md`, un dossier `images/` pour des captures d’écran, ou un dossier `docs/` si tu détailles la méthodologie.

---

## 📊 Structure des données (Excel)

Le fichier `arbres-plantes-par-projet.xlsx` regroupe les principales informations nécessaires au suivi des projets de plantation.

Exemple de colonnes typiques (à adapter selon ton fichier) :

| Colonne              | Description                                               |
|----------------------|-----------------------------------------------------------|
| `Projet`             | Nom ou code du projet de plantation                      |
| `Organisation`       | Porteur du projet (ville, ONG, entreprise, etc.)        |
| `Localisation`       | Pays / région / ville / site                             |
| `Date_plantation`    | Date (ou période) de plantation                          |
| `Nombre_arbres`      | Nombre d’arbres plantés                                  |
| `Essence`            | Type d’arbre / espèce plantée                            |
| `Type_projet`        | (Optionnel) Reboisement, agroforesterie, urbain, etc.   |
| `Commentaire`        | (Optionnel) Notes ou précisions sur le projet           |

> Si les noms de colonnes sont différents, tu peux les préciser ici pour que le README reste parfaitement aligné avec ton fichier.

---

## 📈 Dashboard Power BI

Le fichier `arbres-plantes-par-projet.pbix` propose un **rapport interactif** construit à partir du fichier Excel.

### Principales fonctionnalités (exemples à adapter)

- **Vue globale** :
  - Nombre total d’arbres plantés
  - Nombre de projets
  - Répartition par année / période

- **Analyses par dimension** :
  - Arbres plantés par **projet**
  - Arbres plantés par **localisation** (pays / région / ville)
  - Arbres plantés par **type d’essence** ou type de projet

- **Filtres (slicers)** :
  - Année / période
  - Projet
  - Localisation
  - Type d’essence / type de projet

Tu peux ajouter dans ce README une capture d’écran du dashboard, par exemple dans un dossier `images/`, puis :

```markdown
![Aperçu du dashboard Power BI](images/dashboard_apercu.png)
