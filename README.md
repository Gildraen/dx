# dx

Catalogue documentaire des projets qui composent l'environnement de
developpement partage de Gildraen. Ce depot ne publie pas de Feature, d'outil,
 de Taskfile ni de workflow reutilisable.

## Projets

| Projet | Responsabilite |
| --- | --- |
| [dx-dev-feature](https://github.com/Gildraen/dx-dev-feature) | Source, tests et publication de la Dev Container Feature `developer-setup`. |
| [dx-agents](https://github.com/Gildraen/dx-agents) | Instructions, roles et skills partages. |
| [dx-tools](https://github.com/Gildraen/dx-tools) | Outils et Taskfiles partages, dont le lanceur MCP GitHub. |
| [ci-workflows](https://github.com/Gildraen/ci-workflows) | Workflows GitHub Actions reutilisables. |
| [renovate-config](https://github.com/Gildraen/renovate-config) | Preset Renovate partage. |

Voir la [carte des responsabilites](docs/components.md).

## Agents DX pour la maintenance

Les agents, instructions et skills partages restent la propriete de
[`dx-agents`](https://github.com/Gildraen/dx-agents). Ce catalogue les consomme
pour ses propres travaux de documentation; il ne les copie pas et ne les
redistribue pas.

Apres un clone initial ou une mise a jour du depot, initialiser le checkout
epingle des ressources partagees :

```sh
git submodule update --init --recursive
```

Le `AGENTS.md` racine charge le bootstrap partage avant les regles propres au
catalogue. Les reglages VS Code du depot exposent les repertoires locaux
`agents/` et `skills/`; la decouverte native depend de la version et du harness
utilises. En cas d'indisponibilite du picker, suivre le bootstrap explicite.
Cette integration est un outil de maintenance, pas une Feature ou un runtime
livre aux consommateurs DX.
