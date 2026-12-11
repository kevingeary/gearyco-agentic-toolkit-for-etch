# Etch Studio conventions

Project conventions for content types, templates and assets on Etch Studio sites.

## URL slugs

- Name any custom field that stores a URL path segment **Slug**.
- Use the field key `slug`.
- Reference it in dynamic routes as `{this.fields.slug}`.
- Do not use alternatives such as `url_segment`, `url`, or `permalink` for this purpose.
- Before creating the field, inspect the content type and reuse or rename an equivalent field instead of adding a duplicate.

Example:

```text
Field name: Slug
Field key: slug
Route segment: {this.fields.slug}
```

## Main template

- Name the primary site template `index`.
- The `index` template contains the shared header and footer and renders the current record’s content.
- Wrap the `@render` block in a `<main>` element, placed between the header and footer. Do not leave `@render` as a direct sibling of the header and footer.
- Reuse `index` for standard routes instead of creating equivalent templates with names such as `Default Page` or `Main`.
- Templates render the current record through `this`. Read its fields directly: `this.title`, `this.fields.excerpt`, `this.fields.publishDate.dateFormat("M j, Y")`. Relationship fields resolve to full records (`this.fields.category.title`, `getPath(this.fields.category.id)`), an image field on the record is an object (`this.fields.featuredImage.id`), and an image field on a related record is a bare asset id (`this.fields.author.fields.headshot`).
- Never loop over a data source to fetch the record a template is already rendering (`data('posts', …, this.id)` with a limit of 1). Never use a one-item loop as an "if any" check either. For "has items", use a condition: `data('blog-posts', '', this.id).at(0)` (verified). `.length` renders nothing, and a bare `data(…)` is truthy even when empty.
- `this.*` is empty in the template preview because templates have no record. That's expected. Verify on a real record (temporary blocks on a post, not saved) or on the deployed page, never by changing the template's structure to make the preview show data.
- Templates don't stack, so each one repeats the shared pieces. Shared visible markup (header, footer) goes in a component placed in each template, never a copied block.
- The exception is `etch/head`: inside a component it renders nothing on the deployed site (verified Dec 2026). Head tags such as font preloads go in an `etch/head` block placed directly in each template, as the template's last top-level block. Never put `<title>` or a meta description in one; they override the route's SEO.

## Font preloads

Every site preloads its self-hosted fonts. Without preloads the browser finds the fonts only after parsing the CSS, and the fallback-to-webfont swap is visible on load.

- Each template gets an `etch/head` block named `Font Preloads`, holding one `<link rel="preload">` per font file the site uses. Put it in every template (`index`, single and archive templates alike), as the last top-level block.
- Preload only the files the CSS actually loads (usually the variable `.woff2` for each family). Preloading an unused file wastes bandwidth and logs a console warning.
- `crossorigin` is required, even for same-origin fonts. Without it the preload is fetched twice.
- Whenever fonts change (a family is added, removed or swapped, or a file is renamed or re-uploaded), update the preloads in every template in the same task. Then check the deployed page's `<head>`: each preload `href` must match a font URL in the CSS.
- When building a new template, add the preload block before calling the template done.

```js
const link = (file) => ({ type: 'etch/element', version: 1, context: { name: 'Preload ' + file }, tag: 'link', attributes: { rel: 'preload', href: '/assets/' + file, as: 'font', type: 'font/woff2', crossorigin: '' }, children: [] });
const head = { type: 'etch/head', version: 1, context: { name: 'Font Preloads' }, children: ['archivo-variable.woff2', 'inter-variable.woff2'].map(link) };
```

## Routes sharing a URL level

- Two dynamic routes with the same segment can't be siblings ("A route with this segment already exists here"). To serve two content types at one level (posts and categories both at `/blog/<slug>/`), put one of them under a group route: a segment in parentheses, such as `(categories)`, nests without adding to the URL. Each route keeps its own template.
- Afterwards, check `etch.routes.getPathsAsync()` for `conflict` or `shadowed` paths. A slug used by both types would collide.
- Etch doesn't block a clashing slug when the item is saved. Both pages are marked `conflict` and neither is published, so the existing page disappears too (verified Dec 2026). Before every deploy, run `getPathsAsync()` and stop if any path has status `conflict`; report it to the user instead of deploying.

## Asset collections

- Every uploaded asset must belong to a collection. Never leave an asset uncollected.
- Before uploading, list the existing collections with `etch.assets.listCollectionsAsync()` and reuse a matching one. Only create a collection when none fits.
- Group by what the asset is, using plural names: `Fonts`, `Graphics` (decorative SVGs, patterns, textures), `Icons`, `Logos`, `Photos`, `Documents`.
- Upload files from disk with the MCP `upload_assets` tool when MCP is connected (run the command it returns, exactly as given); fall back to `etch-connector upload` otherwise.
- Assign the collection in the same step as the upload: pass `collectionId` to `upload_assets` or `--collection <id>` to `etch-connector upload`, or call `etch.assets.updateAsync(id, { collectionIds: [collectionId] })` straight after `uploadAsync`.
- `etch.assets.createCollectionAsync(name)` takes the name as a plain string.
- After uploading, confirm with `etch.assets.listAsync()` that no asset has an empty `collectionIds`.

## Image sizes

- An `etch/dynamic-image` only gets a `srcset` when its asset has `width` and `responsiveWidths`. If either is missing (older uploads), regenerate in place, keeping the id: `replaceAsync(id, { data: (await downloadAsync(id)).data })`. If that logs "Decoding error", the file's real format doesn't match its type (e.g. a JPEG named `.webp`): replace it with the true `mimeType`, then `compressAsync(id, { format: 'webp', quality: 85 })`.
- Set `sizes` on every image to the width it actually renders, measured at several viewports, with breakpoints matching the layout's own. Without it, Etch declares the file's full width.
- Attribute expressions have no ternary (`{a ? 'x' : 'y'}` renders empty). When a component's image width depends on a prop (a featured variant, a full-width tier), put one image per variant inside `etch/condition` blocks, each with its own `sizes`.

## Editing components

- A fresh builder loads a component's definition only once something on the open page renders it. Until then `etch.components.getJson(id).blocks` is `[]`, and `enterComponentEditMode` opens an empty tree.
- Before editing a component, confirm its blocks are loaded (non-empty `getJson(id).blocks`, or the content you expect in the edit tree). If they aren't, stop and close with `save: false`. Never write or save an empty component tree.
- Prefer `etch.components.updateAsync(id, { blocks })` on a loaded definition over edit mode for scripted changes. It persists immediately, so read the current blocks, change them, and write them back in one step.

## Block scripts

A block's `script.code` is plain JavaScript source. Never `btoa()` it: Studio's static export ships `code` verbatim inside a `<script type="module">`, so base64 becomes a syntax error and the script silently never runs.

- Attach JavaScript to the element it drives with a block script, never a `<script>` element block. Inline `<script>` text breaks on braces, and asset files are refused as `application/octet-stream`.
- `etch.blocks.update()` rejects a `script` key. Set it with `etch.blocks.replace(id, { ...etch.blocks.getJson(id), script: { code } })`, which returns the new block id, then `saveAsync()`.
