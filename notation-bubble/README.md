# Linked.Archi Basic Visual Notation — Bubble Set

This package is the circle-based (bubble) variant of the Basic visual notation, published at
`https://meta.linked.archi/basic/notation-bubble#`.

Basic is a minimal Linked.Archi modelling language. Its ontology, `https://meta.linked.archi/basic`,
defines three element types (Node, SpecialNode, GroupNode) and three relationship types (Association,
Aggregation and Connection, the generic one). Its manifest, `https://meta.linked.archi/basic/metamodel#Basic`, ties the ontology to a
taxonomy, a presentation-context scheme and two notation sets. Besides Basic's own relationship
types, both sets describe the two core palette classes, `arch:Element` and
`arch:QualifiedRelationship`, so that a renderer has something to draw for an element or
relationship class that nothing nearer describes: a custom extension class directly under a core
class, or a class that its language's notation set does not cover yet.

The default basic set is `../basic-notation.ttl`, published at
`https://meta.linked.archi/basic/notation#`, which draws elements as rectangles. The manifest names
it with `arch:notationSet`. This set draws elements as circles, and the manifest does not name it:
the Workshop participant presentation context in
`https://meta.linked.archi/basic/presentation-contexts#` selects it with `arch:usesNotationSet`.
Both sets use the same palette and the same relationship rendering, so switching between them changes
element geometry only.

## Contents

- `basic-notation-bubble.ttl` — the `BasicBubbleNotation` notation set and its four visual notation
  descriptors.
- `icons/element.svg`, `icons/relationship.svg`, `icons/association.svg`, `icons/aggregation.svg` —
  rendered images, referenced by `arch:prefVisNotation`.
- `icons/glyphs/element.svg`, `icons/glyphs/relationship.svg`, `icons/glyphs/association.svg`,
  `icons/glyphs/aggregation.svg` — compact 16 × 16 glyphs, referenced by `arch:altVisNotation`. They
  draw in `currentColor`: the element glyph sets it to the element outline colour `#424242`, the
  relationship glyphs to `#000000`.

## Coverage

The set describes two core classes and Basic's two relationship types:

- `arch:Element` — any element class that nothing nearer describes. Basic's `Node`, `SpecialNode`
  and `GroupNode` have no descriptor of their own and use this one.
- `arch:QualifiedRelationship` — any relationship class that nothing nearer describes. Core has no
  `arch:Relationship` class; `arch:QualifiedRelationship` is the class every relationship type
  specializes.
- `basic:Association` and `basic:Aggregation` — Basic's own relationship types. `basic:Connection`,
  the generic relationship, has no descriptor of its own and uses the `arch:QualifiedRelationship` one.

Views and other `arch:ModelConcept` subclasses are deliberately not covered.

## Visual rules encoded

- Elements are very light grey-green circles, rendered `ShapeOnly`: a centred label and no icon.
- Relationships carry no colour. Renderers draw them black, and they differ only by line style and
  end decorations:
  - the generic relationship is a solid line with no decoration at the source end and an open
    arrowhead at the target end, so direction reads from source to target;
  - Association is a solid line with no decoration at either end, because it is undirected;
  - Aggregation is a solid line with a hollow diamond at the source end, the whole (the GroupNode),
    and no decoration at the target end.
- Element fill `#E8F0EA` (very light grey-green, HSL 135° 21% 93%), element outline `#424242`, font
  `#212121`. Label text on the fill has a contrast ratio of 13.87:1 (WCAG 2.x relative luminance),
  above the 4.5:1 AA and 7:1 AAA minimums for normal text. The outline is 8.65:1 against the fill and
  10.05:1 against a white canvas, above the 3:1 minimum for non-text graphics. The fill on its own is
  a subtle tint (1.16:1 against white); the outline is what separates an element from the canvas.
- The element outline is a dark neutral, so the tint lives in the element fill alone. It does not
  match the relationship lines, which are black.
- The circle is 80 × 80, the size the repository's other circle-based notation (EDGY v1) uses.
  Fallback elements are drawn next to language-specific ones, so they take a size that already
  exists on the canvas.

## Mapping

| Concept | Kind | Shape | Fill | Stroke | Font | Size | Preferred icon | Glyph |
|---|---|---|---:|---:|---:|---|---|---|
| `arch:Element` | Element | `Circle`, `ShapeOnly` | `#E8F0EA` | `#424242` | `#212121` | 80 × 80 | `https://meta.linked.archi/basic/notation-bubble/icons/element.svg` | `https://meta.linked.archi/basic/notation-bubble/icons/glyphs/element.svg` |
| `arch:QualifiedRelationship` | Relationship | `SolidLine`: `NoDecoration` → `OpenArrowhead` | n/a | `#000000` | n/a | n/a | `https://meta.linked.archi/basic/notation-bubble/icons/relationship.svg` | `https://meta.linked.archi/basic/notation-bubble/icons/glyphs/relationship.svg` |
| `basic:Association` | Relationship | `SolidLine`: `NoDecoration` → `NoDecoration` | n/a | `#000000` | n/a | n/a | `https://meta.linked.archi/basic/notation-bubble/icons/association.svg` | `https://meta.linked.archi/basic/notation-bubble/icons/glyphs/association.svg` |
| `basic:Aggregation` | Relationship | `SolidLine`: `HollowDiamond` → `NoDecoration` | n/a | `#000000` | n/a | n/a | `https://meta.linked.archi/basic/notation-bubble/icons/aggregation.svg` | `https://meta.linked.archi/basic/notation-bubble/icons/glyphs/aggregation.svg` |

The relationship descriptors declare no `lineColor`. `#000000` is what renderers draw for an
uncoloured relationship and what the SVG previews use.

## Selecting the set

The manifest's single `arch:notationSet` names the rectangle set, so this set is never the default.
A tool selects it when the active presentation context is
`https://meta.linked.archi/basic/presentation-contexts#WorkshopContext`, whose
`arch:usesNotationSet` names `https://meta.linked.archi/basic/notation-bubble#BasicBubbleNotation`.
Because the manifest does not name this set, a tool that loads the manifest has to load the sets its
presentation contexts name as well.

## Using the set as a fallback

The element and generic relationship descriptors target the core classes themselves, not a language
class. Anything published for a class itself comes first: a descriptor for the class in the active
set or in a loaded metamodel's default set, or the class's own `arch:prefVisNotation`. Only then does
a renderer take the descriptor of the class's nearest superclass that has one, in the active set or
in a default set. `arch:Element` and `arch:QualifiedRelationship` are the farthest superclasses a
renderer walks to, so these two descriptors apply only when no nearer superclass has a descriptor in
any loaded set. Selecting this set therefore restyles Basic's own classes and classes that nothing
nearer describes, never another language's own notation or a subclass of it. The full order is in
the [visual notation guide](https://meta.linked.archi/docs/guide/visual-notation-guide/#fallback-logic).

## Deployment notes

[`module.json`](../module.json) mounts this set's `icons/` directory, including `glyphs/`, at `/basic/notation-bubble/icons/`.

The TTL references them by their published URIs:

```text
https://meta.linked.archi/basic/notation-bubble/icons/<name>.svg
https://meta.linked.archi/basic/notation-bubble/icons/glyphs/<name>.svg
```

For local or offline use, resolve `https://meta.linked.archi/basic/notation-bubble/icons/` to this set's [`icons/`](icons/) directory.

The SVG files are hand-drawn, self-contained vector assets with no external references.
