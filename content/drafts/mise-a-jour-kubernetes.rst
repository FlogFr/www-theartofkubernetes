Mise à jour de Kubernetes : la méthode pour suivre trois versions par an
########################################################################

:lang: fr
:date: 2027-04-20
:modified: 2027-04-20
:slug: mise-a-jour-kubernetes
:category: Kubernetes
:tags: kubernetes, mise à jour kubernetes, upgrade, api dépréciées, version skew, cycle de vie, exploitation
:authors: Florian Grignon
:seo_title: Mise à jour de Kubernetes : la méthode, pas à pas
:description: Kubernetes sort trois versions par an. Comment faire de la mise à jour de vos clusters une routine : API dépréciées, composants, stratégie et calendrier.
:summary: Kubernetes publie trois versions par an, et chacune n'est maintenue qu'environ quatorze mois. Si chaque mise à jour devient un projet, c'est votre plateforme qui a un problème. Comment en faire une routine.
:logo: logo-kubernetes.webp

.. Draft of the edition 2 series, waiting for the author's review. Brief:
   claude/docs/edition-2-articles.md (article 8). The date above is provisional
   (J + 8 weeks). Replace the illustration when the illustrator's one is ready.
   Link to add when it is published: article 9 (errors) about PodDisruptionBudgets.

.. TODO(author): add your own upgrade routine, or an upgrade that went wrong
   (anonymised). The recommendations below are general practice.

Si mettre à jour Kubernetes est un projet, c'est votre plateforme qui a un problème.

Beaucoup d'organisations repoussent leurs mises à jour jusqu'à ce que leur version ne soit
plus maintenue, puis lancent une opération risquée, sous pression, pour rattraper plusieurs
versions d'un coup. Kubernetes publie pourtant trois versions par an : la mise à jour n'est
pas un événement exceptionnel, c'est le rythme normal de la plateforme. Voici comment en
faire une routine.

Le rythme de Kubernetes
=======================

Le projet Kubernetes publie trois versions mineures par an et maintient en permanence les
trois plus récentes. Chaque version reçoit des correctifs, en général mensuels, pendant
`environ quatorze mois <https://kubernetes.io/releases/patch-releases/>`__ : douze mois de
support standard, puis deux mois de maintenance. Ensuite, plus aucun correctif de sécurité.

Deux règles de la
`politique de compatibilité des versions <https://kubernetes.io/releases/version-skew-policy/>`__
encadrent les mises à jour :

- **le plan de contrôle ne saute pas de version** : pour passer de la 1.35 à la 1.38, il
  faut passer par la 1.36 et la 1.37. Prendre du retard, c'est s'obliger à enchaîner
  plusieurs mises à jour ;
- **les kubelets peuvent avoir jusqu'à trois versions de retard** sur le plan de contrôle,
  ce qui permet de mettre à jour les nœuds après lui, mais pas indéfiniment.

Les offres managées suivent ce rythme. Certaines proposent un support étendu au-delà de
cette période, généralement payant : c'est une solution de secours, pas une stratégie.

Ce qui casse lors d'une mise à jour
===================================

Des API supprimées
------------------

Pendant longtemps, c'était le principal risque. La version 1.22 a supprimé de nombreuses
API en version bêta, dont celle d'Ingress, et la version 1.25 a supprimé
PodSecurityPolicy, une migration que je raconte dans l'article sur
`Pod Security Admission <{filename}pod-security-admission.rst>`__. Les versions récentes
suppriment beaucoup moins d'API, mais le
`guide des API dépréciées <https://kubernetes.io/docs/reference/using-api/deprecation-guide/>`__
reste à consulter avant chaque mise à jour.

Ce qui entoure le cluster
-------------------------

Aujourd'hui, les ruptures viennent surtout d'ailleurs :

- **le système d'exploitation des nœuds** : depuis la version 1.35, le kubelet refuse par
  défaut de démarrer sur un nœud qui utilise encore cgroup v1 ;
- **le runtime de conteneurs** : la version 1.35 est la dernière à prendre en charge
  containerd 1.x ;
- **les composants dépréciés** : mode ipvs de kube-proxy, kube-dns ;
- **l'écosystème** : CNI, pilotes de stockage, contrôleurs d'entrée, cert-manager,
  Operators et charts Helm ont chacun leur matrice de compatibilité. Le
  `retrait d'ingress-nginx <{filename}ingress-nginx-vers-gateway-api.rst>`__, en mars 2026,
  n'était lié à aucune version de Kubernetes, et il a pourtant imposé une migration à
  environ la moitié des environnements cloud native.

