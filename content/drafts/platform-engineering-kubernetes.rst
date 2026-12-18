Platform engineering : votre plateforme Kubernetes est un produit
#################################################################

:lang: fr
:date: 2027-03-09
:modified: 2027-03-09
:slug: platform-engineering-kubernetes
:category: Kubernetes
:tags: kubernetes, platform engineering, plateforme kubernetes, paas, équipe plateforme, internal developer platform
:authors: Florian Grignon
:seo_title: Platform engineering Kubernetes : la plateforme produit
:description: Un cluster Kubernetes n'est pas une plateforme. Ce qu'est le platform engineering, comment penser votre plateforme comme un produit, et par où commencer.
:summary: Beaucoup d'entreprises ont des clusters Kubernetes, peu ont une plateforme. La différence ? Une plateforme est un produit, conçu pour les équipes qui l'utilisent. Ce que cela implique, les erreurs fréquentes, et par où commencer.
:logo: logo-operator.webp

.. Draft of the edition 2 series, waiting for the author's review. Brief:
   claude/docs/edition-2-articles.md (article 5). The date above is provisional
   (J + 2 weeks). Replace the illustration when the illustrator's one is ready.
   When it is published, map "platform engineering kubernetes" to this article in
   the keyword map of claude/docs/seo.md.

Vos équipes ont migré sur Kubernetes. Pourtant, pour mettre une nouvelle application en
production, un développeur copie encore les fichiers YAML d'un autre projet, ouvre trois
tickets et attend qu'un expert de l'infrastructure soit disponible. Vous avez des
clusters, mais pas de plateforme.

Le *platform engineering* part de ce constat. Son idée centrale est simple, et pourtant
rarement appliquée : une plateforme est un produit, et ses utilisateurs sont vos équipes
de développement.

Un cluster n'est pas une plateforme
===================================

Kubernetes fournit des briques : Pods, Services, volumes, contrôle d'accès. Ces briques
sont puissantes, mais elles ne disent pas comment déployer une application chez vous,
comment l'exposer, la superviser, gérer ses secrets ou ses certificats. Si vous découvrez
ces notions, commencez par
`ce qu'est Kubernetes et comment il fonctionne <{filename}what-is-kubernetes.rst>`__.

Une plateforme, c'est Kubernetes plus les composants que vous avez choisis, les
conventions qui les relient, des chemins tout tracés pour les cas courants, de la
documentation et un support. Le tout conçu pour que les équipes applicatives livrent en
autonomie, sans devenir expertes de l'infrastructure.

Gateway API en donne un bon exemple : l'équipe plateforme gère les points d'entrée et les
certificats, les équipes applicatives déclarent leurs routes dans leurs namespaces. C'est
l'une des raisons pour lesquelles je recommande de
`migrer d'ingress-nginx vers Gateway API <{filename}ingress-nginx-vers-gateway-api.rst>`__.

Ce qu'est le platform engineering
=================================

Le *platform engineering* est la discipline qui consiste à construire et à faire vivre une
plateforme interne au service des équipes de développement. La CNCF en a décrit les
principes dans son
`livre blanc sur les plateformes <https://tag-app-delivery.cncf.io/whitepapers/platforms/>`__,
et l'ouvrage *Team Topologies*, de Matthew Skelton et Manuel Pais, a popularisé la notion
d'équipe plateforme.

Rien de tout cela n'est nouveau dans l'esprit : on parlait déjà de *Platform as a Service*
(PaaS). Ce qui change, c'est que Kubernetes et son écosystème permettent de construire
cette plateforme sur mesure, adaptée à votre organisation, plutôt que d'adopter celle d'un
fournisseur.

Penser la plateforme comme un produit
=====================================

Vos utilisateurs sont les développeurs
--------------------------------------

Un produit part des besoins de ses utilisateurs. Interrogez vos équipes : qu'est-ce qui les
ralentit ? Combien de temps faut-il pour mettre un nouveau service en production ? Combien
de tickets pour obtenir une base de données ? Ces réponses valent mieux que n'importe quelle
liste d'outils à la mode.

Des chemins balisés plutôt que des interdictions
------------------------------------------------

Proposez un chemin tout tracé pour les cas les plus fréquents : un modèle de projet qui
déploie une application avec son intégration continue, sa supervision, ses certificats et
une configuration de sécurité correcte par défaut. Les équipes qui suivent ce chemin n'ont
rien à configurer. Celles qui ont des besoins particuliers peuvent s'en écarter, mais elles
en assument le coût.

