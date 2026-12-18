# Edition 2 article series

The author is writing a second edition of the book. The site promotes it as a new
edition with a series of articles that make the target readers (CTOs, technical
decision makers, engineers interested in Kubernetes) react, come to the site and buy
the book. Agreed with the author on 2026-12-18.

Keep this file updated: status of each article, publication dates, answers to the open
questions. The summary table also lives in `content-roadmap.md`.

## Concept

- **Common thread: "what changed since the first edition".** Each article starts from a
  concrete change in Kubernetes or in the way it is used, adds the author's field
  experience, and leads to the book. Together they justify a new edition better than an
  announcement would.
- **Two kinds of articles**, both needed:
  - *search* articles answer a query people type in Google and bring traffic for years
    (migration guides, definitions, comparisons);
  - *opinion* articles take a clear position and spread on LinkedIn and through the
    newsletter; they reach CTOs, who rarely search for how-tos.
- **Book references.** Until the author describes what edition 2 contains, articles only
  use claims already in the site copy: platform built as a PaaS, Kubernetes
  distributions, a security method, the ecosystem, interviews with market players, "high
  service levels with modest resources" (`home_fr.html`). Never announce chapters or
  content of edition 2 that the author has not confirmed.
- **Drafts stay in `content/drafts/`** (`<slug>.rst`) until the author has reviewed them:
  the articles speak in his first person and must match his experience. Publishing =
  moving the file to `content/fr/`, setting `:date:`/`:modified:` to the publication day
  (the dates of articles 4 to 9 are provisional), building and checking.
- **Review markers.** Each draft opens with a comment (brief, illustration, links to add
  later) and holds `.. TODO(author):` comments where the author's story or a fact check
  is needed. Comments are not rendered, but read them all before publishing.
- **Links only point backwards.** A draft links only to articles published before it in
  the schedule (article 4 is never linked from 5 to 9, since J may come after them), so
  each one can be published without broken links. The top comment of a draft lists the
  links to add to it once later articles are out.
- **Illustrations.** Until the illustrator provides one per article, the drafts reuse
  the existing ones (`logo-kubernetes.webp`, `logo-operator.webp`,
  `logo-multicluster.webp`).

## Publication schedule

One article every two weeks, on Tuesday morning (B2B readers, LinkedIn reach). **J** is
the release day of edition 2, to be set by the author.

| # | Date | Working title | Slug | Kind | Status |
| - | ---- | ------------- | ---- | ---- | ------ |
| 1 | 2027-01-12 | Fin d'ingress-nginx : pourquoi et comment migrer vers Gateway API | `ingress-nginx-vers-gateway-api` | search | drafted, waiting for review |
| 2 | 2027-01-26 | Vous n'avez peut-être pas besoin de Kubernetes | `avez-vous-besoin-de-kubernetes` | opinion | drafted, to review (add field stories) |
| 3 | 2027-02-09 | De PodSecurityPolicy à Pod Security Admission : retour d'expérience | `pod-security-admission` | search + experience | drafted, needs the author's story |
| 4 | J | Nouveautés Kubernetes : ce qui a changé depuis la première édition | `nouveautes-kubernetes` | launch | drafted, needs edition 2 contents |
| 5 | J + 2 weeks | Platform engineering : votre plateforme Kubernetes est un produit | `platform-engineering-kubernetes` | opinion + search | drafted, to review |
| 6 | J + 4 weeks | Kubernetes et cloud souverain : des clusters portables face au Cloud Act | `kubernetes-cloud-souverain` | decision makers | drafted, facts to verify |
| 7 | J + 6 weeks | Le vrai coût de Kubernetes : ce que vous payez, ce que vous ne voyez pas | `cout-kubernetes` | decision makers | drafted, to review |
| 8 | J + 8 weeks | Mise à jour de Kubernetes : la méthode pour suivre trois versions par an | `mise-a-jour-kubernetes` | search + experience | drafted, to review (add field stories) |
| 9 | J + 10 weeks | Les erreurs Kubernetes que je vois en production | `erreurs-kubernetes-production` | opinion | drafted, needs the author's cases |

Rules:

- If J is after 2027-02-23 (or still unknown then), keep the two-week cadence: articles
  5, 6, 7… are published before J, in this order, and article 4 is published on J
  whatever its rank.
- Articles 1 to 3 do not depend on edition 2 and can go out earlier once reviewed.
- Slugs are proposals until publication; after publication they never change.
- Dropped by the author on 2026-12-18, do not propose again: leaving VMware for KubeVirt,
  AI/GPU workloads on Kubernetes, Cyber Resilience Act.

