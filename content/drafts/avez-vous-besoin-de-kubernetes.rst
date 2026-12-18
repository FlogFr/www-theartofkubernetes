Vous n'avez peut-être pas besoin de Kubernetes
##############################################

:lang: fr
:date: 2027-01-26
:modified: 2027-01-26
:slug: avez-vous-besoin-de-kubernetes
:category: Kubernetes
:tags: kubernetes, adopter kubernetes, alternative à kubernetes, paas, architecture, décideurs
:authors: Florian Grignon
:seo_title: Avez-vous vraiment besoin de Kubernetes ?
:description: Kubernetes n'est pas toujours la bonne réponse. Ce qu'il coûte vraiment, les alternatives, et une grille pour décider si votre équipe en a besoin.
:summary: Kubernetes est devenu un choix par défaut, mais il ne résout que certains problèmes, et il a un coût. Ce qu'il vous demande avant de vous rapporter, les alternatives, et une grille simple pour décider.
:logo: logo-kubernetes.webp

.. Draft of the edition 2 series, waiting for the author's review. Brief:
   claude/docs/edition-2-articles.md (article 2). Replace the illustration when the
   illustrator's one is ready. Links to add when they are published: article 7
   (cost) in "Ce que Kubernetes vous coûte".

.. TODO(author): add one or two real situations where you advised against
   Kubernetes, or saw it adopted too early (anonymised). They make the article.

J'ai écrit un livre sur Kubernetes. C'est justement pour cela que je peux vous le dire :
vous n'en avez peut-être pas besoin.

Kubernetes est devenu un choix par défaut. On le retrouve dans les offres d'emploi, dans
les conférences et dans les architectures cibles des grandes comme des petites
entreprises. Pourtant, il répond à des problèmes précis : faire tourner de nombreuses
applications, pour plusieurs équipes, avec un niveau de service élevé. Si vous n'avez pas
ces problèmes, vous payez sa complexité sans en tirer les bénéfices. Voici ce qu'il vous
demande, les alternatives qui suffisent souvent, et une grille pour décider.

Ce que Kubernetes vous coûte avant de vous rapporter
====================================================

Kubernetes n'est pas un produit que l'on installe une fois pour toutes. C'est le socle
d'une plateforme qu'il faut construire, faire vivre et sécuriser.

**Des compétences.** Pods, Services, réseau, stockage, contrôle d'accès (RBAC), gestion
des ressources : vos équipes d'exploitation doivent maîtriser ces notions, et vos
développeurs en comprendre l'essentiel. Si vous découvrez le sujet, commencez par
`ce qu'est Kubernetes et comment il fonctionne <{filename}what-is-kubernetes.rst>`__ :
vous mesurerez vite l'étendue du terrain.

**Un rythme.** Kubernetes publie trois versions par an, et chacune n'est maintenue
qu'environ quatorze mois. Vous devez donc mettre à jour vos clusters au moins une fois par
an, et chaque mise à jour peut casser quelque chose. Les composants qui l'entourent
suivent leur propre cycle de vie : ingress-nginx, le contrôleur Ingress le plus répandu,
a par exemple été
`retiré en mars 2026 <{filename}ingress-nginx-vers-gateway-api.rst>`__, obligeant environ
la moitié des environnements cloud native à migrer.

**Un écosystème.** Un cluster nu ne suffit pas. Il faut un point d'entrée pour le trafic,
des certificats, de la supervision, des journaux, des sauvegardes, un outil de
déploiement, une gestion des secrets, des règles de sécurité. Chacun de ces composants doit
être choisi, maintenu et compris, comme je l'explique à propos des
`Operators Kubernetes <{filename}operator-or-not-operator.rst>`__.

**De la sécurité.** Droits d'accès, isolation réseau, sécurité des Pods, provenance des
images : un cluster mal configuré expose toutes les applications qu'il héberge.

Une offre Kubernetes managée allège la charge, mais seulement en partie : le fournisseur
opère le plan de contrôle, pas votre plateforme. Les mises à jour, les composants et la
sécurité de vos charges de travail restent à votre charge.

.. pull-quote::

   Kubernetes ne simplifie pas votre infrastructure : il déplace sa complexité dans une
   plateforme que quelqu'un doit construire et maintenir.

Les signes que vous n'en avez pas (encore) besoin
=================================================

Méfiez-vous si vous vous reconnaissez dans plusieurs de ces situations :

- **une seule équipe et quelques services** : une application, son API, une base de
  données et une file de messages ne justifient pas un orchestrateur ;
- **personne pour s'en occuper durablement** : ni équipe plateforme, ni même une personne
  dont c'est le rôle. Un cluster que l'on ne met plus à jour devient vite un risque ;
- **un trafic stable et prévisible**, que deux machines bien dimensionnées absorbent sans
  peine ;
