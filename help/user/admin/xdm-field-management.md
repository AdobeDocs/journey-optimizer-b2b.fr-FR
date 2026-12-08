---
title: Gestion des champs XDM
description: Utilisez la gestion des champs XDM pour contrôler les données disponibles dans Journey Optimizer B2B edition.
feature: Data Management, Integrations
role: User
exl-id: 4f0f2c79-3831-47ab-b5ed-d5534be000d5
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: c8f3fb27-3167-48ac-a66a-fa4bc3f58dda
    internal-label: Integrations
  - id: f2da1b69-6919-4386-a5d2-9c7b5c9033db
    internal-label: Data management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b23e006f-0a29-4f1d-8fd0-77aa56f3d12b
    internal-label: Data modeling
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
autotag-review: 2026-03-27T22:30:01.860Z
TQID: https://experienceleague.adobe.com/csxH8-xWFB4SJT7s5Omra8tNnz4VsiJuNr3Ujzt-YC4
source-git-commit: d2a9548d3dd6c9b5e7b372399585d9586afe2091
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 61%
---
# Gestion des champs XDM

Les champs de modèle de données d’expérience (XDM) sont des éléments de schéma qui fournissent des données à l’application [!DNL Journey Optimizer B2B Edition]. Utilisez les champs XDM comme filtres et contraintes dans les nœuds de parcours, les groupes d’achat et pour les fonctionnalités de contenu, telles que la personnalisation des e-mails et le contenu conditionnel.

Les schémas définissent des champs en fonction de profils XDM standard. Les configurations XDM standard incluent le profil individuel, le compte professionnel et l’événement d’expérience. Les schémas relationnels définissent également des champs qui vous permettent de modéliser des données structurées de la même manière que les bases de données relationnelles traditionnelles.

Les schémas d’Adobe Experience Platform (AEP) contiennent généralement de nombreux champs organisés en hiérarchies complexes. La traversée des arborescences de schéma XDM prend du temps. La gestion des champs XDM rationalise la sélection des champs en affichant uniquement les champs pertinents pour vos parcours, vos groupes d’achats et votre personnalisation.  Les responsables de l’administration activent ces champs pour une utilisation dans Journey Optimizer B2B Edition, en spécifiant lesquels sont en lecture seule ou modifiables.

Les administrateurs qui comprennent XDM et collaborent avec les ingénieurs de données ou les parties prenantes de la modélisation des données de la plateforme de données client (CDP) B2B utilisent les étapes suivantes pour configurer les champs XDM pour [!DNL Journey Optimizer B2B Edition].

## Accéder aux configurations XDM

1. Dans le volet de navigation de gauche, choisissez **[!UICONTROL Administration]** > **[!UICONTROL Configuration]**.

1. Cliquez sur **[!UICONTROL Configurations XDM]** dans le panneau intermédiaire.

   * Utilisez les onglets **[!UICONTROL Standard]** et **[!UICONTROL Relationnel]** pour ajouter de nouveaux champs et les rendre disponibles dans Journey Optimizer B2B edition.

   * Utilisez l’onglet **[!UICONTROL Événements]** pour [sélectionner des événements d’expérience AEP spécifiques et leurs champs associés](./configure-aep-events.md) à utiliser pour les nœuds d’événement de parcours.

## Types et limites de champs pris en charge {#field-types-limits}

[!DNL Journey Optimizer B2B Edition] mappe chaque champ XDM sélectionné à un type de champ compatible. Le type de cible peut avoir une limite plus stricte que le schéma XDM. Par exemple, un champ de chaîne XDM n’a pas de limite de longueur par défaut, mais [!DNL Journey Optimizer B2B Edition] limite les valeurs de chaîne à 255 ou 2 000 caractères.

Le tableau suivant répertorie les types XDM pris en charge et les limites qui s’appliquent à leurs valeurs :

| Type XDM | Type de Journey Optimizer B2B Edition | Limite |
| --- | --- | --- |
| Chaîne | Chaîne | 255 caractères pour [les champs XDM par défaut](./field-mapping.md). 2 000 caractères pour les autres champs gérés. |
| Nombre (double) | Flottante | Les valeurs décimales peuvent être arrondies. |
| Entier, long, court, octet | Nombre entier | -2 147 483 648 à 2 147 483 647 |
| Booléen | Booléen | `true` ou `false`. |
| Date | Date | Année 1000 à 9999 |
| DateTime | DateTime | Année 1000 à 9999 |

Les types d’objet, de mappage et de tableau ne sont pas pris en charge. Les champs d’énumération utilisent la limite de leur type sous-jacent. Par exemple, un champ d’énumération de chaîne utilise la limite de chaîne.

Pour les attributs de chaîne personnalisés d’une personne, les valeurs de plus de 2 000 caractères sont tronquées. La synchronisation des comptes et des opportunités rejette les valeurs hors limite avec l’erreur 610.

## Sélections de champs