Du libre-service, dans un cadre
-------------------------------

Le libre-service n'est pas l'absence de règles. Les namespaces, les quotas, les droits
d'accès et les politiques de sécurité, comme
`Pod Security Admission <{filename}pod-security-admission.rst>`__, définissent un cadre
dans lequel chaque équipe agit sans risquer de gêner les autres.

Des niveaux de service pour la plateforme elle-même
---------------------------------------------------

Si la plateforme est un produit, elle a des engagements : disponibilité des déploiements,
délai de prise en charge d'une demande, prévisibilité des mises à jour. Mesurez-les,
publiez-les, et prévenez vos utilisateurs des changements qui les concernent.

.. pull-quote::

   Une plateforme réussie ne se mesure pas au nombre d'outils qu'elle contient, mais au
   temps que vos équipes ne passent plus sur l'infrastructure.

Peu d'outils, bien choisis
==========================

Le paysage de la CNCF compte des centaines de projets, et la tentation est grande de les
empiler. Chaque outil ajouté doit pourtant être installé, mis à jour, sécurisé, documenté
et compris par l'équipe, comme je l'explique à propos des
`Operators Kubernetes <{filename}operator-or-not-operator.rst>`__. Le retrait
d'ingress-nginx, utilisé par environ la moitié des environnements cloud native, a rappelé
qu'un outil populaire peut aussi disparaître.

Préférez peu d'outils, éprouvés et bien maintenus, que votre équipe maîtrise réellement.
Et méfiez-vous des portails : un portail développeur est une vitrine utile quand vous avez
beaucoup d'équipes et de services à présenter, mais il ne remplace pas ce qu'il y a
derrière. Commencez par un dépôt modèle et une bonne documentation, ajoutez un portail quand
le besoin apparaît.

L'équipe plateforme
===================

Une plateforme demande une équipe qui en est responsable. Elle peut être petite, mais elle
doit réunir des compétences d'exploitation et de développement, et surtout un état d'esprit
produit : écouter ses utilisateurs, prioriser, dire non à certaines demandes.

Deux dérives la guettent. La première est de devenir un guichet qui traite des tickets, ce
qui recrée exactement le goulet d'étranglement que la plateforme devait supprimer. La
seconde est de construire pour elle-même, sans utilisateurs, une plateforme techniquement
brillante que personne n'adopte.

Côté budget, une plateforme se finance comme un produit, dans la durée, et non comme un
projet qui s'arrête à la mise en production.

Les erreurs fréquentes
======================

- **Tout construire avant d'avoir un premier utilisateur.** Six mois plus tard, la
  plateforme ne répond pas aux vrais besoins.
- **Copier la plateforme d'une grande entreprise du numérique**, conçue pour des milliers
  d'ingénieurs, alors que vous en avez cinquante.
- **Imposer la plateforme sans en démontrer la valeur.** Une bonne plateforme s'adopte
  parce qu'elle fait gagner du temps.
- **Négliger la documentation**, alors que c'est la première interface de votre produit.
- **Ne rien mesurer**, et donc ne jamais savoir si la plateforme aide vraiment.
- **Multiplier les clusters sans raison**, alors qu'une
  `architecture multi-cluster <{filename}multi-cluster.rst>`__ se justifie par des besoins
  précis d'isolation.

Par où commencer
================

1. Identifiez la difficulté la plus fréquente de vos équipes, par exemple le temps
   nécessaire pour mettre un nouveau service en production.
2. Construisez le chemin le plus simple qui la résout, avec les outils que vous avez déjà.
3. Accompagnez une équipe pilote, et améliorez le chemin avec elle.
4. Mesurez le gain, puis élargissez à d'autres équipes et à d'autres besoins.

Et si vous hésitez encore à adopter Kubernetes, posez-vous d'abord la question de
`votre besoin réel <{filename}avez-vous-besoin-de-kubernetes.rst>`__.

.. pull-quote::

   Votre cluster Kubernetes n'est pas une plateforme. Il en est le socle.

Organiser les outils et services de votre infrastructure selon le concept de *Platform as
a Service*, puis construire une plateforme sur mesure capable d'atteindre des niveaux de
service élevés avec des ressources modestes : c'est le cœur de
`The Art of Kubernetes </>`__.