- **un problème qui est ailleurs** : des déploiements manuels, peu de tests automatisés, pas
  de supervision. Kubernetes ne règle aucun de ces problèmes, il les rend seulement plus
  visibles ;
- **une motivation qui n'est pas technique** : faire comme les autres, attirer des
  candidats, préparer « la suite ».

Ce dernier point mérite qu'on s'y arrête. Préparer la croissance est légitime, mais vous
paierez dès aujourd'hui une complexité dont vous n'aurez peut-être besoin que dans
plusieurs années. Et le moment venu, migrer une application bien conçue vers Kubernetes
n'a rien d'insurmontable.

Les alternatives qui suffisent souvent
======================================

Un PaaS managé
--------------

Vous poussez votre code ou votre image, la plateforme se charge du reste : déploiement,
mise à l'échelle, certificats, journaux. Des acteurs français comme
`Clever Cloud <https://www.clever-cloud.com/>`__ ou
`Scalingo <https://scalingo.com/>`__ proposent ce modèle. Le coût unitaire est plus élevé
qu'une machine virtuelle, mais vous n'avez pas d'équipe plateforme à financer.

Les conteneurs serverless
-------------------------

Vous fournissez une image de conteneur, le fournisseur l'exécute et ajuste le nombre
d'instances au trafic, jusqu'à zéro quand personne ne l'utilise. Google Cloud Run, Azure
Container Apps ou Scaleway Serverless Containers fonctionnent ainsi. C'est une très bonne
option pour des API et des traitements dont la charge varie.

Une ou deux machines bien tenues
--------------------------------

Des machines virtuelles, Docker Compose ou systemd, un outil de configuration comme
Ansible, des sauvegardes testées et une supervision. C'est peu spectaculaire, mais cela
fait tourner sereinement une grande partie des applications d'entreprise.

Kubernetes managé, le compromis
-------------------------------

Si vous avez besoin de l'API Kubernetes (portabilité, écosystème, compétences déjà
présentes) sans vouloir opérer un plan de contrôle, une offre managée est le bon
compromis. Gardez seulement en tête qu'elle ne vous dispense ni des mises à jour, ni de
la construction de votre plateforme.

.. TODO(author): check that the offers named above are still current when publishing.

Les signes que vous en avez besoin
==================================

À l'inverse, Kubernetes devient pertinent quand :

- **plusieurs équipes déploient de nombreux services**, et vous voulez leur offrir une
  manière commune de le faire, en libre-service ;
- **vos exigences de disponibilité sont élevées** : auto-réparation, mises à jour sans
  interruption, répartition de charge sur de nombreux services ;
- **vous devez reproduire plusieurs environnements à l'identique**, voire gérer
  `plusieurs clusters <{filename}multi-cluster.rst>`__ ;
- **la portabilité compte** : plusieurs fournisseurs de cloud, des centres de données, ou
  des sites distants comme dans l'`edge computing <{filename}edge-computing.rst>`__ ;
- **vous avez, ou allez constituer, une équipe capable de l'opérer** dans la durée.

Une grille pour décider
=======================

Répondez honnêtement à ces questions :

.. list-table::
   :header-rows: 1
   :widths: 40 30 30

   * - Question
     - Plutôt sans Kubernetes
     - Plutôt avec Kubernetes
   * - Combien d'équipes déploient en production ?
     - Une
     - Plusieurs
   * - Combien de services exploitez-vous ?
     - Quelques-uns
     - Des dizaines
   * - Qui opère la plateforme ?
     - Personne de dédié
     - Au moins une petite équipe
   * - Une interruption de quelques minutes est-elle acceptable ?
     - Oui
     - Non
   * - Où tournent vos applications ?
     - Chez un seul fournisseur
     - Dans plusieurs environnements
   * - À quel rythme déployez-vous ?
     - Quelques fois par mois
     - Plusieurs fois par jour

Si la plupart de vos réponses tombent dans la colonne « Plutôt sans Kubernetes »,
commencez plus simple.
Conteneurisez vos applications, rendez-les sans état, configurez-les par variables
d'environnement : elles passeront sans difficulté majeure d'un PaaS à Kubernetes le jour
où vous en aurez réellement besoin.

Si vous y allez, construisez une plateforme
===========================================

Si la grille vous mène à Kubernetes, ne vous contentez pas d'installer un cluster.
Construisez une plateforme : un ensemble restreint d'outils bien choisis, organisés pour
que vos équipes déploient en autonomie, avec des niveaux de service que vous maîtrisez.

.. pull-quote::

   La bonne question n'est pas « faut-il Kubernetes ? », mais « sommes-nous prêts à
   construire et à faire vivre une plateforme ? ».

C'est tout l'objet de `The Art of Kubernetes </>`__ : comprendre Kubernetes et son
écosystème, puis bâtir une plateforme sur mesure capable d'atteindre des niveaux de service
élevés avec des ressources modestes. Avec, en prime, des entretiens avec des acteurs du
marché qui ont fait ces choix avant vous.
