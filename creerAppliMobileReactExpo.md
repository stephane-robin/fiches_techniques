# CREER UNE APPLI MOBILE AVEC REACT NATIVE

## Construire la structure de l'application

```bash
npx create-expo-app@latest monProjet
cd monProjet
npx expo start
```

Pour arrêter le serveur expo, il suffit de taper Ctrl+c. Pour le relancer simplement :

```bash
npx expo start
```

ou en vidant le cash :

```bash
npx expo start -c
```

Il suffit ensuite de connecter un téléphone à l'aide de l'adresse IP fournie dans la console ou de flasher le QR code également fourni dans la console.

## Configurer l'identifiant Android

Dans ***app.json*** s'assurer d'avoir :

```json
{
  "expo": {
    "name": "Mon projet",
    "slug": "mon-projet",
    "android": {
      "package": "com.developpeur.monprojet"
    }
  }
}
```

Dans le fichier JSON ci-dessus, ***Mon projet*** est le nom affiché sous l'icône de l'application, ***mon-projet*** est l'identifiant du projet dans Expo (minuscules et tirets - pas d'espace), ***com.example.monprojet*** est l'identifiant d'Android (minuscules et points . pas de tiret ni d'espace).

Le fichier ***eas.json*** doit comporter les éléments suivants :

```json
{
  "cli": {
    "version": ">= 12.0.0",
    "appVersionSource": "local"
  },
  "build": {
    "preview": {
      "distribution": "internal",
      "android": {
        "buildType": "apk"
      }
    },
    "production": {
      "autoIncrement": true,
      "android": {
        "buildType": "apk"
      }
    }
  }
}
```

## Lancer le build

Installer l'outil eas si nécessaire (en local et pas en global pour des problèmes de dysfonctionnement) :

```bash
npm install eas-cli
```

puis créer un compte expo et se connecter :

```bash
eas login
eas build:configure
```

Lancer le build (qui peut prendre 10 à 50 minutes en fonction de la file d'attente) :

```bash
eas build --platform android --profile production
```

Récupérer ensuite le fichier APK à l'aide du lien fourni à la fin du build.

A noter que la version ci-dessous avec **preview** est plus adaptée à un téléchargement direct à partir de la console, alors que la version avec **production** est plus adaptée à une publication release:

```bash
eas build --platform android --profile production
```

## Créer une release sur github

Sur github releases, choisir Draft a new release, donner un numéro de tag, renseigner le README.md relatif à la version, changer le numéro de version dans le projet, déposer le fichier APK puis publier la release.

## Installer l'application

Il suffit de cliquer sur le lien github de la release et d'accepter l'installation de source inconnue.

***Attention***, pour une application installée via github, l'utilisateur doit autoriser l'installation depuis des sources inconnues pour son navigateur. Par ailleurs, les mises à jour ne sont pas automatiques et le développeur doit conserver la clé de signature initiale (keystore) afin que chaque mise à jour installée écrase la version précédente sur le téléphone Android de l'utilisateur.
