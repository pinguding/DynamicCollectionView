# A2UI 와 함께 쓰기

**[English](A2UI.md)** · 한국어

[A2UI](https://a2ui.org) 는 서버(에이전트)가 화면을 JSON 으로 기술해 내려주는 Google 의 오픈 프로토콜입니다. 이 문서는 **A2UI v1.0** 형식의 JSON 을 DynamicCollectionView 로 그리는 방법을 설명합니다.

라이브러리 코드는 바뀌지 않습니다. A2UI JSON 은 결국 `[any SectionContext]` 로 바뀌어 `DynamicCollectionView` 에 들어가므로, 엔진 입장에서는 평소와 같은 입력입니다. 이 문서의 코드는 모두 앱 쪽에 두는 예시입니다.

<p align="center">
  <img src="Assets/a2ui-sections.svg" alt="A2UI 메시지 세 개가 차례로 적용되어 캐러셀 섹션과 그리드 섹션이 그려지고, 순서가 바뀌고, 새 상품이 삽입되는 애니메이션" width="880">
</p>

## 목차

- [핵심 관점: 컴포넌트가 아니라 섹션](#핵심-관점-컴포넌트가-아니라-섹션)
- [원칙: 레이아웃은 서버가 내려주지 않는다](#원칙-레이아웃은-서버가-내려주지-않는다)
- [JSON 예시](#json-예시)
- [섹션 카탈로그: 서버와의 약속](#섹션-카탈로그-서버와의-약속)
- [클라이언트 구현](#클라이언트-구현)
  - [1. JSON 읽기](#1-json-읽기)
  - [2. 셀 · 헤더 모델](#2-셀--헤더-모델)
  - [3. 섹션](#3-섹션)
  - [4. 조합](#4-조합)
  - [5. 화면과 액션](#5-화면과-액션)
- [데이터 갱신](#데이터-갱신)
- [섹션이 반복되는 화면](#섹션이-반복되는-화면)
- [정리: 지원 범위](#정리-지원-범위)

---

## 핵심 관점: 컴포넌트가 아니라 섹션

A2UI 의 기본 카탈로그는 `Text`, `Row`, `Column` 같은 작은 컴포넌트를 조립해 화면을 만듭니다. 리스트는 `List → 항목` 두 단계입니다.

DynamicCollectionView 는 **섹션**이 기본 단위입니다. 그래서 A2UI 를 섹션 단위로 씁니다. `List` 와 항목 사이에 섹션 계층이 하나 들어갑니다.

```
원본 A2UI                  DynamicCollectionView 와 함께 쓸 때
─────────                  ────────────────────────────────
List                       List                 = DynamicCollectionView
 └─ 항목 (템플릿)            └─ Section          = SectionContext
                                ├─ header/footer = ReusableViewConfigurableModel
                                └─ 항목 (템플릿)  = CellViewConfigurableModel
```

| A2UI | DynamicCollectionView |
|---|---|
| `root` 의 `List` | `DynamicCollectionView` |
| `List` 의 자식 하나 | 앱에 정의된 `SectionContext` 하나 |
| 섹션의 `children` (템플릿) 항목 하나 | `CellViewConfigurableModel` 하나 |
| 섹션의 `header` / `footer` | `ReusableViewConfigurableModel` |
| 컴포넌트의 `action` | `didSelectItem` 에서 처리 |

A2UI 규격을 벗어나는 것은 없습니다. 섹션은 "자식을 가진 컨테이너 컴포넌트"이고, `Column` 안에 `Row` 를 넣는 것과 형식상 같습니다. 그 컨테이너 타입이 앱이 정의한 커스텀 카탈로그에 있을 뿐입니다.

## 원칙: 레이아웃은 서버가 내려주지 않는다

서버는 **섹션 이름만** 고릅니다. 그 이름이 2열 그리드인지, 캐러셀인지, 간격이 얼마인지는 앱에 미리 정의된 섹션 타입이 갖습니다.

원본 A2UI 도 같은 방식입니다. 기본 카탈로그에는 너비, 높이, 간격, 열 개수 같은 수치가 없고, v1.0 에서는 `theme` 도 제거됐습니다. 생김새는 클라이언트가 정합니다.

| 서버가 바꿀 수 있는 것 | 앱 업데이트가 필요한 것 |
|---|---|
| 섹션의 순서와 개수 | 새로운 종류의 섹션 레이아웃 |
| 각 섹션에 들어갈 데이터 | 새로운 종류의 셀 |
| 어떤 섹션에 어떤 셀을 넣을지 | |

## JSON 예시

배너 캐러셀과 상품 그리드로 된 화면입니다. v1.0 은 `createSurface` 하나에 컴포넌트와 데이터를 함께 담을 수 있어, 메시지 한 벌이 화면 하나가 됩니다.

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
      "productsTitle": "이번 주 인기 상품",
      "banners": [
        {"id": "b1", "title": "겨울 세일", "image": "https://example.com/b1.jpg"},
        {"id": "b2", "title": "신상품", "image": "https://example.com/b2.jpg"}
      ],
      "products": [
        {"id": "p1", "name": "울 코트", "price": "189,000원", "image": "https://example.com/p1.jpg"},
        {"id": "p2", "name": "니트", "price": "59,000원", "image": "https://example.com/p2.jpg"},
        {"id": "p3", "name": "머플러", "price": "29,000원", "image": "https://example.com/p3.jpg"}
      ]
    }
  }
}
```

읽는 법:

- **트리는 id 참조로 이어집니다.** 컴포넌트는 평평한 배열로 오고, `children` / `header` 가 다른 컴포넌트의 `id` 를 가리킵니다. `id: "root"` 가 시작점입니다.
- **`{"@path": "..."}` 는 데이터 바인딩입니다.** `/` 로 시작하면 데이터 모델 루트 기준, 아니면 현재 항목 기준입니다. `product_cell` 의 `"name"` 은 `/products/0/name`, `/products/1/name` 으로 풀립니다.
- **`children` 이 객체면 템플릿입니다.** `/products` 배열의 항목마다 `product_cell` 이 하나씩 만들어집니다. 배열(`["banners", "products"]`)이면 그 순서대로 나열합니다.
- **컴포넌트 `id` 에는 하이픈을 쓸 수 없습니다.** (`product_cell` 은 유효, `product-cell` 은 무효)

## 섹션 카탈로그: 서버와의 약속

서버가 쓸 수 있는 섹션과 셀의 이름, 각각이 받는 속성을 정해 둔 것이 카탈로그입니다. 위 예시의 약속은 다음과 같습니다.

| 컴포넌트 | 종류 | 부모 | 속성 |
|---|---|---|---|
| `BannerCarouselSection` | 섹션 | `List` | `children`: `BannerCard` 목록 |
| `ProductGridSection` | 섹션 | `List` | `children`: `ProductCard` 목록, `header`: `SectionHeader` |
| `BannerCard` | 셀 | `BannerCarouselSection` | `title`, `imageUrl`, `action` |
| `ProductCard` | 셀 | `ProductGridSection` | `title`, `price`, `imageUrl`, `action` |
| `SectionHeader` | 헤더 | `ProductGridSection` | `title` |

A2UI 카탈로그는 JSON Schema 로 작성하며, `allowedParents` / `allowedChildren` 로 위 표의 "부모" 제약을 선언할 수 있습니다. 서버 쪽에서 JSON 을 내보내기 전에 검증하는 데 씁니다.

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

위는 요지만 담은 것입니다. 카탈로그 파일의 전체 형식은 A2UI 공식 저장소의 `specification/v1_0/json/catalog_definition.json` 을 따릅니다.

## 클라이언트 구현

### 1. JSON 읽기

A2UI 메시지를 읽어 컴포넌트 맵과 데이터 모델을 보관하고, 바인딩을 풀어 주는 최소한의 코드입니다. 이 문서의 예시에 필요한 만큼만 구현했습니다.

```swift
import Foundation

/// surface 하나의 상태: 컴포넌트 맵 + 데이터 모델
final class A2UISurface {
    private(set) var components: [String: [String: Any]] = [:]
    private(set) var dataModel: Any = [String: Any]()

    /// 서버 응답을 적용합니다. 메시지 하나 또는 메시지 배열을 받습니다.
    func apply(_ data: Data) throws {
        let json = try JSONSerialization.jsonObject(with: data)
        let messages = (json as? [[String: Any]]) ?? [(json as? [String: Any]) ?? [:]]

        for message in messages where message["version"] as? String == "1.0" {
            if let body = message["createSurface"] as? [String: Any] {
                // 데이터 모델을 먼저 적용해야 컴포넌트가 초기 데이터에 바인딩됩니다.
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

    /// 예시에서는 전체 교체(`/`)와 최상위 키 교체(`/products`)만 다룹니다.
    private func updateDataModel(path: String, value: Any?) {
        let key = String(path.dropFirst())
        if key.isEmpty {
            self.dataModel = value ?? [String: Any]()
        } else if var model = self.dataModel as? [String: Any], key.contains("/") == false {
            model[key] = (value is NSNull) ? nil : value
            self.dataModel = model
        }
    }

    /// `/products/0/name` 같은 경로를 `root` 에서 찾습니다.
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

/// 컴포넌트 정의 + 데이터 위치. 템플릿 안에서는 항목마다 하나씩 만들어집니다.
struct A2UINode {
    let surface: A2UISurface
    let component: [String: Any]
    /// 이 노드가 속한 템플릿 항목의 경로. (`"/products/0"`) 템플릿 밖이면 빈 문자열.
    let itemPath: String

    var type: String { self.component["component"] as? String ?? "" }

    /// 화면 전체에서 유일한 id. diff 의 키가 됩니다.
    ///
    /// 템플릿 항목은 `keyedBy` 필드 값을 써서, 배열 중간에 삽입돼도 같은 항목이 같은 id 를 유지하게 합니다.
    func uniqueId(keyedBy field: String = "id") -> String {
        let componentId = self.component["id"] as? String ?? ""
        guard self.itemPath.isEmpty == false else { return componentId }

        if let key = self.surface.lookup(self.itemPath + "/" + field, in: self.surface.dataModel) {
            return "\(componentId)#\(key)"
        }
        return "\(componentId)@\(self.itemPath)"
    }

    /// 리터럴은 그대로, `{"@path": ...}` 는 데이터 모델에서 읽습니다.
    func resolve(_ raw: Any) -> Any? {
        guard let path = (raw as? [String: Any])?["@path"] as? String else { return raw }
        let absolute = path.hasPrefix("/") ? path : self.itemPath + "/" + path
        return self.surface.lookup(absolute, in: self.surface.dataModel)
    }

    func string(_ key: String) -> String? {
        self.component[key].flatMap(self.resolve).map { "\($0)" }
    }

    /// 정적 목록이면 id 순서대로, 템플릿이면 배열 항목마다 하나씩.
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

    /// `header` 처럼 컴포넌트 하나를 가리키는 속성.
    func child(_ key: String) -> A2UINode? {
        (self.component[key] as? String).flatMap { self.surface.node($0, itemPath: self.itemPath) }
    }

    /// `action.event` 를 현재 데이터로 풀어 돌려줍니다.
    func event(_ key: String = "action") -> (name: String, context: [String: Any])? {
        guard let event = (self.component[key] as? [String: Any])?["event"] as? [String: Any],
              let name = event["name"] as? String
        else { return nil }
        let context = (event["context"] as? [String: Any] ?? [:]).compactMapValues(self.resolve)
        return (name, context)
    }
}
```

### 2. 셀 · 헤더 모델

평소의 `CellViewConfigurableModel` 에 "노드에서 초기화하는 방법"만 추가합니다. 뷰는 A2UI 를 전혀 모릅니다.

> **레지스트리가 없습니다.** Model 과 View 를 `typealias` 로 서로 선언해 두는 것이 전부입니다. Model 은 `typealias CellViewType = ProductCardCell` 로 View 를, View 는 `typealias Model = ProductCardModel` 로 Model 을 가리킵니다. 엔진이 모델 타입에서 셀 타입을 알아내 등록과 dequeue 를 직접 하므로, 뷰 팩토리 · 타입 맵 · `register` 호출을 따로 만들 필요가 없습니다.

```swift
import SwiftUI
import DynamicCollectionView

/// 탭했을 때 A2UI 액션을 꺼내기 위한 표시.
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
        guard let title = node.string("title") else { return nil }   // 필수 값이 없으면 만들지 않음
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
            Color.gray.opacity(0.15).aspectRatio(1, contentMode: .fit)   // 이미지 자리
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

`BannerCardModel` / `BannerCardCell` 도 같은 방식입니다.

### 3. 섹션

섹션도 노드에서 초기화합니다. **레이아웃은 여기 코드에 있습니다.** JSON 에는 `ProductGridSection` 이라는 이름만 있고, 2열이라는 사실은 이 타입이 갖습니다.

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

    // 2열 그리드 + 헤더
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

    // 옆 카드가 살짝 보이는 가로 캐러셀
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

### 4. 조합

JSON 의 `component` 문자열을 Swift 타입에 잇는 부분입니다. 앱이 아는 이름을 `switch` 로 나열하면 됩니다. 여기서 고르는 것은 **Model 뿐**입니다. 그 Model 이 어떤 View 로 그려질지는 2단계의 `typealias` 가 이미 정해 두었으므로, 이 `switch` 가 A2UI 와 화면을 잇는 유일한 연결점입니다. 모르는 이름은 `nil` 을 돌려 건너뛰므로, 구버전 앱이 새 섹션이 섞인 JSON 을 받아도 아는 섹션만 그립니다.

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
    /// `root` 의 `List` 를 읽어 섹션 배열로 만듭니다.
    var sections: [any SectionContext] {
        guard let root = self.node("root"), root.type == "List" else { return [] }
        return root.children().compactMap(makeSection)
    }
}
```

### 5. 화면과 액션

```swift
struct HomeView: View {
    @State private var sections: [any SectionContext] = []
    @State private var surface = A2UISurface()     // 뷰가 다시 만들어져도 유지되도록 State 에 둡니다.

    var body: some View {
        DynamicCollectionView(sections)
            .didSelectItem { item, _ in
                // 탭한 셀의 action.event 를 서버로 보냅니다.
                guard let event = (item as? A2UIBacked)?.node.event() else { return }
                send(event.name, event.context)       // 예: "openProduct", ["productId": "p1"]
            }
            .onAppear { load() }
    }

    private func load() {
        fetchScreenJSON { data in                      // 앱의 네트워크 코드
            try? surface.apply(data)
            sections = surface.sections
        }
    }
}
```

`event.context` 의 바인딩은 탭한 항목의 데이터로 이미 풀려 있습니다. 예시의 `product_cell` 은 `{"productId": {"@path": "id"}}` 였으므로, 두 번째 상품을 탭하면 `["productId": "p2"]` 가 됩니다.

## 데이터 갱신

서버가 `updateDataModel` 을 보내면, 적용한 뒤 섹션을 다시 만들어 넘깁니다. 나머지는 `id` 기반 diff 가 처리합니다.

```json
{
  "version": "1.0",
  "updateDataModel": {
    "surfaceId": "home",
    "path": "/products",
    "value": [
      {"id": "p4", "name": "패딩", "price": "249,000원", "image": "https://example.com/p4.jpg"},
      {"id": "p1", "name": "울 코트", "price": "189,000원", "image": "https://example.com/p1.jpg"},
      {"id": "p3", "name": "머플러", "price": "29,000원", "image": "https://example.com/p3.jpg"}
    ]
  }
}
```

```swift
try surface.apply(updateData)
sections = surface.sections      // p4 삽입, p2 삭제가 애니메이션됩니다.
```

주의할 점이 두 가지 있습니다.

**항목의 `id` 를 데이터에서 가져오세요.** A2UI 템플릿에는 key 개념이 없고 배열 순번만 있습니다. 순번을 셀 `id` 로 쓰면 맨 앞에 하나만 삽입돼도 모든 셀이 "바뀐 것"으로 처리됩니다. 위의 `uniqueId(keyedBy:)` 가 항목의 `id` 필드를 쓰는 이유입니다. 서버는 항목마다 고유한 식별 필드를 내려줘야 합니다.

**`id` 가 같고 값만 바뀐 셀은 다시 그려지지 않습니다.** DynamicCollectionView 는 `id` 로만 같은 항목인지 판단합니다. `p1` 의 가격만 바뀌면 화면에 보이는 셀은 그대로입니다. 대응 방법:

- 값이 바뀌면 `id` 도 바뀌게 합니다. 서버가 항목에 `rev` 같은 변경 번호를 내려주고, `uniqueId` 에 함께 넣습니다. 해당 셀만 교체됩니다.
- 좋아요처럼 셀 안에서 바뀌는 상태는 README 의 "셀 상태: 모델을 단일 진실 공급원(SOT)으로" 방식대로 모델에 둡니다.
- UIKit 에서는 `UIDynamicCollectionView.reloadSection(_:)` 으로 섹션을 통째로 다시 그릴 수 있습니다.

## 섹션이 반복되는 화면

A2UI 템플릿은 배열의 모든 항목에 **같은 컴포넌트 하나**를 찍어냅니다. 그래서 배너·그리드처럼 종류가 섞인 섹션 목록은 위 예시처럼 정적 배열(`["banners", "products"]`)로 나열합니다.

같은 종류의 섹션이 데이터 개수만큼 반복되는 화면에는 `List` 의 `children` 에도 템플릿을 씁니다. 카테고리별 상품 그리드가 그런 경우입니다.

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
  {"id": "outer", "name": "아우터", "products": [{"id": "p1", "name": "울 코트"}]},
  {"id": "knit",  "name": "니트",   "products": [{"id": "p2", "name": "니트"}]}
]}
```

안쪽의 `"path": "products"` 와 `"@path": "name"` 은 상대 경로라서 `/categories/0/products`, `/categories/1/name` 처럼 카테고리마다 따로 풀립니다. 위의 클라이언트 코드는 수정 없이 이 구조를 처리합니다. 섹션 `id` 는 `category_section#outer`, `category_section#knit` 가 됩니다.

셀 `id` 는 화면 전체에서 유일해야 합니다. 같은 상품이 여러 카테고리에 들어갈 수 있다면 `product_cell#p1` 이 두 번 나오므로, 셀 `id` 에 섹션의 키를 함께 넣으세요. (예: `outer/product_cell#p1`)

## 정리: 지원 범위

이 문서의 방식이 쓰는 A2UI v1.0 의 범위입니다.

| 쓰는 것 | 쓰지 않는 것 |
|---|---|
| `createSurface`, `updateComponents`, `updateDataModel` | 기본 카탈로그의 `Text`, `Row`, `Column` 등으로 셀 내부를 조립하는 것 |
| `@path` 바인딩 (절대 / 상대 경로) | `@call` 함수 (`formatString` 등). 서버가 표시용 문자열을 완성해서 내려줍니다 |
| `children` 정적 목록과 템플릿 | 입력 컴포넌트의 양방향 바인딩과 `@checks` 검증 |
| `action.event` | 양방향 함수 호출 메시지 |
| 커스텀 카탈로그 (`@catalogId`) | 스트리밍 중 점진적 렌더링 |

1번의 JSON 읽기 코드는 예시입니다. `updateDataModel` 의 임의 깊이 경로, JSONL 스트림, `@call` 함수까지 필요하면 그 부분을 확장하세요.

같은 JSON 을 A2UI 공식 렌더러(웹, Flutter, Android)에서도 그리려면, 그쪽에도 섹션 카탈로그의 컴포넌트 구현이 있어야 합니다. 공식 렌더러는 기본 카탈로그만 알고 있습니다.
