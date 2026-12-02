---
title: Tableau de bord d’engagement web
description: Analysez le comportement des visiteurs et visiteuses web à l’aide d’analyses de pages vues, d’informations régionales et de la segmentation du secteur pour éclairer votre stratégie de contenu.
feature: Dashboards, Landing Pages
level: Beginner
role: User
exl-id: 9d067d68-fd35-4b1e-9f23-7fbb6c33ad75
autotag-review: 2026-03-30T22:41:52.137Z
TQID: 'https://experienceleague.adobe.com/Uq-9dwXH-k9Y0jmVDXoSfI29i-8gw384J8dXTG07EZk'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
  - id: e666e996-b2cf-4c45-8fc2-1c625212abab
    internal-label: Content management
subfeature_v2:
  - id: a96755d6-1f54-4f3f-a971-d31f83705ab7
    internal-label: Landing pages
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 33d5362f38ad8230c124c787ec99f70ce63447c4
workflow-type: tm+mt
source-wordcount: '605'
ht-degree: 10%
---
# Tableau de bord d’engagement web

Utilisez le tableau de bord de l’engagement web dans [!DNL Adobe Journey Optimizer B2B Edition] pour comprendre comment les visiteurs interagissent avec vos pages web. Examinez les pages vues, le partage des vues de visiteurs connus et inconnus, et l’activité par région de compte et secteur d’activité.

Pour accéder au tableau de bord _Engagement web_, sélectionnez l’élément **[!UICONTROL Tableau de bord]** dans le volet de navigation de gauche. Sélectionnez ensuite l’onglet **[!UICONTROL Engagement web]** en haut de la page.

![Tableau de bord d’engagement web](./assets/web-engagement-dashboard.png){width="700" zoomable="yes"}

## Population du tableau de bord {#dashboard-population}

Le tableau de bord comptabilise les pages vues, y compris les vues répétées du même visiteur. Les totaux des pages vues correspondent au nombre d’activités, et non au nombre de visiteurs uniques. Les pourcentages de visiteurs connus et inconnus représentent la part de pages vues de chaque groupe.

Les graphiques de région de compte et de secteur nécessitent une association de compte active. Ils peuvent ne pas inclure toutes les vues affichées dans [Pages vues en haut](#top-page-views).

Contrairement au tableau de bord [Aperçu de l’engagement](./engagement-dashboard.md), qui comptabilise les comptes distincts, les groupes d’achats et les personnes avec une activité correspondante, ce tableau de bord mesure le volume d’activité web. Les deux tableaux de bord mesurent différents aspects de l’engagement, de sorte que leurs totaux ne sont pas directement comparables.

## Filtrer les données {#filter-data}

Cliquez sur l’icône _Filtre_ ( ![Icône Filtrer](../assets/do-not-localize/icon-filter.svg) ) en haut à gauche pour filtrer les données affichées à l’aide de l’un des attributs suivants :

* **[!UICONTROL Zone géographique du compte]** - Filtre les données selon une ou plusieurs zones géographiques sélectionnées associées aux comptes.
* **[!UICONTROL Secteur d’activité du compte]** - Filtre les données selon une ou plusieurs classifications de secteur sélectionnées associées aux comptes.
* **[!UICONTROL Période]** - Filtre les données selon la période sélectionnée. La plage par défaut est la date actuelle.

![Filtrer les données affichées par attributs](./assets/web-engagement-dashboard-filters-dialog.png){width="500"}

Select autant de valeurs pour chaque attribut que vous souhaitez utiliser pour filtrer les données et cliquez sur **[!UICONTROL Appliquer]**.

## [!UICONTROL Pages les plus vues] {#top-page-views}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_top_page_views"
>title="Pages les plus vues"
>abstract="Les pages les plus fréquemment consultées de votre site web, ce qui vous aide à identifier le contenu qui génère le plus de trafic."

Ce tableau affiche les 10 pages web les plus consultées, ce qui vous permet d’identifier le contenu le plus populaire auprès des visiteurs. Les données incluent :

| Colonne | Description |
| ------ | ----------- |
| Nom de la page | Nom ou titre de la page web. |
| Nombre total de vues | Nombre total de fois où la page a été consultée, y compris les vues répétées du même visiteur. |
| Visiteurs connus (%) | Pourcentage de pages vues attribuées à des visiteurs et visiteuses connus (identifiés). |
| Visiteurs inconnus (%) | Pourcentage de pages vues attribuées à des visiteurs et visiteuses inconnus (anonymes). |

![Tableau des pages les plus vues](./assets/web-engagement-dashboard-top-page-views.png){width="650" zoomable="yes"}

## [!UICONTROL Pages vues par zone géographique de compte] {#page-views-by-region}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_region"
>title="Pages vues par zone géographique des comptes"
>abstract="Nombre de pages vues par région géographique des comptes associés activement."

Cette visualisation affiche le nombre de pages vues par région de compte pour les vues avec une association de compte active. Utilisez-le pour comparer l’activité web entre les régions. Passez la souris sur une barre du graphique pour afficher les détails suivants :

* Nom de la région du compte
* Nombre de pages vues

![Pages vues par zone géographique de compte](./assets/web-engagement-dashboard-page-views-by-account-region.png){width="500" zoomable="yes"}

## [!UICONTROL Pages vues par secteur de compte] {#page-views-by-industry}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_industry"
>title="Pages vues par secteur d’activité des comptes"
>abstract="Nombre de pages vues par classification de secteur des comptes associés de manière active."

Cette visualisation affiche le nombre de pages vues par secteur de compte pour les vues avec une association de compte active. Utilisez-le pour comparer l’activité web entre les secteurs d’activité. Passez la souris sur une barre du graphique pour afficher les détails suivants :

* Nom du secteur du compte
* Nombre de pages vues

![Pages vues par secteur de compte](./assets/web-engagement-dashboard-page-views-by-account-industry.png){width="500" zoomable="yes"}

## Utiliser les données {#engage-with-data}

Pour utiliser les données, utilisez le _Plus_ (**...**) dans le menu en haut à droite de chaque graphique et choisissez **[!UICONTROL Afficher plus]** pour afficher des données et des informations étendues.

Le pop-up affiché comprend un graphique et un tableau qui montrent la répartition des données.

Pour télécharger les données, cliquez sur **[!UICONTROL Télécharger CSV]** en haut à droite du tableau de données.

![Tableau des pages les plus vues Voir plus de fenêtre contextuelle - Cliquez sur Télécharger CSV](./assets/web-engagement-dashboard-top-page-views-view-more.png){width="700" zoomable="yes"}
