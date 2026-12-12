# TP 1.2 : afficher l'annuaire

**Objectif :** afficher la fiche d'un contact et la liste de tous les contacts à partir de données JavaScript, avec l'interpolation et les directives.

**Ressources :** [`style.css`](ressources/style.css) et le [catalogue des composants](ressources/COMPOSANTS.md).

## Mise en place

**1.** Copiez `ressources/style.css` dans `src/assets/`, et importez-le en première ligne de `src/main.js` :

```js
import './assets/style.css'
```

**2.** Remplacez le contenu de `src/App.vue` par le code de départ.

<details>
<summary>Code de départ</summary>

```vue
<script setup>
const contact = {
    firstName: 'Camille',
    lastName: 'Durand',
    service: 'Accueil',
    email: 'camille.durand@exemple.fr',
    remote: true,
    skills: ['Accueil du public', 'Prise de rendez-vous', 'Bureautique'],
};

const contacts = [
    { id: 1, firstName: 'Camille', lastName: 'Durand', service: 'Accueil', email: 'camille.durand@exemple.fr', remote: true },
    { id: 2, firstName: 'Lucas', lastName: 'Martin', service: 'Comptabilité', email: 'lucas.martin@exemple.fr', remote: false },
    { id: 3, firstName: 'Inès', lastName: 'Bernard', service: 'Informatique', email: 'ines.bernard@exemple.fr', remote: true },
    { id: 4, firstName: 'Hugo', lastName: 'Petit', service: 'Accueil', email: 'hugo.petit@exemple.fr', remote: false },
    { id: 5, firstName: 'Léa', lastName: 'Robert', service: 'Ressources humaines', email: 'lea.robert@exemple.fr', remote: false },
];
</script>

<template>
    <h1>Annuaire du service</h1>
</template>
```

</details>

## US 1 : consulter la fiche d'un contact

En tant qu'agent, je veux voir la fiche de Camille Durand afin de connaître son service, son e-mail et ses compétences.

Critères d'acceptation :

- la fiche reprend la [carte contact](ressources/COMPOSANTS.md#carte-contact), avec le nom en majuscules : « Camille DURAND » ;
- un clic sur l'e-mail ouvre la messagerie ;
- le [badge de présence](ressources/COMPOSANTS.md#badge-de-présence) affiche « En télétravail » ou « Sur site » selon `remote` ;
- la carte a une bordure verte uniquement si le contact est en télétravail ;
- les trois compétences s'affichent en liste.

<details>
<summary><strong>Mode guidé</strong></summary>

**1.** Sous le `<h1>`, ajoutez la carte contact du catalogue, avec le prénom, le nom en majuscules (`toUpperCase()`), le service et l'e-mail de `contact`.

<details>
<summary>Corrigé</summary>

`src/App.vue`, sous le `<h1>` :

```vue
    <article class="contact-card">
        <h2 class="contact-card__name">{{ contact.firstName }} {{ contact.lastName.toUpperCase() }}</h2>
        <p>Service : {{ contact.service }}</p>
        <a :href="'mailto:' + contact.email">{{ contact.email }}</a>
    </article>
```

</details>

**2.** Sous le lien, ajoutez le badge de présence avec `v-if` et `v-else`.

<details>
<summary>Corrigé</summary>

```vue
        <p v-if="contact.remote" class="badge badge--remote">En télétravail</p>
        <p v-else class="badge">Sur site</p>
```

</details>

**3.** Sous le badge, ajoutez le titre « Compétences » et la liste, avec `v-for`.

<details>
<summary>Corrigé</summary>

```vue
        <h3 class="contact-card__subtitle">Compétences</h3>
        <ul class="contact-card__skills">
            <li v-for="skill in contact.skills" :key="skill">{{ skill }}</li>
        </ul>
```

</details>

**4.** Ajoutez la classe `contact-card--remote` avec `:class`, uniquement si `contact.remote` vaut `true`.

<details>
<summary>Corrigé</summary>

```vue
    <article class="contact-card" :class="{ 'contact-card--remote': contact.remote }">
```

</details>

**5.** En bas du fichier, ajoutez un `<style scoped>` et collez-y le CSS de la carte contact et du badge de présence, depuis le catalogue.

**6.** Testez : passez `remote` à `false` dans le script, la bordure devient grise et le badge affiche « Sur site ». Remettez `true`.

</details>

## US 2 : voir tous les contacts

En tant qu'agent, je veux voir la liste de tous les contacts du service afin de trouver rapidement un collègue.

Critères d'acceptation :

- un titre affiche « Tous les contacts (5) », le nombre étant calculé à partir de la liste ;
- le [tableau des contacts](ressources/COMPOSANTS.md#tableau-des-contacts) affiche une ligne par contact : nom, service, e-mail cliquable, présence ;
- la présence affiche « Télétravail » ou « Sur site ».

<details>
<summary><strong>Mode guidé</strong></summary>

**1.** Sous la carte, ajoutez le titre avec `contacts.length`.

<details>
<summary>Corrigé</summary>

```vue
    <h2>Tous les contacts ({{ contacts.length }})</h2>
```

</details>

**2.** Sous le titre, ajoutez le tableau du catalogue, avec une ligne par contact (`v-for` sur le `<tr>`). La présence s'affiche avec une condition ternaire.

<details>
<summary>Corrigé</summary>

```vue
    <div class="table-wrapper">
        <table class="contacts-table">
            <thead>
                <tr>
                    <th>Nom</th>
                    <th>Service</th>
                    <th>E-mail</th>
                    <th>Présence</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="person in contacts" :key="person.id">
                    <td>{{ person.firstName }} {{ person.lastName }}</td>
                    <td>{{ person.service }}</td>
                    <td><a :href="'mailto:' + person.email">{{ person.email }}</a></td>
                    <td>{{ person.remote ? "Télétravail" : "Sur site" }}</td>
                </tr>
            </tbody>
        </table>
    </div>
```

</details>

**3.** Ajoutez le CSS du tableau des contacts dans le `<style scoped>`.

**4.** Testez : supprimez un contact du tableau `contacts`, le titre passe à « (4) ». Remettez-le.

</details>

## Bonus

Sous le tableau, affichez `<p class="muted">Aucun contact.</p>` uniquement si la liste est vide. Testez avec `const contacts = [];`.

<details>
<summary>Corrigé</summary>

```vue
    <p v-if="contacts.length === 0" class="muted">Aucun contact.</p>
```

</details>
