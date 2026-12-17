---
title: Déduplication des e-mails
description: Découvrez comment utiliser la déduplication des e-mails dans les parcours de compte pour empêcher que le même e-mail ne soit envoyé plusieurs fois à la même adresse e-mail.
feature: Account Journeys, Channels
topic: Content Management
role: User
level: Beginner, Intermediate
keywords: e-mail, déduplication, parcours, duplication
exl-id: 93107acd-1cb2-4316-acfc-e32ab1e065ae
autotag-review: 2026-03-30T22:08:16.582Z
TQID: 'https://experienceleague.adobe.com/aWKXaC6x4Izeh81A6Fpy-Nrf18fHgnq6jUc-82ohErs'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: f01b5556-e951-40ba-8625-2e3001864f2b
    internal-label: Communication channels
  - id: d77af7eb-afc3-53f3-a50c-dabc0d05ecfd
    internal-label: Channels
subfeature_v2:
  - id: c31bc6c7-76bc-467b-80c0-7315a4e3f6be
    internal-label: Account Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 21fbce544faf291ad01a3301a9981add95442097
workflow-type: tm+mt
source-wordcount: '327'
ht-degree: 1%
---
# Déduplication des e-mails

Pour vous assurer que le même e-mail n’est pas envoyé plusieurs fois à la même adresse e-mail dans un parcours, utilisez la déduplication des e-mails dans les parcours de compte. Lorsque vous activez cette fonctionnalité, les adresses e-mail en double sont bloquées jusqu’à ce que le premier enregistrement avec cette adresse e-mail termine le parcours. Une fois qu’un compte a terminé un parcours, une personne peut se qualifier pour recevoir à nouveau des e-mails dans le cadre d’un nouveau compte entrant dans le parcours.

## Quand utiliser la déduplication des e-mails

Voici quelques scénarios clés à prendre en compte pour activer la déduplication des e-mails :

* **L’adresse e-mail n’est pas utilisée comme identité dans Real-Time CDP**. La même adresse e-mail peut apparaître dans plusieurs profils de personne. Si ces profils en double remplissent les critères du même parcours et que vous souhaitez empêcher l’envoi de l’e-mail plusieurs fois, activez cette fonctionnalité.

* **Une seule personne associée à plusieurs comptes** - Si votre modèle de données [!DNL Real-Time CDP] associe une seule personne à plusieurs comptes, activez cette fonctionnalité pour éviter d’envoyer le même e-mail deux fois lorsque plusieurs profils avec la même adresse e-mail sont qualifiés pour le même parcours.

>[!NOTE]
>
>La déduplication des e-mails s’applique au niveau du parcours. Si une personne disposant de la même adresse e-mail répond aux critères d’éligibilité pour différents parcours, elle peut toujours recevoir des e-mails de chaque parcours.

## Activer la déduplication des e-mails pour un parcours

Pour activer la déduplication des e-mails pour un parcours de compte :

1. Ouvrez un parcours de compte.

1. Cliquez Sur **[!UICONTROL Plus]** (**...**) dans le coin supérieur droit de l’espace de travail du parcours.

   ![Espace de travail de Parcours avec menu Plus développé affichant l&#39;option Déduplication des e-mails](./assets/email-deduplication-more-menu.png){width="450"}

1. Choisissez **[!UICONTROL Déduplication Des E-Mails]**.

1. Dans la boîte de dialogue, cochez la case **[!UICONTROL Déduplication des e-mails]**.

   ![Boîte de dialogue de déduplication des e-mails avec bouton bascule activé](./assets/email-deduplication-dialog.png){width="400"}

1. Cliquez sur **[!UICONTROL Enregistrer]**

Lorsque la déduplication des e-mails est activée, le parcours vérifie chaque adresse e-mail avant d’envoyer l’e-mail. Si un enregistrement ayant la même adresse e-mail a déjà accédé à ce nœud de parcours, la nouvelle entrée est bloquée jusqu’à ce que le premier enregistrement termine le parcours.
