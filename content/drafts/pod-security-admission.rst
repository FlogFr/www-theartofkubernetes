De PodSecurityPolicy à Pod Security Admission : retour d'expérience
###################################################################

:lang: fr
:date: 2027-02-09
:modified: 2027-02-09
:slug: pod-security-admission
:category: Kubernetes
:tags: kubernetes, pod security admission, pod security standards, podsecuritypolicy, sécurité, migration, kyverno, gatekeeper
:authors: Florian Grignon
:seo_title: Pod Security Admission : migrer depuis PodSecurityPolicy
:description: PodSecurityPolicy a disparu de Kubernetes. Comment migrer vers Pod Security Admission dans une grande organisation, et ce que PSA ne fait pas.
:summary: Le remplacement de PodSecurityPolicy par Pod Security Admission semblait simple sur le papier. Dans une grande organisation, la difficulté n'est pas technique : inventaire, propriétaires, dérogations. La méthode, les pièges, et comment combler ce que PSA ne fait pas.
:logo: logo-operator.webp

.. Draft of the edition 2 series, waiting for the author's review. Brief:
   claude/docs/edition-2-articles.md (article 3). Replace the illustration when the
   illustrator's one is ready. Link to add when it is published: article 8
   (upgrades) in the conclusion.

.. TODO(author): this article is announced as a field story. Add your context in
   the introduction and in "La méthode" (anonymised: kind and size of the company,
   number of clusters and teams, duration, what blocked, what you would do
   differently). Everything below is method, no invented anecdote.

Supprimer une API de sécurité dans un grand groupe : sur le papier, c'est une ligne dans
les notes de version. En pratique, le remplacement de PodSecurityPolicy (PSP) par Pod
Security Admission (PSA) a été l'une des migrations les plus délicates de Kubernetes pour
les grandes organisations. Pas pour des raisons techniques : parce qu'elle oblige à savoir
précisément ce que font des centaines de charges de travail, et qui en est responsable.

Voici ce qu'il faut comprendre de ce changement, la méthode qui fonctionne, et comment
combler ce que Pod Security Admission ne fait pas. Ces leçons valent bien au-delà de PSP :
la prochaine API retirée vous posera les mêmes questions.

Pourquoi PodSecurityPolicy a disparu
====================================

PodSecurityPolicy permettait de définir ce qu'un Pod avait le droit de faire : s'exécuter
en root, utiliser le réseau de l'hôte, monter des répertoires du nœud, obtenir des
privilèges. Puissante, elle était aussi difficile à utiliser correctement : une politique
s'appliquait selon les droits de l'utilisateur ou du compte de service qui créait le Pod,
et il était facile d'accorder plus de droits que prévu sans s'en rendre compte.

Le projet Kubernetes a
`annoncé sa dépréciation <https://kubernetes.io/blog/2021/04/06/podsecuritypolicy-deprecation-past-present-and-future/>`__
avec la version 1.21, puis l'a
`supprimée dans la version 1.25 <https://kubernetes.io/blog/2022/08/23/podsecuritypolicy-the-historical-context/>`__,
en août 2022. Son remplaçant, Pod Security Admission, est stable depuis cette même
version.

Ce que fait Pod Security Admission
==================================

`Pod Security Admission <https://kubernetes.io/docs/concepts/security/pod-security-admission/>`__
applique les
`Pod Security Standards <https://kubernetes.io/docs/concepts/security/pod-security-standards/>`__,
trois niveaux de sécurité définis par le projet :

