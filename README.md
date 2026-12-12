# Segmentation de la clientèle bancaire (RFM et Pareto)

Analyse de **962 134 transactions** bancaires réalisées par **822 412 clients**, pour répondre à deux questions marketing :

1. **Qui sont les clients qui font le chiffre d'affaires ?** Analyse de Pareto (règle des 20/80).
2. **Comment adapter la relation à chaque type de client ?** Segmentation RFM (Récence, Fréquence, Montant) en segments actionnables.

Le résultat est un **tableau de bord Tableau** interactif, accompagné d'une stratégie marketing par segment.

![Tableau](https://img.shields.io/badge/Tableau-E97627?logo=tableau&logoColor=white)

![Tableau de bord](images/dashboard.jpg)

---

## Résultat clé

> **20 % des clients génèrent 76 % du chiffre d'affaires.**

La concentration est forte : une petite partie de la clientèle porte l'essentiel de la valeur. La stratégie marketing distingue donc systématiquement les clients du **Top 20 %** des autres, au sein de chaque segment RFM.

---

## Données

- Un jeu de données public de transactions bancaires (Inde, août à octobre 2016), nettoyé puis traduit en français.
- **Champs utilisés** : identifiant de transaction, identifiant client, date et montant de la transaction, localité du client.

| Indicateur | Valeur |
|---|---|
| Transactions | 962 134 |
| Clients distincts | 822 412 |
| Période | 1er août – 21 octobre 2016 |

---

## Le tableau de bord

Le classeur `segmentation_client_rfm.twbx` contient 3 feuilles réunies dans un tableau de bord. Les feuilles sont reliées par des actions de filtre sur l'identifiant client.

### 1. 20/80 meilleurs clients

![Pareto 20/80](images/pareto-20-80.jpg)

Les clients sont classés par montant total décroissant, et la courbe montre le **chiffre d'affaires cumulé**. Les 20 % premiers clients sont colorés en vert.

```
MontantTotal  = SUM([MontantTransaction])
% cumul CA    = RUNNING_SUM(SUM([MontantTransaction])) / TOTAL(SUM([MontantTransaction]))
Top 20%       = IF INDEX() / SIZE() <= 0.20 THEN "Top 20%" ELSE "Autres" END
```

### 2. RFM

![RFM](images/rfm.jpg)

Chaque client reçoit trois scores de 1 à 5, calculés par **quintiles** (`WINDOW_PERCENTILE` à 20, 40, 60 et 80 %) :

| Dimension | Calcul | Meilleur score |
|---|---|---|
| **Récence** | jours depuis la dernière transaction | 5 = transaction la plus récente |
| **Fréquence** | nombre de transactions distinctes | 5 = clients les plus fréquents |
| **Montant** | somme des montants | 5 = clients qui dépensent le plus |

Les trois scores forment un **code RFM** (par exemple `545`), associé à un segment. Voici la répartition des clients obtenue :

| Segment | Part des clients |
|---|---|
| Prometteur | 26,4 % |
| Nouveau client | 18,7 % |
| Client dormant à fort potentiel d'achat | 17,0 % |
| Client dormant à faible potentiel d'achat | 8,0 % |
| Client en hibernation | 7,8 % |
| Client sur le point de dormir | 7,5 % |
| Champions | 5,3 % |
| Loyalistes potentiels | 5,1 % |
| Loyal | 2,1 % |
| À risque | 2,0 % |

Un 11e segment, « Besoin d'attention », est défini dans le modèle mais ne contient aucun client dans ces données (voir les limites).

### 3. Tendances régionales

![Tendances régionales](images/tendances-regionales.jpg)

Le nombre de clients par ville. Mumbai, Bangalore, New Delhi, Gurgaon et Delhi concentrent la plus grande partie de la clientèle.

---

## Stratégie marketing

Le tableau de bord croise le **segment RFM** avec l'appartenance au **Top 20 %** :

| Segment | Client du Top 20 % | Autre client |
|---|---|---|
| Champions | Traitement VIP | Développer l'usage de nouveaux produits |
| Loyaux | Suivi personnalisé | Offres standards |
| Loyalistes potentiels | Accompagnement rapproché | Promotions simples |
| Nouveaux clients | Accueil spécial | Parcours digital classique |
| Prometteurs | Offres premium | Petites promotions |
| Besoin d'attention | Suivi proactif | Relances automatiques |
| Sur le point de dormir | Avantages exclusifs | Rappels digitaux |
| À risque | Offres de rétention fortes | Efforts limités |
| En hibernation et dormants | Solutions spéciales de réactivation | Relances de masse automatisées |

---

## Ouvrir le projet

1. Installez **Tableau Desktop** ou **Tableau Public** (gratuit).
2. Ouvrez `segmentation_client_rfm.twbx`. Le fichier est empaqueté : il contient les données, donc aucune connexion n'est nécessaire.
3. Ouvrez l'onglet **Tableau de bord 1**.

---

## Limites et pistes d'amélioration

- **Fréquence peu discriminante** : environ 85 % des clients n'ont qu'une seule transaction sur la période. Les quintiles de fréquence ne produisent donc presque que des scores de 1 ou de 5, et le segment « Besoin d'attention », qui demande une fréquence de 3 ou 4, reste vide. Des seuils fixes (1, 2, 3, 4 transactions et plus) seraient plus adaptés à cette distribution.
- **Récence relative** : la récence est calculée par rapport à la date du jour (`TODAY()`). Les scores restent corrects, puisqu'ils reposent sur des quintiles, mais calculer la récence par rapport à la dernière date du jeu de données rendrait les jours affichés plus lisibles.
- **Période courte** : moins de trois mois de données. Une année complète donnerait une image plus fiable de la fidélité.

---

## Auteur

**Seydina Mouhamed Ndao**, data scientist et data analyst à Dakar
[LinkedIn](https://www.linkedin.com/in/seydina-mouhamed-ndao-421940297) · [GitHub](https://github.com/SeydinaMNdao-001)
