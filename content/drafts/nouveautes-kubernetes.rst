Nouveautés Kubernetes : ce qui a changé depuis la première édition
##################################################################

:lang: fr
:date: 2027-02-23
:modified: 2027-02-23
:slug: nouveautes-kubernetes
:category: Kubernetes
:tags: kubernetes, nouveautés kubernetes, kubernetes 1.38, sidecar, dra, gateway api, cgroup v2, mise à jour
:authors: Florian Grignon
:seo_title: Nouveautés Kubernetes : ce qui a changé en deux ans
:description: Sidecars, redimensionnement des Pods à chaud, user namespaces, retrait d'ingress-nginx : les nouveautés de Kubernetes et ce qu'elles changent pour vous.
:summary: De la version 1.33 à la version 1.38, Kubernetes a stabilisé des fonctionnalités attendues depuis des années, et retiré des composants que tout le monde utilisait. Ce qui a changé, ce qui a disparu, et ce que cela change pour votre plateforme.
:logo: logo-kubernetes.webp

.. Draft of the edition 2 series (launch article), waiting for the author's review.
   Brief: claude/docs/edition-2-articles.md (article 4). Publish it on the release day
   of edition 2 (J): the date above is provisional. Replace the illustration when the
   illustrator's one is ready.

.. TODO(author): confirm the publication date of the first edition. This draft
   assumes it came out around Kubernetes 1.32 (end of 2024), so it covers v1.33 to
   v1.38. Adjust the versions if needed.

Depuis la première édition de The Art of Kubernetes, Kubernetes a publié six versions, de
la 1.33 à la 1.38. Des fonctionnalités attendues depuis des années sont devenues stables,
et des composants que presque tout le monde utilisait ont été retirés. Pour une plateforme
Kubernetes, ces deux années ont été denses.

Voici ce qui a changé, ce qui a disparu, et surtout ce que cela change pour vous. C'est
aussi la raison d'être de la deuxième édition du livre.

Ce qui est devenu stable
========================

Les conteneurs sidecar
----------------------

Stables depuis la version 1.33, les conteneurs *sidecar* natifs règlent un problème ancien.
Un agent de journalisation, un proxy de service mesh ou un outil de synchronisation tourne
désormais comme un conteneur d'initialisation qui reste actif : il démarre avant
l'application, s'arrête après elle, et ne bloque plus la fin d'un Job. Les contournements
maison peuvent disparaître.

Le redimensionnement des Pods sans redémarrage
----------------------------------------------

Depuis la version 1.35, on peut modifier les ressources CPU et mémoire d'un Pod en cours
d'exécution, sans le redémarrer. La version 1.38 a étendu cette possibilité aux ressources
définies au niveau du Pod entier. C'est une avancée concrète pour ajuster les ressources au
plus près de la consommation réelle, par exemple pour donner plus de CPU au démarrage d'une
application Java puis le reprendre ensuite.

Dynamic Resource Allocation
---------------------------

Le cœur de *Dynamic Resource Allocation* (DRA) est stable depuis la version 1.34, et de
nouvelles briques l'ont rejoint à chaque version suivante. DRA permet de demander des
équipements spécialisés, comme des GPU, avec la même finesse que des volumes de stockage :
par type, par caractéristique, voire par fraction d'équipement.

Une isolation renforcée
-----------------------

Les *user namespaces*, stables depuis la version 1.36, permettent à un processus d'être
root dans son conteneur sans l'être sur le nœud. Une évasion de conteneur devient ainsi
beaucoup moins grave. La même version a stabilisé l'autorisation fine de l'API du kubelet,
et la version 1.37 les certificats de Pod, qui donnent à chaque charge de travail une
identité propre.

Des politiques d'admission natives
----------------------------------

Les politiques de mutation écrites en CEL, *MutatingAdmissionPolicy*, sont stables depuis
la version 1.36. Avec les politiques de validation, stables depuis la version 1.30, une
grande partie des règles qui demandaient un *webhook* ou un outil tiers s'écrivent
désormais directement dans Kubernetes. J'y reviens dans l'article sur
`Pod Security Admission <{filename}pod-security-admission.rst>`__.

