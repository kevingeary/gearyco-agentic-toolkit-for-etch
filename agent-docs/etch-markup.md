# Etch markup reference

Detailed rules and examples for sections, containers, cards, lists, components, images and conditions. The short versions of these rules are in `AGENTS.md`.

## Sections (data-etch-element="section")

Section elements have the following CSS by default. Don't duplicate this CSS. Only override it when necessary.

```css
inline-size: 100%;
display: flex;
flex-direction: column;
align-items: center;
```

## Semantic structure

`data-etch-element="section"` is a layout role, and it can go on any tag. Pick the tag for what the content is, not for the layout.

- **A `<section>` needs its own heading.** It's a thematic group of content, so it starts with an `h2` (or the page's `h1`). A band holding only an image, a divider or a spacer is not a section: make it part of the neighbouring section, or use a `<div>` or `<figure>`.
- **One piece of content is one `<article>`.** A blog post, case study, docs page or changelog entry is an `<article>` carrying `data-etch-element="section"`. Its title, intro, byline and cover image go in a `<header>` inside it, and the body goes in a `<div>` after that header. Never split one post into sibling sections such as a header section, a cover section and a body section.
- **Related content stays outside the article.** Related posts, comments, newsletter sign-ups and CTAs are their own sections, placed after the `<article>`, each with its own heading.
- **Padding moves with the section role.** Etch's section default has no padding; ACSS `section--*` classes add the block padding and the `--gutter` inline padding. When a section becomes a `<header>` or `<div>` inside an `<article>`, put `padding-inline: var(--gutter)` on the article and give each child its own `padding-block` and `inline-size: 100%`.

Bad:

```html
<section class="post-header section--m">…h1, byline…</section>
<section class="post-cover section--xs"><img class="post-cover__image" /></section>
<section class="post-body section--m">…content…</section>
```

Good:

```html
<article class="post" data-etch-element="section">
  <header class="post-header">
    <div class="post-header__inner" data-etch-element="container">…h1, byline…</div>
    <img class="post-header__cover" />
  </header>
  <div class="post-body">
    <div class="post-body__inner" data-etch-element="container">…content…</div>
  </div>
</article>
<section class="post-related section--m">…h2 "Related posts", cards…</section>
```

## Containers (data-etch-element="container")

Grouping content inside a section should be done with a "container" (a div with the attribute data-etch-element="container"). This ensures that the content width of the website stays consistent without having to put a max-width on every individual element.

- Containers have `inline-size: 100%;` and `max-inline-size: var(--content-width);` set on them by default. There's no need to write CSS for this.
- Containers have `margin-inline: auto;` by default. Don't duplicate this CSS.
- Containers have `display: flex;` and `flex-direction: column`; by default. Don't duplicate this CSS.

The standard pattern is section > container > content. There can be multiple sibling containers for multiple content groups.

## Cards

A card is its own BEM **block** — not an element of the parent section. The wrapper class uses a single hyphen: `.section-card`, never `.section__card`. Children inside the card are elements of the card block: `.section-card__title`, `.section-card__text`.

Choose a **semantically accurate HTML tag** for the card wrapper based on context:

- `<article>` for self-contained, independently meaningful content
- `<li>` when the card is a list item inside a `ul` or `ol`
- Other tags when the surrounding structure calls for them

Do not default cards to `<div>`. Do not reference `flex-div` or `data-etch-element="flex-div"` — it is deprecated.

Bad example:

```html
<article class="fx-spotlight__card">
  <h3 class="fx-spotlight__card-title">Title</h3>
</article>
```

Good example — cards in a collection (see Grids and Lists below):

```html
<ul class="posts-list" role="list">
  {#loop posts as post}
  <li class="post-card">
    <article class="post-card__inner">
      <h3 class="post-card__title">{post.title}</h3>
    </article>
  </li>
  {/loop}
</ul>
```

## Grids and Lists

Visually these are often laid out as a grid, but semantically they are usually a **list or collection of items** — not a child element of the parent section. The wrapper is its own BEM **block**: `.section-list`, `.posts-list`, never `.section__grid` or `.section__list`.

Choose a **semantically accurate HTML tag** for the collection wrapper:

- `<ul>` or `<ol>` for a collection of similar items — loop the `<li>`, not the card or item block inside it. When the item is a component, loop the component itself with its `tag` prop set to `li` (see Components)
- `<div>` only when the content is not actually a list (e.g. unrelated panels that merely share a grid layout)

The class name can describe layout (`-grid`) or content (`-list`) — either way it is a block, not a `__` element. CSS Grid handles the visual arrangement; the HTML tag carries the meaning.

Bad example:

```html
<div class="fx-spotlight__grid">
  <article class="fx-spotlight-card">…</article>
</div>
```

Good example — collection of items:

```html
<ul class="fx-spotlight-list" role="list">
  {#loop items as item}
  <li class="fx-spotlight-card">
    <h3 class="fx-spotlight-card__title">{item.title}</h3>
    <p class="fx-spotlight-card__text">{item.text}</p>
  </li>
  {/loop}
</ul>
```

