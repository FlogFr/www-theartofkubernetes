# Content roadmap

Articles bring search traffic to the book. Each one targets one search intent, links to
other articles and to the book. Keep this file updated when an article is published or
planned.

## Published (fr)

| URL | Main keyword | Published | Updated |
| --- | ------------ | --------- | ------- |
| `/fr/qu-est-ce-que-kubernetes` | qu'est-ce que kubernetes | 2024-09-09 | 2026-11-07 |
| `/fr/multi-cluster-kubernetes` | kubernetes multi-cluster | 2024-09-15 | 2026-11-07 |
| `/fr/edge-computing-avec-kubernetes` | edge computing kubernetes | 2024-08-14 | 2026-11-07 |
| `/fr/operator-or-not-operator` | kubernetes operator | 2024-08-01 | 2026-11-07 |

## Edition 2 series (planned)

Articles promoting the second edition of the book. Briefs, promotion plan and open
questions: `claude/docs/edition-2-articles.md`. J = release day of edition 2 (to be set
by the author). Drafts stay in `content/drafts/` until the author has reviewed them.

| # | Date | Working title | Slug | Main keyword | Status |
| - | ---- | ------------- | ---- | ------------ | ------ |
| 1 | 2027-01-12 | Fin d'ingress-nginx : pourquoi et comment migrer vers Gateway API | `ingress-nginx-vers-gateway-api` | gateway api | draft `ingress-nginx-vers-gateway-api.rst`, to review |
| 2 | 2027-01-26 | Vous n'avez peut-être pas besoin de Kubernetes | `avez-vous-besoin-de-kubernetes` | besoin de kubernetes | draft `avez-vous-besoin-de-kubernetes.rst`, to review |
| 3 | 2027-02-09 | De PodSecurityPolicy à Pod Security Admission : retour d'expérience | `pod-security-admission` | pod security admission | draft `pod-security-admission.rst`, to review |
| 4 | J | Nouveautés Kubernetes : ce qui a changé depuis la première édition | `nouveautes-kubernetes` | nouveautés kubernetes | draft `nouveautes-kubernetes.rst`, to review |
| 5 | J + 2 weeks | Platform engineering : votre plateforme Kubernetes est un produit | `platform-engineering-kubernetes` | platform engineering kubernetes | draft `platform-engineering-kubernetes.rst`, to review |
| 6 | J + 4 weeks | Kubernetes et cloud souverain : des clusters portables face au Cloud Act | `kubernetes-cloud-souverain` | kubernetes cloud souverain | draft `kubernetes-cloud-souverain.rst`, to review |
| 7 | J + 6 weeks | Le vrai coût de Kubernetes : ce que vous payez, ce que vous ne voyez pas | `cout-kubernetes` | coût kubernetes | draft `cout-kubernetes.rst`, to review |
| 8 | J + 8 weeks | Mise à jour de Kubernetes : la méthode pour suivre trois versions par an | `mise-a-jour-kubernetes` | mise à jour kubernetes | draft `mise-a-jour-kubernetes.rst`, to review |
| 9 | J + 10 weeks | Les erreurs Kubernetes que je vois en production | `erreurs-kubernetes-production` | erreurs kubernetes | draft `erreurs-kubernetes-production.rst`, to review |

If J is after 2027-02-23, articles 5, 6, 7… keep the two-week cadence before J and
article 4 goes out on J.

## Ideas (stubs in `content/drafts/`)

Ordered by estimated search demand in French. Suggested angle: the book's point of view
(platform/PaaS thinking, pragmatism, few tools, high service levels).

| Draft file | Suggested title | Main keyword | Link to |
| ---------- | --------------- | ------------ | ------- |
| `what-is-k8s-cluster.rst` | Cluster Kubernetes : architecture et composants expliqués | cluster kubernetes | qu-est-ce-que-kubernetes |
| `helm-vs-kustomize.rst` | Helm ou Kustomize : comment choisir ? | helm vs kustomize | argocd-vs-flux |
| `argocd-vs-flux.rst` | Argo CD ou Flux : quel outil GitOps pour Kubernetes ? | argocd vs flux | helm-vs-kustomize, operator |
| `prometheus-grafana.rst` | Superviser Kubernetes avec Prometheus et Grafana | prometheus grafana kubernetes | kubernetes-autoscaler |
| `kubernetes-autoscaler.rst` | Autoscaling Kubernetes : HPA, VPA et Cluster Autoscaler | kubernetes autoscaling | prometheus-grafana |
| `what-is-k3s.rst` | K3s : la distribution Kubernetes légère (et quand l'utiliser) | k3s | microk8s, edge computing |
| `microk8s.rst` | MicroK8s, K3s, Kind : quelle distribution Kubernetes locale ? | microk8s | what-is-k3s |
| `service-mesh-istio.rst` | Service mesh et Istio : en avez-vous vraiment besoin ? | istio kubernetes | multi-cluster |
| `opa-gatekeeper.rst` | Sécuriser Kubernetes avec OPA Gatekeeper | opa gatekeeper | operator |
| `k8s-lens.rst` | Lens : l'IDE pour piloter vos clusters Kubernetes | kubernetes lens | |

Links with the edition 2 series: `opa-gatekeeper.rst` is the natural follow-up of
article 3 (Kyverno, Gatekeeper or ValidatingAdmissionPolicy), `kubernetes-autoscaler.rst`
complements article 7 (cost), `service-mesh-istio.rst` relates to article 1 (Gateway API
also covers the mesh), `argocd-vs-flux.rst` and `helm-vs-kustomize.rst` to article 5
(platform). Do not create two pages for the same intent.

`kubernetes-autoscaler.rst` was published as an empty placeholder until 2026-11; it was
moved to drafts (the URL `/fr/kubernetes-autoscaler` will be reused when it is written).

## Cadence

One article every 2–4 weeks is enough on a niche; quality and internal links matter more
than volume. Announce each article in the newsletter.
