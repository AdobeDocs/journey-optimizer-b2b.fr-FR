---
title: Compétences en parcours pour B2B
description: Découvrez comment préparer des résumés de parcours, passer en revue les brouillons de graphiques validés, configurer les brouillons enregistrés et inspecter les parcours de compte et de personne via la conversation des collègues.
feature: Account Journeys, Person Journeys, Agentic AI
role: User
exl-id: 5d2945ab-4f6c-4d9c-b0a1-1a93dc1849f3
autotag-review: '2026-06-05T16:42:46.785Z'
TQID: 'https://experienceleague.adobe.com/SgjavYf2Tp5yO8s3f0DQexRCUILQRsD5bM6UwmbcgyE'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: bef5003b-cad2-4f40-bdb2-a80426d52ef5
    internal-label: AI Assistant
subfeature_v2:
  - id: ff10f619-348f-47e3-99bf-3ce4c817cf2c
    internal-label: Agentic AI
  - id: c31bc6c7-76bc-467b-80c0-7315a4e3f6be
    internal-label: Account Journeys
  - id: ba367494-9862-4596-bd6f-299c7e10a46b
    internal-label: Person Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 876251dd1b69fc768c790daf0b9b1482015d69af
workflow-type: tm+mt
source-wordcount: '788'
ht-degree: 0%
---
# Compétences en parcours pour B2B

Utilisez la conversation [!DNL Adobe CX Enterprise Coworker] pour rechercher, créer et configurer des parcours dans [!DNL Adobe Journey Optimizer B2B Edition]. Créez des brouillons validés à partir d’un résumé, modifiez les brouillons de graphiques enregistrés et les paramètres de rentrée, puis configurez les nœuds non configurés. Les modifications de parcours s’appliquent aux brouillons enregistrés, et non aux parcours actifs.

