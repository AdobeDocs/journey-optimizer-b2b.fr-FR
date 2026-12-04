---
title: Aligner les désinscriptions aux e-mails sur [!DNL Marketo Engage]
description: Découvrez comment aligner les désabonnements aux e-mails sur [!DNL Journey Optimizer B2B Edition], [!DNL Experience Platform] et une instance de production [!DNL Marketo Engage].
feature: Setup, Channels
role: Admin, User
autotag-review: '2026-10-06T17:03:28.864Z'
TQID: 'https://experienceleague.adobe.com/u8z1-RuRtIAz1Ejr2hE5hT7-h4BziipgnhVYar50Bzo'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: 4515ee43-e3ce-55db-9ba1-60b2b42b9d75
    internal-label: Privacy
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: d77af7eb-afc3-53f3-a50c-dabc0d05ecfd
    internal-label: Channels
  - id: f01b5556-e951-40ba-8625-2e3001864f2b
    internal-label: Communication channels
subfeature_v2:
  - id: ff0c35fa-aa7e-4050-a37c-198fcacd09e6
    internal-label: Email channel
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: bf630917cb9c6c5542dcbde3f9fd5707c87ca636
workflow-type: tm+mt
source-wordcount: '1219'
ht-degree: 1%
---
# Aligner les désinscriptions aux e-mails sur [!DNL Marketo Engage] {#align-opt-outs}

Si vous utilisez également une instance de production [!DNL Marketo Engage], vous pouvez garder les désinscriptions par e-mail alignées sur [!DNL Journey Optimizer B2B Edition], [!DNL Experience Platform] et [!DNL Marketo Engage]. Une personne qui se désabonne dans un système est alors supprimée dans tous les systèmes. Une instance de production [!DNL Marketo Engage] est facultative. Cette page s’applique donc uniquement si vous en utilisez une. Pour plus d’informations sur la manière dont [!DNL Journey Optimizer B2B Edition] évalue le consentement lors de l’envoi, voir [Préférences de consentement](./channels-consent-preferences.md).

## Systèmes concernés {#align-systems}

| Système | Rôle dans l&#39;alignement des désinscriptions |
| --- | --- |
| [!DNL Experience Platform] ([!DNL Real-Time CDP]) | Le magasin de profils et la source de vérité pour [!DNL Journey Optimizer B2B Edition]. Il contient l’attribut de consentement que toutes les sources mettent à jour. |
| [!DNL Journey Optimizer B2B Edition] | Envoie un e-mail et capture les désabonnements par le biais d’un événement de désabonnement d’e-mail. |
| [!DNL Marketo Engage] instance configurée pour [!DNL Journey Optimizer B2B Edition] | Une instance en arrière-plan qui alimente la diffusion e-mail et les workflows pour [!DNL Journey Optimizer B2B Edition]. Il n’est pas destiné aux clients et vous ne l’utilisez pas directement. |
| Instance de production [!DNL Marketo Engage] | Votre instance principale [!DNL Marketo Engage]. Il peut exécuter des actions déclenchées depuis [!DNL Journey Optimizer B2B Edition], mais il ne partage pas de données avec [!DNL Journey Optimizer B2B Edition]. Ses données atteignent [!DNL Experience Platform] uniquement lorsque vous les configurez en tant que connexion source. |

Le diagramme suivant montre comment les opt-outs se déplacent entre ces systèmes pour chaque option d&#39;alignement décrite plus loin sur cette page.

![Trois options alignent le consentement par e-mail sur les e-mails de parcours, [!DNL Marketo Engage] et [!DNL Experience Platform].](./assets/opt-out-alignment-overview.svg){width="800" zoomable="yes"}

## Stockage du consentement {#align-consent-storage}

Toutes les sources mettent à jour un seul attribut de consentement (opt-in ou opt-out) sur le profil [!DNL Experience Platform]. [!DNL Journey Optimizer B2B Edition] et [!DNL Marketo Engage] écrivent tous deux dans le même attribut. Séparément, un événement de désabonnement est généré lorsqu’une personne se désinscrit par le biais d’un e-mail, dans [!DNL Journey Optimizer B2B Edition] et [!DNL Marketo Engage].

