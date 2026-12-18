Fin d'ingress-nginx : pourquoi et comment migrer vers Gateway API
#################################################################

:lang: fr
:date: 2027-01-12
:modified: 2027-01-12
:slug: ingress-nginx-vers-gateway-api
:category: Kubernetes
:tags: kubernetes, gateway api, ingress, ingress-nginx, migration, réseau, sécurité, platform engineering
:authors: Florian Grignon
:seo_title: Migrer d'ingress-nginx vers Gateway API sur Kubernetes
:description: ingress-nginx ne reçoit plus de correctifs de sécurité depuis mars 2026. Pourquoi passer à Gateway API sur Kubernetes, et comment migrer sans panne.
:summary: Depuis mars 2026, ingress-nginx, le contrôleur Ingress le plus répandu de Kubernetes, ne reçoit plus aucun correctif de sécurité. Plutôt que de lui chercher un remplaçant à l'identique, profitez-en pour adopter Gateway API : pourquoi, comment, et les pièges à éviter.
:logo: logo-kubernetes.webp

.. Draft of the edition 2 series, waiting for the author's review. Brief, sources
   and publication schedule: claude/docs/edition-2-articles.md. Replace the
   illustration (:logo:) when the illustrator's one is ready.

Le 24 mars 2026, le projet Kubernetes a retiré ingress-nginx, le contrôleur Ingress
utilisé par environ la moitié des environnements cloud native. Depuis,
il ne reçoit plus aucune mise à jour : ni nouvelle version, ni correction de bug, ni
correctif de sécurité. Le piège, c'est que rien ne casse : vos Ingress continuent de
fonctionner, et vous pourriez ne découvrir le problème qu'à la prochaine faille.

Si vos clusters l'utilisent encore, la migration n'est plus une option. Mais plutôt que de
lui chercher un remplaçant à l'identique, je vous recommande d'en profiter pour adopter
Gateway API, le successeur d'Ingress. Voici pourquoi, et comment migrer sans provoquer de
panne.

Ce qui s'est passé : la fin d'ingress-nginx
===========================================

Pour exposer une application hors du cluster, Kubernetes propose depuis ses débuts l'objet
Ingress, qui décrit comment router le trafic HTTP vers les
`Services de vos applications <{filename}what-is-kubernetes.rst>`__. Un contrôleur Ingress
traduit ensuite ces objets en configuration pour un proxy. Ingress-nginx est né très tôt
dans l'histoire du projet, comme implémentation d'exemple de cette API. Sa souplesse, sa
richesse fonctionnelle et son indépendance vis-à-vis des fournisseurs de cloud en ont fait
l'un des contrôleurs les plus déployés, y compris dans de nombreuses offres Kubernetes
managées.

Cette souplesse a fini par se retourner contre lui. En novembre 2025, le SIG Network et le
Security Response Committee de Kubernetes ont
`annoncé son retrait <https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/>`__
pour mars 2026, pour deux raisons :

- **un manque chronique de mainteneurs** : pendant des années, une ou deux personnes
  seulement l'ont développé, sur leur temps libre, le soir et le week-end ;
- **une dette technique devenue un risque de sécurité** : des options autrefois jugées
  pratiques, comme les annotations *snippets* qui injectent des directives NGINX
  arbitraires, sont aujourd'hui considérées comme de sérieuses failles. Selon les mots du
  projet, la flexibilité d'hier est devenue une dette technique insurmontable.

Le remplaçant que préparaient ses mainteneurs, InGate, n'a jamais atteint la maturité
nécessaire et a lui aussi été abandonné. En janvier 2026, le Steering Committee et le
Security Response Committee ont publié une
`déclaration commune <https://kubernetes.io/blog/2026/01/29/ingress-nginx-statement/>`__
d'une rare fermeté : rester sur ingress-nginx après son retrait, c'est laisser ses
utilisateurs exposés aux attaques.

Un an plus tôt, IngressNightmare avait donné l'alerte
-----------------------------------------------------

