Le vrai coût de Kubernetes : ce que vous payez, ce que vous ne voyez pas
########################################################################

:lang: fr
:date: 2027-04-06
:modified: 2027-04-06
:slug: cout-kubernetes
:category: Kubernetes
:tags: kubernetes, coût kubernetes, finops, réduire les coûts, autoscaling, requests, opencost
:authors: Florian Grignon
:seo_title: Coût de Kubernetes : ce que vous payez vraiment
:description: Le coût de Kubernetes ne se limite pas aux nœuds. Infrastructure, équipe, mises à jour, gaspillage : où part l'argent et comment réduire la facture.
:summary: Kubernetes promet de mieux utiliser vos machines, et pourtant la facture grimpe souvent. La facture des nœuds n'est que la partie visible du coût. Ce que vous payez vraiment, où part l'argent, et comment réduire la facture sans dégrader le service.
:logo: logo-multicluster.webp

.. Draft of the edition 2 series, waiting for the author's review. Brief:
   claude/docs/edition-2-articles.md (article 7). The date above is provisional
   (J + 6 weeks). Replace the illustration when the illustrator's one is ready.
   Link to add when it is published: kubernetes-autoscaler (draft) in "Laisser le
   cluster s'adapter".

.. TODO(author): an order of magnitude from your experience (share of people vs
   infrastructure in the total cost, typical gap between requests and real usage)
   would strengthen the article. Do not add figures you cannot source.

Kubernetes promet de mieux utiliser vos machines : en plaçant intelligemment les
conteneurs sur les nœuds, il évite les serveurs à moitié vides. Pourtant, beaucoup
d'entreprises voient leur facture augmenter après leur migration.

C'est que la facture de vos nœuds n'est que la partie visible du coût de Kubernetes.
Voici ce que vous payez vraiment, où part l'argent, et comment réduire la facture sans
dégrader le service.

Ce que vous payez : l'infrastructure
====================================

C'est la partie que tout le monde regarde, et elle comporte déjà plusieurs lignes :

- **les nœuds**, les machines qui exécutent vos conteneurs, en général le premier poste ;
- **le plan de contrôle**, que certains fournisseurs facturent par cluster et par heure,
  et plus cher encore lorsque votre version de Kubernetes sort du support standard ;
- **les load balancers**, souvent un par Service de type ``LoadBalancer`` ;
- **le réseau** : trafic sortant, trafic entre zones de disponibilité ;
- **le stockage persistant** et ses instantanés ;
- **l'observabilité** : le volume de journaux et de métriques conservés surprend souvent,
  qu'il soit stocké chez un fournisseur ou dans vos propres clusters.