## Promotion

For every article:

- **Publication day**: a LinkedIn post from the author's profile with the hook given in
  the brief, three key takeaways and a link to the **article** (not to Amazon: the
  article page carries the buy button and the newsletter), ending with a question that
  invites comments. Answer comments during the first hours.
- **Newsletter**: the monthly email lists the month's articles and links to the book.
- **Communities**: share the search articles (1, 3, 8) where French-speaking Kubernetes
  users gather (meetups, Slack/Discord groups, Cloud Native Days France), as a resource,
  not an advert.
- **Internal links**: when an article is published, link to it from the earlier
  articles of the series that mention its topic (and update their `:modified:` only if
  the change is substantial).

Launch day (J), needs the author's decisions first (see open questions):

- article 4 published, linking to every published article of the series;
- the site announces the second edition (hero, `BOOKS`, JSON-LD `bookEdition`, cover if
  it changes, ASIN and price if they change), following `claude/rules/workflow.md`;
- dedicated newsletter email and LinkedIn announcement;
- ask readers of the first edition to leave an Amazon review of the new one;
- add one sentence about edition 2 to articles 1 to 3 once its contents are known.

## Open questions for the author

1. What is new in edition 2 (new or rewritten chapters, new interviews)? Each article
   should point to the part of the book that covers its topic.
2. Release date (J), and publication date of the first edition (article 4 compares
   Kubernetes "then and now").
3. Same Kindle product updated, or a new ASIN? Same price? Paperback? (commercial
   changes: the author decides, see `claude/rules/workflow.md`).
4. Illustrations: one 800×500 image per article from the illustrator? Until then the
   drafts reuse existing illustrations (article 1 uses `logo-kubernetes.webp`).
5. Field stories for articles 2, 3, 8 and 9 (anonymised: size of the company, number of
   clusters and teams, duration, what went wrong).

## Briefs

All nine articles are drafted in `content/drafts/<slug>.rst` (2026-12-18); built
together from `content/fr/`, they pass `make check` with 0 errors and render without
horizontal scroll at 390 px. Each brief gives what is needed to write the article. Headings of the outlines are in
French, as in the article. Facts marked *verify* must be checked against the primary
source before writing; `kubernetes.io` is not reachable from Claude's cloud sessions, its
sources are on GitHub (`kubernetes/website`, `content/en/`).

### 1. Fin d'ingress-nginx : pourquoi et comment migrer vers Gateway API

- **File**: `content/drafts/ingress-nginx-vers-gateway-api.rst`.
- **Main keyword**: gateway api (kubernetes). **Secondary**: ingress-nginx retrait /
  fin de support, migrer ingress vers gateway api, remplacer ingress-nginx, ingress2gateway.
- **Reader**: ops/SRE and platform teams running ingress-nginx; CTOs for the security
  risk.
- **Angle**: a forced migration is the opportunity to adopt Gateway API rather than
  another Ingress controller: annotations must be rewritten anyway, Ingress is frozen,
  Gateway API separates roles like a platform does. Honest about its costs.
- **Outline**: Ce qui s'est passé (IngressNightmare, Ingress n'est pas déprécié,
  êtes-vous concerné ?) / Pourquoi Gateway API plutôt qu'un autre contrôleur Ingress
  (rôles, fonctionnalités standard, API vivante, limites) / Ingress et Gateway API côte à
  côte / Migrer sans panne en 6 étapes / Ce que ce retrait nous apprend.
- **Facts (verified 2026-12-18)**: retirement announced 2025-11-11 by SIG Network and
  the Security Response Committee, effective 2026-03-24 (Kubernetes v1.36 release
  notes); no releases, bugfixes or security fixes afterwards, existing deployments keep
  working, repositories read-only; one or two maintainers for years; InGate abandoned;
  Steering + SRC statement of 2026-01-29: "about half of cloud native environments"
  (Datadog research), "none of the available alternatives are direct drop-in
  replacements"; CVE-2025-1974 (IngressNightmare, 2025-03-24, CVSS 9.8, found by Wiz,
  ingress-nginx reads all Secrets by default); Ingress API frozen, not deprecated, no
  plan to remove it; ingress-nginx is not F5's NGINX Ingress Controller; Gateway API
  1.5 (2026-02-27: ListenerSet and HTTPRoute CORS filter stable); ingress2gateway 1.0
  (2026-03-20, 30+ ingress-nginx annotations, warnings for untranslated configuration);
  implicit ingress-nginx behaviours (blog post of 2026-02-27 "Before You Migrate").
