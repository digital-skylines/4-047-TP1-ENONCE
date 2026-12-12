# TP 1.3 : rendre l'annuaire interactif

**Objectif :** permettre aux agents de gérer l'annuaire : mettre des contacts en favori, en supprimer, en rechercher et en ajouter.

**Ressources :** le [catalogue des composants](ressources/COMPOSANTS.md).

## Mise en place

L'annuaire passe de la fiche et du tableau du TP 1.2 à une liste de cartes réactive.

**1.** Dans `src/App.vue`, supprimez l'objet `contact`, la carte, le titre « Tous les contacts » et le tableau, ainsi que tout le contenu du `<style scoped>`.

**2.** Importez `ref` et `computed`, transformez `contacts` en `ref()` et ajoutez une propriété `favorite` à chaque contact : `true` pour Lucas Martin, `false` pour les autres.

<details>
<summary>Corrigé</summary>

`src/App.vue`, début du script :

```js
import { ref, computed } from "vue";

// Données
const contacts = ref([
    { id: 1, firstName: 'Camille', lastName: 'Durand', service: 'Accueil', email: 'camille.durand@exemple.fr', remote: true, favorite: false },
    { id: 2, firstName: 'Lucas', lastName: 'Martin', service: 'Comptabilité', email: 'lucas.martin@exemple.fr', remote: false, favorite: true },
    { id: 3, firstName: 'Inès', lastName: 'Bernard', service: 'Informatique', email: 'ines.bernard@exemple.fr', remote: true, favorite: false },
    { id: 4, firstName: 'Hugo', lastName: 'Petit', service: 'Accueil', email: 'hugo.petit@exemple.fr', remote: false, favorite: false },
    { id: 5, firstName: 'Léa', lastName: 'Robert', service: 'Ressources humaines', email: 'lea.robert@exemple.fr', remote: false, favorite: false },
]);
```

</details>