Good example — non-list panels sharing a grid layout:

```html
<div class="fx-spotlight-grid">
  <article class="fx-spotlight-card">…</article>
  <article class="fx-spotlight-card">…</article>
</div>
```

## Components

Anything that would typically be a component **must be built as an Etch component with editable props** — never as hand-built, repeated markup on a page. This includes cards (post, tool, appearance, product, testimonial, social), list rows, section headers/intros, timelines, CTAs, and any block used more than once or likely to be reused.

- Create the component with `etch.components.createAsync(name)`, then define it with `etch.components.updateAsync(id, { name, key, description, properties, blocks })`. Place it with an `etch/component` block (`componentId`, prop values in `attributes`). The shared kit's `upsertComponent()` and `instance()` do both (see `etch-shared-helpers.md`).
- Every piece of content is a prop: text, links (`url`), images (`image`), and variants/modifiers (`select`). Reference them in the component's blocks as `{props.key}`; use `group` props to keep related values together.
- Heading levels inside a component are a `select` prop (e.g. `h2`, `h3`) applied through a dynamic element, not a hardcoded tag.
- Repeated items that are real data come from a loop over a data source (or content type) that passes values into the component's props. Page-specific copy is placed as instances with props set on the page (see "When to use dynamic data" below).
- The component's classes follow BEM and its CSS lives on its own Etch selectors, like any other block.
- Don't build class names from props (`card--{props.variant}`): Etch only creates and links selectors for literal classes, so the modifier's CSS may never be output. Put the variant in a data attribute (`data-variant="{props.variant}"`) and style it nested in the base selector (`&[data-variant="featured"] { … }`), or let the parent set a scoped custom property.

### When to use dynamic data

A component makes markup reusable. A data source or content type moves the content somewhere else. These are separate decisions: a repeated card should be a component, but its text doesn't need to live in a data source.

Content behind a data source, content type or loop is harder to edit. The user can't change it on the page they're looking at; they have to find the data source or content entry that holds it. Only take that cost when it buys something.

Use a data source, content type or loop when the content:

- appears in more than one place on the site (one edit should update every place), or
- is a genuine collection the user will add to or reorder over time (players, coaches, posts, FAQs, events, sponsors), or
- comes from the CMS or another system.

Keep it static, as component instances with props set directly on the page, when the content is unique to that page. Typical examples are a numbered "what to bring" list, the steps of a tryout or checkout process, a section's feature bullets, or any short copy block written for one page.

When unsure, build it static and ask the user whether they want it managed as data. Static content is easy to convert later; content spread across data sources is a pain to edit now.

### Keeping data sources lean

Keep one source of truth for each kind of data and shape it where it's used. Never keep the same data structured several ways as separate sources: a JSON copy, a filtered helper and a reshaped helper of the same items are three things to keep in sync.

**Work down this order** and stop at the first step that gets the job done:

1. **Read the item's own data.** A template already has its item under `this`: its fields, its repeaters and groups (`{#loop this.fields.steps as step}`), and its relationship fields. A relationship also writes a backlink onto the type it points at, listing the items that link to it. Backlinks come back in creation order, and Etch Studio has no modifier to sort or filter an array, so if the linked items have an `order` field the user edits, use a general source (step 4) that sorts by it instead.
2. **Fix the content's shape if that's the problem.** Store content the way it's used. Several entries belong in a repeater, not in pipe-delimited lines in a textarea that a source has to parse. Display formatting belongs in the template or CSS, not in a source. Expressions don't support operators (`{index + 1}` renders nothing), so use modifiers: a loop with `indexId: 'index'` numbers its items "01", "02"… with `{index.less(9, '0', '')}{index.add(1)}`. Use single quotes inside attribute expressions; nested double quotes break the HTML panel.
3. **Use an existing general source**, shaped where it's read with Etch's modifiers (`.slice()`, `.at()`, `.pluck()`, …) or a couple of arguments (`data('resources', this.id, 3)`).
4. **Create one general source for that kind of data**, named for the data (`Resources`). Give it a few obvious optional arguments (skip an item, limit the count) instead of creating a separate source for each use. Don't let it grow a long list of flags.
   - **Refer to a specific item by slug, never a raw ID.** On a page that isn't that item's own page (like a homepage table showing one comparison), write `data('comparisonRows', 'gamechanger')`, not `data('comparisonRows', 33)`. A bare ID means nothing to the next reader and breaks silently if the item is recreated. A source that's scoped to an item accepts either: an ID from a template (`this.id`), or a slug that it looks up with `queryContent({ type, where: { 'fields.slug': ref } })`. With no argument it returns everything, and with an unknown slug it returns nothing.
5. **Add a computed source only for real computation** that steps 1–4 can't do, such as counting or scoring across items (`Comparison Scoreboard`). Name it for what it computes, and have it read from the same underlying content.

**Beware of helpers.** A source that only re-filters, re-sorts or re-wraps data that's already reachable (the current item's related rows, the steps already in a repeater, the other items of a type) is a helper the order above makes unnecessary. Don't create one, and when you find one, offer to replace it.