- **Links**: `what-is-kubernetes.rst`, `operator-or-not-operator.rst`, the book (`</>`)
  twice. Later: article 5 (roles of a platform), `service-mesh-istio` draft (Gateway API
  also covers the mesh).
- **LinkedIn hook**: « Depuis le 24 mars 2026, environ la moitié des clusters Kubernetes
  exposent leurs applications avec un composant qui ne recevra plus jamais de correctif
  de sécurité. Et rien ne casse, c'est bien le problème. »
- **To review by the author**: the opinions in first person (« tant qu'à migrer,
  migrez une seule fois », the two reasons to stay on Ingress), a field anecdote to add
  if he has one, the illustration.

### 2. Vous n'avez peut-être pas besoin de Kubernetes

- **Main keyword**: besoin de kubernetes. **Secondary**: faut-il utiliser kubernetes,
  alternative à kubernetes, kubernetes ou pas, kubernetes pour une petite équipe.
- **Reader**: CTOs and tech leads of small and medium teams deciding whether to adopt
  Kubernetes; engineers asked to "put everything on Kubernetes".
- **Angle**: the author of a Kubernetes book says "not always". Credibility through
  honesty, consistent with his "use Operators sparingly" stance. Kubernetes pays off
  when you build a platform for several teams and services; below that, its fixed costs
  (skills, upgrades, security, tooling) outweigh its benefits.
- **Outline**: Ce que Kubernetes vous coûte avant de vous rapporter / Les signes que vous
  n'en avez pas (encore) besoin / Les alternatives (PaaS managé, conteneurs serverless,
  une VM bien tenue avec Compose, Kubernetes managé comme compromis) / Les signes que
  vous en avez besoin (plusieurs équipes et services, haute disponibilité, plusieurs
  environnements, hybride ou edge) / Une grille de décision / Si vous y allez,
  construisez une plateforme.
- **Facts / sources**: release cadence and support window (kubernetes.io/releases,
  *verify*); examples of French PaaS and serverless offers (Clever Cloud, Scalingo,
  Scaleway Serverless Containers: *verify* the current offers, no ranking, no
  affiliate).
- **Links**: `what-is-kubernetes.rst`, `operator-or-not-operator.rst`,
  `edge-computing.rst` (a case where Kubernetes is worth it); later article 7 (cost).
  Book: for those who need Kubernetes, build a platform that reaches high service levels
  with modest resources.
- **LinkedIn hook**: « J'ai écrit un livre sur Kubernetes. Et pourtant, je déconseille
  souvent Kubernetes. »
- **Needs from the author**: one or two situations where he advised against
  Kubernetes, or saw it adopted too early.

### 3. De PodSecurityPolicy à Pod Security Admission : retour d'expérience

- **Main keyword**: pod security admission. **Secondary**: podsecuritypolicy
  remplacement, pod security standards, migration psp.
- **Reader**: platform and security teams of large organisations; CTOs for the
  organisational lesson.
- **Angle**: the author's experience of this migration in a large company: the
  technical part is easy, the organisational part is not. PSA does not replace PSP one
  for one, so the migration forces you to inventory workloads, owners and exceptions.
- **Outline**: Pourquoi PodSecurityPolicy a disparu / Ce que fait Pod Security Admission
  (3 niveaux, 3 modes, labels de namespace) / Ce que PSA ne fait pas (pas de mutation,
  pas de règles fines, dérogations globales) / La méthode dans une grande entreprise
  (inventaire, propriétaires, `warn` et `audit` avant `enforce`, dérogations, contrôle
  en CI, communication) / Combler les manques : Kyverno, Gatekeeper ou
  ValidatingAdmissionPolicy / Ce que j'en retiens.
- **Facts / sources (*verify*)**: PSP deprecated in v1.21 and removed in v1.25 (2022);
  Pod Security Admission stable in v1.25; levels `privileged`, `baseline`, `restricted`;
  modes `enforce`, `audit`, `warn` set with `pod-security.kubernetes.io/<mode>` namespace
  labels; exemptions in the admission configuration (usernames, runtime classes,
  namespaces); PSP could mutate pods (defaults), PSA cannot; ValidatingAdmissionPolicy
  (CEL) stable in v1.30. Docs: "Migrate from PodSecurityPolicy to the Built-In
  PodSecurity Admission Controller", "Pod Security Admission", "Pod Security Standards",
  blog "PodSecurityPolicy Deprecation: Past, Present, and Future" (2021).
