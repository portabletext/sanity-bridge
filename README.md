# `@portabletext/sanity-bridge`

> Convert Sanity schemas to Portable Text schemas

The Portable Text Editor and its plugins read a plain [`@portabletext/schema`](https://github.com/portabletext/editor/tree/main/packages/schema) object. This package converts a compiled Sanity schema into that object.

- [Portable Text Editor docs](https://www.portabletext.org)
- [Sanity block type reference](https://www.sanity.io/docs/studio/block-type)
- [Changelog](./CHANGELOG.md)

## Installation

```bash
npm install @portabletext/sanity-bridge @sanity/schema
```

## Quick start

```ts
import {sanitySchemaToPortableTextSchema} from '@portabletext/sanity-bridge'
import {Schema} from '@sanity/schema'
import {defineType} from '@sanity/types'

const body = defineType({
  name: 'body',
  type: 'array',
  of: [
    {
      type: 'block',
      styles: [
        {title: 'Normal', value: 'normal'},
        {title: 'Heading', value: 'h2'},
      ],
      lists: [],
      marks: {
        decorators: [{title: 'Strong', value: 'strong'}],
        annotations: [
          {name: 'link', type: 'object', fields: [{name: 'href', type: 'url'}]},
        ],
      },
    },
    {name: 'image', type: 'object', fields: [{name: 'url', type: 'url'}]},
  ],
})

const sanitySchema = Schema.compile({types: [body]}).get('body')
const schema = sanitySchemaToPortableTextSchema(sanitySchema)
```

`schema` is the Portable Text schema for the `body` field:

```json
{
  "block": {"name": "block"},
  "span": {"name": "span"},
  "styles": [
    {"name": "normal", "title": "Normal", "value": "normal"},
    {"name": "h2", "title": "Heading", "value": "h2"}
  ],
  "lists": [],
  "decorators": [{"name": "strong", "title": "Strong", "value": "strong"}],
  "annotations": [
    {
      "name": "link",
      "title": "Link",
      "fields": [{"name": "href", "type": "string", "title": "Href"}]
    }
  ],
  "blockObjects": [
    {
      "name": "image",
      "title": "Image",
      "fields": [{"name": "url", "type": "string", "title": "Url"}]
    }
  ],
  "inlineObjects": []
}
```

Pass a compiled array type. Compile raw definitions with `Schema.compile`, together with every type they reference by name, and take the field's type with `.get(name)`.

## API

### `sanitySchemaToPortableTextSchema(sanitySchema)`

Returns the Portable Text schema for a compiled Sanity array type.

#### Containers

A block object with an array field that holds `{type: 'block'}` (a code block, callout, table cell) gets its own sub-schema. The nested block's styles, lists, decorators, annotations and inline objects come from that block's own declaration, not from the top-level block.

```ts continue
const codeBlock = defineType({
  name: 'code-block',
  type: 'object',
  fields: [
    {
      name: 'lines',
      type: 'array',
      of: [
        {
          type: 'block',
          styles: [{title: 'Code', value: 'code'}],
          lists: [],
          marks: {decorators: [], annotations: []},
          of: [],
        },
      ],
    },
  ],
})
```

A nested block doesn't inherit from the block around it: anything it leaves undeclared gets Sanity's defaults. Declare what the container allows on its block member. See [Containers and sub-schemas](https://github.com/portabletext/editor/tree/main/packages/schema#containers-and-sub-schemas) for how the result is resolved.

#### Recursive schemas

Types that reference themselves, like an accordion whose body is the array it sits in, convert without looping. Where the conversion meets a type it is already expanding, it stops:

- A named object type becomes a reference, `{type: 'accordion'}`. Its full declaration is at the top level.
- An inline object or annotation gets empty `fields` at the point where it repeats.

Each position that embeds a type gets its own sub-schema, so the output grows with the number of embedding positions, not the number of types. When the full conversion would expand inline objects and annotations more than 100,000 times, the schema converts to a compact form instead:

- A nested block whose annotations and inline objects match the root block's leaves them out where [`compileSchema` and `getSubSchema`](https://github.com/portabletext/editor/tree/main/packages/schema#containers-and-sub-schemas) fill them in from the root.
- Each inline object and annotation is expanded once and reused. Some positions deep inside recursive structures resolve an object type with no fields, so content inserted there loses those fields.

### `createPortableTextMemberSchemaTypes(sanitySchema)`

Returns the members of a Portable Text array as their original Sanity types, with validation, previews and custom components intact. Use it to join a Portable Text type back to its Sanity type by name.

```ts nocheck
import {createPortableTextMemberSchemaTypes} from '@portabletext/sanity-bridge'

const memberTypes = createPortableTextMemberSchemaTypes(sanitySchema)

memberTypes.blockObjects
memberTypes.inlineObjects
memberTypes.annotations
```

### `getSanitySubSchema(sanitySchema, value, path)`

Returns the Sanity types that apply at a path in a value, such as the blocks allowed inside a table cell. It answers the same question as [`getSubSchema`](https://github.com/portabletext/editor/tree/main/packages/schema#containers-and-sub-schemas) from `@portabletext/schema`, with Sanity types.

```ts nocheck
import {getSanitySubSchema} from '@portabletext/sanity-bridge'

const subSchema = getSanitySubSchema(sanitySchema, value, [
  {_key: 'table1'},
  'rows',
  {_key: 'row1'},
  'cells',
  {_key: 'cell1'},
  'content',
  {_key: 'block1'},
])
```

## Related packages

- [`@portabletext/schema`](https://github.com/portabletext/editor/tree/main/packages/schema): the schema this package outputs
- [`@portabletext/editor`](https://github.com/portabletext/editor/tree/main/packages/editor): the Portable Text Editor
- [`@portabletext/block-tools`](https://github.com/portabletext/block-tools): HTML to Portable Text with a Sanity schema

## License

MIT
