# TP 1.1 : installer l'environnement et créer le projet

**Objectif :** disposer d'un projet Vue.js qui fonctionne, dans lequel vous construirez l'annuaire du service pendant toute la journée.

## US 1 : préparer son poste

En tant que développeur, je veux installer Node.js afin de pouvoir créer et lancer un projet Vue.js.

Critères d'acceptation :

- `node -v` affiche une version 22.18 ou supérieure ;
- `npm -v` affiche un numéro de version.

<details>
<summary><strong>Mode guidé</strong></summary>

**1.** Dans PowerShell, vérifiez la version installée avec `node -v`. Si elle est suffisante, passez à l'US 2.

**2.** Sinon, désinstallez l'ancien Node.js (Paramètres de Windows, Applications), puis installez nvm : téléchargez `nvm-setup.exe` sur https://github.com/coreybutler/nvm-windows/releases.

**3.** Fermez et rouvrez PowerShell, puis installez la version LTS :

```powershell
nvm install lts
nvm use lts
node -v
npm -v
```

Si `nvm use` renvoie une erreur d'accès, relancez PowerShell en tant qu'administrateur. Si PowerShell refuse d'exécuter `npm`, utilisez l'invite de commandes (`cmd`).

</details>

## US 2 : créer le projet

En tant que développeur, je veux créer le projet `formation-vue` afin d'y développer l'annuaire.

Critères d'acceptation :

- le projet démarre avec `npm run dev` ;
- http://localhost:5173 affiche « You did it! ».

<details>
<summary><strong>Mode guidé</strong></summary>

**1.** Dans le dossier de vos projets, lancez `npm create vue@latest` et répondez :

| Question | Réponse |
|---|---|
| Nom du projet | `formation-vue` |
| Utiliser TypeScript ? | Non |
| Fonctionnalités à inclure | Aucune (Entrée) |
| Fonctionnalités expérimentales | Non |
| Ignorer tout le code d'exemple ? | Oui |

**2.** Installez les dépendances et lancez le projet :

```powershell
cd formation-vue
npm install
npm run dev
```

**3.** Ouvrez le projet dans VS Code avec `code .` et repérez : la `div` `#app` dans `index.html`, l'appel à `createApp()` dans `src/main.js`, les trois parties de `src/App.vue`.

</details>

## US 3 : afficher un premier message

En tant que développeur, je veux modifier le composant principal afin de vérifier que mes changements s'affichent aussitôt.

Critères d'acceptation :

- la page affiche « Bonjour Vue.js ! » en vert ;
- une modification du texte s'affiche dès l'enregistrement, sans recharger la page.

<details>
<summary><strong>Mode guidé</strong></summary>

**1.** Remplacez le contenu de `src/App.vue` : une constante `name` dans le script, affichée dans un `<h1>`, et un style `scoped` qui met le titre en vert (`#42b883`).

<details>
<summary>Corrigé</summary>

`src/App.vue`, tout le fichier :

```vue
<script setup>
const name = "Vue.js";
</script>

<template>
    <h1>Bonjour {{ name }} !</h1>
</template>

<style scoped>
h1 {
    color: #42b883;
}
</style>
```

</details>

**2.** Remplacez `"Vue.js"` par votre prénom et enregistrez : le titre change aussitôt.

</details>
