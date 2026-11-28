# icons

Collection d'icônes [Lucide](https://lucide.dev) sous forme de composants Vue (SFC), prêtes à l'emploi dans un projet **Vue 3 + Vite + Tailwind CSS**.

## Icônes disponibles

| Fichier            | Icône Lucide  |
| ------------------ | ------------- |
| `Pencil.vue`       | `pencil`      |
| `Print.vue`        | `printer`     |
| `RefreshIcon.vue`  | `refresh-cw`  |

Chaque composant est un simple `<template>` contenant un `<svg>` :
- taille par défaut : `20 × 20` ;
- couleur : `stroke="currentColor"` (hérite de la couleur du texte) ;
- aucune dépendance (pas besoin d'installer `lucide-vue-next`).

## Installation dans un projet Vue

Deux approches : installer le paquet comme dépendance avec npm, ou copier les fichiers dans le projet (par exemple dans `src/components/icons/`).

### Option 1 — avec npm (recommandé)

Directement depuis GitHub :

```bash
npm install github:marcduren/icons
# version précise (tag, branche ou commit) :
npm install github:marcduren/icons#v0.1.0
```

Ou depuis le registre npm, si le paquet y est publié :

```bash
npm install @marcduren/icons
```

Mise à jour : `npm update @marcduren/icons`.

Les icônes s'importent alors depuis le paquet :

```js
import Pencil from '@marcduren/icons/Pencil.vue'
```

Aucune configuration n'est nécessaire : `@vitejs/plugin-vue` compile aussi les fichiers `.vue` situés dans `node_modules`.

### Option 2 — copie avec `degit`

```bash
npx degit marcduren/icons src/components/icons
```

Copie les fichiers sans l'historique git. Relancer la commande avec `--force` pour mettre à jour.

### Option 3 — en sous-module git

```bash
git submodule add git@github.com:marcduren/icons.git src/components/icons
# mise à jour ultérieure :
git submodule update --remote src/components/icons
```

### Option 4 — copie manuelle

Télécharger le ou les fichiers `.vue` voulus et les placer dans `src/components/icons/`.

## Utilisation

### Import dans un composant

Les exemples ci-dessous utilisent des fichiers copiés dans `src/components/icons/`. Avec l'installation npm, remplacer `@/components/icons/` par `@marcduren/icons/`.

```vue
<script setup>
import Pencil from '@/components/icons/Pencil.vue'
import Print from '@/components/icons/Print.vue'
import RefreshIcon from '@/components/icons/RefreshIcon.vue'
</script>

<template>
  <button class="inline-flex items-center gap-2">
    <Pencil />
    Modifier
  </button>
</template>
```

> L'alias `@` → `src` est configuré par défaut dans les projets créés avec `npm create vue@latest`. Sinon, l'ajouter dans `vite.config.js` :
>
> ```js
> import { fileURLToPath, URL } from 'node:url'
> import { defineConfig } from 'vite'
> import vue from '@vitejs/plugin-vue'
>
> export default defineConfig({
>   plugins: [vue()],
>   resolve: {
>     alias: { '@': fileURLToPath(new URL('./src', import.meta.url)) },
>   },
> })
> ```

### Personnalisation avec Tailwind

Les composants ont un seul élément racine (`<svg>`) : grâce à l'héritage d'attributs de Vue, toute classe passée au composant est ajoutée au `<svg>`. Les classes Tailwind priment sur les attributs `width`, `height` et `stroke-width` du SVG.

```vue
<!-- Taille -->
<Pencil class="size-4" />
<Pencil class="w-8 h-8" />

<!-- Couleur (via currentColor) -->
<Print class="text-blue-600" />
<Print class="text-gray-500 hover:text-gray-900 dark:text-gray-400" />

<!-- Épaisseur du trait -->
<RefreshIcon class="stroke-1" />
<RefreshIcon class="stroke-[1.5]" />

<!-- Animation -->
<RefreshIcon class="animate-spin" />
```

La couleur peut aussi venir du parent :

```vue
<button class="text-red-600 hover:text-red-800">
  <Pencil />
</button>
```

Les autres attributs (`aria-*`, `@click`, `title`…) sont transmis de la même façon :

```vue
<!-- Icône décorative -->
<Pencil aria-hidden="true" />

<!-- Icône seule dans un bouton : donner un libellé accessible au bouton -->
<button aria-label="Imprimer" @click="print">
  <Print aria-hidden="true" />
</button>
```

### Enregistrement global (optionnel)

Pour éviter les imports dans chaque composant, dans `src/main.js` :

```js
import { createApp } from 'vue'
import App from './App.vue'
import './style.css'

const app = createApp(App)

const icons = import.meta.glob('./components/icons/*.vue', { eager: true })
for (const [path, mod] of Object.entries(icons)) {
  const name = path.split('/').pop().replace('.vue', '')
  app.component(name, mod.default)
}

app.mount('#app')
```

Avec l'installation npm, importer les icônes depuis le paquet :

```js
import Pencil from '@marcduren/icons/Pencil.vue'
import Print from '@marcduren/icons/Print.vue'
import RefreshIcon from '@marcduren/icons/RefreshIcon.vue'

app.component('Pencil', Pencil)
app.component('Print', Print)
app.component('RefreshIcon', RefreshIcon)
```

Les icônes s'utilisent ensuite directement : `<Pencil class="size-5" />`.

## Ajouter une icône

1. Chercher l'icône sur [lucide.dev/icons](https://lucide.dev/icons) et copier le SVG.
2. Créer un fichier `NomIcone.vue` :

   ```vue
   <template>
     <!-- coller le SVG ici, avec width="20" height="20" et stroke="currentColor" -->
   </template>
   ```

3. Garder un seul élément racine (`<svg>`) pour que les classes passées au composant s'appliquent.
4. Ajouter l'icône au tableau « Icônes disponibles », puis augmenter la version dans `package.json` (par exemple `npm version minor`, qui crée aussi le tag git).

## Licence

Code sous licence MIT. Les icônes proviennent de [Lucide](https://lucide.dev), sous licence ISC.