En mars 2025, des chercheurs de Wiz ont révélé une série de vulnérabilités surnommée
*IngressNightmare*. La plus grave,
`CVE-2025-1974 <https://kubernetes.io/blog/2025/03/24/ingress-nginx-cve-2025-1974/>`__,
notée 9,8 sur 10, permettait à n'importe quel composant ayant accès au réseau des Pods de
prendre le contrôle du cluster, sans aucun identifiant. Une des raisons de cette gravité :
par défaut, ingress-nginx peut lire tous les Secrets du cluster. Des correctifs avaient été
publiés le jour même. La prochaine faille de ce type n'en aura plus.

Ingress n'est pas déprécié, ingress-nginx est retiré
----------------------------------------------------

Deux confusions circulent. D'abord, c'est le **contrôleur** ingress-nginx qui est retiré,
pas l'**API** Ingress. Celle-ci est
`figée <https://kubernetes.io/docs/concepts/services-networking/ingress/>`__ : elle reste
disponible et le projet n'a pas prévu de la supprimer, mais elle n'évoluera plus. Le projet
Kubernetes recommande d'utiliser Gateway API à sa place.

Ensuite, ingress-nginx, maintenu par la communauté Kubernetes, n'a rien à voir avec NGINX
Ingress Controller, le contrôleur publié par F5. Les deux s'appuient sur NGINX, mais ce
sont deux projets distincts : seul le premier est retiré.

Êtes-vous concerné ?
--------------------

Avec des droits d'administrateur du cluster, la commande suivante, proposée par le projet,
suffit dans la plupart des cas :

.. code-block:: bash

   kubectl get pods --all-namespaces --selector app.kubernetes.io/name=ingress-nginx

Si elle renvoie des Pods, une partie de votre trafic passe par un composant qui ne sera
plus jamais corrigé.

Pourquoi Gateway API plutôt qu'un autre contrôleur Ingress
==========================================================

Face à ce retrait, deux options s'offrent à vous : remplacer ingress-nginx par un autre
contrôleur Ingress (Traefik, HAProxy, NGINX Ingress Controller de F5…), ou passer à
Gateway API.

Changer de contrôleur Ingress semble plus rapide. C'est rarement le cas : avec Ingress, les
fonctionnalités avancées passent par des annotations propres à chaque contrôleur. Les vôtres
sont écrites pour ingress-nginx, et il faudra les réécrire de toute façon. Le projet
Kubernetes le dit lui-même : aucune alternative n'est un remplacement direct.

.. pull-quote::

   Changer de contrôleur Ingress, c'est réécrire vos annotations pour arriver sur une API
   figée. Tant qu'à migrer, migrez une seule fois.

Je ne vois que deux bonnes raisons de rester sur Ingress : un délai trop court pour une
vraie migration, ou un outil indispensable qui ne sait pas encore produire autre chose que
des Ingress. Dans les autres cas, Gateway API apporte bien plus qu'une mise en conformité.

Des rôles séparés, comme dans une plateforme
--------------------------------------------

Avec Ingress, un seul objet décrit tout : le nom de domaine, le certificat TLS, les chemins
et les services. Une équipe qui a le droit de créer un Ingress peut donc déclarer
n'importe quel nom de domaine, et les réglages fins passent par des annotations que seul le
contrôleur comprend.

Gateway API découpe cette responsabilité selon
`les rôles d'une organisation <https://kubernetes.io/docs/concepts/services-networking/gateway/>`__ :

- la **GatewayClass** désigne l'implémentation utilisée ; elle relève du fournisseur
  d'infrastructure ;
- la **Gateway** décrit le point d'entrée : adresses, ports, protocoles, certificats, et
  namespaces autorisés à s'y rattacher. Elle appartient à l'équipe plateforme ;
- les **routes** (HTTPRoute, GRPCRoute) décrivent le routage vers les services. Elles
  appartiennent aux équipes applicatives, dans leurs propres namespaces.

