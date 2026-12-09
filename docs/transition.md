# Transfert de publication

Cette note suit la transition de la Feature depuis `Gildraen/dx` vers
[`Gildraen/dx-dev-feature`](https://github.com/Gildraen/dx-dev-feature). Elle
est temporaire et devra être retirée après publication publique vérifiée et
migration des consommateurs connus.

## État

- La PR [dx-dev-feature#6](https://github.com/Gildraen/dx-dev-feature/pull/6)
  propose l'ID explicite `developer-setup` et le
  namespace OCI aligné sur le dépôt :
  `ghcr.io/gildraen/dx-dev-feature/developer-setup`.
- Le dépôt `dx` ne doit plus publier cette Feature après la conversion en
  catalogue.
- La dernière GitHub Release existe, mais son push GHCR vers l'ancien namespace
  a échoué. L'ancien package conserve ses tags publics; le nouveau namespace
  n'a pas encore d'artefact.
- Après merge de la PR #6 et une validation réussie sur `main`, Release Please
  proposera le bump déterminé par le Conventional Commit fusionné. Vérifier la
  version générée avant de fusionner la release PR. Aucun artefact du nouveau
  namespace n'est publié à ce jour.
- Les consommateurs connus `dx-agents` et `renovate-config` restent sur l'ancien
  chemin; leur migration attend la publication publique du nouveau package.

## Prochaines étapes

1. Fusionner `dx-dev-feature#6`; après validation réussie, Release Please
  proposera le prochain bump en fonction du Conventional Commit fusionné.
2. Fusionner cette release PR; le workflow publiera le Feature dans
  `ghcr.io/gildraen/dx-dev-feature/developer-setup`.
3. Vérifier le contenu des nouveaux packages, puis rendre publics le package
  Feature et le package collection créés privés par défaut. Ce changement de
  visibilité est irréversible. Vérifier ensuite un pull anonyme du tag publié.
4. Migrer `dx-agents` et `renovate-config` vers le nouvel ID et URI, régénérer
   leurs lockfiles et reconstruire leurs conteneurs.
5. Garder `ghcr.io/gildraen/dx/dx` et ses anciens tags tant que des consumers
   les utilisent.

Aucun droit **Manage Actions access** sur l'ancien package n'est requis pour
publier dans le namespace du nouveau dépôt. La publication et la visibilité
publique restent deux opérations distinctes.

## Anciens wrappers GitHub Actions

Les chemins `Gildraen/dx/.github/workflows/reusable-validate.yml`,
`reusable-devcontainer-test.yml` et `reusable-maintenance.yml` ne sont plus
maintenus ici. Les consommateurs doivent appeler directement le workflow
correspondant de `Gildraen/ci-workflows`, épinglé par SHA avec son tag dans un
commentaire Renovate. `reusable-feature-test.yml` n'a pas d'équivalent
générique; son test reste dans le dépôt `dx-dev-feature`.

Aucun appelant interne aux trois wrappers génériques n'a été trouvé lors du
recensement. L'ancien workflow `validate.yml` appelait le wrapper de test
Feature; ce test est désormais détenu par `dx-dev-feature`. Les usages externes
publics des anciens chemins n'ont pas pu être exhaustivement vérifiés.

Le statut de chaque étape doit être confirmé dans le dépôt propriétaire; cette
note ne remplace ni les checks de publication ni les vérifications GHCR.