- **Only create a data source when it's necessary.** It has to pass the test above, and no existing content type, field or data source can already supply the data. A template reads its own item through `this.*`; it doesn't need a data source for that.
- **Never create a duplicate.** Before creating one, list the existing sources (`etch.dataSources.list()`) and check what they return with `etch.dataSources.resolveAsync(key, ...args)`. Reuse a source that returns the same content, even under different field names, and pass arguments to a general source (`data('resources', this.id, 3)`) instead of copying its data into a new one. Never hand-copy content type items into a JSON source. On Etch Studio, creating a content type already creates a `js` source under the same key that returns its items, so don't add another.
- **Clean up after changes.** When you change, replace or remove content that uses loops or dynamic data, check whether each data source it read is still needed. If one is unused or now duplicates another, tell the user and offer to remove it.
- **Name it for its data, in Title Case.** The name says what each item is, as a plural noun (`Sign-Up Options`, `Product Feature Categories`), never the page or spot it's used on (`About Categories`, `Join Roles`, `Related Resources`). Demo or placeholder data ends in `(Demo)`. The name is always Title Case (`Comparison Scoreboard`, `Team Season Stats (Demo)`), never sentence case or a raw key. Its key is the camelCase form of the same words (`comparisonRows`), so the name in the Data Manager and the `data('…')` call always match. Renaming the name is safe, because pages reference the key. Changing a key means updating every `data('…')` reference first, found with `auditDataSources()`.
- **Check the entire project before removing one.** Run `auditDataSources()` (see `etch-shared-helpers.md`). It covers every item of every content type, not just pages (an audience or resource item can have its own blocks), plus templates, components, other JS sources and route sources. Delete only sources with no references, and confirm with the user first unless they asked for the cleanup.

**List items:** if a component is rendered as a list item but could also be used outside a list, its root must be the Etch dynamic element with the tag supplied by a component prop — never a hardcoded `li`. Use a `select` prop (e.g. key `tag`, options `li`, `article`, `div`, default the most common) and set the root to `<etch:element tag={props.tag}>` (block type `etch/dynamic-element`, with the tag in its attributes: `attributes: { tag: '{props.tag}', class: '…' }`). In a list, instances set `tag` to `li` directly inside the `ul`/`ol`; don't wrap the component in an extra `li`.

```javascript
const tagProp = {
  name: "Tag",
  key: "tag",
  type: { primitive: "string", specialized: "select" },
  selectOptionsString: ["li", "article", "div"].join("\n"),
};
```

## Images

When asked for images, favor the `<etch:img />` element instead of using a plain `<img />` element:

Bad example:

```html
<img src="{item.featuredImage}" /> // Don't do this
```

Good example for a static use (e.g. no loop), with the URL — use loop key `.featuredImage`:

```html
<etch:img src="{item.featuredImage}" />
```

Good example for a dynamic use (e.g. inside a loop), with the ID — use loop key `.image.id`:

```html
<etch:img mediaId="{item.image.id}" />
```

Important:

- The key for the URL is loop key `.featuredImage`
- The key for the ID is loop key `.image.id`
- Keys loop key `.featuredImage.id` and loop key `.featuredImage.url` do not exist

## Links

- Every link to another domain opens in a new tab: `target="_blank" rel="noopener"`. That includes subdomains (an app, a checkout, docs, a community forum) and links written inside raw HTML or rich-text props. Internal links never get `target`.
- In a component whose link URL is a prop, add a `select` prop for the target (options `_self` and `_blank`, default `_self`) next to the URL prop, and bind it with `target="{props.…}"`. Set it to `_blank` on instances that link off-site. Attribute expressions have no ternary, so the component can't work this out from the URL.
- With ACSS, turn on **Indicate External Links** (`option-indicate-external-links`). It adds an ↗ after every `a[target=_blank]` that doesn't wrap an image or SVG, so the new-tab rule and the indicator stay in sync.

## Conditions

Do not use conditions in defensive programming techniques by default. Act from the assumption that content is available.

Only use conditions when the user requests it, or when it really makes sense.

Conditions and dynamic data in Etch do not support inline fallbacks. Consult the Etch docs (`docs.etchbuilder.io`, or the connected tab's guide via `etch.skills.get()`) whenever you need to know how to use conditions or comparisons.

Bad example:

```html
{#if featuredImage }
<!-- content -->
{#else}
<!-- other content -->
{/if}
```

Good example:

```html
{#if featuredImage }
<!-- content -->
{/if} {#if !featuredImage }
<!-- other content -->
{/if}
```

Bad example:

```html
<etch:img src={item.featuredImage ?? "url-to-fallback-image.jpeg"} />
```

Good example:

```html
{#if featuredImage }
<etch:img src="{item.featuredImage}" />
{/if} {#if !featuredImage }
<etch:img src="url-to-fallback-image.jpeg" />
{/if}
```

## Full pages

If you are asked to build a full page, do not wrap sections in a main tag. Just provide the page section by section.

Bad example:

```html
<main>
  <section></section>
  <section></section>
</main>
```

Good example:

```html
<section></section>
<section></section>
```