| Système | Champ | Valeurs |
| --- | --- | --- |
| [!DNL Experience Platform] (source de vérité pour [!DNL Journey Optimizer B2B Edition]) | `consents.marketing.email.val` | `n` (opt-out), ou aucune valeur |
| [!DNL Marketo Engage] | `unsubscribed` | `TRUE` / `FALSE` |

La connexion source [!DNL Marketo Engage] mappe `unsubscribed` à `consents.marketing.email.val`. `TRUE` devient `n`. `FALSE` n’aboutit à aucune valeur, que [!DNL Journey Optimizer B2B Edition] traite comme ayant été acceptée.

>[!CAUTION]
>
>Les champs utilisent différents formats de valeur et significations. Par exemple, dans [!DNL Marketo Engage] `unsubscribed = TRUE` signifie que la personne s’est désabonnée, tandis que dans [!DNL Experience Platform] `val = n` signifie que la personne s’est désabonnée. Mappez soigneusement les valeurs.
>
>Comme [!DNL Journey Optimizer B2B Edition] et [!DNL Marketo Engage] écrivent dans le même attribut de consentement, la synchronisation sur l’attribut seul peut entraîner le remplacement des précédents par la dernière mise à jour et la création de boucles de commentaires. Les options suivantes évitent cela en effectuant une synchronisation à partir de l’événement unsubscribe ou d’une seule origine.

## Planning de synchronisation {#align-sync-schedule}

[!DNL Journey Optimizer B2B Edition] et [!DNL Experience Platform] synchronisent le consentement en arrière-plan selon un planning asymétrique :

* [!DNL Journey Optimizer B2B Edition] à [!DNL Experience Platform] : toutes les 4 heures environ
* [!DNL Experience Platform] à [!DNL Journey Optimizer B2B Edition] : toutes les 24 heures environ

Les données [!DNL Marketo Engage] qui entrent dans [!DNL Experience Platform] par le biais d’une connexion source sont diffusées environ toutes les 15 minutes.

>[!NOTE]
>
>Les latences sur cette page sont des valeurs approximatives observées pendant les tests. Il ne s&#39;agit pas d&#39;engagements en matière de niveaux de service.

## Options d’alignement {#align-options}

Les options suivantes couvrent les deux directions de la synchronisation. Les options 1 et 2 envoient les désinscriptions de [!DNL Journey Optimizer B2B Edition] à [!DNL Marketo Engage]. L&#39;option 3 envoie les désinscriptions de [!DNL Marketo Engage] à [!DNL Journey Optimizer B2B Edition] et prend également en charge l&#39;opt-in.

| | Option 1 : action de Parcours | Option 2 : activation de l’audience | Option 3 : page de désabonnement [!DNL Marketo Engage] |
| --- | --- | --- | --- |
| Direction | [!DNL Journey Optimizer B2B Edition] à [!DNL Marketo Engage] | [!DNL Journey Optimizer B2B Edition] à [!DNL Marketo Engage] | [!DNL Marketo Engage] à [!DNL Journey Optimizer B2B Edition] |
| Où le désabonnement est capturé | [!DNL Journey Optimizer B2B Edition] | [!DNL Journey Optimizer B2B Edition] | [!DNL Marketo Engage] |
| Latence approximative | Environ 30 minutes | Environ 24-48 heures | Environ 24 heures |

### Option 1 : action de Parcours {#align-option-journey}

Un parcours de [!DNL Journey Optimizer B2B Edition] personnes écoute l’événement de désabonnement et appelle directement une campagne [!DNL Marketo Engage]. Cette option est la plus rapide et permet une suppression en temps quasi réel. La modification revient à [!DNL Experience Platform] via la connexion source [!DNL Marketo Engage] existante.

![Un parcours de personne demande une campagne [!DNL Marketo Engage] pour enregistrer un désabonnement par e-mail et synchroniser le consentement.](./assets/opt-out-option-1-journey-action.svg){width="800" zoomable="yes"}

**Flux de données :**

1. Une personne se désabonne par le biais d’un e-mail [!DNL Journey Optimizer B2B Edition]. Cette opération génère l’événement `directMarketing.emailUnsubscribed`, dont la portée est définie par `mailingKey.sourceType`.
1. Un parcours de personne écoute l’événement et exécute l’action **Demander la campagne**.
1. Une campagne de déclenchement dans l’instance de production [!DNL Marketo Engage] exécute une étape de flux **Modifier la valeur des données** qui définit `unsubscribed` sur `TRUE`.
1. La mise à jour revient à [!DNL Experience Platform] via la connexion source [!DNL Marketo Engage].

