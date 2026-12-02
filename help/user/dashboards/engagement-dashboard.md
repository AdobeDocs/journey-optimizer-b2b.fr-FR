---
title: Tableau de bord de présentation de l’engagement
description: Découvrez comment les activités et les filtres déterminent les comptes engagés et non engagés pour les comptes, les groupes d’achats et les personnes dans le tableau de bord Présentation de l’engagement .
feature: Dashboards, Engagement
role: User
exl-id: 46363ed8-755a-4368-b53c-0b3629b64934
autotag-review: 2026-03-30T22:44:41.871Z
TQID: 'https://experienceleague.adobe.com/kPDEmNYLphx3OIt8Q7LmK3Ofjsj9Gl8giNQ2aTh9H-0'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: afadf741-c5fe-42cd-8013-23bb6ff2d1bc
    internal-label: Buying Groups
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
subfeature_v2:
  - id: d5e018de-9479-48a8-96a8-176c73166631
    internal-label: Engagement
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
source-git-commit: 0bc88b797fe052d0e103d556c3dbacf1c651f558
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 5%
---
# Tableau de bord de présentation de l’engagement

Utilisez le tableau de bord Aperçu de l&#39;engagement dans [!DNL Adobe Journey Optimizer B2B Edition] pour surveiller l&#39;engagement entre les comptes, les groupes d&#39;achat et les personnes. Les graphiques en anneau résument le statut de l’engagement et les graphiques en courbes affichent les modifications au fil du temps.

Pour accéder au tableau de bord de l’_engagement_, sélectionnez l’élément **[!UICONTROL Tableau de bord]** dans le volet de navigation de gauche. Sélectionnez ensuite l’onglet **[!UICONTROL Engagement]** en haut de la page.

<!-- To generate a shareable PDF of your current view, click **[!UICONTROL Export]** at the top-right corner of the page. To engage with the data, use the action menu in the top-right corner. -->

![Tableau de bord de l’engagement](./assets/engagement-dashboard.png){width="800" zoomable="yes"}

## Règles de remplissage des tableaux de bord {#dashboard-population}

Le tableau de bord comptabilise des comptes, des groupes d’achats et des personnes distincts dont l’activité correspond à la période sélectionnée et aux filtres d’attributs. Les nombres excluent les enregistrements supprimés et nécessitent les relations actives appropriées.

Les enregistrements correspondants sont classés comme suit :

