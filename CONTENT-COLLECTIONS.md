# Content Collections en Astro (v5/v6)

Notas de los conceptos que se usaron al arreglar el blog. El curso que estás
siguiendo usa la API vieja (`type: "content"`, `.slug`, `post.render()`), acá
está la API actual.

## 1. Un solo archivo de config: `src/content.config.ts`

Ya no va dentro de `src/content/`, sino directo en `src/`. Ahí se declaran
todas las colecciones del proyecto.

```ts
import { defineCollection, z } from "astro:content";
import { glob } from "astro/loaders";

const postCollection = defineCollection({
  loader: glob({ pattern: "**/*.md", base: "./src/content/postCollection" }),
  schema: z.object({
    title: z.string(),
    description: z.string(),
    image: z.string(),
  }),
});

export const collections = { posts: postCollection };
```

- `defineCollection` y `z` ahora se importan de `astro:content` (antes `z`
  venía de `astro/zod`).
- **`loader` es obligatorio.** Ya no basta con `type: "content"` — hay que
  decirle explícitamente de dónde saca los archivos. `glob()` es el loader
  para colecciones de archivos locales (md/mdx/json/yaml).
- El nombre que se usa en el resto del código (`getCollection("posts")`) es
  la **clave del objeto `collections`**, no el nombre de la carpeta ni el de
  la variable. Acá la carpeta es `postCollection` pero la colección se llama
  `posts`.

## 2. `id` reemplaza a `slug`

Con el loader `glob`, cada entrada trae un campo `id` (derivado del nombre
de archivo), ya no `slug`. Si el código usa `post.slug`, va a dar
`undefined` y romper las rutas.

```ts
const posts = await getCollection("posts");
posts.map((post) => post.id); // "astro-image-component", etc.
```

## 3. Render de contenido: `render(post)`, no `post.render()`

```ts
import { getCollection, render } from "astro:content";

const { Content } = await render(post);
```

Antes el objeto de la entrada traía su propio método `.render()`. Ahora
`render` es una función suelta que se importa de `astro:content`.

## 4. Rutas dinámicas (`getStaticPaths`)

Los tres puntos anteriores se juntan acá — es donde más fácil se rompe algo
si el nombre de la colección o el campo de slug quedaron desactualizados:

```ts
// src/pages/blog/[slug].astro
export async function getStaticPaths() {
  const posts = await getCollection("posts");   // nombre de la colección
  return posts.map((post) => ({
    params: { slug: post.id },                  // id, no slug
    props: { post },
  }));
}

const { post } = Astro.props;
const { Content } = await render(post);          // función, no método
```

## Checklist rápido si un post da 404 o el build tira error de colección

1. ¿`src/content.config.ts` existe en `src/` (no en `src/content/`)?
2. ¿La colección tiene `loader: glob(...)` con el `base` correcto?
3. ¿`getCollection("nombre")` usa la clave de `collections`, no el nombre
   de la carpeta?
4. ¿Se usa `post.id` en vez de `post.slug`?
5. ¿Se usa `render(post)` (import) en vez de `post.render()`?

## Referencia

https://docs.astro.build/en/guides/upgrade-to/v6/#removed-legacy-content-collections
