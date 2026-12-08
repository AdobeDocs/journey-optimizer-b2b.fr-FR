---
title: Événements et champs d’expérience Select
description: Événements et champs Select Experience Platform pour déclencher une prise de décision en temps réel dans les parcours en fonction du comportement du client.
feature: Setup, Integrations
role: Admin
solution: Journey Optimizer B2B Edition, Experience Platform
exl-id: a7696d03-f4c4-4f64-8ef2-b15e59b59770
autotag-review: 2026-03-27T22:58:08.848Z
TQID: 'https://experienceleague.adobe.com/vmRXmmc19LjpJf6EQ0BipW8oXn5GdKT3r-boHLd-XmQ'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
feature_v2:
  - id: c8f3fb27-3167-48ac-a66a-fa4bc3f58dda
    internal-label: Integrations
  - id: d6e625c1-468f-4d73-9f32-fd1edb87f96b
    internal-label: Administration
subfeature_v2:
  - id: f6df9def-cdf7-4728-9ec8-3f65716828c7
    internal-label: Setup
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1d739148fbf05e510451628fe49892c016211d1b
workflow-type: tm+mt
source-wordcount: '1650'
ht-degree: 13%
---
# Événements et champs d’expérience Select

Les administrateurs peuvent sélectionner des [événements d’expérience](https://experienceleague.adobe.com/fr/docs/experience-platform/xdm/classes/experienceevent){target="_blank"} Adobe Experience Platform (AEP) spécifiques et leurs champs associés dans le schéma d’union des événements d’expérience. Une fois la sélection effectuée, les utilisateurs peuvent configurer des règles de prise de décision pour écouter ces événements d’expérience afin d’activer les actions de campagne dynamiques et ciblées basées sur les données d’événement en temps quasi réel.

![Vidéo](../../assets/do-not-localize/icon-video.svg){width="30"} [Regarder la vidéo de présentation](#overview-video)
>[!PREREQUISITES]
>
>L’utilisation des événements d’expérience et des champs dans Journey Optimizer B2B Edition nécessite des schémas d’événement d’expérience activés pour le profil. Pour plus d’informations, consultez [Activer les profils clients en temps réel](https://experienceleague.adobe.com/fr/docs/platform-learn/getting-started-for-data-architects-and-data-engineers/enable-profiles){target="_blank"} dans les tutoriels Experience Platform.

L’utilisation des événements d’expérience AEP dans parcours est un processus en deux étapes :

1. Un administrateur [ajoute des événements d’expérience AEP et des champs](#add-an-event) dans les configurations Journey Optimizer B2B Edition.

1. Dans un parcours, un marketeur utilise les événements configurés de l&#39;une des deux façons suivantes :

   * Ajoute un nœud _Écouter pour un événement_ et [sélectionne un événement d’expérience](../journeys/listen-for-event-nodes.md#experience-events-account-people) pour déclencher la progression du parcours en fonction de l’activité d’événement en temps réel pendant le parcours.
   * Ajoute un nœud _Fractionner les chemins par personnes_ et configure un chemin d’accès à [filtrer sur un événement](../journeys/split-merge-paths-nodes.md#experience-event-history-filtering) à partir du dossier **[!UICONTROL Historique des événements]**.

>[!BEGINSHADEBOX]

## Instructions et restrictions {#guidelines-and-limitations}

Lorsque vous sélectionnez des événements pour atteindre les objectifs de votre entreprise, tenez compte des points suivants :

* Vous pouvez sélectionner jusqu’à 50 événements et 100 champs par événement.

* Parcours peut écouter les événements d’expérience ingérés à l’aide des fonctionnalités de diffusion en continu d’Experience Platform, telles que l’API Web SDK ou HTTP.

* Les données d’événement d’expérience historique commencent à s’accumuler pour une personne lorsque l’événement existe dans la base de données Journey Optimizer B2B Edition. Pour les personnes qui existent déjà lorsqu’un type d’événement est configuré pour la première fois, le renvoi commence au moment de la configuration. Pour les nouvelles personnes, l’accumulation commence lorsque la personne est ajoutée pour la première fois (leurs antécédents ne sont pas disponibles rétroactivement).

* Il n’existe actuellement aucun mécanisme de suppression pour l’historique des événements accumulés. La politique de rétention à long terme peut changer.

* Lorsque vous utilisez un événement d’expérience et publiez le parcours, vous pouvez ajouter d’autres champs, mais vous ne pouvez pas supprimer les champs précédemment sélectionnés.

* Vous pouvez référencer un événement d’expérience dans plusieurs parcours ou l’utiliser plusieurs fois dans le même parcours.

>[!NOTE]
>
>Lors de la sélection de champs XDM pour _[!UICONTROL Standard]_, _[!UICONTROL Relationnel]_ ou _[!UICONTROL Événements]_, seuls les types de données scalaires sont pris en charge. Les tableaux, mappages et objets ne sont pas autorisés. Pour connaître les types de données pris en charge et leurs limites de valeur, consultez [Types et limites de champs pris en charge](./xdm-field-management.md#field-types-limits).

>[!ENDSHADEBOX]

## Gestion des événements d’expérience {#manage-experience-events}

1. Dans le volet de navigation de gauche, choisissez **[!UICONTROL Administration]** > **[!UICONTROL Configurations]**.

1. Cliquez sur **[!UICONTROL Configurations XDM]** dans le panneau intermédiaire, puis sur l’onglet **[!UICONTROL Événements]** pour afficher la liste des événements disponibles.

   ![Accéder aux événements d’expérience sélectionnés](./assets/configurations-xdm-classes-events.png){width="800" zoomable="yes"}

   La liste est affichée en fonction de la colonne _[!UICONTROL Dernière mise à jour]_, les événements les plus récemment mis à jour étant en haut par défaut.

   Sur cette page, vous pouvez [sélectionner](#add-an-event) et [modifier](#edit-an-event) les événements à utiliser dans les parcours.

   Pour accéder aux détails d’un événement sélectionné, cliquez sur son nom.

### Filtrer la liste des événements {#filter-the-event-list}

Saisissez du texte dans le champ _[!UICONTROL Rechercher]_ pour filtrer les événements affichés afin qu&#39;ils correspondent au nom de l&#39;événement.

![Filtrer la liste des événements sélectionnés par nom](./assets/configurations-xdm-classes-events-search.png){width="600" zoomable="yes"}

### Ajouter un événement {#add-an-event}

Pour rendre un événement d’expérience disponible pour un nœud _Écouter un événement_ dans un parcours, sélectionnez l’événement et les champs pris en charge.

1. Cliquez sur **[!UICONTROL Événement d’expérience Select]** en haut à droite.

   La page de détails de l’événement s’affiche. Sur cette page, vous pouvez choisir le type d’événement et les champs.

   ![Détails de l’événement pour un nouvel événement](./assets/configurations-xdm-classes-events-select-new.png){width="700" zoomable="yes"}

1. Choisissez le type d’événement.

   * Cliquez sur **[!UICONTROL Type d’événement Select]**.

   * Dans la boîte de dialogue, choisissez le type d’événement.

     Utilisez le champ _[!UICONTROL Rechercher]_ pour filtrer la liste affichée par nom. Utilisez le curseur **[!UICONTROL Afficher uniquement les champs sélectionnés]** pour passer en revue les sélections actuelles.

     Boîte de dialogue ![Type d’événement Select](./assets/configurations-xdm-classes-select-event-type-dialog.png){width="450" zoomable="yes"}

   * Cliquez sur **[!UICONTROL Sélectionner]**.

1. Choisissez un ou plusieurs champs pour le type d&#39;événement.

   * Cliquez sur **[!UICONTROL Champs Select]**.

   * Dans la boîte de dialogue, sélectionnez les champs à utiliser comme contraintes pour les événements correspondants.

     Utilisez le champ _[!UICONTROL Rechercher]_ pour filtrer la liste affichée par nom. Utilisez le curseur **[!UICONTROL Afficher uniquement les champs sélectionnés]** pour passer en revue les sélections actuelles.

     Boîte de dialogue ![Champs Select](./assets/configurations-xdm-classes-select-fields-dialog.png){width="450" zoomable="yes"}

   * Cliquez sur **[!UICONTROL Sélectionner]**.

1. Dans la page des détails de l&#39;événement, cliquez sur **[!UICONTROL Enregistrer]**.

La liste de l’onglet _[!UICONTROL Événements]_ affiche l’événement enregistré.

### Modification d’un événement {#edit-an-event}

Pour modifier les champs, modifiez les détails de l’événement.

1. Cliquez sur le nom de l’événement ou cliquez sur l’icône _Plus_ ( **...** ) et choisissez **[!UICONTROL Modifier]**.

   ![Cliquez sur l&#39;icône du menu Plus](./assets/configurations-xdm-classes-events-more-menu.png){width="500" zoomable="yes"}

1. Cliquez sur **[!UICONTROL Modifier les champs]** pour ouvrir la boîte de dialogue _[!UICONTROL Champs Select]_ et ajouter d’autres champs.

   Vous ne pouvez pas supprimer des champs précédemment sélectionnés après la publication d’un parcours qui utilise cet événement.

1. Cliquez sur **[!UICONTROL Select]** pour enregistrer vos sélections.

### Supprimer un événement {#remove-an-event}

Pour empêcher l’utilisation d’un événement d’expérience dans un nœud _Écouter un événement_ dans un parcours, supprimez l’événement. Vous ne pouvez pas supprimer un événement si un parcours dont le statut est _Planifié_, _Actif_ ou _Terminé_ l’utilise.

1. Cliquez sur l’icône _Plus_ ( **...** ) en regard du nom de l’événement et choisissez **[!UICONTROL Supprimer]**.

1. Dans la boîte de dialogue de confirmation, cliquez sur **[!UICONTROL Supprimer]**.

   ![Confirmer la suppression de l’événement](./assets/configurations-xdm-events-remove.png){width="500" zoomable="yes"}

## Événements et champs {#events-and-fields}

Pour [!DNL Journey Optimizer B2B Edition], certaines activités au niveau des personnes sont capturées en tant qu’[!DNL Experience Platform] événements d’expérience. Ces événements sont stockés dans un jeu de données système qui utilise le schéma d’événement d’expérience XDM et inclut des groupes de champs spécifiques au parcours. Vous pouvez utiliser ces événements dans [!UICONTROL Journey Optimizer B2B Edition] comme tout autre événement d’expérience.

Chaque événement expose un ensemble défini de champs qui peuvent être utilisés dans le parcours _Écouter un événement_ nœuds (prise de décision basée sur des événements). Pour déterminer les événements et les champs à utiliser dans ces nœuds de parcours, passez en revue les types d’événements disponibles et leurs champs :

### E-mail envoyé {#email-sent}

Cet événement effectue le suivi lorsqu’un e-mail marketing a été envoyé à une personne.

Type d&#39;événement : `directMarketing.emailSent`

+++Champs

| Nom d’affichage | Chemin |
| ------------ | ---- |
| Identifiant | `_id` |
| Type d’événement | `eventType` |
| Date et heure | `timestamp` |
| ID de personne | `personID` |
| ID de source de la personne | `personKey.sourceID` |
| Type de source de la personne | `personKey.sourceType` |
| ID d’instance source de la personne | `personKey.sourceInstanceID` |
| Clé source de la personne | `personKey.sourceKey` |
| ID de la source de l’e-mail | `directMarketing.emailSent.mailingKey.sourceID` |
| Type de source de l’e-mail | `directMarketing.emailSent.mailingKey.sourceType` |
| Identifiant de l’instance source de l’e-mail | `directMarketing.emailSent.mailingKey.sourceInstanceID` |
| Clé source de l’e-mail | `directMarketing.emailSent.mailingKey.sourceKey` |
| Nom du publipostage | `directMarketing.emailSent.mailingName` |
| ID du parcours | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ID de nœud | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### E-mail remis au destinataire {#email-delivered}

Cet événement effectue le suivi lorsqu’un e-mail a été correctement envoyé au service de messagerie d’une personne.

Type d&#39;événement : `directMarketing.emailDelivered`

+++Champs

| Nom d’affichage | Chemin |
| ------------ | ---- |
| Identifiant | `_id` |
| Type d’événement | `eventType` |
| Date et heure | `timestamp` |
| ID de personne | `personID` |
| ID de source de la personne | `personKey.sourceID` |
| Type de source de la personne | `personKey.sourceType` |
| ID d’instance source de la personne | `personKey.sourceInstanceID` |
| Clé source de la personne | `personKey.sourceKey` |
| Identifiant de la source du publipostage | `directMarketing.mailingKey.sourceID` |
| Type de source de mailing | `directMarketing.mailingKey.sourceType` |
| Identifiant de l’instance source du mailing | `directMarketing.mailingKey.sourceInstanceID` |
| Clé source du mailing | `directMarketing.mailingKey.sourceKey` |
| Nom du publipostage | `directMarketing.mailingName` |
| ID du parcours | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ID de nœud | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### E-mail ouvert {#email-opened}

Cet événement effectue le suivi lorsqu’une personne a ouvert un e-mail marketing.

Type d&#39;événement : `directMarketing.emailOpened`

+++Champs

| Nom d’affichage | Chemin |
| ------------ | ---- |
| Identifiant | `_id` |
| Type d’événement | `eventType` |
| Date et heure | `timestamp` |
| ID de personne | `personID` |
| ID de source de la personne | `personKey.sourceID` |
| Type de source de la personne | `personKey.sourceType` |
| ID d’instance source de la personne | `personKey.sourceInstanceID` |
| Clé source de la personne | `personKey.sourceKey` |
| Identifiant de la source du publipostage | `directMarketing.mailingKey.sourceID` |
| Type de source de mailing | `directMarketing.mailingKey.sourceType` |
| Identifiant de l’instance source du mailing | `directMarketing.mailingKey.sourceInstanceID` |
| Clé source du mailing | `directMarketing.mailingKey.sourceKey` |
| Nom du publipostage | `directMarketing.mailingName` |
| Est un appareil mobile | `device.isMobileDevice` |
| Modèle d’appareil | `device.model` |
| Agent utilisateur | `environment.browserDetails.userAgent` |
| Operating system (Système d’exploitation) | `environment.operatingSystem` |
| ID du parcours | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ID de nœud | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### E-mail sur lequel l’utilisateur a cliqué {#email-clicked}

Cet événement effectue le suivi lorsqu’une personne clique sur un lien dans un e-mail marketing.

Type d&#39;événement : `directMarketing.emailClicked`

+++Champs

| Nom d’affichage | Chemin |
| ------------ | ---- |
| Identifiant | `_id` |
| Type d’événement | `eventType` |
| Date et heure | `timestamp` |
| ID de personne | `personID` |
| ID de source de la personne | `personKey.sourceID` |
| Type de source de la personne | `personKey.sourceType` |
| ID d’instance source de la personne | `personKey.sourceInstanceID` |
| Clé source de la personne | `personKey.sourceKey` |
| Identifiant de la source du publipostage | `directMarketing.mailingKey.sourceID` |
| Type de source de mailing | `directMarketing.mailingKey.sourceType` |
| Identifiant de l’instance source du mailing | `directMarketing.mailingKey.sourceInstanceID` |
| Clé source du mailing | `directMarketing.mailingKey.sourceKey` |
| Nom du publipostage | `directMarketing.mailingName` |
| URL du lien | `directMarketing.linkURL` |
| Est un appareil mobile | `device.isMobileDevice` |
| Modèle | `device.model` |
| Agent utilisateur | `environment.browserDetails.userAgent` |
| Operating system (Système d’exploitation) | `environment.operatingSystem` |
| ID du parcours | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ID de nœud | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### E-mail renvoyé {#email-bounced}

Cet événement effectue le suivi du rebond d’un e-mail envoyé à une personne.

Type d&#39;événement : `directMarketing.emailBounced`

+++Champs

| Nom d’affichage | Chemin |
| ------------ | ---- |
| Identifiant | `_id` |
| Type d’événement | `eventType` |
| Date et heure | `timestamp` |
| ID de personne | `personID` |
| ID de source de la personne | `personKey.sourceID` |
| Type de source de la personne | `personKey.sourceType` |
| ID d’instance source de la personne | `personKey.sourceInstanceID` |
| Clé source de la personne | `personKey.sourceKey` |
| Identifiant de la source du publipostage | `directMarketing.mailingKey.sourceID` |
| Type de source de mailing | `directMarketing.mailingKey.sourceType` |
| Identifiant de l’instance source du mailing | `directMarketing.mailingKey.sourceInstanceID` |
| Clé source du mailing | `directMarketing.mailingKey.sourceKey` |
| Nom du publipostage | `directMarketing.mailingName` |
| E-mail | `directMarketing.email` |
| Code de rebond de l’e-mail | `directMarketing.emailBouncedCode` |
| Détails de l’e-mail rebond | `directMarketing.emailBouncedDetails` |
| ID du parcours | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ID de nœud | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### E-mail renvoyé provisoirement {#email-bounced-soft}

Cet événement effectue le suivi des soft bounces d&#39;un e-mail envoyé à une personne.

Type d&#39;événement : `directMarketing.emailBouncedSoft`

+++Champs

| Nom d’affichage | Chemin |
| ------------ | ---- |
| Identifiant | `_id` |
| Type d’événement | `eventType` |
| Date et heure | `timestamp` |
| ID de personne | `personID` |
| ID de source de la personne | `personKey.sourceID` |
| Type de source de la personne | `personKey.sourceType` |
| ID d’instance source de la personne | `personKey.sourceInstanceID` |
| Clé source de la personne | `personKey.sourceKey` |
| Identifiant de la source du publipostage | `directMarketing.mailingKey.sourceID` |
| Type de source de mailing | `directMarketing.mailingKey.sourceType` |
| Identifiant de l’instance source du mailing | `directMarketing.mailingKey.sourceInstanceID` |
| Clé source du mailing | `directMarketing.mailingKey.sourceKey` |
| Nom du publipostage | `directMarketing.mailingName` |
| E-mail | `directMarketing.email` |
| Code de rebond de l’e-mail | `directMarketing.emailBouncedCode` |
| Détails de l’e-mail rebond | `directMarketing.emailBouncedDetails` |
| ID du parcours | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ID de nœud | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### E-mail désinscrit {#email-unsubscribed}

Cet événement effectue le suivi lorsqu’une personne s’est désabonnée d’un e-mail marketing.

Type d&#39;événement : `directMarketing.emailUnsubscribed`

+++Champs

| Nom d’affichage | Chemin |
| ------------ | ---- |
| Identifiant | `_id` |
| Type d’événement | `eventType` |
| Date et heure | `timestamp` |
| ID de personne | `personID` |
| ID de source de la personne | `personKey.sourceID` |
| Type de source de la personne | `personKey.sourceType` |
| ID d’instance source de la personne | `personKey.sourceInstanceID` |
| Clé source de la personne | `personKey.sourceKey` |
| Identifiant de la source du publipostage | `directMarketing.mailingKey.sourceID` |
| Type de source de mailing | `directMarketing.mailingKey.sourceType` |
| Identifiant de l’instance source du mailing | `directMarketing.mailingKey.sourceInstanceID` |
| Clé source du mailing | `directMarketing.mailingKey.sourceKey` |
| Nom du publipostage | `directMarketing.mailingName` |
| ID du parcours | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ID de nœud | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### Visite de page web {#visit-web-page}

Ce type d’événement est la méthode standard pour marquer l’accès comme une page vue.

Type d&#39;événement : `web.webpagedetails.pageViews`

+++Champs

| Nom d’affichage | Chemin |
| ------------ | ---- |
| Identifiant | `_id` |
| Type d’événement | `eventType` |
| Date et heure | `timestamp` |
| ID de personne | `personID` |
| ID de source de la personne | `personKey.sourceID` |
| Type de source de la personne | `personKey.sourceType` |
| ID d’instance source de la personne | `personKey.sourceInstanceID` |
| Clé source de la personne | `personKey.sourceKey` |
| Identifiant de la source de la page web | `web.webPageDetails.webPageKey.sourceID` |
| Type de source de la page web | `web.webPageDetails.webPageKey.sourceType` |
| Identifiant de l’instance source de la page web | `web.webPageDetails.webPageKey.sourceInstanceID` |
| Clé source de la page web | `web.webPageDetails.webPageKey.sourceKey` |
| Nom de la page web | `web.webPageDetails.name` |
| URL de la page web | `web.webPageDetails.URL` |
| Paramètres de requête des pages web | `web.webPageDetails.queryParameters` |
| Identifiant de la page web | `web.webPageDetails.webPageID` |
| Agent utilisateur | `environment.browserDetails.userAgent` |
| URL du référent | `web.webReferrer.URL` |

+++

### Formulaire rempli {#form-filled-out}

Cet événement effectue le suivi lorsqu’une personne a rempli un formulaire sur une page web.

Type d&#39;événement : `web.formFilledOut`

+++Champs

| Nom d’affichage | Chemin |
| ------------ | ---- |
| Identifiant | `_id` |
| Type d’événement | `eventType` |
| Date et heure | `timestamp` |
| ID de personne | `personID` |
| ID de source de la personne | `personKey.sourceID` |
| Type de source de la personne | `personKey.sourceType` |
| ID d’instance source de la personne | `personKey.sourceInstanceID` |
| Clé source de la personne | `personKey.sourceKey` |
| Identifiant de la source du formulaire web | `web.fillOutForm.webFormKey.sourceID` |
| Type de source du formulaire web | `web.fillOutForm.webFormKey.sourceType` |
| Identifiant de l’instance source du formulaire web | `web.fillOutForm.webFormKey.sourceInstanceID` |
| Clé source du formulaire web | `web.fillOutForm.webFormKey.sourceKey` |
| ID du formulaire web | `web.fillOutForm.webFormID` |
| Nom du formulaire web | `web.fillOutForm.webFormName` |
| Paramètres de requête des pages web | `web.webPageDetails.queryParameters` |
| Identifiant de la page web | `web.webPageDetails.webPageID` |
| Agent utilisateur | `environment.browserDetails.userAgent` |
| URL du référent | `web.webReferrer.URL` |

+++

### Lien web sur lequel l’utilisateur a cliqué {#web-link-clicked}

L’événement signale que le SDK Web a automatiquement enregistré un clic sur le lien.

Type d&#39;événement : `web.webinteraction.linkClicks`

+++Champs

| Nom d’affichage | Chemin |
| ------------ | ---- |
| Identifiant | `_id` |
| Type d’événement | `eventType` |
| Date et heure | `timestamp` |
| ID de personne | `personID` |
| ID de source de la personne | `personKey.sourceID` |
| Type de source de la personne | `personKey.sourceType` |
| ID d’instance source de la personne | `personKey.sourceInstanceID` |
| Clé source de la personne | `personKey.sourceKey` |
| Identifiant de la source de l&#39;interaction web | `web.webInteraction.webInteractionKey.sourceID` |
| Type de source de l&#39;interaction web | `web.webInteraction.webInteractionKey.sourceType` |
| Identifiant de l&#39;instance source de l&#39;interaction web | `web.webInteraction.webInteractionKey.sourceInstanceID` |
| Clé source de l’interaction web | `web.webInteraction.webInteractionKey.sourceKey` |
| Identifiant du lien de l&#39;interaction web | `web.webInteraction.linkID` |
| URL du lien d&#39;interaction web | `web.webInteraction.linkURL` |
| Paramètres de requête des pages web | `web.webPageDetails.queryParameters` |
| Identifiant de la page web | `web.webPageDetails.webPageID` |
| Agent utilisateur | `environment.browserDetails.userAgent` |
| URL du référent | `web.webReferrer.URL` |

+++

### Moment significatif {#interesting-moment}

Cet événement permet de déterminer à quel moment un moment intéressant a été enregistré pour une personne.

Type d&#39;événement : `leadOperation.interestingMoment`

+++Champs

| Nom d’affichage | Chemin |
| ------------ | ---- |
| Identifiant | `_id` |
| Type d’événement | `eventType` |
| Date et heure | `timestamp` |
| ID de personne | `personID` |
| ID de source de la personne | `personKey.sourceID` |
| Type de source de la personne | `personKey.sourceType` |
| ID d’instance source de la personne | `personKey.sourceInstanceID` |
| Clé source de la personne | `personKey.sourceKey` |
| Date du moment | `leadOperation.interestingMoment.date` |
| Description du moment | `leadOperation.interestingMoment.description` |
| Source du moment | `leadOperation.interestingMoment.source` |
| Type de moment | `leadOperation.interestingMoment.type` |
| ID du parcours | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ID de nœud | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

## Vidéo de présentation

>[!VIDEO](https://video.tv.adobe.com/v/3448685/?captions=fre_fr&learn=on)