Pour les identifiants de compétence de recherche, de création et de règles et leurs actions prises en charge, consultez la [référence des compétences du parcours de collègues](./coworker-overview.md#skills). Cet article fournit de brefs conseils de préparation et des exemples d’observabilité parcours :

* [Conseils sur la création de Parcours](#journey-creation-skills) : préparez un résumé et passez en revue un brouillon avant la création.
* [Conseils sur l’observabilité des Parcours](#journey-observability-skills) : posez des questions sur la manière dont les comptes et les personnes se déplacent sur les parcours actifs.

Pour obtenir des instructions sur l’ouverture de l’application et le démarrage de conversations, utilisez le [guide de l’interface Coworker](https://experienceleague.adobe.com/fr/docs/coworker/content/chat/ui-guide){target="_blank"}.

## Compétences en création de parcours {#journey-creation-skills}

La compétence de création de parcours transforme un brief en graphique de parcours de compte ou de personne validé. Il résout l’audience nommée sur son identifiant d’audience [!DNL Adobe Experience Platform] et prévisualise le graphique avant de créer un brouillon.

Vous devez approuver explicitement l&#39;aperçu avant que [!DNL Coworker] ne crée le brouillon. La compétence de création ne permet pas de découvrir des audiences, de configurer des règles de nœud, de créer, de copier des messages, de publier ou de supprimer des parcours.

### Préparer un brief {#basic-usage}

Décrivez le brouillon de parcours souhaité en langage naturel. Insérez les détails suivants :

* Type de parcours : Compte ou personne.
* Audience existante : nom ou identifiant de l’audience à utiliser.
* Flux de parcours : actions, attentes et branches à inclure.
* Paramètres de rentrée : si et quand des comptes ou des personnes peuvent être saisis à nouveau.

Incluez les détails pertinents de votre résumé de campagne afin que [!DNL Coworker] puisse interpréter l’objectif. Affinez la requête si l’aperçu ne correspond pas au flux prévu.

![Invite de création de Parcours dans la conversation avec un collègue.](./assets/coworker-chat-b2b-journey-prompt.png){width="800" zoomable="yes"}

### Vérifier et créer un brouillon {#end-to-end-b2b-journey-creation}

Vérifiez le type de parcours, l’audience résolue, les nœuds et les chemins d’accès dans l’aperçu validé. Valider la création uniquement lorsque le graphique correspond à votre brief.

Après approbation, [!DNL Coworker] crée le brouillon et renvoie son lien. Utilisez une demande de relance pour configurer ses nœuds non configurés via les compétences en règles. Ajoutez une copie du message dans l&#39;application, puis effectuez les [étapes de révision et de publication du parcours](../journeys/create-publish-journey.md).

Pour obtenir un exemple complet, consultez [Créer un parcours de compte](./coworker-overview.md#build-account-journey).

### Parcours à plusieurs étapes

Dans le cas d’un parcours comportant plusieurs étapes, décrivez les actions, les attentes et les branches de chaque étape dans le résumé. Distinguez la structure du graphique des règles et de la copie de message que vous configurez après la création du brouillon.

Pour réviser un brouillon enregistré, demandez des modifications de graphique ou de rentrée via la compétence de création. Utilisez les compétences des règles pour les conditions de partage, les actions, les événements et l’audience de liste dynamique sur les nœuds non configurés.

## Parcours des compétences d’observabilité {#journey-observability-skills}

Les compétences d’observabilité du parcours vous permettent de poser des questions en langage naturel sur la manière dont les comptes et les personnes se déplacent dans vos parcours B2B, sans devoir parcourir les cartes de parcours, les journaux ou les tableaux de bord. Ils couvrent deux domaines principaux : la progression du parcours et l’observabilité de la synchronisation des données.

![invite et réponse d&#39;observabilité du Parcours dans [!DNL CX Coworker]](./assets/journey-observability-prompt-response.png){width="800" zoomable="yes"}

### Insight de parcours au niveau du compte

Suivez le cheminement d’un compte spécifique dans un parcours en posant des questions telles que :

* « Donnez-moi des informations de base sur les comptes Bodea Cloud. »
* « Dites-moi comment le compte Northstar Services a suivi la stratégie parcours de soutien des GAB. »
* « Quand le compte Contoso LLC a-t-il lancé ce parcours ? »

### Raisonnement et décomptes en chemin partagé

Comprenez pourquoi une branche a été utilisée et combien de personnes ou de comptes ont suivi chaque chemin :

* « Pourquoi le compte QiDemoAccount24 a-t-il accédé au petit chemin technique US California au nœud partagé c764a9 ? »
* « Indiquez-moi le nombre de personnes pour chaque chemin d’accès dans le nœud partagé 459c7c. »
* « Montrez-moi des personnes sur le chemin San Jose pour le compte8. »

Les compétences d’observabilité du parcours analysent la logique de division, les attributs de compte et les activités afin d’expliquer les décisions de routage et le retour des nombres par chemin ou des listes de personnes.

### Résultats du parcours au niveau des personnes

Analysez les résultats individuels au sein d’un compte ou sur l’ensemble d’un parcours, ce qui est particulièrement utile pour l’analyse de groupe d’achat et le suivi du comportement des décideurs par rapport à celui des influenceurs :

* « Donnez-moi le nombre de personnes dans chaque chemin de partage pour le parcours d’engagement web Bodea Next. »
* « Répertorier les personnes dans le chemin de saut masqué. »
* « Montrez-moi les personnes dont le chemin d’accès à l’emplacement est San Diego pour ce compte. »

### Cycle de vie et durée du parcours

Récupérez les dates et heures clés d’un parcours ou de comptes spécifiques :

* « Quand ce parcours a-t-il été mis en ligne ? »
* « Quand le premier compte a-t-il rejoint ce parcours ? »
* « Quand le compte QiDemoAccount50 a-t-il démarré ce parcours ? »

### Audience externe et visibilité de l’activation

Pour les parcours qui diffusent vers des canaux externes tels que LinkedIn, vous pouvez vérifier le statut d’activation :

* « bsmith@acme.com est-il présent dans l’audience externe ? »
* « Répertoriez toutes les personnes activées sur LinkedIn via ObservabilityExtAudience01. »

### Synchronisation des données et observabilité du pipeline

Les compétences d’observabilité du parcours peuvent également faire apparaître les informations d’intégrité de la synchronisation des données pour aider à résoudre les problèmes pourquoi un compte ou un prospect n’a pas été inclus dans un parcours :

* Mesures et statut de la tâche d’exportation d’audience externe
* Plannings de segmentation par lots et heures d’achèvement
* Planification de la maintenance du groupe d&#39;achats
* Statut du gestionnaire de tâches (terminé/échec)