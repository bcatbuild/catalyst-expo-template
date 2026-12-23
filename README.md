<p align="center">
  <a href="https://expo.dev">
    <img src="https://github.com" width="110" height="110" alt="Expo" />
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://bcat.website">
    <img src="https://bcat.website" width="110" height="110" alt="Catalyst" />
  </a>
</p>

<h1 align="center">Catalyst — Modèle Mobile Expo</h1>

<p align="center">
  Dépôt officiel pour <strong><a href="https://bcat.website">Catalyst</a></strong>, conçu avec <a href="https://expo.dev">Expo</a> et React Native.
</p>

---

## Démarrage et structure du code

1. **Installer les dépendances**

   ```bash
   npm install
   ```

2. **Démarrer le serveur de développement**

   ```bash
   npx expo start
   ```

- **Navigation par fichiers :** Ajoutez vos écrans dans `app/` ; chaque fichier devient une route via [Expo Router](https://expo.dev).
- **Vider le projet :** Lancez `npm run reset-project` pour déplacer l'exemple dans `app-example/` et démarrer sur un dossier `app/` vierge.
- **Aperçu rapide :** Ouvrez l'application dans un [Development Build](https://expo.dev), un simulateur mobile ou [Expo Go](https://expo.dev).
- **Qualité du code :** Utilisez `npx expo lint` pour [ESLint](https://expo.dev) et configurez [TypeScript](https://expo.dev) via `tsconfig.json`.

---

## Préparation pour Catalyst

- **Suivi Git :** Versionnez `package.json`, votre fichier de verrouillage (`package-lock.json`, `yarn.lock`, etc.) et la configuration (`app.json` ou `app.config.ts`).
- **Compatibilité native :** Contrôlez que chaque module natif correspond aux versions de React Native, d'Expo et des SDK cibles. Les paquets limités à Expo Go peuvent échouer lors d'une compilation native.

---

## Vérification et compilation Catalyst CLI

Validez la configuration puis lancez le pipeline choisi (`local` ou `actions`) depuis la racine du projet :

### Android

```bash
catalyst check . --target android --deep
catalyst run . --mode local --target android
```

### iOS

```bash
catalyst check . --target ios --deep
catalyst run . --mode actions --target ios
```

- L'indicateur `--deep` lance une résolution npm complète (plus longue mais plus stricte).
- Employez uniquement le mode configuré pour votre dépôt ; une chaîne distante comme EAS n'est pas incluse par défaut.

---

## Variables, identifiants et signature

- **Configuration :** Déclarez les variables requises dans l'espace de build correspondant.
- **Sécurité :** Gardez certificats, profils et clés dans les paramètres protégés du projet ou les secrets CI.
- **Identifiants :** Alignez `package` (Android) et `bundleIdentifier` (iOS) avec vos stores et canaux de diffusion.

---

## Dépannage et validation

- **Erreurs Metro :** Inspectez les journaux du bundler ou la sortie de la commande CLI.
- **Erreurs natives :** Vérifiez les permissions, plugins Expo et versions de SDK cibles.
- **Tests post-build :** Après installation de l'artefact, contrôlez les permissions, liens profonds, notifications et le lancement hors ligne.

---

## Documentation et liens

- **Guide Catalyst Expo :** [bcat.website/docs/guides/build-expo-react-native](https://bcat.website)
- **CLI Catalyst :** [bcat.website/docs/cli](https://bcat.website)
- **Documentation Expo :** [docs.expo.dev](https://expo.dev)