Ce qui a été retiré, ou est en passe de l'être
==============================================

Les versions récentes suppriment peu d'API. Ce sont désormais les composants autour de
Kubernetes qui imposent des migrations, et elles ne figurent pas toujours en tête des
notes de version :

- **ingress-nginx**, le contrôleur Ingress le plus répandu, a été retiré le 24 mars 2026.
  Il ne reçoit plus aucun correctif de sécurité. J'explique
  `pourquoi et comment migrer vers Gateway API <{filename}ingress-nginx-vers-gateway-api.rst>`__ ;
- **cgroup v1** : depuis la version 1.35, le kubelet refuse par défaut de démarrer sur un
  nœud qui utilise encore cgroup v1. Un réglage permet de repousser l'échéance, pas de
  l'éviter : le support sera supprimé ;
- **containerd 1.x** : la version 1.35 est la dernière à le prendre en charge. Il faut
  passer à containerd 2 avant de mettre à jour au-delà ;
- **le mode ipvs de kube-proxy** est déprécié depuis la version 1.35 ;
- **kube-dns** est déprécié depuis la version 1.37, au profit de CoreDNS ;
- **l'API Endpoints** est dépréciée depuis la version 1.33, au profit des EndpointSlices ;
- **le champ externalIPs des Services** est déprécié depuis la version 1.36, avec une
  suppression prévue en version 1.43.

.. pull-quote::

   Les mises à jour de Kubernetes cassent de moins en moins d'API, et de plus en plus de
   choses autour : système d'exploitation des nœuds, runtime de conteneurs, contrôleurs.

Ce que cela change pour votre plateforme
========================================

**Les mises à jour concernent toute la pile.** Passer à cgroup v2 ou à containerd 2, c'est
mettre à jour le système d'exploitation de vos nœuds et parfois leurs images. Remplacer
ingress-nginx, c'est revoir l'exposition de toutes vos applications. La mise à jour d'un
cluster n'est plus seulement celle de son plan de contrôle.

**Des contournements peuvent disparaître.** Sidecars natifs, redimensionnement à chaud,
politiques natives : chacune de ces fonctionnalités remplace des scripts, des *webhooks*
ou des outils que vous maintenez peut-être encore. Moins de composants, c'est moins de
choses à mettre à jour.

**La sécurité par défaut progresse**, à condition de l'activer : user namespaces,
identité des charges de travail, politiques natives. Rien de tout cela ne s'applique à vos
applications si votre plateforme ne le propose pas.

**La question n'est plus de savoir si Kubernetes vous convient, mais comment vous
l'exploitez.** Si vous hésitez encore, lisez d'abord
`pourquoi vous n'avez peut-être pas besoin de Kubernetes <{filename}avez-vous-besoin-de-kubernetes.rst>`__.

.. TODO(author): section about edition 2, to write once its contents are known
   (new or rewritten chapters, new interviews). Never announce content that is not
   in the book. Suggested heading and shape:

   Ce qui est nouveau dans la deuxième édition
   ===========================================

   One paragraph on why a new edition, then a short list of what changed in the book,
   each item linked to the matching article of the series when there is one.

Par où commencer
================

Selon votre situation :

- vous exploitez ingress-nginx : commencez par
  `la migration vers Gateway API <{filename}ingress-nginx-vers-gateway-api.rst>`__, c'est
  le sujet le plus urgent ;
- vous préparez une mise à jour : vérifiez vos nœuds (cgroup v2, containerd 2) avant toute
  chose ;
- vous découvrez Kubernetes : lisez
  `ce qu'est Kubernetes et comment il fonctionne <{filename}what-is-kubernetes.rst>`__.

Et pour prendre du recul sur l'ensemble, la deuxième édition de
`The Art of Kubernetes </>`__ vous aide à comprendre Kubernetes et son écosystème, puis à
bâtir une plateforme sur mesure capable d'atteindre des niveaux de service élevés avec des
ressources modestes.

.. TODO(author): check each version number against the release announcements
   before publishing (sources listed in claude/docs/edition-2-articles.md).