**3.** Sous le `<h1>`, affichez une [carte contact](ressources/COMPOSANTS.md#carte-contact) par contact, dans la [liste de cartes](ressources/COMPOSANTS.md#liste-de-cartes). Pas de badge ni de compétences cette fois. Copiez le CSS des deux éléments dans le `<style scoped>`.

<details>
<summary>Corrigé</summary>

```vue
    <div class="contact-list">
        <article
            v-for="contact in contacts"
            :key="contact.id"
            class="contact-card"
            :class="{ 'contact-card--remote': contact.remote }"
        >
            <h2 class="contact-card__name">{{ contact.firstName }} {{ contact.lastName.toUpperCase() }}</h2>
            <p>Service : {{ contact.service }}</p>
            <a :href="'mailto:' + contact.email">{{ contact.email }}</a>
        </article>
    </div>
```

</details>

## US 1 : mettre un contact en favori

En tant qu'agent, je veux marquer des contacts comme favoris afin de repérer ceux que je sollicite souvent.

Critères d'acceptation :

- chaque carte a un bouton « Ajouter aux favoris », qui devient « Retirer des favoris » une fois le contact en favori ;
- une étoile s'affiche devant le nom des contacts en favori ;
- sous le titre, un compteur affiche « 5 contacts, dont 1 en favori. » et se met à jour à chaque clic ;
- au départ, seul Lucas Martin est en favori.

<details>
<summary><strong>Mode guidé</strong></summary>

**1.** Dans le script, sous les données, créez la fonction `onToggleFavorite(contact)`, qui inverse `contact.favorite`.

<details>
<summary>Corrigé</summary>

```js
function onToggleFavorite(contact) {
    contact.favorite = !contact.favorite;
}
```

</details>

**2.** À la fin de chaque carte, ajoutez la zone de boutons du catalogue avec le bouton des favoris. Son texte dépend de `contact.favorite`.

<details>
<summary>Corrigé</summary>

```vue
            <div class="contact-card__actions">
                <button type="button" class="btn btn--light" @click="onToggleFavorite(contact)">
                    {{ contact.favorite ? "Retirer des favoris" : "Ajouter aux favoris" }}
                </button>
            </div>
```

</details>

**3.** Dans le `<h2>` de la carte, ajoutez l'étoile devant le nom, uniquement pour un contact en favori.

<details>
<summary>Corrigé</summary>

```vue
            <h2 class="contact-card__name">
                <span v-if="contact.favorite" class="contact-card__star">★</span>
                {{ contact.firstName }} {{ contact.lastName.toUpperCase() }}
            </h2>
```

</details>

**4.** Créez la valeur calculée `favoritesCount`, puis affichez le compteur entre le `<h1>` et la liste.

<details>
<summary>Corrigé</summary>

Dans le script, au-dessus des fonctions :

```js
const favoritesCount = computed(() => contacts.value.filter(contact => contact.favorite).length);
```

Dans le template, sous le `<h1>` :

```vue
    <p class="muted">{{ contacts.length }} contacts, dont {{ favoritesCount }} en favori.</p>
```

</details>

</details>

## US 2 : supprimer un contact

En tant qu'agent, je veux supprimer un contact afin de retirer une personne qui a quitté le service.

Critères d'acceptation :

- chaque carte a un bouton « Supprimer », sans demande de confirmation ;
- la carte disparaît et le compteur se met à jour, favoris compris ;
- après un rechargement de la page, tous les contacts reviennent (rien n'est enregistré).

<details>
<summary><strong>Mode guidé</strong></summary>

**1.** Créez la fonction `onRemove(id)`, qui retire le contact de la liste.

<details>
<summary>Corrigé</summary>

```js
function onRemove(id) {
    contacts.value = contacts.value.filter(contact => contact.id !== id);
}
```

</details>

**2.** Dans la zone de boutons, après le bouton des favoris, ajoutez le bouton « Supprimer ».

<details>
<summary>Corrigé</summary>

```vue
                <button type="button" class="btn btn--danger" @click="onRemove(contact.id)">Supprimer</button>
```

</details>

</details>

## US 3 : rechercher un contact

En tant qu'agent, je veux rechercher un contact par son nom afin de le trouver sans parcourir toute la liste.

Critères d'acceptation :

- la [barre de recherche](ressources/COMPOSANTS.md#barre-de-recherche) se place entre le compteur et la liste ;
- la recherche porte sur le prénom suivi du nom, sans tenir compte des majuscules : « AR » trouve Lucas Martin et Inès Bernard ;
- le compteur continue de compter tous les contacts ;
- si aucun contact ne correspond, la page affiche « Aucun contact trouvé. ».

<details>
<summary><strong>Mode guidé</strong></summary>

**1.** Créez une donnée `search`, vide au départ.

<details>
<summary>Corrigé</summary>

```js
// Recherche
const search = ref("");
```

</details>

**2.** Créez la valeur calculée `filteredContacts`.

<details>
<summary>Corrigé</summary>

```js
const filteredContacts = computed(() => {
    return contacts.value.filter(contact => {
        const fullName = contact.firstName + " " + contact.lastName;
        return fullName.toLowerCase().includes(search.value.toLowerCase());
    });
});
```

</details>

**3.** Sous le compteur, ajoutez la barre de recherche reliée à `search`, et le message « Aucun contact trouvé. ». Copiez le CSS de la barre de recherche.

<details>
<summary>Corrigé</summary>

```vue
    <input v-model="search" type="search" class="search-bar" placeholder="Rechercher un contact">

    <p v-if="filteredContacts.length === 0" class="muted">Aucun contact trouvé.</p>
```

</details>

**4.** Dans le `v-for` des cartes, remplacez `contacts` par `filteredContacts`.

</details>

## US 4 : ajouter un contact

En tant qu'agent, je veux ajouter un contact afin d'accueillir un nouveau collègue dans l'annuaire.

Critères d'acceptation :

- le [formulaire d'ajout](ressources/COMPOSANTS.md#formulaire-dajout) se place entre le compteur et la barre de recherche ;
- le prénom et le nom sont obligatoires : sinon, le message « Le prénom et le nom sont obligatoires. » s'affiche sous le formulaire et rien n'est ajouté ;
- le nouveau contact apparaît en dernier, sur site et hors favoris ;
- après l'ajout, les champs se vident, le service revient à « Accueil » et le message d'erreur disparaît.

<details>
<summary><strong>Mode guidé</strong></summary>

**1.** Créez les données `form` et `error`.

<details>
<summary>Corrigé</summary>

```js
// Formulaire
const form = ref({ firstName: "", lastName: "", service: "Accueil", email: "" });
const error = ref("");
```

</details>

**2.** Créez la fonction `onCreate()`.

<details>
<summary>Corrigé</summary>

```js
function onCreate() {
    if (form.value.firstName !== "" && form.value.lastName !== "") {
        contacts.value.push({ id: Date.now(), ...form.value, remote: false, favorite: false });

        form.value = { firstName: "", lastName: "", service: "Accueil", email: "" };
        error.value = "";
    } else {
        error.value = "Le prénom et le nom sont obligatoires.";
    }
}
```

</details>

**3.** Sous le compteur, ajoutez le formulaire du catalogue, relié à `form` avec `v-model`, et le message d'erreur. Copiez le CSS du formulaire.

<details>
<summary>Corrigé</summary>

```vue
    <form class="contact-form" @submit.prevent="onCreate">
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
```

</details>

</details>

## Bonus

Ajoutez sous la barre de recherche une liste déroulante pour filtrer par service. Ses options sont calculées à partir des services présents dans la liste.

<details>
<summary>Corrigé</summary>

Dans le script :

```js
const selectedService = ref("");

const services = computed(() => new Set(contacts.value.map(contact => contact.service)));
```

```js
const filteredContacts = computed(() => {
    return contacts.value.filter(contact => {
        const fullName = contact.firstName + " " + contact.lastName;
        const matchSearch = fullName.toLowerCase().includes(search.value.toLowerCase());
        const matchService = selectedService.value === "" || contact.service === selectedService.value;
        return matchSearch && matchService;
    });
});
```

Dans le template, sous la barre de recherche :

```vue
    <select v-model="selectedService" class="search-bar">
        <option value="">Tous les services</option>
        <option v-for="service in services" :key="service">{{ service }}</option>
    </select>
```

</details>