- **privileged** : aucune restriction, pour les composants système qui en ont besoin ;
- **baseline** : bloque les élévations de privilèges connues (conteneurs privilégiés,
  réseau ou répertoires de l'hôte…), tout en restant compatible avec la plupart des
  applications ;
- **restricted** : applique les bonnes pratiques de durcissement (exécution sans root,
  capacités Linux retirées, profil seccomp…).

Le niveau se choisit **par namespace**, avec des labels, et pour trois modes :

- ``enforce`` : un Pod qui ne respecte pas le niveau est refusé ;
- ``audit`` : la violation est enregistrée dans le journal d'audit, le Pod est accepté ;
- ``warn`` : l'utilisateur reçoit un avertissement, le Pod est accepté.

.. code-block:: yaml

   apiVersion: v1
   kind: Namespace
   metadata:
     name: boutique
     labels:
       pod-security.kubernetes.io/enforce: baseline
       pod-security.kubernetes.io/enforce-version: v1.36
       pod-security.kubernetes.io/warn: restricted
       pod-security.kubernetes.io/audit: restricted

Ce namespace refuse tout Pod qui ne respecte pas le niveau *baseline*, et signale ceux qui
ne respectent pas encore le niveau *restricted* : c'est une bonne manière de durcir
progressivement.

Ce que Pod Security Admission ne fait pas
=========================================

C'est ici que la migration se complique. PSA est volontairement plus simple que PSP, et le
`guide de migration officiel <https://kubernetes.io/docs/tasks/configure-pod-container/migrate-from-psp/>`__
liste ce qui disparaît :

- **pas de valeurs par défaut** : PSP pouvait modifier les Pods à leur création, par
  exemple pour fixer l'utilisateur d'exécution. PSA se contente de valider. Les
  applications qui comptaient sur ces valeurs implicites doivent désormais les déclarer
  elles-mêmes ;
- **pas de règles sur mesure** : trois niveaux, pas un de plus. Interdire un registre
  d'images ou un type de volume précis demande un autre outil ;
- **pas de granularité plus fine que le namespace** : impossible d'accorder un niveau
  différent à un compte de service particulier. Les seules dérogations possibles (par
  utilisateur, par *RuntimeClass* ou par namespace) se configurent globalement, dans la
  configuration du contrôleur d'admission.

Deux pièges supplémentaires attendent les équipes. D'abord, le mode ``enforce`` s'applique
aux Pods, pas aux Deployments : un Deployment non conforme est accepté, puis ses Pods sont
refusés, et l'erreur n'apparaît que dans les événements de son ReplicaSet. Ensuite, le
niveau étant porté par un label, **quiconque peut modifier un namespace peut abaisser son
niveau de sécurité**. Vérifiez qui détient ce droit avant de commencer.

.. pull-quote::

   Pod Security Admission ne remplace pas PodSecurityPolicy un pour un. La migration vous
   oblige à rendre explicite tout ce que PSP faisait en silence.

La méthode dans une grande organisation
=======================================

1. Faire l'inventaire
---------------------

Avant de toucher à quoi que ce soit, il faut savoir quelles politiques existent, à quels
comptes elles s'appliquent, quels Pods utilisent des fonctions privilégiées, et surtout
**à quelle équipe appartient chaque charge de travail**. Sans propriétaire identifié,
aucune correction n'aboutit.

2. Mesurer sans rien casser
---------------------------

Kubernetes permet de tester un niveau sur un namespace sans l'appliquer. Cette commande
renvoie un avertissement pour chaque Pod existant qui serait refusé :

.. code-block:: bash

   kubectl label --dry-run=server --overwrite ns boutique \
     pod-security.kubernetes.io/enforce=baseline

Pour les charges de travail qui ne tournent pas en permanence (tâches planifiées,
déploiements occasionnels), activez les modes ``warn`` et ``audit`` sur tous les
namespaces, et laissez-les tourner plusieurs semaines. Le journal d'audit vous donnera la
liste réelle des violations.

3. Donner aux équipes de quoi corriger
--------------------------------------

Les équipes applicatives ne sont pas expertes en sécurité des Pods. Donnez-leur la liste
de leurs violations, une échéance, et des exemples prêts à copier : exécution sans root,
``allowPrivilegeEscalation: false``, capacités retirées, profil seccomp
``RuntimeDefault``. Intégrez ces valeurs dans vos modèles de charts Helm : la correction
se propage alors à toutes les applications qui les utilisent.

4. Traiter les dérogations comme des dettes
-------------------------------------------

Certains composants ont réellement besoin de privilèges : réseau du cluster, pilotes de
stockage, agents de supervision. Isolez-les dans des namespaces dédiés au niveau
*privileged*, documentez la raison de chaque dérogation, et revoyez-les régulièrement.
Une dérogation sans date de révision devient permanente.

5. Appliquer namespace par namespace
------------------------------------

Passez en mode ``enforce`` progressivement, en commençant par les namespaces déjà
conformes. Fixez la version de la politique appliquée avec le label ``enforce-version`` :
le niveau *restricted* évolue avec Kubernetes, et une mise à jour du cluster ne doit pas
se traduire par des Pods refusés du jour au lendemain. Laissez ``warn`` sur la dernière
version pour voir venir les changements.

6. Vérifier avant la production
-------------------------------

Ajoutez un contrôle dans votre intégration continue (CI) : un manifeste refusé en
production aurait dû l'être dès la revue de code. Un ``kubectl apply --dry-run=server``
sur un cluster de test suffit à attraper la plupart des erreurs.

Combler les manques : Kyverno, Gatekeeper ou les politiques natives
===================================================================

Pod Security Admission couvre le socle. Pour le reste (valeurs par défaut, règles
propres à votre organisation), trois approches existent :

- `Kyverno <https://kyverno.io/>`__ et
  `OPA Gatekeeper <https://open-policy-agent.github.io/gatekeeper/>`__, deux projets de la
  CNCF qui ajoutent des politiques de validation et de mutation, avec un écosystème de
  règles prêtes à l'emploi ;
- les politiques d'admission natives de Kubernetes, écrites en CEL :
  `ValidatingAdmissionPolicy <https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/>`__,
  stable depuis la version 1.30, et MutatingAdmissionPolicy, stable depuis la version 1.36.
  Elles ne demandent aucun composant supplémentaire dans le cluster.

Mon conseil : commencez par les politiques natives. Chaque outil que vous ajoutez à votre
cluster doit être maintenu et compris, comme je l'explique à propos des
`Operators Kubernetes <{filename}operator-or-not-operator.rst>`__. N'ajoutez Kyverno ou
Gatekeeper que si vos besoins dépassent ce que CEL permet d'exprimer simplement.

Ce que j'en retiens
===================

.. TODO(author): your own conclusions from the migration. The paragraphs below are
   general lessons; adapt or replace them.

Entre l'annonce de la dépréciation et la suppression de PodSecurityPolicy, les équipes
disposaient de plus d'un an. Pour une grande organisation, ce n'est pas long : il faut
inventorier, convaincre, corriger, puis appliquer, au rythme de dizaines d'équipes qui ont
leurs propres priorités. La leçon est simple : **activez les modes d'observation dès
l'annonce d'un changement**, pas à quelques semaines de l'échéance.

La même histoire s'est répétée en 2026 avec le
`retrait d'ingress-nginx <{filename}ingress-nginx-vers-gateway-api.rst>`__ : un composant
que tout le monde utilisait, une échéance connue à l'avance, et des organisations prises
de court.

.. pull-quote::

   La sécurité d'un cluster ne tient pas à un outil, mais à une méthode et à des
   responsabilités claires.

C'est l'approche que je défends dans `The Art of Kubernetes </>`__ : une méthode et des
outils compatibles avec Kubernetes pour renforcer la sécurité de vos clusters, au sein
d'une plateforme pensée pour durer.
