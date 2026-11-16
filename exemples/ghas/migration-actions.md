# Migration vers des actions composites

Etat du 2026-11-11 : les actions composites sont publiees et testees dans le fork.
La derniere revue exige une bibliotheque sans workflows GHAS propres au depot.
Les adaptateurs et la CI GHAS ont donc ete retires localement. Les workflows
preexistants de la bibliotheque sans rapport avec ce kit ne sont pas touches.
Voir les [preuves exportees](./preuves/composite-actions-validation.md).

## Architecture de livraison

- `actions/ghas-codeql/` : action composite, validation du langage, init et analyse.
- `actions/ghas-dependency-review/` : action composite, controle des dependances de PR.
- `actions/ghas-prepare-fork/` : action composite, preparation du fork via API.
- `exemples/ghas/security.yml` : modele a installer dans le depot analyse.
- `exemples/ghas/prepare-fork.yml` : modele a installer dans un depot d'administration externe.
- `tests/ghas/` : tests locaux, aussi executables depuis une CI externe.

Aucun fichier GHAS sous `.github/workflows` n'est livre dans la bibliotheque.
Les actions sont appelees avec `jobs.<job>.steps[].uses` et ne definissent ni
declencheur ni runner. Le depot consommateur conserve son orchestration,
ses permissions, ses regles de branche et ses secrets. Un modele sous
`exemples/` n'est pas execute par GitHub dans ce depot.

## References

Les exemples et README utilisent le commit publie et teste
`8c108cedf0faa03e3ff6cf153ef1b62484a6d8c7`.
Les fichiers generes utilisent egalement un SHA complet. Fournir un commit
contenant les nouvelles actions dans `library-sha`, pas un ancien commit
de workflows seulement. Le code des actions reste inchange par ce nettoyage.
Un pin de l'action externe ne fige pas les versions des actions tierces qu'elle
appelle ; elles restent a maintenir.

## Migration des consumers avant publication du retrait

Un workflow externe qui appelle
`.../.github/workflows/ghas-codeql.yml@feature/ghas-toolkit` ou
`.../.github/workflows/ghas-dependency-review.yml@feature/ghas-toolkit`
depend encore de fichiers retires. Publier leur suppression sans migrer ce
consumer ferait echouer ses prochains runs.

1. Reperer les appels aux anciens workflows sur la branche de bibliotheque concernee.
2. Remplacer les appels de jobs workflow_call par des jobs locaux avec checkout,
   matrice et actions composites au SHA teste, selon security.yml.
3. Verifier la PR du consumer, ses tests et ses regles de branche. Les noms de
   controles requis doivent correspondre aux nouveaux jobs.
4. Integrer cette migration dans le depot consommateur avant de publier le
   retrait des fichiers de la branche de bibliotheque qu'il utilise.
5. Pour le fork cluster, la PR 12 porte cette migration ; ne pas la confondre
   avec la PR 38 de la bibliotheque. Examiner son diff et ses derniers controles.

Les anciens tests et commits restent des observations historiques, pas une
garantie de compatibilite des appels de branche apres suppression.

## Tests locaux et preuves

```bash
python3 -m venv /tmp/ghas-tests
/tmp/ghas-tests/bin/python -m pip install -r tests/ghas/requirements.txt
/tmp/ghas-tests/bin/python -m unittest discover -s tests/ghas -v
```

Les tests couvrent le format composite, les shells, les entrees, les exemples,
l'absence de workflows GHAS dans la bibliotheque, les SHA, les gardes de cible,
les activations partielles/refusees, les variables et le generateur.
Ils ne font aucun appel reseau et ne remplacent pas les tests GitHub.
La CI GHAS propre a cette bibliotheque n'est pas livree ; les memes commandes
peuvent etre utilisees dans la CI d'un depot externe.

Verification locale du 2026-11-11 : 38 tests reussis, les deux modeles appelants
valides par Actionlint 1.7.7 (ShellCheck/Pyflakes desactives), et aucun changement
net sous `.github` par rapport a la reference locale `origin/main`.

Les anciennes validations Actionlint de la CI et des adaptateurs correspondent
aux etats historiques retires. Dans la livraison actuelle, seuls les modeles
de workflows appelants doivent etre lintes comme workflows GHAS.

Les [preuves composites](./preuves/composite-actions-validation.md) confirment :
CodeQL Actions/Python, rejet de requests 2.19.1 puis retour au vert sur la PR 12,
preview sans mutation, installation sur une branche sans fusion, et verification
des deux variables. La fixture presente sur dev a ete retiree par la PR 13.
Les tests ont utilise un workflow temporaire dans la bibliotheque ; ce fichier
ne fait pas partie de la livraison.

## Utilisation depuis un autre depot

1. Choisir un depot d'administration externe de confiance. Le nom n'est pas
   impose par le kit et aucun nouveau depot n'a ete cree automatiquement.
2. Y installer prepare-fork.yml dans `.github/workflows/`. Configurer la variable
   GHAS_APP_ID et le secret GHAS_APP_PRIVATE_KEY dans ce depot seulement.
3. Autoriser la GitHub App sur le fork cible et limiter le jeton a ce fork.
4. Lancer preview avec activation/variables false, puis examiner les resultats.
5. Demander explicitement les mutations autorisees, verifier la proposition,
   et tester les scans sur une PR dans le fork, jamais vers le depot source.
6. Faire revoir et publier les preuves dans un emplacement approuve.

La fusion de la bibliotheque n'ajoute aucun bouton manuel GHAS dans ses Actions.
Le bouton appartient au workflow installe sur la branche par defaut du depot
d'administration. Aucun ancien run temporaire ne doit etre reutilise : il
conserve ses anciennes permissions et options.

## Limites

L'activation facturable composite sur un depot desactive, une nouvelle detection
controlee CodeQL et un run planifie ne sont pas prouves par les runs de migration.
Secret Scanning/Push Protection possedent des preuves historiques distinctes.
Les langages compiles, registres prives, protections de branche et validation
complete multi-depot restent des profils/extensions a verifier.
Le kit ne cree ni ne supprime les forks, n'active pas Dependabot version updates
sur un nouveau fork et ne garantit pas une seule licence. Exporter les preuves
avant suppression des depots : les liens seuls ne constituent pas un archivage.