La Gateway choisit les routes qu'elle accepte, et chaque route désigne la Gateway à
laquelle elle se rattache : la confiance est explicite dans les deux sens. Les équipes
applicatives gagnent en autonomie sans recevoir les clés de l'infrastructure.

On retrouve la logique d'une plateforme (*Platform as a Service*) : les outils et services
de l'infrastructure sont organisés pour que les équipes applicatives les consomment en
autonomie, dans un cadre défini par l'équipe plateforme. C'est l'approche que je défends
dans `The Art of Kubernetes </>`__.

Des fonctionnalités standard plutôt que des annotations
-------------------------------------------------------

Ce qu'Ingress ne permettait qu'avec des annotations fait partie de la spécification de
Gateway API : routage selon les en-têtes ou les paramètres de requête, répartition pondérée
du trafic entre plusieurs versions d'un service (pour un déploiement *canary*),
redirections, réécriture d'URL, modification d'en-têtes, délais d'expiration. Gateway API
gère aussi gRPC nativement, avec GRPCRoute.

Ces fonctionnalités sont décrites de la même façon quelle que soit l'implémentation, et des
tests de conformance vérifient qu'elles se comportent comme prévu. Votre configuration n'est
plus prisonnière de votre contrôleur.

Une API qui continue d'évoluer
------------------------------

Ingress est figé ; Gateway API, lui, progresse à chaque version. La version 1.5, publiée en
février 2026, a par exemple stabilisé les ListenerSets, qui facilitent la gestion des
certificats TLS par les équipes applicatives, ainsi que le filtre CORS. L'écosystème a
suivi : Envoy Gateway, Istio, Cilium, Traefik, Kong, NGINX Gateway Fabric ou kgateway
implémentent Gateway API, tout comme les load balancers des principaux fournisseurs de
cloud. La liste complète est tenue à jour sur
`le site du projet <https://gateway-api.sigs.k8s.io/implementations/>`__.

Ce que Gateway API ne règle pas
-------------------------------

Gateway API n'a rien de magique, et il serait malhonnête de le présenter ainsi :

- **plus d'objets** : là où un Ingress suffisait, il faut une Gateway et des routes. C'est le
  prix de la séparation des rôles ;
- **des CRD à gérer** : Gateway API n'est pas intégré à Kubernetes. C'est une extension,
  installée sous forme de *Custom Resource Definitions*, qu'il faut mettre à jour comme tout
  composant de la plateforme ;
- **un support inégal des fonctionnalités avancées** : certaines sont optionnelles, d'autres,
  comme les expressions régulières, dépendent de l'implémentation. Vérifiez ce que la vôtre
  supporte réellement ;
- **des comportements non standardisés**, comme la normalisation des URL, qui varient d'une
  implémentation à l'autre.

Autrement dit, le choix de l'implémentation compte autant que celui de l'API.

Ingress et Gateway API côte à côte
==================================

Prenons une application exposée en HTTPS sur ``boutique.example.com``, dont le chemin
``/api`` est servi par le Service ``api``. Avec ingress-nginx, un seul Ingress suffit :

.. code-block:: yaml

   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: boutique
     namespace: boutique
   spec:
     ingressClassName: nginx
     tls:
     - hosts:
       - boutique.example.com
       secretName: boutique-tls
     rules:
     - host: boutique.example.com
       http:
         paths:
         - path: /api
           pathType: Prefix
           backend:
             service:
               name: api
               port:
                 number: 8080

Ce manifeste cache un comportement implicite : parce que la section ``tls`` est présente,
ingress-nginx redirige automatiquement le trafic HTTP vers HTTPS. Avec Gateway API, rien
n'est implicite.

L'équipe plateforme déclare la Gateway dans son propre namespace. Elle y gère le
certificat, et n'autorise que le namespace ``boutique`` à publier des routes pour ce nom de
domaine :

