---
title: Notes de mise à jour de Journey Optimizer B2B Edition
description: Découvrez les dernières fonctionnalités, améliorations et corrections de bugs d’Adobe Journey Optimizer B2B Edition. Restez informé des nouvelles fonctionnalités et des améliorations apportées au produit.
role: User, Admin
exl-id: 7d3f1c26-d8a6-4065-a70f-5b30cb975dc8
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: f467931a-9b22-4ca8-869f-adfbd64061ce
    internal-label: Onboarding
  - id: d6e625c1-468f-4d73-9f32-fd1edb87f96b
    internal-label: Administration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
autotag-review: 2026-03-30T22:58:45.043Z
TQID: https://experienceleague.adobe.com/l-vflrFipj9LP8xYNOQP8C1ZPJUu1XoQpUT5uV0uDEM
source-git-commit: 81b4844bc7b333baaa2218639a542fefd512102f
workflow-type: tm+mt
source-wordcount: '5901'
ht-degree: 58%
---
# Notes de mise à jour de Journey Optimizer B2B Edition

Adobe Journey Optimizer B2B Edition offre en permanence des nouveautés, des améliorations aux fonctionnalités existantes en passant par les correctifs.

Journey Optimizer B2B Edition est créé de manière native sur [!DNL Adobe Experience Platform] et hérite de ses dernières innovations et améliorations. En savoir plus sur ces modifications dans les [Notes de mise à jour d’Adobe Experience Platform](https://experienceleague.adobe.com/fr/docs/experience-platform/release-notes/latest){target="_blank"}.

Consultez la [description du produit](https://helpx.adobe.com/fr/legal/product-descriptions/adobe-journey-optimizer-b2b.html){target="_blank"} pour plus d’informations sur les droits, les mécanismes de sécurisation des performances et les limitations.

## Notes de mise à jour 2026.10 {#rel-2026-10}

**Date de déploiement** : 6 novembre 2026

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Listes de personnes | Utilisez des listes d’utilisateurs statiques et dynamiques pour cibler les profils en fonction des critères que vous avez définis, tels que les attributs démographiques et l’historique des événements d’expérience. [En savoir plus](../audiences/people-lists.md) |
| Fonctionnalité | Libellés de nœud de parcours | Ajoutez des libellés aux nœuds de parcours pour les identifier sur la zone de travail de parcours. [En savoir plus](../journeys/create-publish-journey.md#label-a-node). |
| Amélioration | Filtres de liste des membres de la personne | Utilisez les filtres _[!UICONTROL Membre de la liste des personnes]_ pour inclure ou exclure des profils en fonction de leur appartenance à la liste des personnes statique ou dynamique. [En savoir plus](../journeys/split-merge-paths-nodes.md#membership-filtering) |
| Amélioration | Actions de parcours de la liste des personnes | Ajouter des personnes aux listes statiques ou en supprimer par le biais de parcours de compte et de personne. [En savoir plus](../journeys/action-nodes.md#people-actions) |

>[!NOTE]
>Ces modifications de version débutent le 6 novembre 2026, avec un déploiement échelonné de chaque fonctionnalité et amélioration. Les dates de sortie des fonctionnalités et des améliorations sont susceptibles d’être modifiées.

## notes de mise à jour 2026.9 {#rel-2026-9}

**Date de déploiement** : 25 septembre 2026

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Amélioration | Intégrité des actions externes | Les administrateurs peuvent désormais surveiller les performances des actions externes sur un tableau de bord qui affiche le nombre de requêtes, le nombre d’erreurs et les taux d’erreur. [En savoir plus](../admin/configure-external-actions.md#monitor-health) |
| Amélioration | Membre du filtre Audience de profil | Ce filtre est désormais disponible pour les conditions de chemin de partage des parcours de personne, les conditions de chemin de partage des personnes du parcours de compte et les _filtres de nœud Écouter un événement_ pour inclure ou exclure des profils en fonction de l’appartenance à l’audience. [En savoir plus](../journeys/split-merge-paths-nodes.md#membership-filtering) |
| Amélioration | Membre du filtre Groupe d&#39;achats - Est supprimé par défaut | Dans les conditions _split path by people_ et les filtres de nœud _Écouter un événement_, la contrainte _[!UICONTROL Est supprimée]_ est désormais sélectionnée par défaut et définie sur `false` lorsque vous ajoutez le filtre _[!UICONTROL Membre du groupe d’achats]_. Le filtre renvoie uniquement les membres actuels du groupe d&#39;achats, sauf si vous modifiez ou supprimez la contrainte. [En savoir plus](../journeys/split-merge-paths-nodes.md#membership-filtering) |
| Amélioration | Parcours de rentrée - parcours de personnes | La prise en charge de la rentrée des parcours est désormais disponible pour les parcours de personnes. |

>[!NOTE]
>
>Ces modifications de version débutent le 25 septembre 2026, avec un déploiement échelonné de chaque fonctionnalité et amélioration. Les dates de sortie des fonctionnalités et des améliorations sont susceptibles d’être modifiées.

## notes de mise à jour 2026.8 {#rel-2026-8}

**Date de déploiement** : 14 août 2026

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Parcours de personne | (Auparavant Beta, déploiement anticipé pour la disponibilité générale) Vous pouvez désormais créer des parcours pour orchestrer le marketing basé sur les prospects à l’aide des audiences et des données Experience Platform. [En savoir plus](../journeys/journeys-overview.md) |
| Fonctionnalité | _Chemins de division des variantes_ nœuds de parcours | (Anciennement Beta pour les parcours de compte) Les marketeurs peuvent désormais tester les variations au sein d’un parcours de compte ou de personne en attribuant des comptes ou des personnes à différents chemins de parcours en fonction de pourcentages définis. [En savoir plus](../journeys/variant-split-paths-nodes.md) |
| Fonctionnalité | Métadonnées C2PA | Les images générées ou modifiées à l’aide d’outils d’IA génératifs sont désormais automatiquement signées avec des métadonnées C2PA, ce qui vous aide à respecter les exigences de transparence du contenu et de divulgation de l’IA. [En savoir plus](../content/c2pa-metadata.md) |
| Amélioration | Écoute des déclencheurs d’événement et des filtres - parcours de compte | Pour les parcours de compte, la prise en charge de plusieurs déclencheurs et filtres dans un nœud _Écouter pour un événement_ avec le type d’événement _Personnes_ est désormais disponible. [En savoir plus](../journeys/listen-for-event-nodes.md) |
| Amélioration | Nœuds de chemin de partage externes - parcours de personne | La prise en charge de _chemins de partage externes_ nœuds est désormais disponible pour les parcours de personnes. [En savoir plus](../journeys/external-nodes.md#external-action) |
| Amélioration | Nœuds d’action externe - parcours de personne | La prise en charge de _nœuds d’action externe_ est désormais disponible pour les parcours de personnes. [En savoir plus](../journeys/external-nodes.md#external-split-paths) |
| Amélioration | Jeux de données relationnels AEP | De nouveaux jeux de données relationnels apparaissent désormais dans votre sandbox AEP, aux côtés des jeux de données existants. |
| Amélioration | Autorisations de produit - Canal WhatsApp | Les administrateurs de produit peuvent désormais définir les autorisations `Manage B2B WhatsApp Settings` et `Manage B2B WhatsApp Presets` pour les _[!UICONTROL configurations de canal B2B]_. |

>[!NOTE]
>
>Le déploiement de ces modifications de version commence le 14 août 2026, avec un déploiement échelonné de chaque fonctionnalité et amélioration. Les dates de sortie des fonctionnalités et des améliorations sont susceptibles d’être modifiées.

## Notes de mise à jour 2026.6 {#rel-2026-6}

**Date de déploiement** : 10 juillet 2026

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | _Chemins de partage de variantes_ nœuds de parcours - parcours de compte | (Beta) Les marketeurs peuvent désormais tester les variations au sein d’un parcours en attribuant des comptes ou des personnes à différents chemins de parcours en fonction de pourcentages définis. [En savoir plus](../journeys/variant-split-paths-nodes.md) |
| Amélioration | _Écouter un événement_ nœuds de parcours | Dans les parcours en personne, les nœuds d’écouteur d’événement peuvent désormais être configurés avec plusieurs événements à déclencher. Le premier événement éligible avance le record sur le parcours. (Prise en charge prévue des parcours de compte pour la prochaine version.) [En savoir plus](../journeys/listen-for-event-nodes.md#person-journeys) |
| Amélioration | _Écouter un événement_ nœuds de parcours | L’onglet _[!UICONTROL Filtres]_ pour les événements personnes/personne est remplacé par un sélecteur d’action unique dans une interface de créateur de règles. Cela permet de prendre en charge plusieurs configurations d’activité à l’aide d’événements d’expérience configurés. [En savoir plus](../journeys/listen-for-event-nodes.md#filters-people-event) |
| Amélioration | _Effectuer une action_ nœuds de parcours | D’autres actions sont désormais disponibles pour le parcours Personnes du compte et depuis un parcours Personne : _Ajouter au parcours Personne_ et _Supprimer du parcours Personne_. [En savoir plus](../journeys/action-nodes.md#people-actions) |

>[!NOTE]
>
>Ces modifications de version débutent le 10 juillet 2026, avec un déploiement échelonné de chaque fonctionnalité et amélioration. Les dates de sortie des fonctionnalités et des améliorations sont susceptibles d’être modifiées.

## Notes de mise à jour 2026.5 {#rel-2026-5}

**Date de déploiement** : 22 mai 2026

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Pages de destination | Des landing pages sont disponibles dans Journey Optimizer B2B Edition pour prendre en charge les parcours et les programmes _(auparavant une fonctionnalité de programme Beta)_. <ul><li>Les administrateurs peuvent configurer les sous-domaines et les préréglages de page de destination pour activer la publication des pages de destination. [En savoir plus](../admin/configure-channels-landing-pages.md)</li><li>Les marketeurs peuvent créer, concevoir et publier des pages de destination pour prendre en charge leurs parcours avec du contenu web personnalisé. [En savoir plus](../content/landing-pages.md)</li></ul> |
| Fonctionnalité | Formulaires | Journey Optimizer B2B Edition prend désormais en charge les composants de formulaire réutilisables pour activer l’envoi de données à partir des pages de destination _(précédemment une fonctionnalité de programme Beta)_. <ul><li>Les administrateurs peuvent configurer plusieurs paramètres prédéfinis de formulaire à l’aide de différentes combinaisons de jeux de données et de connexions en continu. [En savoir plus](../admin/configure-channels-forms.md)</li><li>Les marketeurs peuvent désormais définir des composants de formulaire réutilisables pour capturer les informations des visiteurs de la page web. [En savoir plus](../content/forms.md)</li></ul> |
| Fonctionnalité | Filtre de liste des membres de compte | Utilisez l’appartenance à une liste de comptes comme point d’orchestration dans les parcours de compte. Les marketeurs peuvent créer des places sur la liste bloquée de comptes, des listes de priorités ou tout autre type de sous-ensemble de leur audience et fournir aux comptes des expériences uniques dans les parcours en fonction de leur appartenance. [En savoir plus](../accounts/account-lists-journeys.md#split-paths-member-of-account-list) |
| Fonctionnalité | Filtrage de l’historique des événements d’expérience | Cette fonctionnalité permet à l’orchestration des parcours B2B d’utiliser l’engagement historique pour orienter les décisions basées sur le comportement des membres de l’audience. [En savoir plus](../journeys/split-merge-paths-nodes.md#experience-event-history-filtering) |
| Fonctionnalité | Nœuds de parcours du meilleur chemin suivant | Vous pouvez optimiser la prise de décision de chemin partagé pour les parcours de personne, en affinant la manière dont les audiences sont acheminées entre les chemins avant l’activation du parcours ou au moment de l’exécution. [En savoir plus](../journeys/next-best-path-node.md) |
| Fonctionnalité | Tableau de bord des performances des e-mails | Le tableau de bord Performances des emails offre aux marketeurs une vue unifiée de l&#39;activité des emails sur tous les parcours dans Adobe Journey Optimizer B2B Edition. [En savoir plus](../dashboards/email-performance-dashboard.md) |
| Amélioration | Compétences B2B Audience Agent | Les compétences B2B d’Audience Agent sont mises à jour, y compris la création de modèles de groupe d’achats optimisés par l’IA. Utilisez le mappage d’intention et de personnage propriétaire pour générer des modèles de groupe d’achats, passer en revue les mappages rôle/personnage recommandés par l’IA et affiner les modèles avec le langage naturel avant de les publier. [En savoir plus](../agents/audience-skills-b2b.md) |
| Amélioration | Tableau de bord de présentation des parcours - parcours de personne | Les parcours de personne (Beta) incluent désormais un onglet _[!UICONTROL Aperçu]_ avec les mêmes analyses que les parcours de compte, y compris la répartition du taux d’achèvement des parcours, les parcours par type d’engagement et les actions d’exploration et d’exportation. [En savoir plus](../dashboards/journeys-dashboard.md) |
| Amélioration | Prise en charge des jeux de données relationnels d’AEP | De nouveaux jeux de données relationnels apparaissent désormais dans votre sandbox AEP, aux côtés des jeux de données existants. |

>[!NOTE]
>
>Ces modifications de version débutent le 22 mai 2026, avec un déploiement échelonné de chaque fonctionnalité et amélioration. Les dates de publication des fonctionnalités et des améliorations peuvent changer.

## Notes de mise à jour 2026.3 {#rel-2026-3}

**Date de déploiement** : 27 mars 2026

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Canal WhatsApp | Les marketeurs peuvent désormais envoyer des messages WhatsApp directement à partir des parcours de compte via [!DNL Meta Cloud API]. Cette fonctionnalité permet une intégration transparente de la messagerie WhatsApp pour prendre en charge les canaux de contenu parcours. [En savoir plus](../admin/configure-channels-whatsapp.md) |
| Fonctionnalité | Prise en charge de [!DNL Firefly] et de modèles Generative AI personnalisés | Les équipes marketing peuvent désormais activer l’intégration de modèles [!DNL Firefly] standard et personnalisés, ainsi que de modèles d’image tiers approuvés (tels que [!DNL NanoBanana]). Les concepteurs d’e-mails peuvent sélectionner le meilleur modèle pour chaque cas d’utilisation : [!DNL Firefly] standard pour les besoins généraux, [!DNL Firefly] personnalisé pour la génération sur la marque ou des modèles tiers approuvés pour des scénarios spécialisés ou expérimentaux. [En savoir plus](../content/generative-ai-models.md) |
| Fonctionnalité | Actions externes personnalisées pour parcours | Les développeurs peuvent désormais utiliser des API pour créer des intégrations avec leurs systèmes propriétaires. Grâce à ces intégrations personnalisées, les spécialistes marketing peuvent ajouter des nœuds _Action externe_ et _Chemin de partage externe_ pour effectuer des requêtes sortantes vers des services externes lors de l’exécution du parcours de compte. [En savoir plus](../admin/configure-external-actions.md) |
| Fonctionnalité | Marques | (Beta) Les équipes marketing peuvent maintenir la cohérence de la marque dans leurs ressources de contenu d’e-mail en stockant et en gérant les profils de marque. En ajoutant des ressources, telles que des couleurs, des polices, des logos, des thèmes, du contenu visuel et des directives de conformité, ils peuvent utiliser le profil de marque pour la création de contenu d’IA générative. Ils peuvent également mesurer l’alignement de la marque pour garantir sa conformité. [En savoir plus](../content/brands-overview.md) |
| Amélioration | Envoyer un e-mail - Optimisation de l’heure d’envoi | Pour les nœuds d’action _Envoyer un e-mail_ en personne, vous pouvez utiliser les options _Optimisation de l’heure d’envoi_ pour personnaliser le délai de diffusion des e-mails en prédisant le moment où chaque profil est le plus susceptible d’interagir. [En savoir plus](../content/email-send-time-optimization.md) |
| Amélioration | Outils de conception de modèles d’e-mail - Mode HTML avancé | Avec le _mode HTML avancé_ dans l’espace de conception de modèle d’e-mail, les utilisateurs peuvent apporter des modifications HTML/CSS mineures et ajouter des balises de script à un modèle d’e-mail pour résoudre les problèmes de rendu. [En savoir plus](../content/email-template-advanced-html.md) |
| Amélioration | Objets personnalisés de la personne - modèles de rôles de groupe d&#39;achat | Lorsque les administrateurs configurent des objets personnalisés liés à un profil professionnel, les spécialistes marketing peuvent désormais définir des rôles de groupe d’achats à l’aide de ces objets personnalisés. [En savoir plus](../buying-groups/buying-groups-role-templates.md#add-the-template-roles) |
| Amélioration | Score du contenu des emails - évaluation de la qualité du contenu | Outre l’alignement de la marque, vous pouvez évaluer la qualité globale du contenu pour identifier les problèmes potentiels de lisibilité, de cohésion et d’efficacité (indépendamment des directives de votre marque). Ces contrôles automatisés permettent d’identifier les messages peu clairs, le ton incohérent ou les lacunes structurelles. [En savoir plus](../content/content-evaluation.md) |

>[!NOTE]
>
>Ces modifications de version débutent le 27 mars 2026, avec un déploiement échelonné de chaque fonctionnalité et amélioration. Les dates de publication des fonctionnalités et des améliorations peuvent changer.


## notes de mise à jour 2026.2 {#rel-2026-2}

**Date de déploiement** : 20 février 2026

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Champs XDM/schémas relationnels : prise en charge des objets personnalisés de personne | (Beta) Les administrateurs peuvent désormais sélectionner des objets personnalisés liés à une personne à l’aide d’une relation à un seul niveau avec un compte. Cette fonctionnalité permet à votre organisation marketing de représenter une vue plus riche de vos données commerciales réelles pour cibler, personnaliser et générer des rapports sur les entités au-delà du niveau de la personne ou du compte. [En savoir plus](../admin/xdm-field-management.md#relational-schemas) |
| Fonctionnalité | rentrée de parcours | Vous pouvez désormais envoyer plusieurs fois des comptes/personnes par le biais d’un workflow de parcours. La rentrée prend en charge plusieurs scénarios, tels que la réévaluation des critères de qualification et les workflows de maturation réutilisables. [En savoir plus](../journeys/journey-re-entry.md) |
| Amélioration | Parcours de compte et de personne - prise en charge des objets personnalisés de personne | (Beta) Tirez parti des données relationnelles liées aux comptes pour filtrer les personnes au sein d’un parcours de compte ou de personne. [En savoir plus](../journeys/split-merge-paths-nodes.md#custom-data-filtering) |
| Amélioration | (Beta) Personnalisation du contenu : prise en charge des objets personnalisés d’une personne | Lorsque les marketeurs définissent la personnalisation du contenu à l’aide des objets personnalisés, ils peuvent accéder aux variables des objets personnalisés de classe basés sur un modèle (schémas relationnels). [En savoir plus](../content/personalization.md#custom-datasets) |

>[!NOTE]
>
>Ces modifications de version débutent le 20 février 2026, avec un déploiement échelonné de chaque fonctionnalité et amélioration. Les dates de publication des fonctionnalités et des améliorations peuvent changer.

## Notes de mise à jour 2026.1 {#rel-2026-1}

**Date de déploiement** : 3 février 2026

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Kits de marque | (Beta) Définissez une marque dans Journey Optimizer B2B Edition afin de fournir la source de vérité à votre équipe créative pour qu’elle l’utilise lorsqu’elle crée du contenu visuel ou écrit. Lorsque ces directives sont compilées et que les ressources de la marque sont partagées, n’importe quel membre de l’équipe ou collaborateur peut créer du contenu de marque pour votre produit. [En savoir plus](../content/brands-overview.md) |
| Fonctionnalité | Marques pour la génération de contenu d’e-mail | Vous pouvez définir les directives de votre marque et utiliser ces informations pour générer du contenu d’e-mail. Grâce à cette fonctionnalité, le contenu des e-mails est conforme aux directives, aux styles et au ton de rédaction propres à votre marque. [En savoir plus](../content/generate-content-emails.md) |
| Amélioration | Nœud _Wait_ de parcours - paramètres avancés | Pour un nœud _Wait_ dans un parcours, les spécialistes du marketing peuvent désormais spécifier les jours et heures de sortie et sélectionner les fuseaux horaires. Cette amélioration permet un meilleur contrôle de l’orchestration des parcours et du timing des campagnes. [En savoir plus](../journeys/wait-nodes.md#advanced-wait-settings) |
| Amélioration | Membre du filtre Groupe d&#39;achat - Est supprimé | Pour un nœud de _partage du chemin par les personnes_, le filtre _[!UICONTROL Membre du groupe d’achat]_ inclut désormais la contrainte _Est supprimé_. Lorsque vous le sélectionnez, le filtre peut inclure le membre du groupe d&#39;achats supprimé ou l&#39;exclure. Elle est également prise en charge dans les listes dynamiques Marketo Engage, où vous pouvez utiliser cette nouvelle contrainte dans le filtre _[!UICONTROL Membre du groupe d’achat]_. |
| Amélioration | Conception d’e-mail - puces à plusieurs niveaux | Les outils de l’espace de conception de contenu d’e-mail prennent désormais en charge les sous-puces (niveaux de puce). |

>[!NOTE]
>
>Ces modifications de version débutent le 3 février 2026, avec un déploiement échelonné de chaque fonctionnalité. Les dates de publication des fonctionnalités et des améliorations peuvent changer.

## Fonctionnalités d’IA agentique {#rel-agents}

Les fonctionnalités d’IA dédiée aux agents suivantes sont désormais disponibles pour Journey Optimizer B2B Edition dans l’interface de chat :

| Agent | Mise à jour | Description |
| ----- | ------ | ----------- |
| Agent de création de parcours | Nouveau et mis à jour | L’agent de création de parcours analyse, identifie et co-crée des parcours en temps réel, ce qui permet aux responsables marketing de se lancer plus rapidement, d’améliorer l’engagement et de générer des taux de conversion plus élevés. [En savoir plus](../agents/journey-skills.md) |
| Agent Audience | Nouveau | L’agent Audience identifie et crée automatiquement des groupes d’achats à l’aide de données structurées et non structurées. Ainsi, les responsables marketing ciblent les bonnes personnes plus rapidement et plus précisément. [En savoir plus](../agents/audience-skills-b2b.md) |
| [!DNL Marketo Qualifier] | Nouveau | [!DNL Adobe Marketo Qualifier] est une application gérée par l’IA qui s’intègre à [!DNL Journey Optimizer B2B Edition]. Il met en œuvre Account Qualification Agent et est conçu pour rationaliser les workflows pour les représentants du développement commercial (BDR). Il automatise les workflows de qualification des prospects, de sensibilisation et d’engagement des acheteurs sur l’ensemble des canaux. [En savoir plus](https://experienceleague.adobe.com/fr/docs/marketo-qualifier/using/home){target="_blank"} |

## Notes de mise à jour 2025.10 {#rel-2025-10}

**Date de déploiement** : 31 octobre 2025

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Activer vers la destination pour les parcours | Utilisez l’action de compte d’entreprise _Activer vers la destination_ pour une activation directe vers les entreprises plutôt que vers les individus. (Limité aux sociétés LinkedIn pour cette version.) [En savoir plus](../journeys/action-nodes.md#activate-deactivate-destination) |
| Fonctionnalité | Thèmes de marque | Les thèmes de marque permettent désormais aux profils non techniques de créer du contenu réutilisable adapté à une marque et à un langage de conception spécifiques en ajoutant des styles personnalisés aux modèles standard. [En savoir plus](../content/brand-themes.md) |
| Fonctionnalité | Modèles d’e-mail - convertir l’image en HTML | Vous pouvez désormais utiliser vos fichiers de conception stockés en tant que fichiers image JPG ou PNG et générer automatiquement des modèles d’e-mail. [En savoir plus](../content/email-template-image-convert.md) |
| Fonctionnalité | Mappage de persona | Liez les membres de compte aux personas établies avec le mappage d’attributs. [En savoir plus](../admin/persona-mapping.md) |
| Fonctionnalité | Informations commerciales pour Salesforce et Dynamics | Les membres de l’équipe des ventes peuvent désormais afficher les groupes d’achats arrivant à maturité et les informations connexes dans une intégration Salesforce ou Dynamics pour identifier de nouvelles opportunités. Les détails du groupe d’achats tels que l’étape, le score et les membres associés sont inclus. [En savoir plus](../buying-groups/incrm-insights.md) |
| Fonctionnalité | Activer l&#39;audience vers [!DNL Adobe Target] | Vous pouvez désormais activer une audience à partir d’un parcours de compte vers une audience client externe et la pousser vers [!DNL Adobe Target]. Avec cette intégration, vous pouvez diffuser une audience qualifiée par le biais d’une séquence de parcours pour une expérience web conçue dans [!DNL Target]. [En savoir plus](../audiences/target-external-audience.md) |
| Fonctionnalité | Tableau de bord d’engagement web | Nouveau tableau de bord qui fournit des informations sur la manière dont les visiteurs et visiteuses web interagissent avec le contenu clé. Il segmente les données entre les secteurs de compte et les régions afin de vous aider à comprendre les tendances d’engagement. [En savoir plus](../dashboards/web-engagement-dashboard.md) |
| Fonctionnalité | Tableau de bord Role Insights | Le nouveau tableau de bord _[!UICONTROL Role Insights]_ fournit des informations sur la manière dont vos campagnes et parcours influencent l’acquisition et l’engagement des rôles de groupe d’achat. [En savoir plus](../buying-groups/buying-group-role-insights.md) |
| Amélioration | Amélioration de la notation d’exhaustivité du groupe d’achat | Vous pouvez désormais vous assurer que les groupes d’achat reflètent les processus de prise de décision réels grâce à des seuils personnalisables de membres associés à un rôle pour le calcul du score d’exhaustivité.  [En savoir plus](../buying-groups/completeness-scores.md) |
| Amélioration | Traitements de maintenance des groupes d’achat | La fréquence des traitements de maintenance des groupes d’achat passe de « hebdomadaire » à « quotidienne ». |
| Amélioration | Progression de parcours de compte | Pour un parcours publié dont le statut est défini sur _Actif_, _Fermé aux nouvelles entrées_, _Abandonné_ ou _Terminé_, vous pouvez ouvrir la cartographie du parcours afin de consulter une liste de comptes pour chaque nœud de parcours. |

>[!NOTE]
>
>Ces modifications de version débutent le 31 octobre 2025, avec un déploiement échelonné de chaque fonctionnalité. Les dates de publication des fonctionnalités et des améliorations peuvent changer.

### Architecture mise à jour

Avec l’architecture mise à jour, Journey Optimizer B2B Edition et Marketo Engage ne sont plus sur le même système et magasin de données. Journey Optimizer B2B Edition reçoit des données de Adobe Experience Platform. Cependant, il continue de s’appuyer sur les droits d’utilisation de Marketo Engage et sur certaines fonctionnalités de configuration pour approvisionner et configurer le système.

>[!NOTE]
>
>Les notes de mise à jour précédentes appelaient ce déploiement l’*architecture simplifiée*. Ce modèle est désormais l’implémentation par défaut de Journey Optimizer B2B Edition.

Cette implémentation offre plusieurs avantages :

* **Unifier et mettre à l’échelle facilement vos données** : la plateforme mise à jour prend en charge des modèles de données complexes, y compris les objets personnalisés, les groupes d’achats et les événements de compte.
* **Connecter plusieurs instances Adobe Marketo Engage** : gérez et unifiez les données de plusieurs environnements Adobe Marketo Engage en un seul endroit.
* **Protégez vos données** : les fonctionnalités avancées de confidentialité et de sécurité vous aident à protéger les informations de vos clients.
* **Conçue pour une évolutivité à long terme** : cette mise à jour prépare votre entreprise aux améliorations et innovations continues.

>[!NOTE]
>
>Consultez la [liste de contrôle d&#39;installation](../setup-ultimate.md) pour obtenir des conseils sur la configuration.

Les nouvelles fonctionnalités et améliorations suivantes sont disponibles dans la version 2025.10 avec l’architecture mise à jour :

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Modèle de données relationnelles | Tirez parti des données relationnelles liées aux comptes B2B pour filtrer les comptes dans un parcours de compte ou personnaliser le contenu des e-mails. Ces données relationnelles peuvent représenter des entités commerciales réelles telles que des enregistrements d’achat, des enregistrements d’événement, des licences logicielles, des abonnements à des services ou des réservations. [En savoir plus](../admin/xdm-field-management.md#relational-schemas) |
| Fonctionnalité | Plusieurs activations de Marketo Engage | Configurez des connexions à des instances Marketo Engage distantes et utilisez ces connexions pour configurer des actions Marketo Engage pour parcours. Ces actions, telles que l’ajout ou la suppression de personnes dans des listes ou l’ajout de personnes à une campagne de demande, s’appliquent à l’instance Marketo Engage désignée. [En savoir plus](../admin/marketo-actions-connect.md) |
| Fonctionnalité | Déduplication des e-mails (procédure anti-fatigue) | Vous pouvez désormais activer la déduplication des e-mails pour vous assurer que le même e-mail n’est pas envoyé plusieurs fois à la même adresse dans un parcours. Les adresses en double sont bloquées jusqu’à ce que le premier enregistrement avec cette adresse e-mail termine le parcours.  [En savoir plus](../content/email-deduplication.md) |
| Amélioration | Pondération du score d’engagement - Événements AEP | La pondération du score de l’engagement peut désormais inclure n’importe quel événement Experience Platform standard ou personnalisé et être pondérée en fonction de vos besoins. [En savoir plus](../admin/engagement-score-weighting.md) |
| Amélioration | Limites de communication | Le système respecte désormais les limites de communication combinées de Marketo Engage et de Journey Optimizer B2B Edition. [En savoir plus](../admin/configure-channels-emails.md#communication-limits) |

## Notes de mise à jour 2025.9 {#rel-2025-9}

**Date de déploiement** : 30 septembre 2025

Cette version comprend les nouvelles fonctionnalités et améliorations suivantes :

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Collaboration sur le contenu d’e-mail | Les équipes marketing peuvent désormais commenter les autres utilisateurs de Journey Optimizer B2B Edition et collaborer avec eux, dans le cadre d’une ressource d’e-mail. Il peut taguer les membres de l’équipe pour recevoir une notification par e-mail contenant les détails du commentaire. La notification est également disponible sous la forme d’une notification Pulse. [En savoir plus](../content/email-collaboration-tools.md) |
| Fonctionnalité | Mode sombre pour la conception d’e-mail | L’espace de conception d’e-mail comprend désormais la possibilité de passer en _mode sombre_. En mode sombre, vous pouvez prévisualiser le contenu de l’e-mail et définir des paramètres personnalisés à afficher spécifiquement pour les destinataires qui consultent leurs e-mails dans ce mode. [En savoir plus](../content/email-dark-mode.md) |
| Amélioration | Parcours - Fractionner le chemin en fonction du nombre de personnes dans le rôle | Utilisez un nœud de fractionnement de chemin par compte pour cibler un compte en fonction du nombre de personnes remplissant un ou plusieurs rôles au sein d’un groupe d’achat. Dans le chemin, vous pouvez évaluer le niveau de préparation du groupe d’achat pour les alertes commerciales et d’autres actions d’engagement en fonction de la couverture des rôles. [En savoir plus](../journeys/split-merge-paths-nodes.md#buying-group-filtering-accounts) |
| Amélioration | Parcours - Filtres de personnes pour les événements | Utilisez les filtres de personnes pour écouter les événements liés aux personnes. Ces filtres incluent la possibilité de cibler un rôle spécifique pour un groupe d’achat correspondant. [En savoir plus](../journeys/listen-for-event-nodes.md#filters-people-event) |

>[!NOTE]
>
>Ces modifications de version commencent le 30 septembre 2025, avec un déploiement échelonné de chaque fonctionnalité. Les dates de sortie des fonctionnalités et des améliorations sont susceptibles d’être modifiées.

## Notes de mise à jour 2025.8 {#rel-2025-8}

**Date de déploiement** : 26 août 2025

Cette version comprend les nouvelles fonctionnalités et améliorations suivantes :

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Filtres de score d’engagement de personne pour les modèles de rôles et les parcours | Vous pouvez désormais utiliser le _score d’engagement de personne_ comme filtre dans les modèles de rôles utilisés pour créer des groupes d’achat et dans les nœuds de parcours de chemin de partage. [En savoir plus](../buying-groups/buying-groups-role-templates.md#add-the-template-roles) |
| Fonctionnalité | Configuration des rôles personnalisés des groupes d’achat | Vous avez désormais la possibilité de configurer des rôles personnalisés pour les groupes d’achat, ce qui vous permet de définir les rôles spécifiques à vos cas d’utilisation. [En savoir plus](../buying-groups/default-custom-roles.md) |
| Fonctionnalité | Configuration de la pondération du score d’engagement | Vous pouvez désormais attribuer des pondérations aux activités qui influencent le score d’engagement du groupe d’achat. Cette fonctionnalité inclut la définition de vos propres modèles de score personnalisés et la modification du modèle actif qui influence les calculs de score d’engagement. [En savoir plus](../admin/engagement-score-weighting.md) |
| Amélioration | Contenu conditionnel pour les fragments | Vous pouvez désormais utiliser les outils de contenu conditionnel pour concevoir des fragments visuels. [En savoir plus](../content/conditional-content.md) |
| Amélioration | Mises à jour du score d’engagement | La logique de score d’engagement du groupe d’achat est mise à jour pour normaliser les scores. De plus, vous pouvez utiliser les scores d’engagement au niveau de la personne membre, ainsi que les scores d’engagement collectif pour l’ensemble du groupe d’achat. [En savoir plus](../buying-groups/engagement-scores.md) |
| Amélioration | Observabilité du parcours actif : comptes sur chaque nœud | Pour un parcours de compte actif, vous pouvez accéder à la liste des comptes qui ont atteint chaque nœud de compte dans le parcours. |

## Notes de mise à jour 2025.6 {#rel-2025-6}

**Date de déploiement** : 15 juillet 2025

Cette version comprend les nouvelles fonctionnalités et améliorations suivantes :

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Intégration à GenStudio for Performance Marketing | (Disponibilité limitée) Vous pouvez désormais intégrer les expériences d’e-mail de GenStudio for Performance Marketing à Journey Optimizer B2B Edition afin d’améliorer l’efficacité marketing et de maintenir la cohérence de la marque. Grâce à cette intégration, vous pouvez combiner la création de contenu optimisée par l’IA dédiée à GenStudio avec les fonctionnalités avancées d’orchestration de Journey Optimizer B2B Edition. [En savoir plus](../content/genstudio-email-workflow.md) |
| Fonctionnalité | Rapports de détection de spams | Pour éviter les filtres anti-spam et vous assurer que les messages sont envoyés aux boîtes de réception de l’audience, vous pouvez générer un _rapport sur les spams_ directement dans l’espace de conception des e-mails. [En savoir plus](../content/email-spam-report.md) |
| Fonctionnalité | Page de détails de la personne | Les utilisateurs peuvent désormais cliquer sur le nom d’une personne lorsqu’il est affiché (sous la forme d’un lien hypertexte) dans le tableau de bord intelligent, les pages Détails du groupe d’achats et les pages Détails du compte. Cette action ouvre la page des détails de la personne associée, avec des informations sur le contact, son activité et les groupes d’achats les plus engagés. [En savoir plus](../accounts/person-details.md) |
| Fonctionnalité | Actions du compte et du groupe d’achat | Agissez directement à partir des pages Détails du compte et Détails du groupe d’achat pour un engagement opportun et intentionnel. <li>Utilisez l’action _Envoyer un e-mail_ pour envoyer un e-mail Marketo Engage approuvé aux contacts du compte ou aux membres du groupe d’achat sélectionnés. [En savoir plus](../accounts/account-details.md#send-email) <li>Dans les détails du groupe d’achat, les actions incluent également _Attribuer un nouveau membre_, _Supprimer un membre_ et _Modifier un rôle_. [En savoir plus](../buying-groups/buying-group-details.md#members-tab) |
| Fonctionnalité | Accéder aux pages de détails dans CRM | Vous pouvez désormais configurer des liens directs vers les pages de détails de Journey Optimizer B2B Edition pour les comptes, contacts et leads dans votre outil de gestion de la relation clientèle (CRM), tel que Salesforce ou Microsoft Dynamics. [En savoir plus](../accounts/crm-linking.md) |
| Fonctionnalité | Prise en charge de CSS personnalisé pour la conception de contenu | Vous pouvez désormais ajouter votre propre CSS personnalisé lorsque vous créez du contenu d’e-mail et de page de destination dans l’espace de conception. [En savoir plus](../content/design-custom-css.md) |
| Fonctionnalité | Configuration du mappage de mots-clés d’intention | Pour activer et gérer le modèle de détection des intentions, les administrateurs peuvent désormais charger une feuille de calcul pour définir une catégorie de mappage des données d’intention. [En savoir plus](../admin/intent-data.md) |
| Amélioration | Simuler le contenu à partir du résumé de l’e-mail | Vous pouvez désormais accéder aux outils _Simuler le contenu_ à partir du résumé de l’e-mail (détails et propriétés) lorsque vous ouvrez un e-mail à partir de la liste E-mails. Cet accès s’ajoute à l’espace de conception des e-mails. [En savoir plus](../content/email-simulate-content.md#display-preview) |
| Amélioration | Affichage du nombre total pour la liste des modèles de rôle | La page de liste _[!UICONTROL Modèles de rôle]_ est améliorée avec l’affichage du nombre total à côté de la barre de recherche. |

## Notes de mise à jour 2025.5 {#rel-2025-5}

**Date de déploiement** : 3 juin 2025

Cette version comprend les nouvelles fonctionnalités et améliorations suivantes :

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Test des e-mails avec Litmus | Avec un [compte Litmus Enterprise](https://www.litmus.com/email-testing){target="_blank"}, vous pouvez désormais prévisualiser le rendu de vos e-mails dans les principaux clients de messagerie à partir de Journey Optimizer B2B Edition. Cette intégration vous permet de vous assurer que le contenu de votre e-mail s’affiche correctement et fonctionne comme prévu dans chaque boîte de réception d’e-mail. [En savoir plus](../content/email-test-rendering.md) |
| Amélioration | Dupliquer l’e-mail | Vous pouvez désormais dupliquer un e-mail existant pour l’ajouter à un nœud de parcours. Modifiez le paramètre ou le contenu de l’e-mail dupliqué ou laissez-le intact.  [En savoir plus](../content/add-email.md#add-an-email-to-your-journey) |
| Amélioration | Format du jeton Handlebars pour l’e-mail | Les jetons de personnalisation pour le contenu des e-mails utilisent désormais un format mis à jour entièrement compatible avec les scripts Handlebars. Ce format utilise la _Camel Case_ ou des traits de soulignement qui éliminent les espaces. [En savoir plus](../content/email-authoring.md#personalize-content) |
| Amélioration | Affichage du nombre total pour les listes | Les pages de liste _[!UICONTROL Intérêts de la solution]_ et _[!UICONTROL Parcours de compte]_ sont améliorées avec l’affichage du nombre total à côté de la barre de recherche. |

## Notes de mise à jour 2025.4 {#rel-2025-4}

**Date de déploiement** : 29 avril 2025

Cette version comprend les nouvelles fonctionnalités et améliorations suivantes :

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Listes de comptes | Vous pouvez désormais créer une liste de comptes statiques ou dynamiques pour cibler les comptes nommés en fonction de vos critères définis, tels que le secteur d’activité, l’emplacement ou la taille de l’entreprise. <a href="../accounts/account-lists.md">En savoir plus</a> |
| Fonctionnalité | Orchestration de parcours de listes de comptes | Utilisez les nœuds d’action de parcours pour ajouter et supprimer des comptes pour les listes de comptes statiques. <a href="../accounts/account-lists-journeys.md#take-an-action-node---add-to-account">En savoir plus</a> |
| Amélioration | Filtrer l’appartenance à un parcours dans Marketo Engage | Utilisez les listes de comptes Adobe Journey Optimizer B2B Edition pour l’audience de parcours, puis utilisez le filtre _Membre d’une liste de comptes_ dans les listes intelligentes Marketo Engage. |
| Fonctionnalité | Filtres d’inactivité | Orchestrez des parcours en fonction de l’inactivité dans les campagnes et programmes Marketo Engage, y compris l’inactivité des e-mails, les moments intéressants, les modifications de valeur des données et les pages web visitées. |
| Amélioration | Filtre des pages web visitées | Orchestrez des parcours en fonction de l’activité des pages web visitées associées aux campagnes et programmes Marketo Engage. |
| Amélioration | Liste des e-mails | Consultez une liste globale des e-mails actifs et des brouillons d’e-mail pour les rechercher, les examiner et les mettre à jour dans les parcours de compte associés. <a href="../content/emails-list.md">En savoir plus</a> |

## Notes de mise à jour 2025.3 {#rel-2025-3}

**Date de publication** : 1er avril 2025

Cette version comprend les nouvelles fonctionnalités et améliorations suivantes :

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Dupliquer des parcours de compte | Une action de duplication est désormais disponible pour les parcours de compte.&#x200B; Vous pouvez dupliquer les détails du parcours de compte ou simplement un squelette de la structure des flux et des chemins d’accès. <a href="../journeys/journeys-overview.md#duplicate-journey">En savoir plus</a> |
| Fonctionnalité | Mes jetons pour les parcours de compte | Vous pouvez maintenant définir un ensemble de jetons personnalisés avec des valeurs spécifiques au parcours de compte. Cet ensemble de jetons personnalisés est appelé _Mes jetons_ et l’un de ces jetons personnalisés est destiné à la personnalisation lors de la création d’e-mails de parcours. <a href="../content/personalization-my-tokens.md">En savoir plus</a> |
| Fonctionnalité | Supprimer les étapes du groupe d’achat | Vous pouvez supprimer le modèle d’étapes du groupe d’achat lorsqu’il est à l’état brouillon ou publié. S’il est publié (actif), vous pouvez le supprimer uniquement s’il n’est pas associé à un intérêt de solution. <a href="../buying-groups/buying-group-stages.md#delete-the-buying-group-stages-model">En savoir plus</a> |
| Amélioration | Nombre de nœuds de parcours | Visibilité améliorée du nombre de membres des parcours publiés au niveau du nœud. Dans le _mappage de parcours_, les nœuds affichent _[!UICONTROL Total des comptes saisis]_. Lorsqu’un spécialiste marketing sélectionne un nœud d’action, les détails sur la droite incluent également _[!UICONTROL Comptes non encore activés]_. Les détails des nœuds _Écouter un événement_ incluent les _[!UICONTROL Comptes à cette étape]_. Ces informations sont utiles pour valider la progression du compte dans les parcours actifs, terminés et abandonnés. |

## Notes de mise à jour 2025.2 {#rel-2025-2}

**Date de déploiement** : 11 mars 2025

Cette version comprend les nouvelles fonctionnalités et améliorations suivantes :

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Champs personnalisables – Fragments de contenu | Durant la conception du fragment visuel, vous pouvez désigner un paramètre pour un composant du fragment comme étant modifiable. Cette fonctionnalité permet à la personne créant l’e-mail ou le modèle de spécifier une valeur de champ personnalisé spécifique à ses besoins. Cette option de personnalisation est limitée aux composants visuels d’image, de texte et de bouton. <a href="../content/fragment-authoring.md#enable-fragment-customization">En savoir plus</a> |
| Fonctionnalité | Types de duplication de parcours | Lorsque vous dupliquez un parcours de compte, vous pouvez inclure les détails du nœud, à l’exclusion des e-mails et des SMS créés dans Journey Optimizer B2B Edition. Vous pouvez également créer une copie squelette de la structure et des flux de chemin d’accès, sans détails ni paramètres de nœud. <a href="../journeys/journeys-overview.md#duplicate-journey">En savoir plus</a> |
| Amélioration | Quatre exemples supplémentaires de modèles d’e-mail | La bibliothèque d’exemples de modèles d’e-mail comprend désormais quatre modèles _SecurFinancial_ comme exemples de contenu de réengagement, d’information, de support et de commentaires. |

<!-- | Feature | B2B built-in roles and product permissions | Experience Platform now includes a set of built-in (default) roles that you can use to manage access to the B2B product capabilities. <a href="../admin/user-management.md#b2b-built-in-roles">Learn more</a> <br/>Administrators can now define custom roles in Adobe Experience Platform to include Journey Optimizer B2B Edition product permissions.  <a href="../admin/user-management.md#b2b-product-permissions">Learn more</a> | -->

## Notes de mise à jour 2025.1 {#Jan-2025}

**Date de déploiement** : 6 février 2025

Cette version comprend les nouvelles fonctionnalités et améliorations suivantes :

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Transfert des événements d’expérience | Les administrateurs peuvent configurer des définitions d’événement basées sur Adobe Experience Platform (AEP). Ces configurations permettent aux responsables marketing de créer des parcours de compte qui réagissent aux événements d’expérience AEP.  <a href="../admin/configure-aep-events.md">En savoir plus</a> |
| Fonctionnalité | Destinations de médias achetés | Qualifiez des personnes connues pour des campagnes de médias achetés à partir d’un parcours de compte afin de pouvoir les impliquer davantage sur les plateformes publicitaires telles que LinkedIn. Utilisez un nœud de partage de chemin pour segmenter les audiences de comptes en fonction d’un comportement spécifique et identifier les comptes qui nécessitent un engagement supplémentaire. Ajoutez ensuite les personnes de ces comptes à une audience cliente externe via Real-Time CDP vers une destination de médias achetés prise en charge. <a href="../journeys/action-nodes.md#journey-optimizer-b2b-actions">En savoir plus</a> |
| Fonctionnalité | Tableau de bord intelligent | Affichez la progression des groupes d’achat à travers leurs parcours de compte, y compris les informations générées par l’IA pour une analyse plus intelligente et une hiérarchisation précise des comptes. <a href="../dashboards/intelligent-dashboard.md">En savoir plus</a> |
| Fonctionnalité | Détails du groupe d’achat et du compte | Consultez des informations au niveau du groupe d’achat et du compte pour disposer de davantage de données contextuelles et historiques lorsque vous commencez à interagir avec un client.<p>Les détails du groupe d’achat incluent toute intention propriétaire détectée. <a href="../buying-groups/buying-group-details.md">En savoir plus</a><p>La page des détails du compte met en évidence l’augmentation soudaine de l’intention d’engagement détectée, de sorte que les spécialistes marketing puissent avertir les ventes des comptes prêts pour un engagement personnalisé axé sur les ventes.  <a href="../accounts/account-details.md">En savoir plus</a> |
| Fonctionnalité | Tableau de bord de présentation de Parcours | Pour les parcours de compte, l’onglet **[!UICONTROL Aperçu]** fournit un instantané complet de vos parcours actifs, avec des graphiques circulaires et à barres qui catégorisent et quantifient les tâches terminées et les activités d’engagement. <a href="../dashboards/journeys-dashboard.md">En savoir plus</a> |
| Fonctionnalité | Modification d’images avec Adobe Express | Les actions rapides d’Adobe Express vous permettent d’effectuer des modifications simples (comme recadrer et redimensionner) sur vos images afin d’apporter une touche plus soignée à vos contenus. <a href="../content/image-edit-adobe-express.md#quick-actions-in-adobe-express">En savoir plus</a>  <p>Pour bénéficier d’un ensemble plus complet d’outils de conception, cette intégration permet d’utiliser une licence complète d’Adobe Express dans Adobe Journey Optimizer B2B Edition. Grâce à cette configuration, l’interface d’utilisation complète d’Adobe Express devient accessible dans l’espace de travail des ressources locales. <a href="../content/image-edit-adobe-express.md#adobe-express-enterprise-license">En savoir plus</a> |
| Fonctionnalité | Filtres d’intention pour les rôles de groupe d’achat | Lorsque vous envoyez vos mots-clés d’intention, le modèle de détection d’intention prédit une solution/un produit d’intérêt avec un degré de confiance suffisamment élevé en fonction de l’activité d’un lead. <a href="../admin/intent-data.md">En savoir plus</a> <p>Ces données d’intention sont disponibles pour définir les conditions de rôle du groupe d’achat <a href="../buying-groups/buying-groups-role-templates.md#add-the-template-roles">En savoir plus</a> |
| Amélioration | Prise en charge des événements Marketo Engage dans les parcours | Le nœud de parcours _Écouter l’événement_ prend désormais en charge deux événements Marketo Engage au niveau des personnes : _Page web des visites_ et _Formulaire rempli_. <a href="../journeys/listen-for-event-nodes.md#listen-for-marketo-engage-event">En savoir plus</a> |
| Amélioration | Filtres de groupe d’achat pour les listes intelligentes Marketo Engage | Affichez et créez des listes intelligentes avec des filtres de groupe d’achat dans Marketo Engage. Ces filtres ajoutés vous permettent d’exclure et d’inclure des membres de groupes d’achat dans les campagnes et programmes Marketo Engage depuis les parcours de compte de Journey Optimizer B2B Edition. _Fonctionnalité obsolète_ |
| Amélioration | Filtre d’appartenance à une liste Marketo Engage pour les parcours et les rôles | Dans Journey Optimizer B2B, vérifiez l’abonnement à la liste Marketo Engage comme condition d’un nœud _fractionner le chemin par personne_ afin d’éliminer les doublons dans les activités de parcours. <a href="../journeys/split-merge-paths-nodes.md#add-a-split-path-by-people-node">En savoir plus</a> <p> Pour les modèles de rôles de groupes d’achat, utilisez l’appartenance à une liste comme condition de rôle. <a href="../buying-groups/buying-groups-role-templates.md#add-the-template-roles">En savoir plus</a> |
| Amélioration | Tableau de bord de vue d’ensemble de l’engagement | Ce tableau de bord est mis à jour afin de fournir une vue complète de l’engagement. Il présente des mesures en temps réel des interactions des comptes et des individus par le biais de graphiques circulaires instantanés et de graphiques linéaires révélateurs de tendances au fil du temps. <a href="../dashboards/engagement-dashboard.md">En savoir plus</a> |

## Versions de 2024 {#2024-releases}

Développez les listes suivantes pour connaître les fonctionnalités et améliorations de Journey Optimizer B2B Edition publiées en 2024.

+++Notes de version d’octobre 2024

**Date de déploiement** : 29 octobre 2024

Cette version comprend les nouvelles fonctionnalités et améliorations suivantes :

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Contenu conditionnel dans les e-mails | Personnalisez le contenu de votre e-mail en fonction du comportement et des caractéristiques du destinataire au niveau du compte et du prospect. <p>Lorsque vous créez un e-mail pour votre parcours de compte dans l’espace de conception visuelle d’e-mail, utilisez des règles conditionnelles pour définir plusieurs variantes pour tout composant de contenu. <a href="../content/conditional-content.md">En savoir plus</a> |
| Fonctionnalité | Actions de personne _Ajouter à la liste_ et _Supprimer de la liste_ dans les parcours | Utilisez des actions de parcours pour ajouter ou supprimer des personnes d’une liste statique dans une instance Marketo Engage connectée, en coordination avec l’orchestration du parcours de votre compte. <a href="../journeys/action-nodes.md">En savoir plus</a> |
| Fonctionnalité | Gouvernance du contenu et verrouillage des composants | Pour garantir le respect des conceptions de contenu approuvées, utilisez les fonctionnalités de gouvernance du contenu pour verrouiller les composants de contenu des modèles d’e-mail. Lorsque la gouvernance du contenu est activée dans le modèle d’e-mail, les responsables marketing ne peuvent modifier que les éléments autorisés afin de préserver la conformité avec la stratégie de contenu. <a href="../content/template-content-governance.md">En savoir plus</a> |
| Fonctionnalité | Étapes des groupes d’achat | Lorsque vous définissez et publiez un modèle personnalisé des étapes des groupes d’achat, vous pouvez suivre la progression de ces groupes tout au long des étapes de leur cycle de vie. Utilisez ces étapes pour identifier les meilleures actions à entreprendre pour les membres du groupe d’achat. Vous configurez les règles de transition et les nœuds de parcours qui déterminent la progression des étapes et déclenchent des actions en fonction des modifications. <a href="../buying-groups/buying-group-stages.md">En savoir plus</a> |
| Amélioration | Nouveaux modèles d’e-mail prêts à l’emploi | La bibliothèque d’exemples de modèles comprend désormais des modèles d’e-mail supplémentaires conçus pour les responsables marketing B2B. Utilisez ces exemples de modèles comme point de départ, et ajoutez votre propre image de marque et vos propres messages. <a href="../content/email-templates.md#select-a-design-template">En savoir plus</a> |
| Amélioration | Champs personnalisés comme attributs de personne | Si des champs de personne personnalisés sont définis dans le schéma d’audience de comptes dans Experience Platform, ces champs peuvent également être utilisés comme attributs de personne dans les conditions. Utilisez ces attributs personnalisés dans : <li>Modèles de rôles <a href="../buying-groups/buying-groups-role-templates.md#add-the-template-roles">En savoir plus</a></li><li>Fractionner les chemins par nœuds de parcours de personnes <a href="../journeys/split-merge-paths-nodes.md#add-a-split-path-by-people-node">En savoir plus</a></li> |
| Amélioration | Paramètres de canal E-mail | Les paramètres d’e-mail sont désormais visibles dans l’interface Journey Optimizer B2B Edition. Vous pouvez passer rapidement en revue les configurations actuelles et les administrateurs et administratrices peuvent cliquer sur _[!UICONTROL Modifier les paramètres]_ pour accéder directement aux paramètres dans Marketo Engage et les mettre à jour en fonction des besoins de votre organisation. <a href="../admin/configure-channels-emails.md">En savoir plus</a> |

+++

+++Notes de mise à jour de septembre 2024

**Date de déploiement** : 7 octobre 2024

Cette version comprend les nouvelles fonctionnalités et améliorations suivantes :

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Amélioration | Bibliothèque de ressources centrale | La _bibliothèque de ressources centrale_ améliorée, vous permet d’utiliser toutes les ressources d’image de votre instance Marketo Engage dans les espaces de travail Design Studio. Il existe des mécanismes de sécurisation intégrés qui empêchent les modifications apportées aux ressources Marketo Engage à partir de Journey Optimizer B2B Edition, ainsi que les opérations de suppression et de déplacement. Ces protections garantissent que les ressources sources (Marketo Engage Design Studio) sont conservées tout en facilitant la lecture et la réutilisation dans Journey Optimizer B2B Edition.<p>Pour les ressources destinées exclusivement à Journey Optimizer B2B Edition, un espace de travail spécifique fournit des fonctions complètes de gestion des ressources. <a href="../content/internal-image-assets.md">En savoir plus</a> |
| Fonctionnalité | Ressources récemment consultées | La page d’accueil de l’application Journey Optimizer B2B Edition comprend désormais la section _[!UICONTROL Récemment consultées]_, qui fournit une liste des dernières ressources consultées par les spécialistes du marketing ou l’équipe d’aministration. Vous pouvez utiliser cette liste pour accéder directement à la ressource sur laquelle vous avez récemment travaillé sans devoir parcourir une série de pages de ressources ni effectuer de recherche. <p>La liste fournit des informations supplémentaires concernant la modification afin que vous puissiez décider laquelle des ressources doit être modifiée par rapport à la dernière session. Pour les ressources d’e-mail, elle affiche le parcours de compte dans lequel la ressource d’e-mail est utilisée. <a href="../home-page.md">En savoir plus</a> |
| Amélioration | Nœud de fractionnement de parcours – Réorganiser les chemins | Dans les nœuds de cheminement fractionné, le filtrage des chemins est évalué de haut en bas. Chaque personne ou compte suit le premier chemin correspondant. Vous pouvez réorganiser les chemins définis en cliquant sur les flèches vers le haut ou vers le bas situées en haut à droite de chaque carte de parcours pour la déplacer vers le haut ou vers le bas de la liste. <a href="../journeys/split-merge-paths-nodes.md#split-paths">En savoir plus</a> |
| Amélioration | Nœud de fractionnement de parcours – Attributs supplémentaires pour les conditions d’historique d’activité | Lorsque vous utilisez des conditions pour définir le filtrage du chemin pour un nœud de fractionnement par personne, deux attributs supplémentaires sont disponibles : _E-mail ouvert_ et _E-mail diffusé_. Ces ajouts offrent une plus grande flexibilité pour filtrer les personnes dans le parcours en fonction de l’activité des e-mails. <a href="../journeys/split-merge-paths-nodes.md#split-paths-by-accounts">En savoir plus</a> |

+++

+++Notes de mise à jour d’août 2024

**Date de déploiement** : 29 août 2024

Cette version comprend les nouvelles fonctionnalités et améliorations suivantes :

| Type | Élément | Description |
| ---- | ---- | ----------- |
| Fonctionnalité | Matched Audiences des comptes LinkedIn | Générez des audiences d’annonces LinkedIn par le biais d’audiences correspondantes des comptes pour vous aider à remplir des rôles vides dans vos groupes d’achat. En définissant un ensemble de filtres de groupe d’achat, vous pouvez gérer une Matched Audience LinkedIn pour cibler les prospects qui correspondent aux paramètres de votre groupe d’achat.&#x200B; <p>Cette fonctionnalité tire parti des destinations d’Experience Platform pour gérer certains aspects de l’intégration.&#x200B; <a href="../data/linkedin-account-matched-audiences.md">En savoir plus</a> |
| Amélioration | Cycle de vie par statut des fragments de contenu visuel | Les fragments visuels sont désormais gérés à l’aide d’un cycle de vie par statut. Le statut du fragment détermine sa disponibilité pour une utilisation dans un e-mail ou un modèle d’e-mail, ainsi que les modifications que vous pouvez y apporter. <p>Ce workflow amélioré facilite la gestion du contenu réutilisé en fonction de votre calendrier promotionnel et de communication. <a href="../content/fragments.md#fragment-status-and-lifecycle">En savoir plus</a> |

+++
