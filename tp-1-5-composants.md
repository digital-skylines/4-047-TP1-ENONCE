# TP 1.5 : découper l'annuaire en composants

**Objectif :** découper la page de l'annuaire en composants réutilisables, qui communiquent par des props, des événements, un `v-model` et des slots.

**Ressources :** le [catalogue des composants](ressources/COMPOSANTS.md).

L'arbre de composants à obtenir :

```
App
└── ContactsPage
    ├── PageSection « Nouveau contact »
    │   └── ContactForm
    └── PageSection « Contacts »
        ├── SearchBar
        └── ContactCard (une par contact)
```

Les données `contacts` et `search`, et les fonctions qui modifient `contacts`, restent dans `ContactsPage`. À la fin de chaque US, l'application doit fonctionner exactement comme avant.

## US 1 : un composant pour la carte contact

En tant que développeur, je veux un composant `ContactCard` afin de ne décrire la carte qu'à un seul endroit.

Critères d'acceptation :

- `src/components/ContactCard.vue` reçoit le contact en prop ;
- la carte ne modifie pas le contact elle-même : elle émet `toggle-favorite` et `remove`, avec l'identifiant du contact ;
- les favoris et la suppression fonctionnent comme avant.

<details>
<summary><strong>Mode guidé</strong></summary>

**1.** Créez `ContactCard.vue` et déplacez-y l'`<article>` de la carte, sans le `v-for` ni la `:key`. Déplacez aussi le CSS de la carte contact dans son `<style scoped>`. Sans ce déplacement, la carte perd son style : le CSS `scoped` de la page ne s'applique pas à l'intérieur d'un composant enfant.

<details>
<summary>Corrigé</summary>

`src/components/ContactCard.vue`, script et template :

```vue
<script setup>
defineProps(["contact"]);
const emit = defineEmits(["toggle-favorite", "remove"]);
</script>

<template>
    <article class="contact-card" :class="{ 'contact-card--remote': contact.remote }">
        <h2 class="contact-card__name">
            <span v-if="contact.favorite" class="contact-card__star">★</span>
            {{ contact.firstName }} {{ contact.lastName.toUpperCase() }}
        </h2>
        <p>Service : {{ contact.service }}</p>
        <a :href="'mailto:' + contact.email">{{ contact.email }}</a>

        <div class="contact-card__actions">
            <button type="button" class="btn btn--light" @click="emit('toggle-favorite', contact.id)">
                {{ contact.favorite ? "Retirer des favoris" : "Ajouter aux favoris" }}
            </button>
            <button type="button" class="btn btn--danger" @click="emit('remove', contact.id)">Supprimer</button>
        </div>
    </article>
</template>
```

</details>

**2.** Dans `ContactsPage`, importez `ContactCard` et remplacez l'`<article>` par le composant.

<details>
<summary>Corrigé</summary>

```js
import ContactCard from '@/components/ContactCard.vue';
```

```vue
        <div class="contact-list">
            <ContactCard
                v-for="contact in filteredContacts"
                :key="contact.id"
                :contact="contact"
                @toggle-favorite="onToggleFavorite"
                @remove="onRemove"
            />
        </div>
```

</details>

**3.** `onToggleFavorite` reçoit maintenant un identifiant : cherchez le contact avec `find()`.

<details>
<summary>Corrigé</summary>

```js
function onToggleFavorite(id) {
    const contact = contacts.value.find(contact => contact.id === id);
    contact.favorite = !contact.favorite;
}
```

</details>

</details>

## US 2 : un composant pour la recherche

En tant que développeur, je veux un composant `SearchBar` relié à la page par `v-model` afin de réutiliser la barre de recherche.

Critères d'acceptation :

- `src/components/SearchBar.vue` utilise `defineModel()` ;
- la page l'utilise avec `<SearchBar v-model="search" />` ;
- la recherche « AR » trouve toujours Lucas Martin et Inès Bernard.

<details>
<summary><strong>Mode guidé</strong></summary>

**1.** Créez `SearchBar.vue` avec la barre de recherche et son CSS.

<details>
<summary>Corrigé</summary>

```vue
<script setup>
const search = defineModel();
</script>

<template>
    <input v-model="search" type="search" class="search-bar" placeholder="Rechercher un contact">
</template>
```

</details>

**2.** Dans `ContactsPage`, importez `SearchBar` et remplacez le champ de recherche par `<SearchBar v-model="search" />`.

</details>

## US 3 : un composant pour le formulaire

