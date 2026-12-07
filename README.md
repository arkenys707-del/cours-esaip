# Mes cours ESAIP – Fiches de révision

## C'est quoi, ce dépôt ?

Ce dépôt rassemble mes fiches de révision en développement web, réalisées pendant ma formation à l'ESAIP. Elles condensent deux cours que j'ai rédigés à partir des formations AnjouSOFT : l'un sur la création d'une **API avec Node.js**, l'autre sur le framework **Vue.js**.

Les deux cours se complètent. Le premier montre comment construire la partie **serveur** : un programme qui stocke les données et les envoie au format JSON. Le second montre comment construire la partie **navigateur** : une interface qui récupère ces données et les affiche sans recharger la page. Mis bout à bout, ils couvrent toute la chaîne d'une application web moderne.

Ces fiches ne remplacent pas les cours complets : elles servent à retrouver vite l'essentiel avant un TP ou un examen.

**Ordre conseillé :** commencer par l'API (les bases de JavaScript y sont reprises), puis passer à Vue.js.

---

## Partie 1 – Construire une API avec Node.js

Tout au long du cours, un même exemple sert de fil conducteur : un **distributeur de billets (DAB)**, que l'on améliore à chaque nouvelle notion.

### 1. JavaScript, ECMAScript et Node.js
- **ECMAScript** désigne la norme officielle (ECMA-262), **JavaScript** le nom que tout le monde utilise, et **V8** le moteur qui exécute le code.
- La version de 2015 (ES6) a tout changé : `let`/`const`, classes, modules, fonctions fléchées, promesses.
- **Node.js** n'est ni un langage ni un framework : c'est un environnement d'exécution qui réunit V8 et des outils pour accéder au système (`fs`, `http`, `process`).
- Node travaille sur **un seul fil d'exécution** : au lieu d'attendre une réponse (fichier, réseau, base de données), il passe à la suite et reprend le résultat plus tard via la boucle d'événements.
- Conséquence : il ne faut **jamais bloquer ce fil unique**, par exemple avec `readFileSync` dans un serveur.

