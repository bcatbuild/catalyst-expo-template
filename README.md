<p align="center">
  <a href="https://expo.dev"><img src="https://avatars.githubusercontent.com/u/12504344?s=200&v=4" width="110" height="110" alt="Expo" align="middle" /></a>
  &nbsp;&nbsp;<img src="plus.svg" width="64" height="64" alt="+" align="middle" />&nbsp;&nbsp;
  <a href="https://bcat.website"><img src="https://www.bcat.website/assets/catalyst-logo-X1GLchXv.png" width="110" height="110" alt="Catalyst" align="middle" /></a>
</p>

<h1 align="center">Catalyst — Modèle Mobile Expo</h1>

<p align="center">
  Modèle officiel <strong><a href="https://bcat.website">Catalyst</a></strong> pour démarrer une application avec <a href="https://expo.dev">Expo</a> et React Native.
</p>

---

## Pourquoi un builder Expo chez Catalyst ?

Soyons francs : reproduire un builder pour les applications Expo n'était pas l'idée la plus astucieuse de Catalyst, puisqu'Expo propose déjà ses propres outils de build.

Mais Catalyst développe des solutions de build pour les artefacts React Native. Dans la continuité de cette activité, il nous a paru impératif de mettre aussi un builder Expo à votre disposition.

> [!TIP]
> **Nous recommandons d'utiliser le builder d'Expo ([EAS Build](https://docs.expo.dev/eas-build/)).**
> Le builder Catalyst reste une alternative, avec des résultats et des scores très satisfaisants ainsi qu'un bon système de gestion des artefacts.

| Votre besoin | Choix |
| --- | --- |
| Compiler une application Expo, cas général | **EAS Build** (recommandé) |
| Centraliser vos builds et artefacts React Native dans Catalyst | **Builder Catalyst** |

---

## Démarrage rapide

**Prérequis :** Node.js (version LTS), npm et Git.

```bash
npm install
npx expo start
```

Ouvrez ensuite l'application dans un Development Build, un émulateur, un simulateur ou Expo Go.

---

## Structure et commandes utiles

- **Écrans :** chaque fichier placé dans `app/` devient une route (Expo Router).
- **Projet vierge :** `npm run reset-project` déplace l'exemple dans `app-example/` et crée un `app/` vide.
- **Lint :** `npx expo lint`
- **TypeScript :** configuration dans `tsconfig.json`.

---

## Compiler avec Expo (recommandé)

Il vous faut un compte [Expo](https://expo.dev).

```bash
npm install -g eas-cli
eas login
eas build:configure
```

Puis lancez la plateforme voulue :

```bash
eas build --platform android
eas build --platform ios
```

Un build iOS destiné à un appareil ou à l'App Store exige un compte Apple Developer. Guide complet : [créer son premier build](https://docs.expo.dev/build/setup/).

---

## Compiler avec Catalyst

### 1. Préparer le projet

- Versionnez `package.json`, le fichier de verrouillage et `app.json` (ou `app.config.ts`).
- Vérifiez que chaque module natif est compatible avec vos versions d'Expo, de React Native et des SDK cibles. Un paquet limité à Expo Go peut faire échouer la compilation.
- Renseignez `package` (Android) et `bundleIdentifier` (iOS).

### 2. Vérifier puis compiler

Depuis la racine du projet, avec la CLI Catalyst installée :

**Android (mode local)**

```bash
catalyst check . --target android --deep
catalyst run . --mode local --target android
```

**iOS (mode GitHub Actions)**

```bash
catalyst check . --target ios --deep
catalyst run . --mode actions --target ios
```

- `--deep` lance une résolution npm complète : plus lente, mais plus stricte.
- Utilisez uniquement le mode (`local` ou `actions`) configuré pour votre dépôt.
- Une chaîne distante comme EAS n'est pas incluse par défaut.

### 3. Récupérer les artefacts

Catalyst permet de télécharger les fichiers produits (APK, AAB, IPA), accompagnés d'une empreinte SHA-256 pour vérifier leur intégrité.

---

## Variables, identifiants et signature

- Déclarez les variables requises dans l'espace de build.
- Gardez certificats, profils et clés dans les paramètres protégés ou les secrets CI, jamais dans Git.
- Alignez les identifiants avec vos stores et canaux de diffusion.

---

## Dépannage

| Symptôme | À vérifier |
| --- | --- |
| Erreur Metro | Journaux du bundler ou sortie de la CLI |
| Erreur native | Permissions, plugins Expo, versions des SDK |
| Module introuvable ou incompatible | `npx expo install --fix` |

**Après installation de l'artefact**, testez les permissions, les liens profonds, les notifications et le lancement hors ligne.

---

## Documentation

- [Catalyst](https://bcat.website)
- [EAS Build](https://docs.expo.dev/eas-build/)
- [EAS CLI](https://docs.expo.dev/eas/cli/)
- [Expo CLI](https://docs.expo.dev/more/expo-cli/)
