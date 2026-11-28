# Using DynamicCollectionView with A2UI

English · **[한국어](A2UI_Kor.md)**

[A2UI](https://a2ui.org) is Google's open protocol in which a server (agent) describes a screen as JSON. This guide shows how to render **A2UI v1.0** JSON with DynamicCollectionView.

The library itself does not change. A2UI JSON ends up as `[any SectionContext]` and goes into `DynamicCollectionView`, so from the engine's point of view it is the usual input. All code in this guide is example code that lives in your app.

<p align="center">
  <img src="Assets/a2ui-sections.svg" alt="Animation: three A2UI messages are applied in turn. A carousel section and a grid section are rendered, their order is swapped, and a new product is inserted." width="880">
</p>

## Table of Contents

- [The key idea: sections, not components](#the-key-idea-sections-not-components)
- [Principle: the server does not send layout](#principle-the-server-does-not-send-layout)
- [Example JSON](#example-json)
- [Section catalog: the contract with the server](#section-catalog-the-contract-with-the-server)
- [Client implementation](#client-implementation)
  - [1. Reading the JSON](#1-reading-the-json)
  - [2. Cell and header models](#2-cell-and-header-models)
  - [3. Sections](#3-sections)
  - [4. Composition](#4-composition)
  - [5. Screen and actions](#5-screen-and-actions)
- [Updating data](#updating-data)
- [Screens with repeating sections](#screens-with-repeating-sections)
- [Summary: what is covered](#summary-what-is-covered)

---

## The key idea: sections, not components

A2UI's Basic Catalog builds screens from small components such as `Text`, `Row` and `Column`. A list has two levels: `List → item`.

DynamicCollectionView's basic unit is the **section**, so we use A2UI at section granularity. One extra level, the section, sits between `List` and its items.

```
Stock A2UI                 With DynamicCollectionView
─────────                  ────────────────────────────────
List                       List                 = DynamicCollectionView
 └─ item (template)         └─ Section          = SectionContext
                                ├─ header/footer = ReusableViewConfigurableModel
                                └─ item (template) = CellViewConfigurableModel
```

| A2UI | DynamicCollectionView |
|---|---|
| The `List` at `root` | `DynamicCollectionView` |
| One child of the `List` | One app-defined `SectionContext` |
| One item of a section's `children` template | One `CellViewConfigurableModel` |
| A section's `header` / `footer` | `ReusableViewConfigurableModel` |
| A component's `action` | Handled in `didSelectItem` |

Nothing here leaves the A2UI specification. A section is a container component with children, formally the same as putting a `Row` inside a `Column`. The container type simply comes from a custom catalog defined by your app.

## Principle: the server does not send layout

The server picks **section names only**. Whether a name means a two-column grid or a carousel, and what the spacing is, belongs to the section type already defined in the app.

Stock A2UI works the same way. The Basic Catalog has no widths, heights, spacing or column counts, and v1.0 removed `theme` as well. Appearance is the client's decision.

| What the server can change | What needs an app update |
|---|---|
| Order and number of sections | A new kind of section layout |
| The data inside each section | A new kind of cell |
| Which cells go into which section | |

## Example JSON

A screen with a banner carousel and a product grid. In v1.0 a single `createSurface` can carry both components and data, so one message is one screen.

```json
{
  "version": "1.0",
  "createSurface": {
    "surfaceId": "home",
    "catalogId": "https://example.com/catalogs/dcv-sections/v1",
    "components": [
      {
        "id": "root",
        "component": "List",
        "@catalogId": "https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json",
        "children": ["banners", "products"]
      },

      {
        "id": "banners",
        "component": "BannerCarouselSection",
        "children": {"path": "/banners", "componentId": "banner_cell"}
      },
      {
        "id": "banner_cell",
        "component": "BannerCard",
        "title": {"@path": "title"},
        "imageUrl": {"@path": "image"},
        "action": {"event": {"name": "openBanner", "context": {"bannerId": {"@path": "id"}}}}
      },

      {
        "id": "products",
        "component": "ProductGridSection",
        "header": "products_header",
        "children": {"path": "/products", "componentId": "product_cell"}
      },
      {
        "id": "products_header",
        "component": "SectionHeader",
        "title": {"@path": "/productsTitle"}
      },
      {
        "id": "product_cell",
        "component": "ProductCard",
        "title": {"@path": "name"},
        "price": {"@path": "price"},
        "imageUrl": {"@path": "image"},
        "action": {"event": {"name": "openProduct", "context": {"productId": {"@path": "id"}}}}
      }
    ],
    "dataModel": {
      "productsTitle": "Popular this week",
      "banners": [
        {"id": "b1", "title": "Winter Sale", "image": "https://example.com/b1.jpg"},
        {"id": "b2", "title": "New Arrivals", "image": "https://example.com/b2.jpg"}
      ],
      "products": [
        {"id": "p1", "name": "Wool Coat", "price": "$189", "image": "https://example.com/p1.jpg"},
        {"id": "p2", "name": "Knit", "price": "$59", "image": "https://example.com/p2.jpg"},
        {"id": "p3", "name": "Muffler", "price": "$29", "image": "https://example.com/p3.jpg"}
      ]
    }
  }
}
```

How to read it:

- **The tree is linked by id.** Components arrive as a flat array, and `children` / `header` point at other components' `id`. `id: "root"` is the entry point.
- **`{"@path": "..."}` is a data binding.** A path starting with `/` is resolved from the data model root; otherwise it is relative to the current item. `"name"` in `product_cell` resolves to `/products/0/name`, `/products/1/name`, and so on.
- **An object-valued `children` is a template.** One `product_cell` is created per item of the `/products` array. An array (`["banners", "products"]`) lists children in that order.
- **Component `id`s cannot contain hyphens.** (`product_cell` is valid, `product-cell` is not.)

## Section catalog: the contract with the server

A catalog fixes the names of the sections and cells the server may use and the properties each one accepts. The contract for the example above:

| Component | Kind | Parent | Properties |
|---|---|---|---|
| `BannerCarouselSection` | Section | `List` | `children`: list of `BannerCard` |
| `ProductGridSection` | Section | `List` | `children`: list of `ProductCard`, `header`: `SectionHeader` |
| `BannerCard` | Cell | `BannerCarouselSection` | `title`, `imageUrl`, `action` |
| `ProductCard` | Cell | `ProductGridSection` | `title`, `price`, `imageUrl`, `action` |
| `SectionHeader` | Header | `ProductGridSection` | `title` |

A2UI catalogs are written in JSON Schema, and `allowedParents` / `allowedChildren` can declare the "Parent" constraint from the table. The server uses this to validate JSON before sending it.

```json
{
  "catalogId": "https://example.com/catalogs/dcv-sections/v1",
  "components": {
    "ProductGridSection": {
      "type": "object",
      "allowedParents": ["List"],
      "allowedChildren": ["ProductCard", "SectionHeader"],
      "properties": {
        "component": {"const": "ProductGridSection"},
        "header": {"$ref": "common_types.json#/$defs/Child"},
        "children": {"$ref": "common_types.json#/$defs/ChildList"}
      },
      "required": ["component", "children", "header"]
    }
  }
}
```

This is only the gist. The full catalog file format follows `specification/v1_0/json/catalog_definition.json` in the official A2UI repository.

## Client implementation

### 1. Reading the JSON

The minimum code to read A2UI messages, keep the component map and data model, and resolve bindings. It implements only what this guide's examples need.

```swift
import Foundation

/// State of one surface: component map + data model
final class A2UISurface {
    private(set) var components: [String: [String: Any]] = [:]
    private(set) var dataModel: Any = [String: Any]()

    /// Applies a server response. Accepts a single message or an array of messages.
    func apply(_ data: Data) throws {
        let json = try JSONSerialization.jsonObject(with: data)
        let messages = (json as? [[String: Any]]) ?? [(json as? [String: Any]) ?? [:]]

        for message in messages where message["version"] as? String == "1.0" {
            if let body = message["createSurface"] as? [String: Any] {
                // Apply the data model first so components bind to the initial data.
                if let model = body["dataModel"] { self.dataModel = model }
                self.upsert(body["components"])
            } else if let body = message["updateComponents"] as? [String: Any] {
                self.upsert(body["components"])
            } else if let body = message["updateDataModel"] as? [String: Any] {
                self.updateDataModel(path: body["path"] as? String ?? "/", value: body["value"])
            }
        }
    }

    private func upsert(_ list: Any?) {
        for component in list as? [[String: Any]] ?? [] {
            if let id = component["id"] as? String { self.components[id] = component }
        }
    }

    /// This example handles only a full replace (`/`) and a top-level key replace (`/products`).
    private func updateDataModel(path: String, value: Any?) {
        let key = String(path.dropFirst())
        if key.isEmpty {
            self.dataModel = value ?? [String: Any]()
        } else if var model = self.dataModel as? [String: Any], key.contains("/") == false {
            model[key] = (value is NSNull) ? nil : value
            self.dataModel = model
        }
    }

    /// Looks up a path such as `/products/0/name` in `root`.
    func lookup(_ path: String, in root: Any?) -> Any? {
        var current = root
        for token in path.split(separator: "/").map(String.init) {
            if let object = current as? [String: Any] {
                current = object[token]
            } else if let array = current as? [Any], let index = Int(token), array.indices.contains(index) {
                current = array[index]
            } else {
                return nil
            }
        }
        return current
    }

    func node(_ componentId: String, itemPath: String = "") -> A2UINode? {
        self.components[componentId].map { A2UINode(surface: self, component: $0, itemPath: itemPath) }
    }
}

/// Component definition + data position. Inside a template, one is created per item.
struct A2UINode {
    let surface: A2UISurface
    let component: [String: Any]
    /// Path of the template item this node belongs to (`"/products/0"`). Empty outside a template.
    let itemPath: String

    var type: String { self.component["component"] as? String ?? "" }

    /// An id unique across the screen. Used as the diffing key.
    ///
    /// Template items use the value of the `keyedBy` field, so an item keeps its id even when others are inserted before it.
    func uniqueId(keyedBy field: String = "id") -> String {
        let componentId = self.component["id"] as? String ?? ""
        guard self.itemPath.isEmpty == false else { return componentId }

        if let key = self.surface.lookup(self.itemPath + "/" + field, in: self.surface.dataModel) {
            return "\(componentId)#\(key)"
        }
        return "\(componentId)@\(self.itemPath)"
    }

    /// Literals are returned as is; `{"@path": ...}` is read from the data model.
    func resolve(_ raw: Any) -> Any? {
        guard let path = (raw as? [String: Any])?["@path"] as? String else { return raw }
        let absolute = path.hasPrefix("/") ? path : self.itemPath + "/" + path
        return self.surface.lookup(absolute, in: self.surface.dataModel)
    }

    func string(_ key: String) -> String? {
        self.component[key].flatMap(self.resolve).map { "\($0)" }
    }

    /// A static list yields nodes in id order; a template yields one per array item.
    func children(_ key: String = "children") -> [A2UINode] {
        if let ids = self.component[key] as? [String] {
            return ids.compactMap { self.surface.node($0, itemPath: self.itemPath) }
        }
        guard let template = self.component[key] as? [String: Any],
              let path = template["path"] as? String,
              let componentId = template["componentId"] as? String
        else { return [] }

        let absolute = path.hasPrefix("/") ? path : self.itemPath + "/" + path
        let items = self.surface.lookup(absolute, in: self.surface.dataModel) as? [Any] ?? []
        return items.indices.compactMap { self.surface.node(componentId, itemPath: "\(absolute)/\($0)") }
    }

    /// A property that points at a single component, such as `header`.
    func child(_ key: String) -> A2UINode? {
        (self.component[key] as? String).flatMap { self.surface.node($0, itemPath: self.itemPath) }
    }

    /// Returns `action.event` resolved against the current data.
    func event(_ key: String = "action") -> (name: String, context: [String: Any])? {
        guard let event = (self.component[key] as? [String: Any])?["event"] as? [String: Any],
              let name = event["name"] as? String
        else { return nil }
        let context = (event["context"] as? [String: Any] ?? [:]).compactMapValues(self.resolve)
        return (name, context)
    }
}
```

### 2. Cell and header models

Take your usual `CellViewConfigurableModel` and add a way to initialize it from a node. The views know nothing about A2UI.

> **There is no registry.** Declaring the Model and the View to each other with a `typealias` is all it takes. The Model points at the View with `typealias CellViewType = ProductCardCell`, and the View points at the Model with `typealias Model = ProductCardModel`. The engine derives the cell type from the model type and handles registration and dequeuing itself, so there is no view factory, type map or `register` call to write.

```swift
import SwiftUI
import DynamicCollectionView

/// Marker used to get the A2UI action when a cell is tapped.
protocol A2UIBacked {
    var node: A2UINode { get }
}

final class ProductCardModel: CellViewConfigurableModel, A2UIBacked {
    typealias CellViewType = ProductCardCell    // Model → View

    let id: String
    let title: String
    let price: String
    let imageURL: URL?
    let node: A2UINode

    init?(node: A2UINode) {
        guard let title = node.string("title") else { return nil }   // no model without the required value
        self.id = node.uniqueId()
        self.title = title
        self.price = node.string("price") ?? ""
        self.imageURL = node.string("imageUrl").flatMap(URL.init(string:))
        self.node = node
    }
}

struct ProductCardCell: CellView {
    typealias Model = ProductCardModel         // View → Model
    private let model: ProductCardModel

    init(model: ProductCardModel, indexPath: IndexPath) {
        self.model = model
    }

    var body: some View {
        VStack(alignment: .leading, spacing: 6) {
            Color.gray.opacity(0.15).aspectRatio(1, contentMode: .fit)   // image placeholder
            Text(model.title).font(.subheadline)
            Text(model.price).font(.subheadline.bold())
        }
    }
}

final class SectionHeaderModel: ReusableViewConfigurableModel {
    typealias ReusableViewType = SectionHeaderView   // Model → View

    let id: String
    let title: String

    init?(node: A2UINode) {
        guard let title = node.string("title") else { return nil }
        self.id = node.uniqueId()
        self.title = title
    }
}

struct SectionHeaderView: ReusableView {
    typealias Model = SectionHeaderModel       // View → Model
    static var elementKind: ReusableViewElementKind { .header }
    private let model: SectionHeaderModel

    init(model: SectionHeaderModel, indexPath: IndexPath) {
        self.model = model
    }

    var body: some View {
        HStack { Text(model.title).font(.headline); Spacer() }
            .padding(.horizontal, 16)
    }
}
```

`BannerCardModel` / `BannerCardCell` follow the same pattern.

### 3. Sections

Sections are initialized from a node too. **The layout lives here, in code.** The JSON only says `ProductGridSection`; the fact that it has two columns belongs to this type.

```swift
struct ProductGridSection: SectionContext {
    let id: String
    var items: [any CellViewConfigurableModel]
    var reusableItems: [String: [any ReusableViewConfigurableModel]] = [:]

    init?(node: A2UINode) {
        guard let header = node.child("header").flatMap(SectionHeaderModel.init(node:)) else { return nil }
        self.id = node.uniqueId()
        self.items = node.children().compactMap(makeCell)
        self.reusableItems[ReusableViewElementKind.header.rawValue] = [header]
    }

    // Two-column grid + header
    var layout: some SectionLayout {
        GridSectionLayout(
            header: { _, _ in ReusableItemLayout(kind: .header, height: .absolute(44)) },
            body: { _, _ in
                HGroupLayout(width: .fractionalWidth(1.0), height: .estimated(240), spacing: 8) {
                    GridItemLayout(width: .fractionalWidth(0.5), height: .estimated(240))
                    GridItemLayout(width: .fractionalWidth(0.5), height: .estimated(240))
                }
            }
        )
        .interGroupSpacing(12)
    }
}

struct BannerCarouselSection: SectionContext {
    let id: String
    var items: [any CellViewConfigurableModel]
    var reusableItems: [String: [any ReusableViewConfigurableModel]] = [:]

    init?(node: A2UINode) {
        self.id = node.uniqueId()
        self.items = node.children().compactMap(makeCell)
    }

    // Horizontal carousel with the next card peeking in
    var layout: some SectionLayout {
        GridSectionLayout(body: { _, _ in
            HGroupLayout(width: .fractionalWidth(0.8), height: .absolute(160)) {
                GridItemLayout(width: .fractionalWidth(1.0), height: .fractionalHeight(1.0))
            }
        })
        .orthogonalScrollingBehavior(.groupPagingCentered)
        .interGroupSpacing(12)
    }
}
```

### 4. Composition

This is where the `component` string from JSON meets a Swift type. List the names your app knows in a `switch`. What you pick here is **only the Model**. Which View draws that Model was already fixed by the `typealias` in step 2, so this `switch` is the single connection point between A2UI and the screen. Unknown names return `nil` and are skipped, so an older app that receives JSON containing a newer section still renders the sections it knows.

```swift
func makeSection(_ node: A2UINode) -> (any SectionContext)? {
    switch node.type {
    case "ProductGridSection":    return ProductGridSection(node: node)
    case "BannerCarouselSection": return BannerCarouselSection(node: node)
    default:                      return nil
    }
}

func makeCell(_ node: A2UINode) -> (any CellViewConfigurableModel)? {
    switch node.type {
    case "ProductCard": return ProductCardModel(node: node)
    case "BannerCard":  return BannerCardModel(node: node)
    default:            return nil
    }
}

extension A2UISurface {
    /// Reads the `List` at `root` and builds the section array.
    var sections: [any SectionContext] {
        guard let root = self.node("root"), root.type == "List" else { return [] }
        return root.children().compactMap(makeSection)
    }
}
```

### 5. Screen and actions

```swift
struct HomeView: View {
    @State private var sections: [any SectionContext] = []
    @State private var surface = A2UISurface()     // kept in State so it survives view re-creation

    var body: some View {
        DynamicCollectionView(sections)
            .didSelectItem { item, _ in
                // Send the tapped cell's action.event to the server.
                guard let event = (item as? A2UIBacked)?.node.event() else { return }
                send(event.name, event.context)       // e.g. "openProduct", ["productId": "p1"]
            }
            .onAppear { load() }
    }

    private func load() {
        fetchScreenJSON { data in                      // your app's networking code
            try? surface.apply(data)
            sections = surface.sections
        }
    }
}
```

Bindings in `event.context` are already resolved against the tapped item's data. `product_cell` declared `{"productId": {"@path": "id"}}`, so tapping the second product yields `["productId": "p2"]`.

## Updating data

When the server sends `updateDataModel`, apply it and rebuild the sections. The `id`-based diff does the rest.

```json
{
  "version": "1.0",
  "updateDataModel": {
    "surfaceId": "home",
    "path": "/products",
    "value": [
      {"id": "p4", "name": "Puffer", "price": "$249", "image": "https://example.com/p4.jpg"},
      {"id": "p1", "name": "Wool Coat", "price": "$189", "image": "https://example.com/p1.jpg"},
      {"id": "p3", "name": "Muffler", "price": "$29", "image": "https://example.com/p3.jpg"}
    ]
  }
}
```

```swift
try surface.apply(updateData)
sections = surface.sections      // p4 is inserted and p2 removed, animated.
```

Two things to watch:

**Take item `id`s from the data.** A2UI templates have no key concept, only array positions. If you use the position as the cell `id`, inserting one item at the front makes every cell look "changed". That is why `uniqueId(keyedBy:)` above uses the item's `id` field. The server must send a unique identifying field per item.

**A cell whose `id` is unchanged is not redrawn when only its values change.** DynamicCollectionView decides item identity by `id` alone. If only the price of `p1` changes, the visible cell stays as it is. Options:

- Make the `id` change when the content changes. Have the server send a revision field such as `rev` per item and include it in `uniqueId`. Only that cell is replaced.
- Keep state that changes inside a cell (likes, etc.) in the model, as described in the README section "Cell state: keep the model as the single source of truth".
- In UIKit, `UIDynamicCollectionView.reloadSection(_:)` redraws a whole section.

## Screens with repeating sections

An A2UI template stamps **one and the same component** for every array item. A mixed list of sections (banner, grid, ...) is therefore written as a static array (`["banners", "products"]`), as in the example above.

When the same kind of section repeats once per data item, use a template on the `List`'s `children` as well. A product grid per category is such a case.

```json
{"id": "root", "component": "List",
 "children": {"path": "/categories", "componentId": "category_section"}},

{"id": "category_section", "component": "ProductGridSection",
 "header": "category_header",
 "children": {"path": "products", "componentId": "product_cell"}},

{"id": "category_header", "component": "SectionHeader", "title": {"@path": "name"}}
```

```json
{"categories": [
  {"id": "outer", "name": "Outerwear", "products": [{"id": "p1", "name": "Wool Coat"}]},
  {"id": "knit",  "name": "Knit",   "products": [{"id": "p2", "name": "Knit"}]}
]}
```

The inner `"path": "products"` and `"@path": "name"` are relative, so they resolve per category: `/categories/0/products`, `/categories/1/name`. The client code above handles this without changes. Section `id`s become `category_section#outer` and `category_section#knit`.

Cell `id`s must be unique across the whole screen. If the same product can appear in several categories, `product_cell#p1` would occur twice, so include the section's key in the cell `id` (for example `outer/product_cell#p1`).

## Summary: what is covered

The part of A2UI v1.0 that this approach uses:

| Used | Not used |
|---|---|
| `createSurface`, `updateComponents`, `updateDataModel` | Composing cell contents from Basic Catalog components (`Text`, `Row`, `Column`, ...) |
| `@path` bindings (absolute / relative) | `@call` functions (`formatString`, ...). The server sends display-ready strings |
| Static and template `children` | Two-way binding of input components and `@checks` validation |
| `action.event` | Bidirectional function-call messages |
| Custom catalogs (`@catalogId`) | Progressive rendering while streaming |

The JSON-reading code in step 1 is an example. If you need `updateDataModel` at arbitrary path depth, JSONL streams or `@call` functions, extend that part.

To render the same JSON with the official A2UI renderers (web, Flutter, Android), those platforms need implementations of the section catalog's components too. The official renderers only know the Basic Catalog.