- **Links**: `operator-or-not-operator.rst` (rights given to cluster components),
  article 1 (another forced migration), later article 8 (upgrades). Book: the security
  theme ("a method and tools to strengthen the security of your clusters"). The
  `opa-gatekeeper.rst` draft can become the follow-up ("Kyverno, Gatekeeper ou
  ValidatingAdmissionPolicy ?").
- **LinkedIn hook**: « Supprimer une API de sécurité dans un grand groupe : le plus dur
  n'a pas été technique. »
- **Needs from the author**: the story (anonymised): context, number of clusters and
  teams, duration, what blocked, what he would do differently.

### 4. Nouveautés Kubernetes : ce qui a changé depuis la première édition

- **Main keyword**: nouveautés kubernetes. **Secondary**: kubernetes 1.38, évolutions
  kubernetes, kubernetes 2026.
- **Reader**: everyone; the launch article of edition 2.
- **Angle**: what changed in Kubernetes between the first and second edition, what it
  changes for a platform, and why the book needed a new edition. Evergreen slug: update
  it at each edition or once a year (`:modified:`).
- **Outline**: Ce qui a changé dans Kubernetes / Ce qui a disparu ou a été retiré / Ce
  que cela change pour votre plateforme / Ce qui est nouveau dans la deuxième édition /
  Par où commencer.
- **Facts (*verify each on the release blog posts*)**: sidecar containers stable
  (v1.33), Dynamic Resource Allocation stable (v1.34), in-place Pod resize stable
  (v1.35), user namespaces and fine-grained kubelet API authorization stable (v1.36),
  `service.spec.externalIPs` deprecated (v1.36), Kubernetes v1.38 (2026-12-16);
  ingress-nginx retired (2026-03-24), Gateway API 1.5, ingress2gateway 1.0; Helm 4
  (*verify* date).
- **Links**: every published article of the series; the book everywhere (launch).
- **LinkedIn hook**: the edition 2 announcement, with the three changes that matter most
  for a platform.
- **Needs from the author**: open questions 1 to 3.

### 5. Platform engineering : votre plateforme Kubernetes est un produit

- **Main keyword**: platform engineering kubernetes. **Secondary**: plateforme
  kubernetes, internal developer platform, équipe plateforme.
- **Reader**: CTOs and heads of infrastructure; platform teams.
- **Angle**: the core of the book. A Kubernetes cluster is not a platform: a platform is
  a product whose users are the development teams, with a small set of well-chosen
  tools, self-service paths and service levels. Against tool accumulation and "Backstage
  first" projects.
- **Outline**: Un cluster n'est pas une plateforme / Penser la plateforme comme un
  produit (utilisateurs, chemins balisés, libre-service, niveaux de service) / Peu
  d'outils, bien choisis / L'équipe plateforme / Les erreurs fréquentes / Par où
  commencer.
- **SEO note**: "platform engineering kubernetes" is mapped to `/` in the keyword map
  of `claude/docs/seo.md`; when this article is published, map it to the article and
  keep "kubernetes paas" and "plateforme kubernetes" on the home page.
- **Links**: `what-is-kubernetes.rst`, `operator-or-not-operator.rst`,
  `multi-cluster.rst`, article 1 (role separation). Book: strongest call to action
  (PaaS, "Mise en œuvre", high service levels with modest resources).
- **LinkedIn hook**: « Votre cluster Kubernetes n'est pas une plateforme. »

### 6. Kubernetes et cloud souverain : des clusters portables face au Cloud Act

- **Main keyword**: kubernetes cloud souverain. **Secondary**: kubernetes secnumcloud,
  souveraineté numérique kubernetes, réversibilité cloud.
- **Reader**: CTOs and decision makers of French companies and public bodies.
- **Angle**: Kubernetes does not make you sovereign, it makes you portable, if you design
  for it. What is portable (workloads, manifests, GitOps, Gateway API) and what is not
  (identity, managed databases, load balancers, storage, observability).
- **Outline**: Pourquoi la souveraineté revient sur la table / Ce que Kubernetes rend
  portable / Ce qu'il ne rend pas portable / Les offres Kubernetes françaises et
  européennes / Concevoir pour la réversibilité / Le multi-cluster comme assurance.
- **Facts / sources (*verify*)**: US CLOUD Act (2018); ANSSI SecNumCloud qualification
  and which Kubernetes offers hold it; managed Kubernetes from OVHcloud, Scaleway,
  Outscale and others; "trusted cloud" offers. No ranking of providers.
- **Links**: `multi-cluster.rst` (isolation of data by region), `edge-computing.rst`,
  article 1 (portable API). Book: Kubernetes distributions, platform.
- **LinkedIn hook**: « Kubernetes ne vous rend pas souverain. Il vous rend portable, à
  condition de le vouloir dès le départ. »

### 7. Le vrai coût de Kubernetes : ce que vous payez, ce que vous ne voyez pas

- **Main keyword**: coût kubernetes. **Secondary**: finops kubernetes, réduire coûts
  kubernetes, prix kubernetes managé.
- **Reader**: CTOs, finance-minded engineering managers, platform teams.
- **Angle**: the total cost of ownership: infrastructure is the visible part; people,
  upgrades, security and tooling are the rest. Then where the money leaks (oversized
  requests, idle environments, no autoscaling) and how to stop it.
- **Outline**: Ce que vous payez (infrastructure, plan de contrôle managé, réseau,
  stockage) / Ce que vous ne voyez pas (équipe, mises à jour, sécurité, outillage) / Où
  part l'argent / Réduire la facture (requests et limits, autoscaling, consolidation des
  nœuds, environnements éteints la nuit, coûts par équipe) / Mesurer avant d'optimiser.
