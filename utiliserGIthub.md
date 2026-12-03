# UTILISER GITHUB

## Création d'un repository github

1. Créer le projet sur l'ordinateur. Par exemple le dossier local contenant le projet pourra s'appeler monProjet.

2. Créer le repository vide sur Github. Ne pas l'initialiser avec un README.md et un .gitignore. Cela compliquerait le workflow inutilement. Copier l'URL créée pour le projet. Elle ressemble à https://github.com/nom-compte-github/monProjet.git.

3. Lier le dossier local au repository distant avec les commandes suivantes :
```bash
git init
git add .
git commit -m "commit initial, configuration"
git branch -M main
git remote add origin https://github.com/nom-compte-github/monProjet.git
git push -u origin main
```

4. Il faut ensuite donner l'identifiant de connexion github puis valider le token comme un mot de passe.


## Lorsque le repository est en avance sur le dossier local

Il arrive parfois que des modifications soient effectuées directement dans le repository github. Dans ce cas, le repository a pris de l'avance sur le dossier local et toute nouvelle modification de ce dernier entraînera un conflit lors du commit. Durant ce conflit il faudra choisir les versions à conserver.

Pour éviter cela, il est possible de mettre à jour le dossier local facilement si aucune modication n'a été faite sur celui-ci.

1. Vérifier que le dossier local est propre :
```bash
git status
```

2. Si aucune modification n'a été effectuée dans le dossier local, récupérer et fusionner les modifications du repository :
```bash
git pull origin main
```

3. Puis commiter pour synchroniser :
```bash
git add .
git commit -m "mise à jour du dossier local en retard"
```

## Lorsque le repository existe déjà et qu'on veut le lier à un dossier

Si on utilise un nouvel ordinateur et qu'on veut associer un dossier de cet ordinateur au repository. NE PAS créer de dossier au nom du repository, celui-ci va se créer automatiquement lors du clonage. Il suffit de se rendre dans le dossier parent, là où l'on veut positionner notre projet, puis d'exécuter :

```
git clone adresse_repository_projet
```

où **adresse_repository_projet** représente l'adresse du repository qu'on peut copier sur github à partir du 
bouton **Code**.

Il est possible de vérifier l'état du dossier en exécutant :

```
cd projet
git status
```

On peut ensuite se rendre dans le dossier du projet qui vient de se créer et mettre à jour le projet puis le repository normalement.