.. code-block:: yaml

   apiVersion: gateway.networking.k8s.io/v1
   kind: Gateway
   metadata:
     name: public
     namespace: plateforme
   spec:
     gatewayClassName: ma-classe  # selon l'implémentation
     listeners:
     - name: https-boutique
       protocol: HTTPS
       port: 443
       hostname: boutique.example.com
       tls:
         mode: Terminate
         certificateRefs:
         - name: boutique-tls
       allowedRoutes:
         namespaces:
           from: Selector
           selector:
             matchLabels:
               kubernetes.io/metadata.name: boutique
     - name: http
       protocol: HTTP
       port: 80
       allowedRoutes:
         namespaces:
           from: Same

Elle ajoute la redirection de HTTP vers HTTPS, valable pour tous les noms de domaine :

.. code-block:: yaml

   apiVersion: gateway.networking.k8s.io/v1
   kind: HTTPRoute
   metadata:
     name: redirection-https
     namespace: plateforme
   spec:
     parentRefs:
     - name: public
       sectionName: http
     rules:
     - filters:
       - type: RequestRedirect
         requestRedirect:
           scheme: https
           statusCode: 301

L'équipe applicative, elle, ne déclare que son routage, dans son namespace. Au passage,
elle envoie 10 % du trafic vers la nouvelle version de son API, sans aucune annotation :

.. code-block:: yaml

   apiVersion: gateway.networking.k8s.io/v1
   kind: HTTPRoute
   metadata:
     name: boutique
     namespace: boutique
   spec:
     parentRefs:
     - name: public
       namespace: plateforme
       sectionName: https-boutique
     hostnames:
     - boutique.example.com
     rules:
     - matches:
       - path:
           type: PathPrefix
           value: /api
       backendRefs:
       - name: api
         port: 8080
         weight: 90
       - name: api-v2
         port: 8080
         weight: 10

Il y a plus d'objets, mais chacun a un propriétaire clair : l'équipe plateforme contrôle
qui peut publier quoi, et l'équipe applicative fait évoluer son routage sans ticket ni
annotation propre à un contrôleur.

Migrer sans panne, étape par étape
==================================

1. Faire l'inventaire
---------------------

Listez vos Ingress, et surtout les annotations qu'ils utilisent. Cette commande compte les
annotations d'ingress-nginx sur tout le cluster :

.. code-block:: bash

   kubectl get ingress --all-namespaces -o json \
     | jq -r '.items[].metadata.annotations // {} | keys[]' \
     | grep '^nginx.ingress.kubernetes.io/' | sort | uniq -c | sort -rn

N'oubliez pas la configuration globale du contrôleur, dans sa ConfigMap. Repérez en priorité
les annotations *snippets* (``configuration-snippet``, ``server-snippet``) : elles injectent
du code NGINX arbitraire et n'ont pas d'équivalent dans Gateway API. Il faudra comprendre ce
que fait chacune avant de la remplacer.

2. Choisir une implémentation
-----------------------------

Ne choisissez pas seulement sur une liste de fonctionnalités. Regardez :

- les fonctionnalités dont vous avez réellement besoin, à comparer aux résultats de
  conformance de chaque implémentation ;
- ce que vous exploitez déjà : si vous utilisez Istio ou Cilium, ils implémentent
  Gateway API ;
- les compétences de votre équipe, par exemple sur Envoy ou sur NGINX ;
- **la santé du projet** : nombre de mainteneurs, gouvernance, entreprises qui le
  financent. Le retrait d'ingress-nginx le rappelle : un composant utilisé par la moitié de
  l'écosystème peut disparaître faute de mainteneurs.

Comme pour les `Operators Kubernetes <{filename}operator-or-not-operator.rst>`__, chaque
composant que vous ajoutez à votre cluster doit être maintenu, mis à jour et compris par
votre équipe. Plus il est critique, plus ce critère pèse.

3. Traduire avec ingress2gateway
--------------------------------