* **[!UICONTROL Engagé]** : enregistrements avec au moins une activité d&#39;engagement entrant éligible pendant la période de création de rapports sélectionnée.
* **[!UICONTROL Pas d&#39;engagement]** : enregistrements avec activité correspondante mais aucune activité d&#39;engagement entrant éligible pendant cette période.

Le nombre de [!UICONTROL Non engagés] n’inclut pas tous les enregistrements inactifs de votre base de données. Un enregistrement doit avoir une activité correspondant à la période et aux filtres sélectionnés pour apparaître dans l’une des catégories.

Ces classifications sont distinctes des [scores d’engagement](../buying-groups/engagement-scores.md), qui utilisent des activités et des rôles pondérés pour calculer des scores numériques. Le tableau de bord utilise l’activité admissible pendant la période de création de rapports et non un seuil de score numérique.

Contrairement au tableau de bord [Engagement web](./web-engagement-dashboard.md), qui comptabilise les pages vues, ce tableau de bord comptabilise des enregistrements distincts avec l’activité correspondante. Les deux tableaux de bord mesurent différents aspects de l’engagement, de sorte que leurs totaux ne sont pas directement comparables.

## Engagement par comptes / groupe d&#39;achat / personnes {#engagement-accounts-buying-groups-people}

Les graphiques circulaires divisent les comptes, les groupes d&#39;achat ou les personnes correspondants en [!UICONTROL catégories Engagement] et [!UICONTROL Non engagé]. La figure centrale affiche le nombre total d’enregistrements correspondants pour ce graphique.

![Engagement par comptes et par personnes](assets/engagement-accounts.png){width="500"}

## Comptes / groupes d&#39;achat / personnes engagées dans le temps {#engagement-over-time}

Ces graphiques en courbes affichent le nombre de comptes, de groupes d&#39;achats ou de personnes correspondants au fil du temps. Les lignes distinctes affichent les enregistrements [!UICONTROL Engagé] et [!UICONTROL Non engagé]. Passez la souris sur une ligne pour afficher le nombre pour une date donnée.

![Engagement par comptes et par personnes au fil du temps](assets/engagement-accounts-over-time.png){width="500"}

## Filtrer les données {#filter-data}

Vous pouvez filtrer les données affichées par période et attributs.

### Filtre de période {#date-range-filter}

Utilisez le filtre _[!UICONTROL Période]_ en haut à droite pour filtrer les données en fonction de la période.

![Filtrer les données affichées par période](./assets/engagement-date-filter.png){width="380"}

Pour la plage **[!UICONTROL personnalisée]**, cliquez sur l’icône _Calendrier_ ( ![icône Calendrier](../assets/do-not-localize/icon-calendar.svg) ) pour spécifier une date de début et de fin. La date de fin par défaut est le jour en cours.

![Filtrer les données affichées par attributs](./assets/engagement-date-filter-custom.png){width="380"}

### Filtre d’attribut {#attribute-filter}

Cliquez sur l’icône _Filtre_ ( ![Icône Filtrer](../assets/do-not-localize/icon-filter.svg) ) en haut à gauche pour filtrer les données affichées à l’aide de l’un des attributs suivants :

* Intérêt de la solution
* Type d’engagement
* Région
* Secteur industriel
* Rôle de membre du groupe d’achat

![Filtrer les données affichées par attributs](./assets/engagement-dashboard-filters.png){width="500"}

Select autant de valeurs pour chaque attribut que vous souhaitez utiliser pour filtrer les données et cliquez sur **[!UICONTROL Appliquer]**.

## Utiliser les données {#engage-with-data}

Pour utiliser les données, utilisez le menu _Plus_ ( **...** ) en haut à droite de chaque graphique.

![Données du tableau de bord de l’engagement - menu Action](assets/engagement-action-menu.png){width="300"}

### Analyser en amont {#drill-through}

Pour un graphique en cercle, choisissez **[!UICONTROL Analyser en amont]** pour une analyse approfondie des données d’engagement de chaque groupe.

Les filtres globaux (période et attributs) appliqués au tableau de bord sont conservés. Cliquez sur l’icône _Filtre_ ( ![icône Filtre](../assets/do-not-localize/icon-filter.svg) ) en haut à gauche pour [modifier les filtres d’attribut](#filter-data) pour la vue d’exploration amont. Utilisez le sélecteur de période en haut à droite pour [modifier la période](#date-range-filter) pour la vue d’exploration amont.

![Analyser en amont pour accéder aux données du graphique](./assets/engagement-buying-groups-drill-through.png){width="700" zoomable="yes"}

| Engagement par comptes | Engagement par groupes d’achat | Engagement par personne |
| ---------------------- | --------------------------- | -------------------- |
| <li>Nom du compte <li>Statut <li>Personnes engagées (nombre)<li>Activités d&#39;engagement (nombre) <li>Dernier engagement (date) | <li>Groupe d’achat <li>Compte <li>Intérêt de la solution <li>Statut <li>Activités d&#39;engagement (nombre) | <li>Nom <li>Statut <li>E-mail (adresse) <li>Activités d&#39;engagement (nombre) <li>Dernier engagement (date) |

Vous pouvez cliquer sur l’icône de menu _Plus_ ( **...** ) en haut à droite et choisir **[!UICONTROL Afficher plus]** pour [afficher les données et informations étendues](#view-more).

### Afficher plus {#view-more}

Choisissez **[!UICONTROL Afficher plus]** pour obtenir des données et des informations étendues.

![Engagement par comptes et par personnes](./assets/engagement-buying-groups-time-view-more.png){width="700" zoomable="yes"}

En fonction du graphique, il existe des données étendues pour les éléments suivants :

| Engagement par comptes / groupes d&#39;achat / personnes | Comptes / groupes d&#39;achat / personnes engagées dans le temps |
| ----------------------------------------------- | -------------------------------------------------- |
| <li>Engagé <li>Non engagé | <li>Date <li>Comptes / Groupes d&#39;achat / Personnes (nombre) <li>Engagé/non engagé |

Pour copier les données étendues, cliquez sur **[!UICONTROL Télécharger CSV]** en haut à droite.