En tant que développeur, je veux un composant `ContactForm` qui gère sa saisie et sa vérification afin d'alléger la page.

Critères d'acceptation :

- le formulaire, `form`, `error` et la vérification passent dans `src/components/ContactForm.vue` ;
- à l'envoi, si les champs obligatoires sont remplis, il émet `create` avec une copie du contact, puis se vide ;
- s'ils ne le sont pas, il affiche le message d'erreur et n'émet rien : la saisie n'est pas perdue ;
- la page ajoute le contact reçu à la liste.

<details>
<summary><strong>Mode guidé</strong></summary>

**1.** Créez `ContactForm.vue` et déplacez-y le formulaire, le message d'erreur, `form`, `error` et le CSS du formulaire.

<details>
<summary>Corrigé</summary>

```vue
<script setup>
import { ref } from "vue";

const emit = defineEmits(["create"]);

const form = ref({ firstName: "", lastName: "", service: "Accueil", email: "" });
const error = ref("");

function onSubmit() {
    if (form.value.firstName !== "" && form.value.lastName !== "") {
        emit("create", { ...form.value });

        form.value = { firstName: "", lastName: "", service: "Accueil", email: "" };
        error.value = "";
    } else {
        error.value = "Le prénom et le nom sont obligatoires.";
    }
}
</script>

<template>
    <form class="contact-form" @submit.prevent="onSubmit">
        <input v-model.trim="form.firstName" type="text" placeholder="Prénom">
        <input v-model.trim="form.lastName" type="text" placeholder="Nom">
        <select v-model="form.service">
            <option>Accueil</option>
            <option>Comptabilité</option>
            <option>Informatique</option>
            <option>Ressources humaines</option>
        </select>
        <input v-model.trim="form.email" type="email" placeholder="E-mail">
        <button type="submit" class="btn">Ajouter</button>
    </form>
    <p v-if="error" class="error">{{ error }}</p>
</template>
```

</details>

**2.** Dans `ContactsPage`, supprimez `form` et `error`, remplacez `onCreate` par la version ci-dessous, et affichez `<ContactForm @create="onCreate" />` à la place du formulaire.

<details>
<summary>Corrigé</summary>

```js
import ContactForm from '@/components/ContactForm.vue';
```

```js
function onCreate(contact) {
    contacts.value.push({ id: Date.now(), ...contact, remote: false, favorite: false });
}
```

</details>

</details>

## US 4 : des sections avec un titre

En tant qu'agent, je veux que la page soit découpée en sections titrées afin de m'y retrouver.

Critères d'acceptation :

- un composant `PageSection` affiche une [section de page](ressources/COMPOSANTS.md#section-de-page), avec un slot `title` pour le titre et un slot par défaut pour le contenu ;
- la page affiche une section « Nouveau contact » avec le formulaire, et une section « Contacts » avec la recherche, le message vide et la liste ;
- dans les Vue DevTools, l'arbre correspond à celui du début de l'énoncé.

<details>
<summary><strong>Mode guidé</strong></summary>

**1.** Créez `PageSection.vue` avec ses deux slots et son CSS.

<details>
<summary>Corrigé</summary>

```vue
<template>
    <section class="page-section">
        <h2 class="page-section__title">
            <slot name="title" />
        </h2>
        <slot />
    </section>
</template>
```

</details>

**2.** Dans `ContactsPage`, importez `PageSection` et répartissez le contenu sous le compteur dans les deux sections.

<details>
<summary>Corrigé</summary>

```js
import PageSection from '@/components/PageSection.vue';
```

```vue
    <PageSection>
        <template #title>Nouveau contact
```

</details>

</details>

## Bonus

Conservez les contacts après un rechargement de la page : relisez-les dans le `localStorage` au montage de la page, et enregistrez-les à chaque modification avec `watch`.

<details>
<summary>Corrigé</summary>

Dans `ContactsPage.vue`, importez `onMounted` et `watch` depuis `vue`, puis sous les données :

```js
// Sauvegarde dans le localStorage
onMounted(() => {
    const storedContacts = localStorage.getItem("contacts");

    if (storedContacts !== null) {
        contacts.value = JSON.parse(storedContacts);
    }
});

watch(contacts, () => {
    localStorage.setItem("contacts", JSON.stringify(contacts.value));
}, { deep: true });
```

Pour repartir de la liste de départ : F12, onglet Application, Stockage local, supprimez la clé `contacts`.

</details>
