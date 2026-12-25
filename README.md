# Analyse des livraisons en Île-de-France

**PySpark · Spark SQL · Analyse géospatiale**

Où se concentrent les commandes et comment évolue la vitesse des livreurs au fil de la journée ? Le notebook croise le journal des commandes avec les positions GPS enregistrées chaque minute à Paris et en petite couronne.

[Parcourir le notebook](notebooks/exercice_livraisons.ipynb) · [Voir les contrôles](resultats/verification_notebook.json) · [Explorer les vitesses](resultats/10_03_heatmap_vitesses.png)

| Clients | Commandes | Événements de livraison ou d’échec | Contrôles réussis |
| ---: | ---: | ---: | ---: |
| 8 000 | 271 617 | 279 902 | 12 / 12 |

![Répartition géographique des livraisons](resultats/10_02_carte_livraisons.png)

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
