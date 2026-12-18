Kubernetes et cloud souverain : des clusters portables face au Cloud Act
########################################################################

:lang: fr
:date: 2027-03-23
:modified: 2027-03-23
:slug: kubernetes-cloud-souverain
:category: Kubernetes
:tags: kubernetes, cloud souverain, souveraineté numérique, secnumcloud, cloud act, réversibilité, portabilité
:authors: Florian Grignon
:seo_title: Kubernetes et cloud souverain : la portabilité d'abord
:description: Kubernetes ne rend pas souverain, il rend portable. Ce qui passe d'un cloud à l'autre, ce qui vous retient, et comment préparer la réversibilité.
:summary: Face au Cloud Act, Kubernetes est souvent présenté comme la clé de la souveraineté. Il ne l'est qu'à moitié : il rend vos applications portables, à condition de le vouloir dès la conception. Ce qui se déplace facilement, ce qui vous retient, et comment s'y préparer.
:logo: logo-multicluster.webp

.. Draft of the edition 2 series, waiting for the author's review. Brief:
   claude/docs/edition-2-articles.md (article 6). The date above is provisional
   (J + 4 weeks). Replace the illustration when the illustrator's one is ready.

.. TODO(author): the facts flagged by TODO comments below could not be checked from Claude's
   session (the sites are not reachable). Check them, add the source links, and
   confirm the names and qualifications of the offers before publishing.

La souveraineté numérique est revenue au premier plan des préoccupations des entreprises
et des administrations françaises. Et dans les discussions, Kubernetes est souvent
présenté comme la solution : déployez sur Kubernetes, et vous pourrez changer de
fournisseur quand vous le voudrez.

C'est vrai à moitié. Kubernetes ne vous rend pas souverain : il vous rend portable, à
condition de le vouloir dès la conception. Voici ce qui se déplace facilement d'un cloud à
l'autre, ce qui vous retient, et comment préparer votre réversibilité.

Pourquoi la souveraineté revient sur la table
=============================================

Le *CLOUD Act*, une loi américaine de 2018, permet aux autorités des États-Unis d'exiger
d'un fournisseur américain les données qu'il contrôle, y compris lorsqu'elles sont
hébergées hors des États-Unis. Héberger ses données dans un centre de données situé en
France ne suffit donc pas : c'est la nationalité de l'opérateur qui compte.

.. TODO(author): verify and add the source (senat.fr) before keeping this paragraph.

En juin 2025, entendu par une commission d'enquête du Sénat, un représentant de Microsoft
France a ainsi reconnu ne pas pouvoir garantir que des données de clients français ne
seraient jamais transmises aux autorités américaines.

En France, la qualification
`SecNumCloud <https://cyber.gouv.fr/>`__ de l'ANSSI fixe un niveau d'exigence élevé pour
les services cloud, y compris en matière de protection vis-à-vis des lois
extra-européennes. La doctrine « cloud au centre » de l'État l'exige pour l'hébergement de
ses données les plus sensibles.

.. TODO(author): verify the SecNumCloud paragraph above (protection against
   extra-European laws, « cloud au centre » requirement) and link the sources.

Mais la souveraineté ne se limite pas au droit. Hausses de prix, arrêt d'un service,
changement de conditions commerciales : pouvoir partir est aussi une question de
résilience et de pouvoir de négociation.

Ce que Kubernetes rend portable
===============================

Kubernetes apporte une API commune à toutes les distributions conformes, certifiées par le
programme *Certified Kubernetes* de la CNCF. Concrètement, se déplacent sans grande
difficulté :

- **vos charges de travail** : Deployments, Services, ConfigMaps, Jobs se décrivent de la
  même façon partout ;
- **vos images de conteneurs**, au format standard OCI ;
- **vos manifestes, charts Helm et dépôts GitOps**, qui décrivent l'état souhaité de vos
  applications ;
- **l'exposition de vos applications**, si vous utilisez une API standard comme
  `Gateway API <{filename}ingress-nginx-vers-gateway-api.rst>`__ plutôt que des annotations
  propres à un fournisseur ;
- **les compétences de vos équipes**, qui restent valables d'un fournisseur à l'autre.

Ce qu'il ne rend pas portable
=============================

Tout ce qui entoure le cluster reste propre à chaque fournisseur :