Le désabonnement atteint également [!DNL Experience Platform] directement par le biais de la synchronisation en arrière-plan à partir de [!DNL Journey Optimizer B2B Edition] (environ 4 heures).

**Latence :** environ 30 minutes. Cela inclut [!DNL Journey Optimizer B2B Edition] à [!DNL Marketo Engage] (en temps quasi réel), la campagne intelligente [!DNL Marketo Engage] et [!DNL Marketo Engage] à [!DNL Experience Platform] (environ 15 minutes).

**Ce que vous avez configuré :**

* Dans [!DNL Journey Optimizer B2B Edition] : l’intégration à l’instance de production [!DNL Marketo Engage], la configuration d’événement XDM pour `emailUnsubscribed` (y compris `mailingKey.sourceType`) et un parcours de personne avec l’action **Demander la campagne**.
* Dans [!DNL Marketo Engage] : programme opérationnel avec une campagne de déclenchement sur **Campagne de demande** qui exécute **Modifier la valeur des données**.

**Avantages :**

* La plus rapide des trois options.
* Étendue par `sourceType`, de sorte que seuls les désabonnements provenant de [!DNL Journey Optimizer B2B Edition] se propagent.

**Considérations :** vous devez créer et gérer une action de parcours et une campagne intelligente de réception.

### Option 2 : activation de l’audience {#align-option-audience}

[!DNL Experience Platform] crée une audience à partir de l’événement unsubscribe et l’active dans [!DNL Marketo Engage]. La logique réside dans [!DNL Experience Platform]. Un critère temporel est requis pour prendre en charge l’opt-in.

![[!DNL Experience Platform] active une audience de désabonnement à [!DNL Marketo Engage], où une campagne enregistre des désinscriptions.](./assets/opt-out-option-2-audience-activation.svg){width="800" zoomable="yes"}

**Flux de données :**

1. Une personne se désabonne par le biais d’un e-mail [!DNL Journey Optimizer B2B Edition] et l’événement de désabonnement est envoyé à [!DNL Experience Platform].
1. Dans [!DNL Experience Platform], une audience est créée sur l’événement de désabonnement, à l’aide d’un critère temporel d’opt-in.
1. L’audience est activée sur [!DNL Marketo Engage] via la destination [!DNL Marketo Engage].
1. Une campagne intelligente [!DNL Marketo Engage] lit l’appartenance à l’audience et définit `unsubscribed` sur `TRUE`.

**Latence :** d’environ 24 à 48 heures. Cela inclut [!DNL Journey Optimizer B2B Edition] à [!DNL Experience Platform] (environ 4 heures), la segmentation par lots [!DNL Experience Platform] (toutes les 24 heures), l’activation (environ 2 heures), la campagne intelligente [!DNL Marketo Engage] et [!DNL Marketo Engage] à [!DNL Experience Platform] (environ 15 minutes).

**Ce que vous avez configuré :**

* Dans [!DNL Experience Platform] : une audience basée sur l’événement de désabonnement (et non l’attribut de consentement partagé), un critère temporel d’opt-in et une destination [!DNL Marketo Engage] avec activation.
* Dans [!DNL Marketo Engage] : une campagne intelligente qui lit l’appartenance à l’audience et exécute **Modifier la valeur des données**.

**Avantages :**

* Basé sur l’événement plutôt que sur l’attribut partagé, ce qui évite les boucles de commentaires.
* Le critère temporel supprime les personnes de l’audience de désabonnement lorsqu’elles resouscrivent.

**Considérations :**

* Plus lent que les autres options, car cela dépend du planning de segmentation par lots.
* Plus de systèmes à aligner ([!DNL Journey Optimizer B2B Edition] sur [!DNL Experience Platform], [!DNL Experience Platform] sur [!DNL Marketo Engage] et [!DNL Marketo Engage] sur [!DNL Experience Platform]).

### Option 3 : page de désabonnement [!DNL Marketo Engage] {#align-option-marketo-page}

