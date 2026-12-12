# TP 1.4 : transformer l'annuaire en page

**Objectif :** ranger l'annuaire dans un composant de page, pour que `App.vue` ne serve plus qu'à afficher les pages.

## US 1 : créer la page de l'annuaire

En tant que développeur, je veux que l'annuaire soit un composant de page afin de pouvoir ajouter d'autres pages plus tard.

Critères d'acceptation :

- l'annuaire est dans `src/pages/ContactsPage.vue` ;
- `App.vue` ne fait qu'afficher `ContactsPage` ;
- l'application fonctionne exactement comme à la fin du TP 1.3 ;
- dans les Vue DevTools, l'arbre des composants affiche `App`, puis `ContactsPage`.

<details>
<summary><strong>Mode guidé</strong></summary>

**1.** Créez le dossier `src/pages/` et le fichier `ContactsPage.vue`.

**2.** Coupez tout le contenu de `App.vue`, script, template et style, et collez-le dans `ContactsPage.vue`. Le CSS `scoped` suit le template : il reste dans le même fichier que lui.

**3.** Dans `App.vue`, importez et affichez la page.

<details>
<summary>Corrigé</summary>

`src/App.vue`, tout le fichier :

```vue
<script setup>
import ContactsPage from '@/pages/ContactsPage.vue';
</script>

<template>
    <ContactsPage />
</template>
```

</details>

**4.** Ouvrez les Vue DevTools, cliquez sur `ContactsPage` et modifiez le prénom du premier contact : la carte change aussitôt.

</details>
