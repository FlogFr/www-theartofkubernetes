Les erreurs Kubernetes que je vois en production
################################################

:lang: fr
:date: 2027-05-04
:modified: 2027-05-04
:slug: erreurs-kubernetes-production
:category: Kubernetes
:tags: kubernetes, erreurs kubernetes, bonnes pratiques, production, requests, sondes, poddisruptionbudget, rbac
:authors: Florian Grignon
:seo_title: Erreurs Kubernetes en production : les pièges à éviter
:description: Requests absentes, sondes mal réglées, une seule réplique, droits trop larges : les erreurs Kubernetes les plus fréquentes en production et leurs remèdes.
:summary: Les mêmes erreurs reviennent d'un cluster Kubernetes à l'autre, et elles ne se voient qu'en production, au pire moment. Les plus fréquentes, ce qu'elles provoquent, et comment les éviter.
:logo: logo-operator.webp

.. Draft of the edition 2 series, waiting for the author's review. Brief:
   claude/docs/edition-2-articles.md (article 9). The date above is provisional
   (J + 10 weeks). Replace the illustration when the illustrator's one is ready.

.. TODO(author): the title speaks in your name. Keep, remove or reorder the
   mistakes according to what you really see, and add a short real case (anonymised)
   to the ones you have met. The list below is common practice, no invented story.

Les mêmes erreurs reviennent d'un cluster Kubernetes à l'autre. Elles passent inaperçues
en développement, puis se révèlent en production, souvent au pire moment : pendant une
mise à jour, un pic de trafic ou un incident.

Voici les plus fréquentes, regroupées par thème, avec ce qu'elles provoquent et comment
les éviter. Aucune n'est compliquée à corriger. Toutes coûtent cher quand on les découvre
trop tard.

Ressources et disponibilité
===========================

1. Des requests absentes ou fantaisistes
----------------------------------------

**Le problème.** Sans *requests*, le scheduler place les Pods à l'aveugle et ces Pods sont
les premiers expulsés quand un nœud manque de mémoire. Avec des *requests* trop élevées,
vous payez des ressources inutilisées. Trop basses, les Pods se gênent et la mémoire vient
à manquer.

**Comment l'éviter.** Mesurez la consommation réelle et fixez les *requests* en
conséquence. Fixez une limite de mémoire, puisqu'un conteneur qui la dépasse est arrêté
plutôt que de mettre en danger tout le nœud. Utilisez les limites de CPU en connaissance
de cause : elles provoquent un ralentissement (*throttling*) parfois plus gênant que le
problème qu'elles évitent. Le sujet a aussi un impact direct sur le
`coût de Kubernetes <{filename}cout-kubernetes.rst>`__.

2. Des sondes qui tuent des Pods en bonne santé
-----------------------------------------------

**Le problème.** Une sonde de vivacité (*liveness*) qui vérifie la base de données
redémarre tous les Pods dès que la base ralentit. L'incident s'aggrave au lieu de se
résorber. Une sonde trop impatiente tue une application qui met du temps à démarrer.

**Comment l'éviter.** La sonde de vivacité ne vérifie que le processus lui-même. La sonde
de disponibilité (*readiness*) vérifie que l'application peut servir du trafic, y compris
ses dépendances : un Pod qui échoue est simplement retiré de la répartition de charge. La
sonde de démarrage (*startup*) laisse aux applications lentes le temps de démarrer.

3. Une seule réplique
---------------------

**Le problème.** Une application qui ne tourne qu'en un exemplaire s'interrompt à chaque
déploiement mal réglé, à chaque redémarrage de nœud, à chaque mise à jour du cluster.

**Comment l'éviter.** Au moins deux réplicas pour tout ce qui sert des utilisateurs,
répartis sur plusieurs nœuds, et si possible sur plusieurs zones, avec des contraintes de
répartition (*topology spread constraints*).

4. Des PodDisruptionBudgets absents ou impossibles à respecter
--------------------------------------------------------------

**Le problème.** Sans *PodDisruptionBudget*, rien n'empêche une opération de maintenance
de vider tous les nœuds qui portent les réplicas d'une application en même temps. À
l'inverse, un budget qui exige que tous les réplicas restent disponibles bloque
indéfiniment la vidange des nœuds, et donc les
`mises à jour du cluster <{filename}mise-a-jour-kubernetes.rst>`__.

**Comment l'éviter.** Un *PodDisruptionBudget* pour chaque application critique, qui
autorise au moins une interruption à la fois.

.. pull-quote::

   La plupart des pannes Kubernetes ne viennent pas de Kubernetes, mais de réglages par
   défaut que personne n'a remis en question.

Images et configuration
=======================

5. Le tag latest
----------------