.. pull-quote::

   Une mise à jour de Kubernetes n'est pas celle d'un logiciel, mais celle de toute la pile
   qui l'entoure.

Détecter ce qui va casser, avant
================================

Lire les notes de version
-------------------------

Chaque annonce de version contient une section consacrée aux dépréciations et aux
suppressions. Lisez-la pour chaque version que vous allez traverser, pas seulement pour la
dernière.

Interroger le cluster
---------------------

Depuis la version 1.19, l'API server signale les appels à des API dépréciées par une
métrique dédiée, dont le label ``removed_release`` indique la version qui les supprimera :

.. code-block:: bash

   kubectl get --raw /metrics | grep apiserver_requested_deprecated_apis

Elle a un avantage décisif : elle révèle les appels réels, y compris ceux d'outils et de
scripts qui ne figurent dans aucun dépôt.

Analyser les manifestes
-----------------------

Des outils comme Pluto ou kube-no-trouble analysent vos manifestes, vos charts Helm et
votre cluster pour y trouver les API dépréciées. Intégrez-les à votre intégration continue :
le problème apparaît alors au moment où l'on écrit le manifeste, pas le jour de la mise à
jour.

Tenir l'inventaire des composants
---------------------------------

Listez chaque composant de votre plateforme, sa version, les versions de Kubernetes qu'il
prend en charge et son responsable. Sans cet inventaire, chaque mise à jour commence par
une enquête.

Mettre à jour sur place ou basculer vers un nouveau cluster
===========================================================

Sur place
---------

C'est la méthode standard, que les offres managées automatisent en grande partie : le plan
de contrôle d'abord, puis les nœuds, groupe par groupe, en les vidant un à un. Elle est
économique, mais un retour en arrière du plan de contrôle est difficile, voire impossible.
Elle suppose aussi que vos applications supportent le déplacement de leurs Pods, ce qui
demande plusieurs réplicas et des *PodDisruptionBudgets* bien réglés.

Bleu-vert
---------

Vous créez un nouveau cluster dans la version cible, vous y redéployez vos applications,
puis vous basculez le trafic. L'ancien cluster reste disponible en cas de problème. Cette
méthode est plus coûteuse et suppose que tout soit décrit sous forme de code, mais elle
offre un vrai retour arrière. Elle est particulièrement adaptée aux changements profonds,
comme le passage à cgroup v2 ou à un nouveau système d'exploitation. Elle s'appuie sur les
mêmes outils qu'une
`architecture multi-cluster <{filename}multi-cluster.rst>`__.

Les applications avec état, comme les bases de données, compliquent cette approche : leurs
données doivent suivre, ou rester en dehors des clusters.

Faire de la mise à jour une routine
===================================

1. **Fixez un calendrier.** Planifiez chaque mise à jour quelques semaines après la sortie
   d'une version, une fois les premiers correctifs publiés. Restez toujours dans la fenêtre
   de support, idéalement à une ou deux versions de la plus récente.
2. **Appliquez la même procédure partout**, dans le même ordre : développement, recette,
   puis production. Une procédure automatisée et répétée devient fiable.
3. **Vérifiez après chaque étape** : santé des nœuds et des composants, tests de bout en
   bout des applications critiques.
4. **Prévenez les équipes applicatives** des changements qui les concernent, bien avant la
   mise à jour.
5. **Mesurez le temps passé.** S'il augmente d'une mise à jour à l'autre, votre plateforme
   accumule de la dette : trop de composants, trop de configurations particulières.

Le coût de ces mises à jour fait partie du
`coût réel de Kubernetes <{filename}cout-kubernetes.rst>`__ : une plateforme qui comporte
peu de composants, bien choisis, se met à jour plus vite.

.. pull-quote::

   Une mise à jour que l'on fait souvent devient banale. Une mise à jour que l'on repousse
   devient un projet.

Une plateforme pensée pour durer intègre ce rythme dès sa conception. C'est l'approche de
`The Art of Kubernetes </>`__ : bâtir une plateforme sur mesure, capable d'atteindre des
niveaux de service élevés avec des ressources modestes, et donc de suivre l'évolution de
Kubernetes sans s'épuiser.