### 2. Premier script
- On installe Node (version LTS) et VS Code ; NVM ou FNM permettent de jongler entre plusieurs versions.
- On déclare avec `const` par défaut et `let` si la valeur doit changer ; on oublie `var`.
- Il n'existe qu'un type `number` ; `typeof` vérifie un type, `parseInt`, `parseFloat` et `Number` font les conversions.
- `process.argv[2]` récupère le premier argument tapé après le nom du script (c'est toujours du texte).
- Le débogueur de VS Code (F5, F10, F11) est bien plus efficace qu'une avalanche de `console.log`.

### 3. Le DAB en JavaScript
- On compare toujours avec `===` et on connaît les valeurs considérées comme fausses (*falsy*).
- Les « clauses de garde » (sortir tôt d'une fonction) évitent les `if` empilés.
- `map`, `filter`, `find` et `reduce` rendent la plupart des boucles inutiles.
- Une fonction calcule et renvoie un résultat ; l'affichage se fait ailleurs. Passer un objet en paramètre rend l'appel plus clair.
- Pour gérer l'attente, trois générations : callback, puis promesse, puis `async`/`await` (la plus lisible).
- Deux systèmes de modules : CommonJS (`require`), l'ancien, et ESM (`import`/`export`), le standard actuel.
- npm sert à créer un projet (`npm init`), installer des paquets et même publier le sien.
- Astuce : on compte l'argent **en centimes entiers** pour éviter les erreurs d'arrondi.

### 4. Un serveur Web
- Toute réponse HTTP contient un code, des en-têtes et un corps, et doit se terminer par `response.end()`.
- `nodemon` ou `node --watch` redémarrent le serveur automatiquement à chaque modification.
- On lit les fichiers avec `fs/promises` et `await`, et on sépare le HTML des données grâce aux templates **EJS**.
- **Express** organise le serveur en routes et en middlewares qui s'exécutent dans l'ordre ; la page 404 se place en dernier.
- Pour gérer des droits, on préfère une **session** stockée sur le serveur à un cookie que l'utilisateur peut modifier.

### 5. Une API REST
- Un **ORM** (ici Sequelize) permet d'interroger la base SQLite avec des objets JavaScript au lieu d'écrire du SQL.
- Les principes **REST** : l'adresse désigne la ressource (`/books/87/comments`), le verbe HTTP indique l'action, et les en-têtes `Accept`/`Content-Type` fixent le format (JSON, XML ou CSV).
- Une bonne adresse utilise des noms au pluriel et en minuscules, aucun verbe, et place filtres et tris après le `?`.
- Chaque réponse porte le bon code : 200, 201, 204, 400, 404, 406, 500.
- Une fois en ligne, **PM2** relance l'API si elle tombe, et **Artillery** teste sa résistance sous la charge.

---

## Partie 2 – Créer une interface avec Vue.js (Vue 3)

### Les idées de départ
- Un **site classique** renvoie une page entière à chaque clic. Une **application JavaScript** n'échange que des données et ne met à jour que la zone utile.
- Vue, créé en 2014 par Evan You, se veut **léger et progressif** : on peut l'ajouter à une seule zone d'une page ou bâtir toute une application.
- Son **DOM virtuel** est une copie de la page en mémoire : Vue compare l'avant et l'après, puis ne modifie que ce qui a réellement changé.
- Vue suit le modèle **MVVM** : les données (Modèle), le HTML (Vue) et l'application qui relie les deux (VueModèle).

### Démarrer une application
```js
Vue.createApp({
  data() { return { message: 'Bonjour Vue !' }; }
}).mount('#app');
```
- `data` est une fonction qui renvoie un objet : chacune de ses propriétés devient **réactive**, et l'écran suit ses changements tout seul.
- Les doubles accolades `{{ ... }}` affichent une valeur dans le texte d'une balise, mais pas dans un attribut.

### Les directives à connaître
| Directive | Raccourci | À quoi elle sert |
|---|---|---|
| `v-if` / `v-else-if` / `v-else` | – | Ajouter ou retirer un élément selon une condition |
| `v-show` | – | Masquer un élément en CSS, sans le supprimer |
| `v-for` + `:key` | – | Afficher un élément pour chaque entrée d'une liste |
| `v-on` | `@` | Réagir à un événement (`.prevent`, `.stop`, `.once`, `.enter`) |
| `v-bind` | `:` | Relier un attribut à une donnée (dans un seul sens) |
| `v-model` | – | Relier un champ de formulaire dans les deux sens (`.lazy`, `.number`, `.trim`) |

### Calculer et réagir
- `computed` : une valeur déduite d'autres données, **gardée en mémoire** tant qu'elles ne changent pas ; on l'écrit sans parenthèses.
- `methods` : des fonctions pour agir ou calculer avec des paramètres, relancées à chaque appel.
- `watch` : du code qui se déclenche quand une donnée change, parfait pour les appels au serveur.
- Piège classique : pas de fonction fléchée dans ces trois options si on utilise `this`.

### Les composants
- Un composant est un bloc d'interface réutilisable, déclaré avec `app.component(...)` ou rangé dans un fichier `.vue`.
- Les données **descendent** du parent vers l'enfant par les *props* (que l'enfant ne modifie pas) ; les messages **remontent** par des événements (`this.$emit`).
- Les *slots* permettent au parent d'insérer du contenu HTML dans l'enfant.

### Le cycle de vie
- `mounted` s'exécute quand le composant apparaît : c'est là qu'on charge des données ou qu'on touche au DOM.
- `unmounted` sert à faire le ménage (arrêter un minuteur, par exemple).
- `ref="champ"` et `this.$refs.champ` donnent accès à un vrai élément de la page, une fois le composant monté.

### Pour la suite
Créer un projet avec Vite (`npm create vue@latest`), ajouter Vue Router pour gérer plusieurs pages, Pinia pour partager des données entre composants, et découvrir l'API Composition.

---

*Fiches réalisées par Allison LE MORVAN FEKETE.*