Le projet Kubernetes publie
`ingress2gateway <https://github.com/kubernetes-sigs/ingress2gateway>`__, dont la
`version 1.0 <https://kubernetes.io/blog/2026/03/20/ingress2gateway-1-0-release/>`__,
sortie en mars 2026, prend en charge plus de 30 annotations courantes d'ingress-nginx. Il
lit vos manifestes ou directement votre cluster, et produit les Gateway et HTTPRoute
correspondantes :

.. code-block:: bash

   ingress2gateway print --providers=ingress-nginx --all-namespaces > gwapi.yaml

Surtout, il signale ce qu'il n'a pas pu traduire et ce qu'il faut vérifier à la main. C'est
un assistant, pas un convertisseur automatique : relisez sa sortie et ses avertissements
avant d'appliquer quoi que ce soit.

4. Débusquer les comportements implicites d'ingress-nginx
---------------------------------------------------------

C'est l'étape la plus sous-estimée. Ingress-nginx applique des comportements par défaut dont
vos applications dépendent peut-être sans que vous le sachiez, et une traduction correcte en
apparence peut alors provoquer des erreurs 404. Le blog de Kubernetes en
`détaille plusieurs <https://kubernetes.io/blog/2026/02/27/ingress-nginx-before-you-migrate/>`__ :

- avec l'annotation ``use-regex``, les expressions régulières sont des correspondances de
  préfixe, insensibles à la casse, alors que la plupart des implémentations de Gateway API
  font des correspondances complètes et sensibles à la casse ;
- cette annotation s'applique à tous les chemins d'un même nom de domaine, y compris ceux
  déclarés dans d'autres Ingress ;
- l'annotation ``rewrite-target`` active implicitement les expressions régulières ;
- une requête vers ``/chemin`` est redirigée vers ``/chemin/`` lorsque seul ce dernier est
  déclaré ;
- les URL sont normalisées (``//``, ``./``, ``../``) avant le routage ;
- le trafic HTTP est redirigé vers HTTPS dès qu'un Ingress déclare du TLS.

Pour chacun de ces comportements, décidez consciemment s'il faut le reproduire, ou profiter
de la migration pour l'abandonner.

5. Faire cohabiter, puis basculer progressivement
-------------------------------------------------

Déployez la nouvelle implémentation à côté d'ingress-nginx : elle obtient sa propre adresse,
et rien ne change pour vos utilisateurs. Testez chaque nom de domaine en envoyant des
requêtes directement à la nouvelle adresse, par exemple avec ``curl --resolve``. Baissez la
durée de vie (TTL) de vos enregistrements DNS, puis basculez les noms de domaine un par un,
en commençant par les moins critiques. Gardez ingress-nginx en secours quelques jours, puis
supprimez-le, avec ses droits de lecture sur tous les Secrets du cluster.

6. Adapter l'outillage autour
-----------------------------

La migration ne s'arrête pas aux manifestes. Vérifiez que vos outils savent travailler avec
Gateway API : cert-manager pour les certificats, external-dns pour les enregistrements DNS,
vos tableaux de bord et vos alertes, qui surveillaient peut-être des métriques propres à
ingress-nginx. Pensez aussi à vos charts Helm : beaucoup génèrent encore des Ingress, et il
faudra les configurer pour produire des HTTPRoute, ou les compléter.

Ce que ce retrait nous apprend
==============================

Le retrait d'ingress-nginx dépasse la question du réseau. Un composant critique, utilisé par
environ la moitié des environnements cloud native, reposait sur une ou deux personnes
bénévoles. Combien d'autres briques de vos clusters sont dans la même situation ?

.. pull-quote::

   Un composant critique ne se choisit pas seulement sur ses fonctionnalités, mais aussi sur
   la capacité de son projet à durer.

Une plateforme Kubernetes solide n'est pas une collection d'outils à la mode. C'est un
ensemble restreint de composants choisis, compris et maintenus, organisés pour servir les
équipes. Comprendre les extensions qui forment votre distribution Kubernetes, et les
organiser en plateforme pour atteindre des niveaux de service élevés, c'est précisément
l'objet de `The Art of Kubernetes </>`__.
