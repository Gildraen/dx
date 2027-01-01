# dx - Instructions de maintenance du catalogue

Ce dépôt indexe et explique les responsabilités des projets DX; il ne contient
pas leur runtime ni leurs outils.

## Ressources DX partagées

Avant toute tâche, résoudre `DX_AGENTS_HOME` depuis l'environnement du
processus; en son absence, utiliser `.devcontainer/components/agents` depuis la
racine du dépôt. Lire le `AGENTS.md` de ce checkout et suivre son bootstrap
partagé avant de sélectionner un rôle ou un skill. Si le checkout ou son
bootstrap manque, demander d'initialiser le sous-module avec
`git submodule update --init --recursive` et ne pas poursuivre silencieusement
sans les règles partagées.

Avant de modifier une description, vérifier le contrat dans le dépôt qui en est
propriétaire. Garder les références courantes sans versions recopiées et
distinguer clairement les faits publiés des étapes de transition.

La validation automatique de ce dépôt vérifie les liens Markdown. Il n'y a pas
de Feature, de Taskfile ou de commande DX à exécuter ici.