- **Facts / sources (*verify*)**: managed control plane fees and paid extended support
  of the main providers; OpenCost (CNCF); Cluster Autoscaler, Karpenter.
- **Links**: article 2, `multi-cluster.rst` (sharing services to reduce costs),
  `kubernetes-autoscaler.rst` draft when published. Book: "high service levels with
  modest resources" (site copy).
- **LinkedIn hook**: « La facture de vos nœuds n'est que la partie visible du coût de
  Kubernetes. »

### 8. Mise à jour de Kubernetes : la méthode pour suivre trois versions par an

- **Main keyword**: mise à jour kubernetes. **Secondary**: upgrade kubernetes, montée de
  version kubernetes, api dépréciées kubernetes.
- **Reader**: platform and ops teams; CTOs who see upgrades turn into projects.
- **Angle**: if upgrading Kubernetes is a project, your platform has a problem. Make it a
  routine: calendar, inventory of deprecated APIs, tests, strategy (in place or new
  cluster), using articles 1 and 3 as examples of forced migrations.
- **Outline**: Le rythme de Kubernetes / Ce qui casse lors d'une mise à jour / Détecter
  les API dépréciées / Mettre à jour sur place ou basculer vers un nouveau cluster / Les
  composants autour du cluster / Faire de la mise à jour une routine.
- **Facts / sources (*verify*)**: three minor releases a year, about 14 months of patch
  support per minor version; version skew policy; deprecated API migration guide;
  `apiserver_requested_deprecated_apis` metric; tools such as pluto and kube-no-trouble;
  paid extended support of managed offers.
- **Links**: articles 1 and 3, `multi-cluster.rst` (blue/green clusters). Book:
  platform, high service levels.
- **LinkedIn hook**: « Si mettre à jour Kubernetes est un projet, c'est votre plateforme
  qui a un problème. »
- **Needs from the author**: his upgrade routine, or an upgrade that went wrong.

### 9. Les erreurs Kubernetes que je vois en production

- **Main keyword**: erreurs kubernetes. **Secondary**: bonnes pratiques kubernetes
  production, kubernetes en production.
- **Reader**: engineers and tech leads; shareable list format.
- **Angle**: the mistakes the author sees most often, each with its consequence and the
  fix. Field experience is the value: no generic list copied from elsewhere.
- **Candidate mistakes** (to select with the author): no requests/limits, liveness
  probes that check dependencies, no PodDisruptionBudget, a single replica, `latest`
  tags, Secrets in clear in Git, cluster-admin for everyone or for the CI, no quotas,
  expired certificates, deprecated APIs ignored until the upgrade, Operators everywhere.
- **Sources**: kubernetes.io blog post "Seven Kubernetes Pitfalls (and How to Avoid
  Them)" (2025): read it to avoid repeating it.
- **Links**: `operator-or-not-operator.rst`, articles 3, 7 and 8. Book: platform, high
  service levels, interviews (field experience).
- **LinkedIn hook**: « Ces erreurs, je les vois dans presque tous les clusters que
  j'audite. » (adapt to the author's real situation)
- **Needs from the author**: his list and real cases.
