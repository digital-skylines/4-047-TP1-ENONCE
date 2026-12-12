# Catalogue des composants : Annuaire

Ce catalogue contient le HTML et le CSS de chaque élément de l'annuaire. Le HTML est statique : à vous d'y ajouter les directives Vue.

- Les classes communes (boutons, champs, messages) sont dans `style.css`, importé une fois pour toute l'application.
- Le CSS propre à un élément est donné avec lui : copiez-le dans le `<style scoped>` du composant qui affiche cet élément.

## Sommaire

- [Éléments globaux](#éléments-globaux)
- [Carte contact](#carte-contact)
- [Badge de présence](#badge-de-présence)
- [Tableau des contacts](#tableau-des-contacts)
- [Liste de cartes](#liste-de-cartes)
- [Formulaire d'ajout](#formulaire-dajout)
- [Barre de recherche](#barre-de-recherche)
- [Section de page](#section-de-page)

## Éléments globaux

Ces classes sont déjà dans `style.css` et s'utilisent partout.

```html
<!-- Boutons -->
<button type="button" class="btn">Principal</button>
<button type="button" class="btn btn--light">Secondaire</button>
<button type="button" class="btn btn--danger">Supprimer</button>

<!-- Texte secondaire, compteur, message « vide » -->
<p class="muted">5 contacts, dont 1 en favori.</p>

<!-- Message d'erreur -->
<p class="error">Le prénom et le nom sont obligatoires.</p>
```

Aucun CSS à copier : les classes sont dans `style.css`.

## Carte contact

La carte d'un contact. Au TP 1.2, elle affiche aussi le badge de présence et les compétences ; à partir du TP 1.3, l'étoile et les boutons.

Seule au TP 1.2, puis dans la [liste de cartes](#liste-de-cartes) à partir du TP 1.3.

```html
<article class="contact-card contact-card--remote">
  <h2 class="contact-card__name">
    <span class="contact-card__star">★</span>
    Camille DURAND
  </h2>
  <p>Service : Accueil</p>
  <a href="mailto:camille.durand@exemple.fr">camille.durand@exemple.fr</a>

  <!-- TP 1.2 seulement : badge de présence et compétences -->
  <p class="badge badge--remote">En télétravail</p>
  <h3 class="contact-card__subtitle">Compétences</h3>
  <ul class="contact-card__skills">
    <li>Accueil du public</li>
  </ul>

  <!-- À partir du TP 1.3 : boutons -->
  <div class="contact-card__actions">
    <button type="button" class="btn btn--light">Ajouter aux favoris</button>
    <button type="button" class="btn btn--danger">Supprimer</button>
  </div>
</article>
```

- `contact-card--remote` : bordure verte, uniquement pour un contact en télétravail.
- `contact-card__star` : l'étoile, uniquement pour un contact en favori.

CSS à copier dans le `<style scoped>` du composant :

```css
.contact-card {
    padding: 1rem 1.25rem;
    background: #fff;
    border: 2px solid var(--border);
    border-radius: 10px;
}

.contact-card--remote {
    border-color: var(--green);
}

.contact-card p {
    margin: 0 0 0.25rem;
}

.contact-card__name {
    margin-top: 0;
    font-size: 1.15rem;
}

.contact-card__star {
    color: var(--yellow);
}

.contact-card__subtitle {
    margin: 0.75rem 0 0.25rem;
    font-size: 1rem;
}

.contact-card__skills {
    margin: 0;
    padding-left: 1.25rem;
}

.contact-card__actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-top: 0.75rem;
}
```

## Badge de présence

Indique si le contact est en télétravail ou sur site.

Dans la [carte contact](#carte-contact), au TP 1.2.

```html
<p class="badge badge--remote">En télétravail</p>
<p class="badge">Sur site</p>
```

CSS à copier dans le `<style scoped>` du composant :

```css
.badge {
    display: block;
    width: fit-content;
    margin-top: 0.5rem;
    padding: 0.1rem 0.6rem;
    border-radius: 999px;
    background: #eef0f3;
    color: var(--muted);
    font-size: 0.85rem;
    font-weight: 600;
}

.badge--remote {
    background: #e8f6eb;
    color: var(--green);
}
```

## Tableau des contacts

La liste des contacts sous forme de tableau. Sur téléphone, le tableau défile horizontalement.

Au TP 1.2, sous la carte contact.

```html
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
      <tr>
        <td>Camille Durand</td>
        <td>Accueil</td>
        <td><a href="mailto:camille.durand@exemple.fr">camille.durand@exemple.fr</a></td>
        <td>Télétravail</td>
      </tr>
    </tbody>
  </table>
</div>
```

Une ligne `<tr>` par contact, dans le `<tbody>`.

CSS à copier dans le `<style scoped>` du composant :

```css
.table-wrapper {
    overflow-x: auto;
    background: #fff;
    border: 1px solid var(--border);
    border-radius: 10px;
}

.contacts-table {
    width: 100%;
    border-collapse: collapse;
}

.contacts-table th,
.contacts-table td {
    padding: 0.6rem 0.75rem;
    border-bottom: 1px solid var(--border);
    text-align: left;
    white-space: nowrap;
}

.contacts-table th {
    background: #f8f9fb;
}
```

## Liste de cartes

La grille qui contient les cartes contact : une colonne sur téléphone, deux sur tablette, trois sur ordinateur.

Conteneur des [cartes contact](#carte-contact), à partir du TP 1.3. Son CSS va dans le composant qui contient la liste (`App.vue`, puis `ContactsPage.vue`).

```html
<div class="contact-list">
  <!-- les cartes contact -->
</div>
```

CSS à copier dans le `<style scoped>` du composant :

```css
.contact-list {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1rem;
}

@media (min-width: 640px) {
    .contact-list {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (min-width: 960px) {
    .contact-list {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

## Formulaire d'ajout

Le formulaire de création d'un contact : un champ par ligne sur téléphone, sur une ligne à partir de la tablette.

À partir du TP 1.3. Le message d'erreur (`.error`) se place juste après le formulaire.

```html
<form class="contact-form">
  <input type="text" placeholder="Prénom">
  <input type="text" placeholder="Nom">
  <select>
    <option>Accueil</option>
    <option>Comptabilité</option>
    <option>Informatique</option>
    <option>Ressources humaines</option>
  </select>
  <input type="email" placeholder="E-mail">
  <button type="submit" class="btn">Ajouter</button>
</form>
```

CSS à copier dans le `<style scoped>` du composant :

```css
.contact-form {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
}

@media (min-width: 640px) {
    .contact-form {
        flex-direction: row;
        flex-wrap: wrap;
    }

    .contact-form input,
    .contact-form select {
        flex: 1 1 180px;
        width: auto;
    }
}
```

## Barre de recherche

Le champ de recherche des contacts.

À partir du TP 1.3, au-dessus de la liste de cartes.

```html
<input type="search" class="search-bar" placeholder="Rechercher un contact">
```

CSS à copier dans le `<style scoped>` du composant :

```css
.search-bar {
    margin: 1rem 0;
}
```

## Section de page

Une section avec un titre, qui regroupe une partie de la page.

Au TP 1.5. Le titre et le contenu sont fournis par la page.

```html
<section class="page-section">
  <h2 class="page-section__title">Contacts</h2>
  <!-- contenu de la section -->
</section>
```

CSS à copier dans le `<style scoped>` du composant :

```css
.page-section {
    margin-top: 2rem;
}

.page-section__title {
    padding-bottom: 0.5rem;
    border-bottom: 2px solid var(--border);
    font-size: 1.35rem;
}
```
