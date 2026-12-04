---
user-guide-title: Documentation de Journey Optimizer B2B Edition
user-guide-description: Découvrez Adobe Journey Optimizer B2B Edition et comment l’utiliser pour orchestrer les parcours des comptes et des groupes d’achat grâce à une IA générative intégrée et une automatisation de pointe.
source-git-commit: d6d06ea60fad744b200e8c6ab19c16efe8a23d24
workflow-type: tm+mt
source-wordcount: '480'
ht-degree: 77%
---

# Guide d’utilisation de Journey Optimizer B2B Edition {#user}

+ [Documentation d’Adobe Journey Optimizer B2B Edition](guide-overview.md)
+ [Notes de mise à jour](./release-notes/release-notes.md)
+ Commencer {#get-started}
  + [Vue d’ensemble de Journey Optimizer B2B Edition](about-journey-optimizer-b2b-edition.md)
  + Configuration de l’environnement {#admin-setup}
    + [Liste de contrôle de configuration](./setup-ultimate.md)
    + [Espaces de noms et schéma](./data/namespaces-schemas.md)
    + [Sélection de champ XDM](./admin/xdm-field-management.md)
    + [Événements d’expérience et champs](./admin/configure-aep-events.md)
    + [Domaines de branding](./start/branding-domains.md)
    + [Tracking et diffusion des e-mails](./start/email-protocols.md)
    + [Configuration des e-mails](./start/email-setup.md)
    + [Actions du parcours Marketo Engage](./admin/marketo-actions-connect.md)
    + [Gestion des utilisateurs et utilisatrices](./admin/user-management.md)
  + [Intégration des utilisateurs](./start/get-started.md)
  + [Connexion et page d’accueil](home-page.md)
+ Données {#data}
  + [Disponibilité des données et synchronisation temporelle](./data/data-availability-timing.md)
  + [Jeux de données exportés](./data/aep-exported-datasets.md)
  + [Requêtes de jeu de données](./data/aep-query-examples.md)
+ Fonctionnalités d’IA {#ai-capabilities}
  + [Présentation](./ai-coworker/ai-overview.md)
  + [Activer l’accès](./ai-coworker/enable-ai-access.md)
  + [Conseils sur les questions](./ai-coworker/question-guidance.md)
  + [Scores d’intention](./ai-coworker/intent-scores.md)
  + CX Enterprise Coworker {#coworker-skills}
    + [Présentation](./agents/coworker-overview.md)
    + [Compétences en audience pour les comptes et les personnes B2B](./agents/audience-skills-b2b.md)
    + [Compétences en parcours pour B2B](./agents/journey-skills.md)
+ Tableaux de bord intelligents {#dashboards}
  + [Tableau de bord des informations](./dashboards/intelligent-dashboard.md)
  + [Tableau de bord de l’engagement](./dashboards/engagement-dashboard.md)
  + [Tableau de bord d’engagement web](./dashboards/web-engagement-dashboard.md)
  + [Rapport Performances des emails](./dashboards/email-performance-dashboard.md)
  + [Tableau de bord des groupes d&#39;achat](./dashboards/buying-groups-dashboard.md)
  + [Tableau de bord Parcours](./dashboards/journeys-dashboard.md)
+ Gestion des parcours {#journeys}
  + [Parcours compte et personne](./journeys/journeys-overview.md)
  + [Créer et publier un parcours](./journeys/create-publish-journey.md)
  + {hide-from-toc}[Contrôle de trafic de Parcours](./journeys/journey-traffic-control.md)
  + [rentrée de parcours](./journeys/journey-re-entry.md)
  + {hide-from-toc}[nœuds de Parcours](./journeys/journey-nodes.md)
  + Nœuds de parcours {#journey-nodes}
    + [Audience de compte](./journeys/account-audience-nodes.md)
    + [Audience de la personne](./journeys/person-audience-nodes.md)
    + [Entreprendre une action](./journeys/action-nodes.md)
    + [Écouter un événement](./journeys/listen-for-event-nodes.md)
    + [Fractionner et fusionner les chemins](./journeys/split-merge-paths-nodes.md)
    + [Variantes de chemins partagés](./journeys/variant-split-paths-nodes.md)
    + [Deuxième meilleur chemin](./journeys/next-best-path-node.md)
    + [Attente](./journeys/wait-nodes.md)
    + [Nœuds externes](./journeys/external-nodes.md)
  + [Détails du parcours](./journeys/journey-details.md)
+ Contenu de parcours {#journey-content}
  + Gestion du marketing des canaux {#channel-marketing}
    + [Présentation du consentement](./content/channels-consent-preferences.md)
    + [Alignement du processus de désinscription aux e-mails](./content/opt-out-alignment.md)
  + [Canal SMS](./content/sms-authoring.md)
  + [Canal WhatsApp](./content/whatsapp-authoring.md)
  + Canal e-mail {#email-channel}
    + [Ajouter un e-mail](./content/add-email.md)
    + [Optimisation de l’heure d’envoi](./content/email-send-time-optimization.md)
    + [Création d’e-mails](./content/email-authoring.md)
    + [Générer le contenu d’un e-mail](./content/generate-content-emails.md)
    + [Workflows GenStudio](./content/genstudio-email-workflow.md)
    + [Mode sombre pour la conception d’e-mail](./content/email-dark-mode.md)
    + [Modèles régis](./content/email-authoring-governance.md)
    + [Déduplication des e-mails](./content/email-deduplication.md)
    + [Suivi des e-mails](./content/email-tracking-manage.md)
  + Canal web {#web-channel}
    + [Présentation](./content/web-experiences.md)
    + [Conception d’expériences web](./content/web-experience-design.md)
    + [Applications monopages](./content/web-single-page-applications.md)
  + [Jetons de personnalisation sur mesure](./content/personalization-my-tokens.md)
+ Audiences {#audiences}
  + [Audiences Experience Platform](./audiences/account-audience-overview.md)
  + [Cibler des audiences externes](./audiences/target-external-audience.md)
  + [Audiences correspondantes du compte LinkedIn](./data/linkedin-account-matched-audiences.md)
  + [Champs XDM par défaut](./admin/field-mapping.md)
  + [Profils de test](./audiences/test-profiles.md)
+ Comptes {#accounts}
  + Groupes d’achat {#buying-groups}
    + [Vue d’ensemble](./buying-groups/buying-groups-overview.md)
    + [Intérêts de la solution](./buying-groups/solution-interests.md)
    + [Modèles de rôle](./buying-groups/buying-groups-role-templates.md)
    + [Rôles par défaut et personnalisés](./buying-groups/default-custom-roles.md)
    + [Informations sur les rôles](./buying-groups/buying-group-role-insights.md)
    + Notation du groupe d’achat {#scoring}
      + [Scores d’engagement](./buying-groups/engagement-scores.md)
      + [Scores d’exhaustivité](./buying-groups/completeness-scores.md)
    + [Étapes des groupes d’achat](./buying-groups/buying-group-stages.md)
    + [Créer des groupes d’achat](./buying-groups/buying-groups-create.md)
    + [Exporter des comptes](./audiences/account-list-export.md)
    + [Insights In-CRM](./buying-groups/incrm-insights.md)
  + Listes de comptes {#account-lists}
    + [Présentation](./accounts/account-lists.md)
    + [Utilisation dans les parcours](./accounts/account-lists-journeys.md)
  + Listes de personnes {#people-lists}
    + [Présentation](./audiences/people-lists.md)
    + [Listes de personnes statiques](./audiences/people-lists-static.md)
    + [Listes de personnes dynamiques](./audiences/people-lists-dynamic.md)
    + [Utilisation dans les parcours](./audiences/people-lists-journeys.md)
  + Expérience commerciale {#sales-experience}
    + [Détails du compte](./accounts/account-details.md)
    + [Détails du groupe d’achat](./buying-groups/buying-group-details.md)
    + [Détails de la personne](./accounts/person-details.md)
    + [Liaison CRM](./accounts/crm-linking.md)
+ Gestion de contenu {#content-management}
  + E-mails {#emails}
    + [Travailler avec le contenu des e-mails](./content/emails-list.md)
    + Prévisualisation et validation {#preview}
      + [Simuler du contenu](./content/email-simulate-content.md)
      + [Tester le rendu des e-mails](./content/email-test-rendering.md)
      + [Rapport sur les spams](./content/email-spam-report.md)
    + [Collaboration par e-mail](./content/email-collaboration-tools.md)
  + Ressources {#assets}
    + [Présentation](./content/assets-overview.md)
    + [Métadonnées C2PA](./content/c2pa-metadata.md)
    + Ressources internes {#internal-dam}
      + [Travailler avec des ressources internes](./content/internal-image-assets.md)
      + [Modifier des images à l’aide d’Adobe Express](./content/image-edit-adobe-express.md)
    + [Ressources d’images Experience Manager](./content/aem-assets.md)
  + Modèles {#templates}
    + [Gouvernance du contenu](./content/template-content-governance.md)
    + Modèles d’e-mail {#email-templates}
      + [Vue d’ensemble](./content/email-templates.md)
      + [Création de modèle d’e-mail](./content/email-template-authoring.md)
      + [Modification avancée d’HTML](./content/email-template-advanced-html.md)
      + [Convertir l’image en modèle](./content/email-template-image-convert.md)
    + Modèles de page de destination (version bêta) {#landing-page-templates}
      + [Vue d’ensemble](./content/landing-page-templates.md)
      + [Conception de modèle de page de destination](./content/landing-page-template-design.md)
  + Fragments {#visual-fragments}
    + [Vue d’ensemble](./content/fragments.md)
    + [Création de fragments](./content/fragment-authoring.md)
  + Formulaires {#forms}
    + [Présentation](./content/forms.md)
    + [Conception de formulaire](./content/form-design.md)
  + Pages de destination {#landing-pages}
    + [Présentation](./content/landing-pages.md)
    + [Créer et publier](./content/landing-pages-create-publish.md)
    + [Création de la page de destination](./content/landing-page-design.md)
    + [Générer le contenu de la landing page](./content/generate-content-landing-pages.md)
  + Outils de conception de contenu {#content-design}
    + [Modules de contenu](./content/content-modules.md)
    + [Composants de structure](./content/structure-components.md)
    + [Composants de contenu](./content/content-components.md)
    + [CSS personnalisé](./content/design-custom-css.md)
  + Marques (version bêta) {#brands}
    + [Vue d’ensemble](./content/brands-overview.md)
    + [Gérer et créer](./content/brands-manage-create.md)
    + [Modèles d’IA générative](./content/generative-ai-models.md)
  + [Thèmes de marque](./content/brand-themes.md)
  + [IA générative pour le contenu](./content/generative-ai-content.md)
  + [Évaluation du contenu](./content/content-evaluation.md)
  + [Contenu conditionnel](./content/conditional-content.md)
  + [Accessibilité du contenu](./content/accessible-content.md)
  + Personnalisation {#personalization}
    + [Vue d’ensemble](./content/personalization.md)
    + [Syntaxe de personnalisation](./content/personalization-syntax.md)
    + [Liste des fonctions d’assistance](./content/personalization-helper-functions.md)
    + [Créateur de scripts (Beta)](./content/script-builder.md)
+ Administration {#admin}
  + [Gouvernance](./admin/governance.md)
  + [Gestion de la confidentialité](./admin/privacy-management.md)
  + [Mappage de persona](./admin/persona-mapping.md)
  + Configurations {#configurations}
    + [Référentiels AEM Assets](./admin/configure-aem-repositories.md)
    + [Données d’intention](./admin/intent-data.md)
    + [Pondération du score d’engagement](./admin/engagement-score-weighting.md)
    + [Actions externes](./admin/configure-external-actions.md)
    + {hide-from-toc}[Configurer les flux de données pour la collecte d’événements](./data/aep-event-collection.md)
  + Canaux {#channels}
    + [Configurations des e-mails](./admin/configure-channels-emails.md)
    + [Configuration des SMS](./admin/configure-channels-sms.md)
    + [Configurations WhatsApp](./admin/configure-channels-whatsapp.md)
    + [Configurations du canal web](./admin/configure-channels-web.md)
    + [Configurations des pages de destination](./admin/configure-channels-landing-pages.md)
    + [Configurations de Forms](./admin/configure-channels-forms.md)