**Le problème.** Une image ``latest`` change sans prévenir. Deux Pods de la même
application peuvent exécuter deux versions différentes, et revenir à la version précédente
devient impossible, puisque personne ne sait laquelle c'était.

**Comment l'éviter.** Des tags immuables, idéalement le numéro de version ou le condensé
(*digest*) de l'image, et un registre qui interdit d'écraser un tag existant.

6. Des secrets mal protégés
---------------------------

**Le problème.** Un Secret Kubernetes n'est pas chiffré : il est seulement encodé en
base64. Versionné tel quel dans Git, il est lisible par quiconque accède au dépôt. Et tout
composant autorisé à lire les Secrets d'un namespace, ou de tout le cluster, les lit
tous : c'était l'un des facteurs aggravants des failles d'ingress-nginx, comme je
l'explique dans l'article sur la
`migration vers Gateway API <{filename}ingress-nginx-vers-gateway-api.rst>`__.

**Comment l'éviter.** Le chiffrement des Secrets au repos dans etcd, un outil dédié pour
les gérer hors du dépôt (gestionnaire de secrets externe, secrets chiffrés dans Git), et
des droits de lecture accordés au strict nécessaire.

Sécurité et gouvernance
=======================

7. Des droits trop larges
-------------------------

**Le problème.** Le compte de l'intégration continue est administrateur du cluster, comme
une bonne partie des développeurs. Le jeton du compte de service est monté dans tous les Pods,
même ceux qui n'appellent jamais l'API. Une seule fuite suffit alors à compromettre le
cluster entier.

**Comment l'éviter.** Le moindre privilège : des rôles par namespace, un compte par outil,
``automountServiceAccountToken: false`` quand l'application n'a pas besoin de l'API. Et
surveillez qui peut modifier les namespaces, puisque c'est là que se règle
`Pod Security Admission <{filename}pod-security-admission.rst>`__.

8. Pas de quotas
----------------

**Le problème.** Une équipe déploie par erreur cent réplicas, ou une application qui fuit
consomme toute la mémoire disponible. Les autres équipes en subissent les conséquences.

**Comment l'éviter.** Des *ResourceQuotas* par namespace, et des *LimitRanges* qui donnent
des valeurs par défaut aux conteneurs qui n'en déclarent pas.

Cycle de vie
============

9. Des certificats qui expirent
-------------------------------

**Le problème.** Les certificats clients générés par kubeadm expirent au bout d'un an. Un
cluster que personne n'a mis à jour depuis un an peut cesser de fonctionner du jour au
lendemain.

**Comment l'éviter.** Surveillez les dates d'expiration (``kubeadm certs
check-expiration``), automatisez les renouvellements, et mettez à jour régulièrement :
une mise à jour avec kubeadm renouvelle ces certificats. Pour ceux de vos applications,
confiez le renouvellement à un outil comme cert-manager.

10. Des API dépréciées ignorées jusqu'à la mise à jour
------------------------------------------------------

**Le problème.** Les avertissements de dépréciation s'accumulent pendant des mois sans que
personne ne les lise, jusqu'à la mise à jour qui supprime l'API et casse les déploiements.

**Comment l'éviter.** Détectez les API dépréciées en continu, dans votre intégration
continue et dans le cluster lui-même. Je détaille la méthode dans l'article sur la
`mise à jour de Kubernetes <{filename}mise-a-jour-kubernetes.rst>`__.

11. Des Operators partout
-------------------------

**Le problème.** Un Operator pour chaque base de données, chaque file de messages, chaque
outil. Chacun doit être mis à jour, sécurisé et compris, et l'équipe perd la maîtrise des
services qu'ils gèrent.

**Comment l'éviter.** Réservez les Operators aux cas où ils apportent une vraie valeur. J'ai
consacré un article entier à la question :
`Operator ou pas Operator ? <{filename}operator-or-not-operator.rst>`__

Une plateforme qui rend ces erreurs difficiles
==============================================

Vous remarquerez qu'aucune de ces erreurs n'est due à un manque de compétence individuelle.
Elles viennent de valeurs par défaut que personne n'a remises en question, et de pratiques
laissées à l'appréciation de chaque équipe.

.. pull-quote::

   Une bonne plateforme rend les bonnes pratiques automatiques, et les erreurs difficiles
   à commettre.

C'est le rôle d'une plateforme bien conçue : des modèles qui intègrent les bons réglages,
des politiques qui refusent les configurations dangereuses, et des contrôles avant la
production. Bâtir cette plateforme, capable d'atteindre des niveaux de service élevés avec
des ressources modestes, c'est l'objet de `The Art of Kubernetes </>`__. Et pour l'aborder
du bon côté, pensez-la
`comme un produit <{filename}platform-engineering-kubernetes.rst>`__.