>[!IMPORTANT]
>
>Vous pouvez mettre à jour votre sélection de champs à tout moment en sélectionnant de nouveaux champs ou en désélectionnant les champs dont vous n’avez plus besoin. Lorsque vous publiez un parcours à l’aide de ce schéma, vous verrouillez la structure du schéma. La suppression ou le changement de nom du schéma, l’ajout de nouveaux champs ou la modification des types de champs n’est pas pris en charge et peut entraîner des échecs de parcours.

Suivez les consignes suivantes pour sélectionner des champs :

* Select uniquement les champs avec [types de champs pris en charge](#field-types-limits) et assurez-vous que leurs valeurs restent dans les limites de chaque type.
* Vous ne pouvez ajouter de nouveaux champs qu’après l’utilisation d’un schéma dans un parcours.
* La suppression, le changement de nom ou la modification de types de champ peut entraîner des problèmes de fonctionnalité de parcours. Faites preuve de prudence lors de la manipulation des schémas.
* Ne renommez pas les schémas, ne les supprimez pas et ne modifiez pas les clés des schémas relationnels.

### Schémas standard

Dans l’onglet _[!UICONTROL Standard]_, vous pouvez modifier _Champs gérés_ et _Champs modifiables_ pour les classes standard :

* Les champs gérés apparaissent dans les parcours, les groupes d’achats et les fonctionnalités de personnalisation.
* Les champs pouvant être mis à jour servent de contraintes pour les nœuds de parcours _Mettre à jour le profil de compte_ et _Mettre à jour le profil de personne_.

![Onglet Classes standard affichant la configuration XDM](./assets/xdm-standard.png){width="600" zoomable="yes"}

La liste comprend deux classes :

* **[!UICONTROL XDM Individual Profile]**
* **[!UICONTROL Compte professionnel XDM]**

Les informations de classe affichées comprennent :

* Nombre de champs gérés
* Nombre de champs modifiables
* Heure de la dernière mise à jour

Pour sélectionner des champs dans le schéma d’union, cliquez sur le nom de la classe pour ouvrir la boîte de dialogue de sélection Champs gérés . Ou cliquez sur le menu _Plus_ (**...**) et choisissez entre les champs Géré et Mis à jour .

![Cliquez sur l’icône du menu Plus pour choisir entre les champs gérés et les champs modifiables](./assets/xdm-classes-standard-more-menu.png){width="550" zoomable="yes"}

>[!NOTE]
>
>Un champ doit d’abord être _Géré_ avant de pouvoir être _Mis à jour_. Les _champs pouvant être mis à jour_ que vous sélectionnez doivent exister dans votre schéma fourni par l’utilisateur. Votre schéma peut ne pas inclure les champs obligatoires, à l’exception des champs définis par le système.

#### Champs gérés

Lorsque vous choisissez **[!UICONTROL Champs gérés]**, la boîte de dialogue _Sélectionner les champs_ répertorie tous les champs configurables.

1. Select jusqu’à 100 champs pour chaque schéma XDM.

   Utilisez le champ _[!UICONTROL Rechercher]_ pour filtrer la liste affichée par nom. Utilisez le curseur **[!UICONTROL Afficher uniquement les champs sélectionnés]** pour passer en revue les sélections actuelles.

   ![Boîte de dialogue de sélection des champs gérés pour les schémas XDM standard affichant les options de champs configurables](assets/xdm-standard-managed-fields.png){width="450" zoomable="yes"}

1. Cliquez sur **[!UICONTROL Enregistrer]** pour confirmer vos sélections.

#### Champs modifiables

Pour choisir les champs qui sont modifiés par les actions de parcours **[!UICONTROL Mettre à jour le profil du compte]** ou **[!UICONTROL Mettre à jour le profil de la personne]**, définissez les champs pouvant être mis à jour.

Avant de configurer des champs pouvant être mis à jour, ils doivent résider dans un jeu de données personnalisé. Pour une présentation du workflow du jeu de données personnalisé, voir [Création de jeux de données et ingestion de données](https://experienceleague.adobe.com/en/docs/journey-optimizer-learn/tutorials/data-management/create-datasets-and-ingest-data#){target="_blank"} et utiliser l’option **[!UICONTROL Création d’un jeu de données à partir d’un schéma]**. Ce jeu de données est utilisé pour isoler les champs modifiables. Tous les champs pouvant être mis à jour doivent se trouver dans ce jeu de données.

>[!IMPORTANT]
>
>Mécanismes de sécurisation pour les champs pouvant être mis à jour :
>
>* Schémas - Le schéma doit utiliser l’identité principale de la personne B2B (`b2b.personKey.sourceKey`). Dans la classe XDM Individual Profile, tous les champs obligatoires du schéma doivent être définis par le système, par exemple `identityMap` ou `personID`.
>* Jeux de données - N’utilisez pas un jeu de données déjà utilisé à d’autres fins. Il est recommandé de créer des jeux de données dédiés spécifiquement au stockage des champs pouvant être mis à jour. Utilisez un jeu de données distinct pour chaque schéma XDM.

Créez un jeu de données pour le profil individuel et un autre pour le compte d’entreprise. Sélectionnez chaque nouveau jeu de données pendant le processus de configuration :

1. Pour **[!UICONTROL Jeux de données]**, sélectionnez la nouvelle source de données que vous avez créée.

1. Choisissez les champs du jeu de données sélectionné.

   ![&#x200B; Boîte de dialogue permettant de sélectionner des champs pouvant être mis à jour à partir des jeux de données dans la configuration de schéma XDM](./assets/xdm-select-updateable.png){width="450" zoomable="yes"}

1. Cliquez sur **[!UICONTROL Enregistrer]** pour appliquer vos modifications.

### Schémas relationnels

Les schémas relationnels vous permettent de créer des classes de données personnalisées. Grâce à l’accès à plusieurs jeux de données, vous pouvez créer des classes spécialement adaptées à vos besoins en matière de données. Utilisez des [schémas relationnels](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/schema/relational#) pour les entités commerciales, telles que les achats, les licences et les enregistrements d’événement, dans les décisions de parcours et la personnalisation des e-mails. Vous pouvez sélectionner jusqu’à 20 schémas et 50 champs par schéma.

Plusieurs fonctionnalités prennent en charge l’utilisation des schémas et champs relationnels configurés :

* [Personnalisation du contenu](../content/personalization.md#custom-datasets)
* [Prise de décision par parcours (chemins de partage)](../journeys/split-merge-paths-nodes.md#custom-data-filtering)
* [Rôles de groupe d’achat](../buying-groups/buying-groups-role-templates.md#add-the-template-roles) (Personne B2B uniquement)

>[!NOTE]
>
>Cette fonctionnalité prend actuellement en charge les cas d’utilisation d’objets personnalisés liés au compte et aux personnes, et prévoit de prendre en charge d’autres cas d’utilisation d’objets standard à l’avenir.

Vous pouvez créer des schémas relationnels à l’aide de l’éditeur de schémas (accédez à **[!UICONTROL Gestion des données]** > **[!UICONTROL Schémas]** dans le volet de navigation de gauche).

>[!BEGINSHADEBOX]

**Exigences de schéma**

Lors de la création d&#39;un schéma à utiliser avec  [!DNL Journey Optimizer B2B Edition]&#x200B;[&#128279;](https://experienceleague.adobe.com/fr/docs/platform-learn/tutorials/schemas/create-schemas-for-b2b-data), les valeurs de configuration suivantes sont requises :

* Comportement : enregistrement
* Segmentation : activée
* Type de relation : plusieurs à un
* Schéma de référence : compte B2B ou personne B2B
* Champs obligatoires : clé primaire, clé étrangère et descripteur de version
* Jeu de données associé : défini et mappé sur le schéma

>[!ENDSHADEBOX]

Pour sélectionner des champs de schéma relationnel à utiliser dans [!DNL Journey Optimizer B2B Edition] :

1. Sélectionnez l’onglet **[!UICONTROL Relationnel]** pour afficher vos schémas.

   ![Onglet Schémas relationnels dans l’éditeur de schémas affichant les champs d’entité commerciale pour Adobe Journey Optimizer B2B edition](assets/xdm-relational.png){width="600" zoomable="yes"}

1. Cliquez sur **[!UICONTROL Sélectionner le schéma XDM relationnel]**.

   >[!NOTE]
   >
   >Dans cette version bêta, seuls les _objets personnalisés de compte et de personne à un_ sont pris en charge.

1. Sélectionnez un schéma relationnel et cliquez sur **[!UICONTROL Suivant]**.

   ![Sélectionnez un schéma relationnel dans la boîte de dialogue](./assets/xdm-classes-relational-select-schema-dialog.png){width="500" zoomable="yes"}

1. Saisissez un espace de noms ou utilisez l’espace de noms par défaut. Cliquez sur **[!UICONTROL Suivant]**.

   Vous ne pouvez définir l’espace de noms qu’une seule fois et ne pouvez pas inverser cette action.

   ![Espace de noms par défaut dans la boîte de dialogue Créer un espace de noms &#x200B;](./assets/xdm-classes-relational-create-namespace.png){width="400" zoomable="yes"}

1. Examinez les champs du schéma relationnel.

   Cliquez sur l’icône _Info_ ![Icône Info](../assets/do-not-localize/icon-info-light.svg) pour afficher les métadonnées du champ.

1. Sélectionnez les champs à activer pour les parcours et la personnalisation.

   La plateforme sélectionne automatiquement les champs obligatoires suivants :

   * Clé étrangère
   * Clé primaire
   * Descripteur de version

   Utilisez le champ _[!UICONTROL Rechercher]_ pour filtrer la liste affichée par nom. Utilisez le curseur **[!UICONTROL Afficher uniquement les champs sélectionnés]** pour passer en revue les sélections actuelles.

   ![Sélectionnez les champs du schéma relationnel dans la boîte de dialogue](./assets/xdm-classes-relational-select-schema-fields.png){width="500" zoomable="yes"}

1. Cliquez sur **[!UICONTROL Enregistrer]**
