# Analyse des livraisons en Île-de-France

**PySpark · Spark SQL · Analyse géospatiale**

Où se concentrent les commandes et comment évolue la vitesse des livreurs au fil de la journée ? Le notebook croise le journal des commandes avec les positions GPS enregistrées chaque minute à Paris et en petite couronne.

[Parcourir le notebook](notebooks/exercice_livraisons.ipynb) · [Voir les contrôles](resultats/verification_notebook.json) · [Explorer les vitesses](resultats/10_03_heatmap_vitesses.png)

| Clients | Commandes | Événements de livraison ou d’échec | Contrôles réussis |
| ---: | ---: | ---: | ---: |
| 8 000 | 271 617 | 279 902 | 12 / 12 |

![Répartition géographique des livraisons](resultats/10_02_carte_livraisons.png)

## Architecture et préparation des données

```mermaid
flowchart TD
    A["Catalogue produits"] --> E["Lignes de commande · prix × quantité"]
    B["Journal des commandes"] --> E
    B --> F["Cycle et tentatives par commande"]
    C["Traces GPS mensuelles"] --> G["Sessions de livraison par livreur et jour"]
    F --> H["Rattachement temporel des événements"]
    G --> H
    E --> I["Agrégats ventes et clients"]
    H --> I
    D["Communes · CSV / GeoJSON"] --> J["Rattachement géographique"]
    I --> J
    H --> J
    J --> K["Cartes, heatmaps et rapport de vérification"]
```

| Transformation | Justification métier |
| --- | --- |
| Schémas Spark explicites et identifiant véhicule extrait du chemin GPS | Stabiliser les types et relier les traces au bon véhicule. |
| Calcul du montant par ligne puis agrégation par commande | Conserver une unité financière unique, indépendamment des tentatives. |
| Fenêtres temporelles par livreur et par jour | Isoler les épisodes de livraison et éviter de relier deux journées. |
| Jointure sur livreur, jour et intervalle de livraison | Rattacher les événements signés ou échoués au bon épisode. |
| Position moyenne des livraisons signées puis commune la plus proche | Produire une vue géographique des clients et des livraisons. |

**Contrôles qualité.** Le [rapport enregistré](resultats/verification_notebook.json) contient 12 contrôles : unicité et complétude client, conservation des commandes et du chiffre d’affaires, rattachement exhaustif et sans doublon des événements, cohérence des communes et des taux, segmentation et conservation des signatures cartographiées. Tous sont réussis dans le résultat sauvegardé ; aucun nouveau calcul n’est revendiqué.

## Du journal de bord à la carte

Une commande peut donner lieu à plusieurs tentatives. Pour mesurer le chiffre d’affaires, il faut compter chaque commande une seule fois. Pour analyser les déplacements, chaque tentative compte.

Le notebook vérifie que les jointures conservent les commandes et le chiffre d’affaires, puis que chaque événement de livraison ou d’échec est rattaché une seule fois. Les 8 000 clients ont une position dans le résultat enregistré.

## Comparer les rythmes de livraison

| [Volume de commandes](resultats/10_01_heatmap_commandes.png) | [Vitesse des véhicules](resultats/10_03_heatmap_vitesses.png) |
| --- | --- |
| ![Carte de chaleur des commandes](resultats/10_01_heatmap_commandes.png) | ![Carte de chaleur des vitesses](resultats/10_03_heatmap_vitesses.png) |

Pour explorer un pic de demande, repérer le créneau sur la première figure, puis relever la vitesse mesurée sur la seconde. Chaque figure possède sa propre échelle de couleurs.

## Reproduire l’analyse

Ouvrir le notebook dans un environnement PySpark et renseigner les chemins des fichiers CSV du catalogue, des commandes, des communes et des traces GPS mensuelles.

Les [graphiques](resultats/) et le rapport de vérification se consultent directement sur GitHub.
