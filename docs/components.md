# Responsabilités des projets DX

Chaque dépôt est propriétaire de son code, de son cycle de vie et de sa
publication. `Gildraen/dx` fournit uniquement cette carte documentaire.

| Dépôt | Responsabilité | Consommation |
| --- | --- | --- |
| [dx-dev-feature](https://github.com/Gildraen/dx-dev-feature) | Assemblage et publication de la Dev Container Feature `developer-setup` à partir des snapshots agents et outils. | Voir le dépôt propriétaire pour les références et versions disponibles. |
| [dx-agents](https://github.com/Gildraen/dx-agents) | Source canonique des instructions, rôles et skills partagés. | Plugin ou checkout selon le consommateur. |
| [dx-tools](https://github.com/Gildraen/dx-tools) | Source canonique des outils et Taskfiles partagés. | Commandes et includes Taskfile choisis par le consommateur. |
| [ci-workflows](https://github.com/Gildraen/ci-workflows) | Workflows GitHub Actions réutilisables. | Appels versionnés par les dépôts consommateurs. |
| [renovate-config](https://github.com/Gildraen/renovate-config) | Preset de dépendances et gestionnaires personnalisés Renovate. | Configuration Renovate des dépôts. |

## Relations

La Feature est un assemblage, pas la source des agents ou des outils. Elle
installe des snapshots versionnés de `dx-agents` et `dx-tools`; les dépôts
consommateurs choisissent séparément leurs workflows et dépendances Renovate.
Une modification dans un dépôt propriétaire doit y être publiée avant que les
consommateurs puissent la sélectionner.

## Anciens wrappers GitHub Actions

Les chemins `Gildraen/dx/.github/workflows/reusable-validate.yml`,
`reusable-devcontainer-test.yml` et `reusable-maintenance.yml` ne sont plus
maintenus ici. Les consommateurs doivent appeler directement le workflow
correspondant de `Gildraen/ci-workflows`, épinglé par SHA avec son tag dans un
commentaire Renovate. `reusable-feature-test.yml` n'a pas d'équivalent
générique; son test reste dans le dépôt `dx-dev-feature`.

Aucun appelant interne aux trois wrappers génériques n'a été trouvé lors du
recensement. Les usages externes publics n'ont pas pu être exhaustivement
vérifiés.