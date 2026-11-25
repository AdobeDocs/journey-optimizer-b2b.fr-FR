---
title: Collègue dans Adobe Journey Optimizer B2B Edition
description: Découvrez comment utiliser CX Enterprise Coworker pour rechercher, créer et configurer des parcours de compte et de personne, consulter les aperçus de brouillons et approuver la création de parcours.
feature: Account Journeys, Person Journeys, Agentic AI
role: User
level: Beginner
autotag-review: '2026-11-24T23:47:29.469Z'
TQID: 'https://experienceleague.adobe.com/gkizS-MB6qEMoG1pMqD3tSCBtcEuv-m-GMD5H6Z4JsY'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: 9b63d357-750f-5558-9208-62fc8a356785
    internal-label: Approval
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: beb5f4be-cec3-471a-9db6-831a77dd3ac9
    internal-label: Audiences
  - id: c2f21a5c-bae4-56c6-97e3-2fc9a0e6c120
    internal-label: Use Cases
subfeature_v2:
  - id: ba367494-9862-4596-bd6f-299c7e10a46b
    internal-label: Person Journeys
  - id: c31bc6c7-76bc-467b-80c0-7315a4e3f6be
    internal-label: Account Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 81b4844bc7b333baaa2218639a542fefd512102f
workflow-type: tm+mt
source-wordcount: '780'
ht-degree: 2%
---

# [!DNL CX Enterprise Coworker] dans [!DNL Adobe Journey Optimizer B2B Edition] {#coworker-overview}

Utiliser la conversation [!DNL Adobe CX Enterprise Coworker] pour terminer les tâches dans [!DNL Adobe Journey Optimizer B2B Edition]. Décrivez un objectif en langage clair. [!DNL Coworker] planifie le travail, l&#39;effectue, valide les résultats et présente le travail pour votre approbation.

Recherchez les parcours de compte et de personne existants, créez de nouveaux brouillons de parcours ou mettez à jour les brouillons enregistrés. [!DNL Coworker] transforme votre brief en graphe de parcours validé et le prévisualise avant de créer le brouillon. Vous devez approuver explicitement la prévisualisation avant que [!DNL Coworker] ne crée le parcours.

