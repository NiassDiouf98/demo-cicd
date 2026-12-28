# demo-cicd

Démo pour découvrir l'intégration continue avec GitHub Actions.

## Ce que fait le dépôt

- `script.py` affiche `Hello CI/CD` ;
- `.github/workflows/hello.yml` lance un job sur Ubuntu à chaque push sur `main`, ou à la main depuis l'onglet **Actions**, et affiche un message dans les logs.

## Essayer

1. Faire un push sur `main`, ou cliquer sur **Run workflow** dans l'onglet **Actions**.
2. Ouvrir l'exécution pour voir le message du job `say-hello`.

En local :

```bash
python script.py
```

## Technologies

Python, GitHub Actions