.. TODO(author): add current prices of managed control planes and of their extended
   support if you want figures (verify on the providers' pricing pages).

Ce que vous ne voyez pas : les personnes et le temps
====================================================

Le plus gros poste n'apparaît pas sur la facture du fournisseur. Une plateforme Kubernetes
demande des personnes pour la construire, l'exploiter et la faire évoluer :

- **l'équipe plateforme**, même réduite ;
- **les mises à jour** : trois versions de Kubernetes par an, plus celles de chaque
  composant de l'écosystème ;
- **la sécurité** : droits d'accès, politiques, correctifs, audits ;
- **les incidents et l'astreinte** ;
- **la formation** des équipes d'exploitation et de développement ;
- **les outils et leurs abonnements** : support, supervision, sécurité.

C'est pour cela que la première question n'est pas « comment réduire la facture ? », mais
`« avez-vous vraiment besoin de Kubernetes ? » <{filename}avez-vous-besoin-de-kubernetes.rst>`__.
Si la réponse est oui, ce coût fixe se rentabilise d'autant mieux que la plateforme sert
de nombreuses équipes.

.. pull-quote::

   La facture de vos nœuds n'est que la partie visible du coût de Kubernetes.

Où part l'argent
================

Des requests surdimensionnées
-----------------------------

C'est la source de gaspillage la plus fréquente. Kubernetes réserve pour chaque conteneur
les ressources déclarées dans ses *requests*, qu'il les utilise ou non. Une application qui
demande quatre fois ce qu'elle consomme occupe quatre fois la place nécessaire, et vous
payez les nœuds en conséquence. Par prudence, les équipes surestiment presque toujours.

Des environnements qui ne dorment jamais
----------------------------------------

Les environnements de développement, de test ou de recette tournent souvent la nuit et le
week-end, alors que personne ne les utilise.

Trop de clusters
----------------

Chaque cluster a ses coûts fixes : plan de contrôle, composants système, nœuds minimum,
supervision. Un cluster par équipe ou par projet multiplie ces coûts. Une
`architecture multi-cluster <{filename}multi-cluster.rst>`__ se justifie par des besoins
d'isolation ; à défaut, mutualiser les services communs réduit la facture.

Un load balancer par application
--------------------------------

Exposer chaque application avec son propre load balancer coûte cher. Un point d'entrée
partagé, comme une Gateway, sert de nombreuses applications à la fois : c'est un argument
de plus pour
`passer à Gateway API <{filename}ingress-nginx-vers-gateway-api.rst>`__.

Des données d'observabilité conservées sans limite
--------------------------------------------------

Tout journaliser et tout conserver semble prudent, jusqu'à la facture. Définissez ce qui
mérite d'être gardé, et combien de temps.

Réduire la facture
==================

Ajuster les requests à la consommation réelle
---------------------------------------------

Mesurez la consommation réelle de vos applications sur plusieurs semaines, et ajustez les
*requests* en conséquence. Le Vertical Pod Autoscaler, en mode recommandation, propose des
valeurs sans rien modifier. Depuis la version 1.35 de Kubernetes, les ressources d'un Pod
peuvent même être modifiées sans le redémarrer.

Laisser le cluster s'adapter
----------------------------

L'Horizontal Pod Autoscaler ajuste le nombre de réplicas à la charge. Le Cluster Autoscaler
ou Karpenter ajoutent et retirent des nœuds selon les besoins, et regroupent les Pods pour
libérer des machines. Pour les traitements qui tolèrent une interruption, les instances à
prix réduit (*spot*) réduisent fortement le coût de calcul.

Éteindre ce qui ne sert pas
---------------------------

Réduisez à zéro réplica les environnements hors production en dehors des heures de
travail. Une simple tâche planifiée suffit pour commencer.

Mutualiser
----------

Des clusters partagés entre plusieurs équipes, séparées par des namespaces, des quotas et
des droits d'accès, coûtent moins cher que des clusters dédiés. C'est aussi plus simple à
maintenir.

Rendre les coûts visibles par équipe
------------------------------------

On n'optimise que ce que l'on voit. Avec des namespaces et des labels cohérents, un outil
comme `OpenCost <https://www.opencost.io/>`__, projet de la CNCF, répartit les coûts par
équipe, par application ou par environnement. Commencez par les montrer aux équipes, avant
de songer à les leur refacturer.

Mesurer avant d'optimiser
=========================

Avant de traquer le moindre cœur de processeur inutilisé, mesurez le coût complet de votre
plateforme : infrastructure, personnes et temps. Vous constaterez souvent que le levier
principal n'est pas la taille des nœuds, mais la simplicité de la plateforme : moins
d'outils à maintenir, moins de clusters, plus d'automatisation.

.. pull-quote::

   Une plateforme simple coûte moins cher qu'une plateforme optimisée dans ses moindres
   détails, mais que personne ne comprend.

Atteindre des niveaux de service élevés avec des ressources modestes, c'est précisément
l'objectif de la plateforme que je décris dans `The Art of Kubernetes </>`__. Pour poser
les bases d'une plateforme utile et sobre, pensez-la d'abord
`comme un produit <{filename}platform-engineering-kubernetes.rst>`__.