[!DNL Coworker] respecte les [autorisations de produit](../admin/user-management.md#b2b-product-permissions) existantes de votre organisation. Vous ne pouvez effectuer que les actions que vous êtes déjà autorisé à effectuer. Les administrateurs contrôlent à quel moment vous disposez d’un accès en écriture. Pour connaître les exigences d’accès, voir [Activer l’accès à l’IA](../ai-coworker/enable-ai-access.md).

[!DNL Coworker] fonctionne dans l’écosystème Adobe, pas seulement dans [!DNL Journey Optimizer B2B Edition]. Pour en savoir plus sur ses fonctionnalités étendues, consultez la [présentation du chat Adobe CX Enterprise Coworker](https://experienceleague.adobe.com/fr/docs/coworker/content/chat/overview){target="_blank"}. Pour obtenir des instructions sur l’ouverture de l’application et le démarrage de conversations, utilisez le [guide de l’interface Coworker](https://experienceleague.adobe.com/fr/docs/coworker/content/chat/ui-guide){target="_blank"}.

## Compétences en parcours {#skills}

Utilisez ces trois compétences pour inspecter les parcours, créer des graphiques de parcours et configurer des nœuds. Les identifiants de compétence sont des noms techniques exacts.

| Compétence | Qu’est-ce que cela peut vous aider ? | Hors de portée de la compétence |
| --- | --- | --- |
| `journey-lookup-ajob2b` | Répertorier, compter, rechercher et expliquer les parcours de compte et de personne. Inspectez les nœuds, les paramètres de rentrée et les activités, attributs ou audiences d’événement qu’un parcours utilise. Cette compétence ne change pas les parcours. | Créer ou modifier des parcours, configurer des règles, créer une copie de message, gérer des modèles de groupe d&#39;achat, publier ou supprimer. |
| `journey-creation-ajob2b` | Transformer un brief en parcours. Sélectionnez le type de parcours, résolvez l’audience sur son identifiant d’audience [!DNL Adobe Experience Platform], validez le graphique et prévisualisez-le. Créez le brouillon après approbation explicite. Modifiez le graphique d’un brouillon enregistré et les paramètres de rentrée. | Recherchez des parcours existants, configurez des règles, créez une copie de message, gérez des modèles de groupe d&#39;achats, découvrez des audiences, publiez ou supprimez. |
| `journey-rules-ajob2b` | Configurez les conditions de partage, les actions, les événements et l’audience de liste dynamique sur les nœuds non configurés d’un parcours enregistré. | Modifiez le graphique, recherchez des parcours, créez une copie d’e-mail ou de SMS, découvrez des audiences ou publiez. |

Pour obtenir des conseils rapides supplémentaires, voir [Compétences de Parcours pour B2B](./journey-skills.md). Pour utiliser les audiences de compte et de personne, consultez [Compétences d’audience pour les comptes B2B et les personnes](./audience-skills-b2b.md).

## Exemples de cas d’utilisation {#use-cases}

Utilisez des requêtes distinctes pour créer un brouillon, configurer ses nœuds et inspecter les parcours existants.

### Création d’un parcours de compte {#build-account-journey}

Créez un parcours d’alimentation de compte à partir d’un brief, puis configurez ses nœuds.

Exemple d’invite : _Créez un parcours de compte pour l’audience Comptes Enterprise Target qui envoie un e-mail de bienvenue, attend trois jours, puis envoie un e-mail d’étude de cas._

1. Décrivez l’audience et le flux de parcours dans la conversation [!DNL Coworker].
1. Examinez le graphique de parcours validé et l’aperçu. [!DNL Coworker] résout l’audience nommée sur son identifiant d’audience [!DNL Experience Platform].
1. Validez explicitement l’aperçu. [!DNL Coworker] crée le brouillon et renvoie son lien.
1. Demandez à [!DNL Coworker] de configurer les nœuds non configurés du brouillon.
1. Ouvrez le brouillon dans [!DNL Journey Optimizer B2B Edition] pour ajouter une copie de message et réviser le parcours.

Le résultat est un brouillon de parcours, et non un parcours publié. Suivez les [étapes de révision et de publication de parcours](../journeys/create-publish-journey.md) dans l&#39;application.

### Inspection et mise à jour des parcours {#inspect-update-journeys}

Passez en revue votre inventaire de parcours, puis affinez les conditions de fractionnement et les paramètres de rentrée d’un brouillon enregistré.

Exemple d&#39;invite de recherche : _Combien de parcours de compte sont actifs ? Montrez-moi où le parcours 14251 a des comptes en attente._

1. Demandez à [!DNL Coworker] le nombre de parcours par état ou recherchez un parcours par nom ou ID.
1. Examinez les détails du parcours et le nombre de comptes sur chaque nœud.
1. Identifiez le brouillon enregistré à mettre à jour.
1. Demander à [!DNL Coworker] de configurer sa condition de partage. Par exemple : _Pour le brouillon de parcours 14252, la branche à intention élevée nécessite une visite de la page de tarification._
1. Demandez la modification de rentrée. Par exemple : _Pour le brouillon de parcours 14252, empêchez les comptes de saisir à nouveau pendant 30 jours._

Les modifications s’appliquent au brouillon enregistré. La publication est une étape distincte. Pour plus d’informations sur la configuration, voir [Partage et fusion de chemins](../journeys/split-merge-paths-nodes.md) et [rentrée de Parcours](../journeys/journey-re-entry.md).

## Outils MCP {#mcp-tools}

[!DNL Coworker] utilise les outils MCP (Model Context Protocol) suivants pour les tâches de parcours. Les outils de lecture examinent les informations existantes, l’outil de vérification valide un graphique et les outils d’écriture modifient les paramètres du parcours ou les brouillons.

| Outil | Action prise en charge | Type |
| --- | --- | --- |
| `list_account_journeys` | Renvoyer une liste paginée des parcours de compte. | Lecture |
| `list_person_journeys` | Renvoie une liste paginée de parcours de personne. | Lecture |
| `count_account_journeys` | Compter les parcours de compte par état. | Lecture |
| `count_person_journeys` | Compter les parcours de personne par état. | Lecture |
| `get_journey` | Lire les nœuds de parcours et les paramètres de rentrée. | Lecture |
| `get_journey_rules` | Lire les cibles de configuration des nœuds non configurés d’un parcours. | Lecture |
| `get_journey_node_catalog` | Renvoie `ruleset_types`, qui sont des entrées valides pour les données de règle. | Lecture |
| `validate_journey_graph` | Validez un brouillon de graphique créé. | Vérifier |
| `create_journey` | Prévisualiser le parcours avec `confirm=false`. Après approbation explicite, créez le brouillon et renvoyez son lien. | Écriture |
| `update_journey` | Modifiez le graphique d’un brouillon de parcours enregistré. | Écriture |
| `set_journey_reentry` | Modifiez les paramètres de rentrée. | Écriture |
| `set_journey_split_conditions` | Définissez les conditions de la branche de division. | Écriture |
| `apply_journey_rules` | Appliquez `rule_data` à un parcours pour les conditions, actions, événements et l’audience de liste dynamique. | Écriture |