- **l'identité et les droits d'accès**, souvent liés au système d'identité du cloud ;
- **les services managés** : bases de données, files de messages, stockage objet,
  gestion des clés. C'est généralement là que la dépendance est la plus forte ;
- **le réseau** : load balancers, réseaux privés, DNS, souvent configurés par des
  annotations spécifiques ;
- **le stockage persistant**, ses classes et ses instantanés ;
- **l'observabilité**, quand elle repose sur les services du fournisseur ;
- **les données elles-mêmes**, dont le volume rend parfois le déménagement long et coûteux.

.. pull-quote::

   Kubernetes ne vous rend pas souverain. Il vous rend portable, à condition de le vouloir
   dès la conception.

Les offres Kubernetes françaises et européennes
===============================================

.. TODO(author): verify the offers, their current names and which ones are
   SecNumCloud-qualified, and for which perimeter. No ranking, no affiliate link.

Plusieurs fournisseurs français proposent du Kubernetes managé, comme OVHcloud, Scaleway ou
3DS Outscale. D'autres offres, dites « de confiance », reposent sur des technologies
américaines opérées par des entreprises françaises. Avant de choisir, vérifiez précisément
**ce qui est qualifié** : un fournisseur peut détenir une qualification pour son
infrastructure sans que son offre Kubernetes managée soit couverte.

Vous pouvez aussi installer votre propre distribution Kubernetes sur une infrastructure
qualifiée. Vous gagnez en maîtrise, au prix de l'exploitation du plan de contrôle.

Concevoir pour la réversibilité
===============================

1. Classer ses applications
---------------------------

Toutes vos applications n'ont pas besoin d'un cloud souverain. Classez-les selon la
sensibilité de leurs données et leurs contraintes réglementaires, et réservez les offres
les plus exigeantes, souvent plus chères, à celles qui en ont réellement besoin.

2. Garder la couche applicative standard
----------------------------------------

Les manifestes de vos applications ne devraient contenir que des API Kubernetes standard.
Les spécificités du fournisseur (annotations de load balancer, classes de stockage
particulières) appartiennent à la couche plateforme, qui les traduit. Quand vous changez
de fournisseur, seule cette couche change.

3. Préférer les services aux protocoles ouverts
-----------------------------------------------

Une base PostgreSQL ou un stockage compatible S3 se retrouvent chez presque tous les
fournisseurs, managés ou non. Une base de données propriétaire vous attache à son éditeur.
Si vous opérez ces services vous-même dans Kubernetes, pesez bien la charge que cela
représente, comme je l'explique à propos des
`Operators Kubernetes <{filename}operator-or-not-operator.rst>`__.

4. Décrire l'infrastructure sous forme de code
----------------------------------------------

Vos clusters, leurs réseaux et leurs composants doivent pouvoir être recréés à partir de
code versionné, avec des outils comme OpenTofu ou Cluster API. Une plateforme que l'on ne
sait pas reconstruire ne se déplace pas.

5. Tester la réversibilité
--------------------------

Une réversibilité jamais testée n'existe pas, exactement comme une sauvegarde jamais
restaurée. Redéployez régulièrement une application représentative chez un autre
fournisseur, et mesurez ce qui a coincé.

Le multi-cluster comme assurance
================================

Plutôt qu'un déménagement complet, beaucoup d'organisations répartissent leurs charges de
travail : les applications sensibles sur une offre qualifiée, les autres là où c'est le
plus pertinent. C'est l'un des usages d'une
`architecture multi-cluster Kubernetes <{filename}multi-cluster.rst>`__, qui permet
justement d'isoler les données par zone géographique ou par fournisseur. Le même principe
s'applique aux sites distants de l'`edge computing <{filename}edge-computing.rst>`__.

La portabilité se construit
===========================

La souveraineté se joue moins dans le choix d'un fournisseur que dans la conception de
votre plateforme. Une plateforme qui s'appuie sur des API standard, des protocoles ouverts
et une infrastructure décrite sous forme de code peut changer d'hébergeur. Une plateforme
construite sur les services propres d'un fournisseur, non.

Choisir la distribution Kubernetes et les extensions qui forment votre plateforme, en
connaissance de cause, est l'un des sujets de `The Art of Kubernetes </>`__. Et si vous
construisez cette plateforme, commencez par la penser
`comme un produit <{filename}platform-engineering-kubernetes.rst>`__.