Au lieu d’utiliser une page de désabonnement [!DNL Journey Optimizer B2B Edition], utilisez la page de désabonnement [!DNL Marketo Engage] dans votre instance de production. Lorsqu’une personne se désabonne, [!DNL Marketo Engage] définit le champ `unsubscribed` de la personne sur `TRUE`. La connexion source [!DNL Marketo Engage] synchronise l’enregistrement de personne sur [!DNL Experience Platform] et mappe le champ à l’attribut de consentement. La synchronisation en arrière-plan transmet ensuite la modification à [!DNL Journey Optimizer B2B Edition].

![[!DNL Marketo Engage] désabonnements mettent à jour [!DNL Experience Platform] profils pour supprimer les e-mails de parcours.](./assets/opt-out-option-3-marketo-unsubscribe-page.svg){width="800" zoomable="yes"}

**Flux de données :**

1. Une personne se désabonne via la page de désabonnement [!DNL Marketo Engage] (ou via un formulaire web ou une mise à jour CRM). [!DNL Marketo Engage] définit `unsubscribed` sur `TRUE` dans l’enregistrement de personne.
1. La connexion source [!DNL Marketo Engage] synchronise l’enregistrement de personne avec [!DNL Experience Platform] et mappe `unsubscribed` à `consents.marketing.email.val` (défini sur `n`).
1. La synchronisation en arrière-plan transmet l’attribut de consentement mis à jour de [!DNL Experience Platform] à [!DNL Journey Optimizer B2B Edition].
1. La personne est supprimée dans [!DNL Journey Optimizer B2B Edition].

**Latence :** environ 24 heures. Cela inclut [!DNL Marketo Engage] à [!DNL Experience Platform] (environ 15 minutes) et [!DNL Experience Platform] à [!DNL Journey Optimizer B2B Edition] (environ 24 heures).

**Ce que vous avez configuré :** les options de désabonnement [!DNL Marketo Engage] existantes (e-mail, formulaire web ou CRM) et la connexion source [!DNL Marketo Engage] existante dans [!DNL Experience Platform].

**Avantages :**

* Réutilise la connexion source existante, de sorte qu’une nouvelle configuration est peu nécessaire.
* Fournit un chemin pour les désabonnements et l&#39;opt-in.

**Considérations :**

* Les désabonnements qui ont lieu sur la page de désabonnement [!DNL Marketo Engage] ne sont pas inclus dans les rapports d’e-mail [!DNL Journey Optimizer B2B Edition].
* L&#39;application dans [!DNL Journey Optimizer B2B Edition] prend environ 24 heures, en raison de la synchronisation en arrière-plan depuis [!DNL Experience Platform].

## Recommandation Opt-in {#align-opt-in}

Conserver l&#39;opt-in sur l&#39;itinéraire [!DNL Marketo Engage]. Le nouveau consentement provient de [!DNL Marketo Engage] et passe par le même chemin de connexion source que l’option 3, plutôt que par un centre de préférences distinct intégré à [!DNL Journey Optimizer B2B Edition].

![[!DNL Marketo Engage] opt-ins mettent à jour [!DNL Experience Platform] profils pour restaurer l&#39;éligibilité aux e-mails de parcours.](./assets/opt-in-marketo-route.svg){width="700" zoomable="yes"}

1. Une personne opt-in par le biais d&#39;un formulaire web [!DNL Marketo Engage] ou un représentant commercial met à jour l&#39;enregistrement dans le CRM.
1. La connexion source [!DNL Marketo Engage] synchronise l’enregistrement de personne avec [!DNL Experience Platform]. Lorsque `unsubscribed` est défini sur `FALSE`, l’attribut de consentement est effacé et la personne est traitée comme ayant souscrit.
1. La personne peut de nouveau recevoir des e-mails de [!DNL Journey Optimizer B2B Edition].

Cette route réutilise la configuration existante, conserve une origine unique pour le nouveau consentement et évite d’écrire l’attribut de consentement partagé à partir de plusieurs systèmes, où les risques de remplacement et de feedback-loop se produisent. Si vous utilisez l’option 2, utilisez également le critère temporel de l’audience afin que les personnes qui se réinscrivent abandonnent l’audience de désabonnement.
