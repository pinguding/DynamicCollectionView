# DynamicCollectionView

**[English](README.md)** · 한국어

> **Server-Driven UI 를 위한 Render Engine.**
> 서버가 내려주는 데이터(Section / Cell / ReusableView 모델)만으로 화면의 레이아웃과 구성이 결정되는, `UICollectionView` 기반 동적 렌더링 엔진입니다.
>
> **Google A2UI v1.0 JSON 을 그대로 그립니다.** 라이브러리 수정 없이, 추가 의존성 없이, 그리드 · 캐러셀 · 헤더가 섞인 화면을 A2UI 메시지 한 벌로 만듭니다. → [A2UI 와 함께 쓰기](#a2ui-와-함께-쓰기)

`UICollectionView` 의 `UICollectionViewCompositionalLayout` 과 `UICollectionViewDiffableDataSource` 를 **SwiftUI 에서도 최대한 그대로 사용할 수 있도록** 만든 프로젝트이며, **3rd-party 의존성이 없습니다.**

## 왜 이 라이브러리인가

- 🤖 **A2UI 를 위한 네이티브 리스트 엔진** — A2UI 기본 카탈로그의 `List` 는 세로 또는 가로 한 방향 배치가 전부입니다. DynamicCollectionView 는 같은 A2UI v1.0 JSON 에 **섹션** 계층을 더해, 한 스크롤 안에 그리드 · 캐러셀 · 헤더/푸터를 섞고 `id` 기반 diff 애니메이션까지 붙입니다. [자세히 보기](#a2ui-와-함께-쓰기)
- 🧩 **Server-Driven UI 렌더 엔진** — 화면을 코드가 아니라 **데이터**로 정의합니다. 서버가 섹션·셀·레이아웃 구성을 내려주면, 모델→셀 매핑 규칙에 따라 그대로 렌더링되므로 **앱 배포 없이 화면 구성을 바꿀 수 있습니다.**
- 🔀 **이종(heterogeneous) 셀 혼합** — "모델 1개 = 셀 1개". 한 컬렉션 안에 서로 다른 타입의 셀과 레이아웃을 자유롭게 섞을 수 있습니다.
- 🎛 **표현력 있는 레이아웃 DSL** — Grid · List · WaterFall · 캐러셀 · 중첩 그룹을 선언형으로 구성. CompositionalLayout 의 표현력을 그대로 노출합니다.
- ✨ **자동 diff** — DiffableDataSource 가 `id` 기준으로 추가·삭제·이동을 자동 애니메이션합니다.
- 🧱 **UIKit · SwiftUI 양쪽 지원** — UIKit `UIDynamicCollectionView` / SwiftUI `DynamicCollectionView`(값·바인딩 init 모두). 의존성 0, 전체 public API **DocC 문서화**.

---

## 목차

- [요구 사항](#요구-사항)
- [설치](#설치-swift-package-manager)
- [A2UI 와 함께 쓰기](#a2ui-와-함께-쓰기)
  - [기본 A2UI 와 무엇이 다른가](#기본-a2ui-와-무엇이-다른가)
  - [세 단계로 끝납니다](#세-단계로-끝납니다)
  - [앱 배포 없이 바뀌는 것](#앱-배포-없이-바뀌는-것)
- [구조](#구조)
  - [디렉터리](#디렉터리)
  - [레이어 설계](#레이어-설계)
  - [데이터 흐름](#데이터-흐름)
- [핵심 개념](#핵심-개념)
- [SwiftUI 에서 사용](#swiftui-에서-사용)
  - [셀 정의 (모델 + 뷰)](#셀-정의-모델--뷰)
  - [셀 상태: 모델을 단일 진실 공급원(SOT)으로](#셀-상태-모델을-단일-진실-공급원sot으로)
  - [섹션 정의 & 화면 표시](#섹션-정의--화면-표시)
  - [Grid 레이아웃](#grid-레이아웃)
  - [중첩 그룹 (그룹 안의 그룹)](#중첩-그룹-그룹-안의-그룹)
  - [List 레이아웃](#list-레이아웃)
  - [WaterFall 레이아웃](#waterfall-레이아웃)
  - [Carousel (가로 페이징)](#carousel-가로-페이징)
  - [Header / Footer](#header--footer)
  - [다중 섹션](#다중-섹션)
  - [이벤트 핸들러](#이벤트-핸들러)
  - [페이지네이션 (무한 스크롤)](#페이지네이션-무한-스크롤)
  - [데이터 갱신 (선언형)](#데이터-갱신-선언형)
- [UIKit 에서 사용](#uikit-에서-사용)
  - [셀 / 모델 / 섹션 정의](#셀--모델--섹션-정의)
  - [UIDynamicCollectionView 사용](#uidynamiccollectionview-사용)
  - [증분 갱신 API](#증분-갱신-api)
- [레이아웃 DSL 레퍼런스](#레이아웃-dsl-레퍼런스)
- [라이선스](#라이선스)

---

## 요구 사항

- iOS 14.0+
- Swift 5.9+

## 설치 (Swift Package Manager)

`Package.swift` 의 의존성에 추가:

```swift
dependencies: [
    .package(url: "https://github.com/pinguding/DynamicCollectionView.git", from: "1.3.1")
]
```

또는 Xcode 의 **File ▸ Add Package Dependencies…** 에 저장소 URL 을 입력합니다.

---

## A2UI 와 함께 쓰기

[A2UI](https://a2ui.org) 는 서버(에이전트)가 화면을 JSON 으로 기술해 내려주는 Google 의 오픈 프로토콜입니다. **DynamicCollectionView 는 A2UI v1.0 JSON 을 그대로 받아 그립니다.** 엔진을 고칠 필요도, 다른 라이브러리를 붙일 필요도 없습니다. A2UI 를 컴포넌트 단위가 아니라 **섹션 단위**로 쓰면 됩니다.

<p align="center">
  <img src="Docs/Assets/a2ui-sections.svg" alt="A2UI 메시지 세 개가 차례로 적용되어 캐러셀 섹션과 그리드 섹션이 그려지고, 순서가 바뀌고, 새 상품이 삽입되는 애니메이션" width="880">
</p>

```
기본 A2UI                  DynamicCollectionView
─────────                  ─────────────────────
List                       List                 = DynamicCollectionView
 └─ 항목 (템플릿)            └─ Section          = SectionContext
                                ├─ header/footer = ReusableViewConfigurableModel
                                └─ 항목 (템플릿)  = CellViewConfigurableModel
```

### 기본 A2UI 와 무엇이 다른가

A2UI 기본 카탈로그는 대화 중에 카드 하나를 띄우는 용도에 맞춰져 있습니다. 커머스 홈이나 피드처럼 구간마다 배치가 다른 긴 화면은 그 어휘로 표현되지 않습니다. 섹션 계층이 그 자리를 채웁니다.

| | A2UI 기본 카탈로그의 `List` | DynamicCollectionView 의 섹션 |
|---|---|---|
| 배치 | 세로 또는 가로, 한 방향 | 섹션마다 Grid · List · WaterFall · 캐러셀 · 중첩 그룹 |
| 한 화면의 구성 | 리스트 하나에 배치 하나 | 한 스크롤 안에 서로 다른 섹션을 혼합 |
| 헤더 / 푸터 | 개념 없음 | 섹션별 header / footer |
| 그리드 | 없음. `Row` 와 `weight` 로 표를 흉내 | N 열 그리드, 가변 높이 WaterFall |
| 데이터 갱신 | 렌더러 구현에 따름 | `id` 기반 diff 로 삽입 · 삭제 · 이동 애니메이션 |
| 셀 재사용 | 렌더러 구현에 따름 | `UICollectionView` 셀 재사용 |
| JSON 규격 | A2UI v1.0 | A2UI v1.0 그대로 (섹션은 커스텀 카탈로그의 컨테이너) |

### 세 단계로 끝납니다

**① 서버는 섹션 이름과 데이터만 보냅니다.** 메시지 한 벌이 화면 하나입니다.

```json
{
  "version": "1.0",
  "createSurface": {
    "surfaceId": "home",
    "components": [
      {"id": "root", "component": "List", "children": ["banners", "products"]},

      {"id": "banners", "component": "BannerCarouselSection",
       "children": {"path": "/banners", "componentId": "banner_cell"}},
      {"id": "banner_cell", "component": "BannerCard", "title": {"@path": "title"}},

      {"id": "products", "component": "ProductGridSection",
       "header": "products_header",
       "children": {"path": "/products", "componentId": "product_cell"}},
      {"id": "products_header", "component": "SectionHeader", "title": {"@path": "/productsTitle"}},
      {"id": "product_cell", "component": "ProductCard",
       "title": {"@path": "name"}, "price": {"@path": "price"}}
    ],
    "dataModel": {
      "productsTitle": "이번 주 인기 상품",
      "banners":  [{"id": "b1", "title": "겨울 세일"}, {"id": "b2", "title": "신상품"}],
      "products": [{"id": "p1", "name": "울 코트", "price": "189,000원"},
                   {"id": "p2", "name": "니트", "price": "59,000원"}]
    }
  }
}
```

**② 앱은 이미 갖고 있는 섹션에 초기화 방법 하나를 더합니다.** 레이아웃은 평소 쓰던 DSL 그대로입니다.

```swift
struct ProductGridSection: SectionContext {
    let id: String
    var items: [any CellViewConfigurableModel]
    var reusableItems: [String: [any ReusableViewConfigurableModel]] = [:]

    init?(node: A2UINode) {                                   // A2UI 노드에서 초기화
        guard let header = node.child("header").flatMap(SectionHeaderModel.init(node:)) else { return nil }
        self.id = node.uniqueId()
        self.items = node.children().compactMap(makeCell)     // 템플릿 항목 → 셀 모델
        self.reusableItems[ReusableViewElementKind.header.rawValue] = [header]
    }

    var layout: some SectionLayout {                          // 2열 그리드 + 헤더
        GridSectionLayout(
            header: { _, _ in ReusableItemLayout(kind: .header, height: .absolute(44)) },
            body: { _, _ in
                HGroupLayout(width: .fractionalWidth(1.0), height: .estimated(240), spacing: 8) {
                    GridItemLayout(width: .fractionalWidth(0.5), height: .estimated(240))
                    GridItemLayout(width: .fractionalWidth(0.5), height: .estimated(240))
                }
            }
        )
    }
}
```

**레지스트리가 없습니다.** 셀을 어디에도 등록하지 않습니다. Model 과 View 가 `typealias` 로 서로를 가리키기만 하면, 엔진이 모델 타입에서 셀 타입을 알아내 등록과 dequeue 를 직접 처리합니다.

```swift
final class ProductCardModel: CellViewConfigurableModel {
    typealias CellViewType = ProductCardCell      // Model → View
    let id: String
    let title: String

    init?(node: A2UINode) {
        guard let title = node.string("title") else { return nil }
        self.id = node.uniqueId()
        self.title = title
    }
}

struct ProductCardCell: CellView {
    typealias Model = ProductCardModel            // View → Model
    private let model: ProductCardModel

    init(model: ProductCardModel, indexPath: IndexPath) { self.model = model }
    var body: some View { Text(model.title) }
}
```

뷰 팩토리도, 타입 맵도, `register` 호출도 없습니다. A2UI 쪽에서 할 일은 `component` 이름을 보고 어떤 Model 을 만들지 고르는 `switch` 하나뿐이고, 그 Model 이 어떤 View 로 그려질지는 위의 `typealias` 두 줄이 이미 정해 두었습니다. 헤더/푸터도 같습니다. (`ReusableViewType` ↔ `Model`)

**③ 그립니다.**

```swift
try surface.apply(jsonData)                    // A2UI 메시지 적용
DynamicCollectionView(surface.sections)        // 캐러셀 + 헤더 달린 2열 그리드
    .didSelectItem { item, _ in
        guard let event = (item as? A2UIBacked)?.node.event() else { return }
        send(event.name, event.context)        // "openProduct", ["productId": "p1"]
    }
```

> `A2UISurface` 와 `A2UINode` 는 라이브러리에 포함된 타입이 아닙니다. [A2UI 가이드](Docs/A2UI_Kor.md)에 실린 120줄 남짓의 예시 코드이며, 앱에 그대로 가져다 쓰면 됩니다.

### 앱 배포 없이 바뀌는 것

서버가 `children` 배열만 바꿔 보내면 화면 구성이 바뀝니다. 상품 그리드를 맨 위로 올리고 캐러셀을 하나 더 넣는 경우입니다.

```json
{"version": "1.0", "updateComponents": {"surfaceId": "home", "components": [
  {"id": "root", "component": "List", "children": ["products", "banners", "new_arrivals"]},
  {"id": "new_arrivals", "component": "BannerCarouselSection",
   "children": {"path": "/newArrivals", "componentId": "banner_cell"}}
]}}
```

데이터만 바꿀 때는 `updateDataModel` 하나면 되고, 삽입 · 삭제 · 이동은 diff 가 애니메이션합니다.

```json
{"version": "1.0", "updateDataModel": {"surfaceId": "home", "path": "/products", "value": [
  {"id": "p3", "name": "패딩", "price": "249,000원"},
  {"id": "p1", "name": "울 코트", "price": "189,000원"}
]}}
```

| 서버가 바꿀 수 있는 것 | 앱 업데이트가 필요한 것 |
|---|---|
| 섹션의 순서와 개수 | 새로운 종류의 섹션 레이아웃 |
| 각 섹션에 들어갈 데이터 | 새로운 종류의 셀 |
| 어떤 섹션에 어떤 셀을 넣을지 | |

**레이아웃 수치는 내려주지 않습니다.** 서버는 `ProductGridSection` 이라는 이름만 고르고, 2열인지 간격이 얼마인지는 앱의 `SectionContext` 타입이 갖습니다. A2UI 기본 카탈로그도 수치를 내려주지 않으므로 같은 원칙이고, 레이아웃 실수는 런타임이 아니라 컴파일 타임에 잡힙니다.

전체 JSON, 클라이언트 코드 전문, 섹션 카탈로그 작성법, 데이터 갱신 시 주의점은 **[A2UI 가이드](Docs/A2UI_Kor.md)** 에 있습니다.

---

## 구조

### 디렉터리

```
Sources/DynamicCollectionView/
├── Internal/
│   └── Array+Safe.swift            # 범위 밖 인덱스 → nil (크래시 방지) 내부 헬퍼
│
├── UIKit/                          # CompositionalLayout 구동 엔진 (UIKit 레이어)
│   ├── UIDynamicCollectionView.swift   # DiffableDataSource 기반 핵심 컬렉션 뷰
│   ├── UISection.swift             # 섹션 추상화 프로토콜 + 내부 Configurator
│   ├── UICell.swift                # 셀이 채택하는 프로토콜
│   ├── UICellConfigurableModel.swift      # 셀 모델 프로토콜 (모델→셀 dequeue/configure)
│   ├── UICellConfigurator.swift           # 추상 셀 모델의 내부 구체화 래퍼
│   ├── UIReusableView.swift               # 서플먼터리(헤더/푸터)가 채택하는 프로토콜
│   ├── UIReusableViewConfigurableModel.swift  # 서플먼터리 모델 프로토콜
│   ├── UIReusableViewConfigurator.swift       # 서플먼터리 모델의 내부 구체화 래퍼
│   └── SelfIdentifiable.swift              # 타입 기반 reuse identifier
│
└── SwiftUI/                        # UIViewRepresentable 래퍼 + 레이아웃 DSL
    ├── DynamicCollectionView.swift        # 선언형 SwiftUI 진입점 (UIViewRepresentable)
    ├── CellView.swift                     # SwiftUI 셀 뷰 프로토콜
    ├── CellViewConfigurableModel.swift    # SwiftUI 셀 모델 프로토콜
    ├── SwiftUICell.swift                  # CellView → UICollectionViewCell 브리지
    ├── ReusableView.swift                 # SwiftUI 서플먼터리 뷰 프로토콜
    ├── ReusableViewConfigurableModel.swift
    ├── SwiftUIReusableView.swift          # ReusableView → UICollectionReusableView 브리지
    └── Section/
        ├── SectionContext.swift           # SwiftUI 섹션 프로토콜 + SwiftUISection 브리지
        ├── LayoutProtocols.swift          # SectionLayout / GroupLayout / ItemLayout / ReusableLayout
        ├── LayoutBuilder.swift            # @resultBuilder (ItemLayoutBuilder / ReusableViewLayoutBuilder)
        ├── LayoutSize.swift               # fractional / estimated / absolute 치수
        ├── ItemLayout/
        │   ├── GridItemLayout.swift       # 단일 아이템
        │   └── ReusableItemLayout.swift   # 헤더/푸터 경계 아이템
        ├── GroupLayout/
        │   ├── HGroupLayout.swift         # 가로 그룹
        │   ├── VGroupLayout.swift         # 세로 그룹
        │   └── WaterFallGroupLayout.swift # Pinterest 식 가변 높이
        └── SectionLayout/
            ├── GridSectionLayout.swift    # 일반 그리드 (헤더/푸터/orthogonal 지원)
            └── ListSectionLayout.swift     # UITableView 형태
```

### 레이어 설계

라이브러리는 **2개 레이어**로 나뉩니다.

```
┌─────────────────────────────────────────────────────────────┐
│  SwiftUI 레이어                                                │
│  DynamicCollectionView (UIViewRepresentable)                  │
│   ├─ SectionContext      ← 사용자가 정의하는 섹션              │
│   ├─ CellView / CellViewConfigurableModel        (셀)         │
│   ├─ ReusableView / ReusableViewConfigurableModel (헤더/푸터)  │
│   └─ 레이아웃 DSL (Grid/List/HGroup/VGroup/WaterFall…)         │
└───────────────────────────┬─────────────────────────────────┘
                            │  SwiftUISection / SwiftUICell 로 브리지
┌───────────────────────────▼─────────────────────────────────┐
│  UIKit 레이어 (엔진)                                          │
│  UIDynamicCollectionView                                     │
│   ├─ UISection                                               │
│   ├─ UICell / UICellConfigurableModel                        │
│   ├─ UIReusableView / UIReusableViewConfigurableModel        │
│   └─ UICollectionViewDiffableDataSource + CompositionalLayout │
└─────────────────────────────────────────────────────────────┘
```

- **UIKit 레이어**가 실제 엔진입니다. `UIDynamicCollectionView` 는 `UICollectionViewDiffableDataSource` 와 `UICollectionViewCompositionalLayout` 을 들고, `UISection` / `UICellConfigurableModel` / `UIReusableViewConfigurableModel` 세 가지 추상 모델로 화면을 구성합니다. UIKit 만으로도 단독 사용할 수 있습니다.
- **SwiftUI 레이어**는 그 위를 감싼 래퍼입니다. `DynamicCollectionView` 는 `UIViewRepresentable` 로 `UIDynamicCollectionView` 를 호스팅하고, 사용자가 정의한 `SectionContext` 를 내부적으로 `SwiftUISection` 으로 변환해 엔진에 전달합니다. SwiftUI 셀/서플먼터리 뷰는 `SwiftUICell` / `SwiftUIReusableView` 가 `UIHostingController` 로 감싸 올립니다.

### 데이터 흐름

```
[사용자 데이터]
   │  ColorItem(:CellViewConfigurableModel), GridSection(:SectionContext) …
   ▼
DynamicCollectionView(sections)         // SwiftUI 진입점
   │  sections.map { SwiftUISection($0) }
   ▼
UIDynamicCollectionView.apply(sections:) // DiffableDataSource 스냅샷 적용
   │  section.id / item.id 로 diff → 추가·삭제·이동 애니메이션
   ▼
cellProvider → UICellConfigurator       // 모델 타입으로 셀 타입/식별자 해석 + 자동 register
   │
   ▼
SwiftUICell<CellView>                    // UIHostingController 로 CellView 호스팅 → 화면
```

핵심은 **모델이 곧 셀**이라는 점입니다. `CellViewConfigurableModel` 의 연관타입(`CellViewType`)이 어떤 SwiftUI 뷰로 그려질지를 결정하므로, 같은 섹션 안에 서로 다른 타입의 셀을 섞어도 각 모델이 자기 셀을 알아서 dequeue 합니다. 셀/서플먼터리의 `register` 도 `apply`/`append` 시 자동 처리되어 별도 등록 코드가 필요 없습니다.

---

## 핵심 개념

| 프로토콜 | 역할 |
|---|---|
| `SectionContext` | 하나의 섹션 = `id` + `items`(셀 모델) + `reusableItems`(헤더/푸터 모델) + `layout`(레이아웃) |
| `CellViewConfigurableModel` | 셀 데이터 모델. 연관타입 `CellViewType` 으로 매핑될 SwiftUI 셀을 지정. **`ObservableObject` 채택 불필요** (관찰이 필요할 때만 직접 채택) |
| `CellView` | 셀로 그려질 SwiftUI `View`. `init(model:indexPath:)` 요구 |
| `ReusableViewConfigurableModel` / `ReusableView` | 헤더·푸터(서플먼터리) 모델/뷰. `static var elementKind` 로 헤더/푸터 구분 |
| `SectionLayout` | 섹션의 레이아웃. `GridSectionLayout`, `ListSectionLayout` 제공 |

> 아래 모든 예시는 함께 제공되는 데모 앱에서 **빌드·동작이 검증된 코드**입니다.

---

## SwiftUI 에서 사용

선언형 `DynamicCollectionView` 에 `[any SectionContext]` 배열을 넘기는 방식입니다.

### 셀 정의 (모델 + 뷰)

`CellViewConfigurableModel`(데이터)과 `CellView`(SwiftUI 뷰)를 1:1 로 정의합니다. **`ObservableObject` 가 필요 없으므로** 단순 모델은 평범한 `final class` 로 둡니다.

```swift
import SwiftUI
import DynamicCollectionView

// 데이터 모델 — 관찰이 필요 없으면 그냥 final class
final class ColorItem: CellViewConfigurableModel {
    typealias CellViewType = ColorCell      // 이 모델이 그려질 셀

    let id: String                          // DiffableDataSource 식별자
    let title: String
    let color: Color

    init(id: String, title: String, color: Color) {
        self.id = id
        self.title = title
        self.color = color
    }
}

// 1:1 매칭되는 SwiftUI 셀
struct ColorCell: CellView {
    private let model: ColorItem

    init(model: ColorItem, indexPath: IndexPath) {
        self.model = model
    }

    var body: some View {
        RoundedRectangle(cornerRadius: 12)
            .fill(model.color)
            .overlay(Text(model.title).font(.headline).foregroundColor(.white))
    }
}
```

### 셀 상태: 모델을 단일 진실 공급원(SOT)으로

`CellView` 는 **재사용되는** `UICollectionViewCell` 위에 얹히고, 그 SwiftUI 호스트는 셀이 재사용될 때마다 새로 만들어집니다. 여기서 한 가지 확고한 규칙이 따라옵니다:

> **셀 내부에 `@State` 나 `@Binding` 으로 가변 UI 상태를 두지 마세요.**

이런 상태는 셀 재사용 상황에서 기대대로 동작하지 않습니다:

- 셀이 재사용될 때마다 **초기화**됩니다(셀을 화면 밖으로 스크롤했다가 돌아오면 토글이 사라짐).
- 반대로 초기화를 피하려고 호스트를 살려두면, 상태가 엉뚱한 아이템으로 **번집니다**(아이템 A의 "좋아요" 가, 같은 셀을 재사용한 아이템 B에 나타남).

둘 다 데이터 아이템에 묶여 있지 않기 때문입니다. `@State` 의 수명은 *모델* 이 아니라 *셀* 을 따라가니까요. 순수 `@State` 만으로 재사용 너머까지 아이템별 상태를 보존할 방법은 없습니다 — 상태는 아이템과 같은 수명을 가진 곳, 즉 **모델** 에 있어야 합니다.

따라서 셀이 가변·보존이 필요한 상태(선택, 좋아요, 펼침/접힘 등)를 가질 때는 모델을 진실 공급원으로 삼으세요: `ObservableObject` 를 채택하고, 상태를 `@Published` 로 선언한 뒤, 셀에서 `@ObservedObject` 로 관찰합니다.

```swift
import SwiftUI
import Combine
import DynamicCollectionView

// ✅ 상태가 모델에 있으므로 재사용을 견디고, 올바른 아이템에 묶여 있습니다.
final class ProductItem: CellViewConfigurableModel, ObservableObject {
    typealias CellViewType = ProductCell

    let id: String
    let title: String
    @Published var isLiked = false          // 가변·보존 상태

    init(id: String, title: String) {
        self.id = id
        self.title = title
    }
}

struct ProductCell: CellView {
    @ObservedObject private var model: ProductItem   // @State 가 아니라 모델을 관찰

    init(model: ProductItem, indexPath: IndexPath) {
        self.model = model
    }

    var body: some View {
        HStack {
            Text(model.title)
            Spacer()
            Button {
                model.isLiked.toggle()       // SOT 에 다시 씀
            } label: {
                Image(systemName: model.isLiked ? "heart.fill" : "heart")
            }
            .buttonStyle(.plain)
        }
    }
}
```

셀에 **불변** 데이터만 넘기는 모델이라면 이런 처리가 전혀 필요 없습니다 — 평범한 `final class` 로 두세요. 셀이 실제로 상태를 바꾸고 기억해야 할 때만 `ObservableObject` 를 채택하면 됩니다.

> 같은 규칙이 `ReusableView`(헤더/푸터)에도 적용됩니다. 얘들도 재사용되므로 상태는 `ReusableViewConfigurableModel` 에 두세요.

### 섹션 정의 & 화면 표시

`SectionContext` 로 섹션을 정의하고, `DynamicCollectionView` 에 섹션 배열을 넘기면 끝입니다. 섹션은 **값 타입(struct)** 으로 두는 것을 권장합니다(복사 후 수정이 안전).

```swift
struct ColorSection: SectionContext {
    let id: String
    var items: [any CellViewConfigurableModel]
    var reusableItems: [String: [any ReusableViewConfigurableModel]] = [:]

    init(id: String, items: [ColorItem]) {
        self.id = id
        self.items = items
    }

    // 전체 너비 64pt 행 그리드
    var layout: some SectionLayout {
        GridSectionLayout(body: { _, _ in
            HGroupLayout(width: .fractionalWidth(1.0), height: .absolute(64)) {
                GridItemLayout(width: .fractionalWidth(1.0), height: .fractionalHeight(1.0))
            }
        })
        .interGroupSpacing(8)
    }
}

struct ContentView: View {
    @State private var sections: [any SectionContext] = [
        ColorSection(id: "main", items: [
            ColorItem(id: "1", title: "Red",  color: .red),
            ColorItem(id: "2", title: "Blue", color: .blue),
        ])
    ]

    var body: some View {
        DynamicCollectionView(sections)
    }
}
```

`init` 은 **값**과 **바인딩** 두 가지를 제공합니다. `@State` 등을 `$` 로 넘기고 싶을 때 바인딩 init 을 쓰며, 동작은 값 기반과 동일합니다(매 업데이트마다 현재 값을 읽어 적용).

```swift
@State private var sections: [any SectionContext] = ...

DynamicCollectionView(sections)    // 값
DynamicCollectionView($sections)   // 바인딩
```

### Grid 레이아웃

`HGroupLayout` 안에 너비 1/N 짜리 `GridItemLayout` 을 N 개 두면 N 열 그리드가 됩니다.

```swift
var layout: some SectionLayout {
    GridSectionLayout(body: { _, _ in
        HGroupLayout(width: .fractionalWidth(1.0), height: .absolute(110)) {
            GridItemLayout(width: .fractionalWidth(1.0 / 3.0), height: .fractionalHeight(1.0))
            GridItemLayout(width: .fractionalWidth(1.0 / 3.0), height: .fractionalHeight(1.0))
            GridItemLayout(width: .fractionalWidth(1.0 / 3.0), height: .fractionalHeight(1.0))
        }
    })
}
```

### 중첩 그룹 (그룹 안의 그룹)

`GroupLayout` 은 `ItemLayout` 을 채택하므로, 그룹의 subitem 으로 **또 다른 그룹**을 넣어 복잡한 CompositionalLayout 을 표현할 수 있습니다. 아래는 **가로 그룹 = [큰 아이템 1개(2/3)] + [세로 그룹(1/3): 작은 아이템 2개]** 형태의 매거진 레이아웃입니다.

```swift
var layout: some SectionLayout {
    GridSectionLayout(body: { _, _ in
        // 가로 그룹: 왼쪽 큰 아이템 + 오른쪽 세로 그룹
        HGroupLayout(width: .fractionalWidth(1.0), height: .absolute(200)) {
            GridItemLayout(width: .fractionalWidth(2.0 / 3.0), height: .fractionalHeight(1.0))

            // 그룹 안의 그룹: 작은 아이템 2개를 세로로 스택
            VGroupLayout(width: .fractionalWidth(1.0 / 3.0), height: .fractionalHeight(1.0)) {
                GridItemLayout(width: .fractionalWidth(1.0), height: .fractionalHeight(0.5))
                GridItemLayout(width: .fractionalWidth(1.0), height: .fractionalHeight(0.5))
            }
        }
    })
    .interGroupSpacing(6)
}
```

이 그룹(아이템 3개)이 데이터 길이만큼 세로로 반복됩니다. 결과는 다음과 같습니다(큰 아이템 1 + 작은 아이템 2가 한 줄):

```
┌─────────────────┬───────┐
│                 │  작은  │
│     큰 아이템     ├───────┤
│                 │  작은  │
└─────────────────┴───────┘
```

> `HGroupLayout` / `VGroupLayout` 을 임의 깊이로 중첩할 수 있습니다. `WaterFallGroupLayout` 을 제외한 그룹은 모두 `ItemLayout` 이므로 어디든 subitem 으로 넣을 수 있습니다.

### List 레이아웃

`ListSectionLayout` 은 `UICollectionLayoutListConfiguration` 기반으로 셀프사이징 행을 그립니다.

```swift
var layout: some SectionLayout {
    ListSectionLayout(.plain)   // .plain / .grouped / .insetGrouped …
}
```

### WaterFall 레이아웃

`WaterFallGroupLayout` 으로 Pinterest 식 가변 높이 레이아웃을 구성합니다. 각 아이템의 높이를 `itemHeightContext` 로 알려줍니다.

```swift
struct WaterfallSection: SectionContext {
    let id: String
    var items: [any CellViewConfigurableModel]
    var reusableItems: [String: [any ReusableViewConfigurableModel]] = [:]

    private let heights: [CGFloat]

    init(id: String, photos: [PhotoItem]) {
        self.id = id
        self.items = photos
        self.heights = photos.map(\.height)
    }

    var layout: some SectionLayout {
        let heights = self.heights
        return GridSectionLayout(body: { _, environment in
            WaterFallGroupLayout(
                numberOfColumn: 2,
                numberOfItems: heights.count,
                environment: environment,
                itemHeightContext: { index, _ in heights[index] }
            )
            .interItemSpacing(8)
        })
        .interGroupSpacing(8)
    }
}
```

### Carousel (가로 페이징)

`GridSectionLayout.orthogonalScrollingBehavior(_:)` 로 가로 스크롤 캐러셀을 만듭니다. 그룹 너비를 1.0 미만으로 두면 옆 카드가 살짝 보입니다.

```swift
var layout: some SectionLayout {
    GridSectionLayout(body: { _, _ in
        HGroupLayout(width: .fractionalWidth(0.8), height: .absolute(160)) {
            GridItemLayout(width: .fractionalWidth(1.0), height: .fractionalHeight(1.0))
        }
    })
    .orthogonalScrollingBehavior(.groupPagingCentered)
    .interGroupSpacing(12)
}
```

### Header / Footer

서플먼터리 뷰도 셀과 동일한 패턴입니다. `ReusableViewConfigurableModel` + `ReusableView` 를 정의하고, `static var elementKind` 로 헤더/푸터를 구분합니다.

```swift
// 헤더 모델 + 뷰
final class SectionHeaderModel: ReusableViewConfigurableModel {
    typealias ReusableViewType = SectionHeaderView
    let id: String
    let title: String
    init(id: String, title: String) { self.id = id; self.title = title }
}

struct SectionHeaderView: ReusableView {
    static var elementKind: ReusableViewElementKind { .header }   // .footer 도 가능
    private let model: SectionHeaderModel
    init(model: SectionHeaderModel, indexPath: IndexPath) { self.model = model }
    var body: some View {
        HStack { Text(model.title).font(.headline); Spacer() }
            .padding(.horizontal, 16)
            .frame(maxWidth: .infinity, maxHeight: .infinity)
            .background(Color.gray.opacity(0.15))
    }
}

// 섹션에서 reusableItems + 레이아웃의 header/footer 클로저로 연결
struct HeaderSection: SectionContext {
    let id: String
    var items: [any CellViewConfigurableModel]
    var reusableItems: [String: [any ReusableViewConfigurableModel]]

    init(id: String, items: [ColorItem], headerTitle: String) {
        self.id = id
        self.items = items
        self.reusableItems = [
            ReusableViewElementKind.header.rawValue: [SectionHeaderModel(id: "\(id)-h", title: headerTitle)]
        ]
    }

    var layout: some SectionLayout {
        GridSectionLayout(
            header: { _, _ in ReusableItemLayout(kind: .header, height: .absolute(44)) },
            body: { _, _ in
                HGroupLayout(width: .fractionalWidth(1.0), height: .absolute(60)) {
                    GridItemLayout(width: .fractionalWidth(1.0), height: .fractionalHeight(1.0))
                }
            }
        )
    }
}
```

### 다중 섹션

`DynamicCollectionView` 에 서로 다른 레이아웃의 섹션을 섞어 넘기면, 섹션마다 자기 레이아웃으로 그려집니다.

```swift
let sections: [any SectionContext] = [
    CarouselSection(id: "banner",  items: banners),     // 가로 캐러셀
    GridSection(id: "grid",        items: products),    // 3열 그리드
    ListSection(id: "list",        items: rows)         // 리스트
]

DynamicCollectionView(sections)
```

### 이벤트 핸들러

체이닝 모디파이어로 선택·표시 이벤트를 받습니다. 핸들러는 매 업데이트마다 갱신되어 **항상 최신 상태**로 호출됩니다.

```swift
DynamicCollectionView(sections)
    .didSelectItem { item, indexPath in
        guard let item = item as? ColorItem else { return }
        print("선택: \(item.title) @ \(indexPath)")
    }
    .willDisplayItem { item, indexPath in
        // 셀이 화면에 나타나기 직전 (노출 로깅, 페이지네이션 등)
    }
    .willDisplayReusableItem { item, indexPath in
        // 헤더/푸터가 나타나기 직전
    }
    .keyboardDismissMode(.onDrag)   // 스크롤 시 키보드 내림
```

### 페이지네이션 (무한 스크롤)

`willDisplayItem` 에서 마지막 근처 아이템 표시를 감지해 다음 페이지를 로드합니다. 선언형이므로 **새 데이터를 합쳐 sections 를 다시 만들면** diff 가 추가분만 애니메이션합니다.

```swift
struct FeedView: View {
    @State private var items: [ColorItem] = []

    private var sections: [any SectionContext] {
        [GridSection(id: "feed", items: items)]
    }

    var body: some View {
        DynamicCollectionView(sections)
            .willDisplayItem { _, indexPath in
                if indexPath.item >= items.count - 3 {   // 끝에서 3번째 도달
                    loadNextPage()
                }
            }
            .onAppear { loadNextPage() }
    }

    private func loadNextPage() {
        // 비동기 로드 후 메인에서 합치기
        items.append(contentsOf: nextPageItems())
    }
}
```

### 데이터 갱신 (선언형)

데이터 갱신은 별도 API 없이 **sections(또는 그 source 가 되는 state)를 바꾸기만** 하면 됩니다. `id` 기반 diff 로 추가/삭제/이동이 자동 애니메이션됩니다.

```swift
struct EditableView: View {
    // 진짜 상태는 items(셀 데이터). sections 는 거기서 파생한다.
    @State private var items: [ColorItem] = ColorItem.sample()

    private var sections: [any SectionContext] {
        [ColorSection(id: "main", items: items)]
    }

    var body: some View {
        VStack {
            HStack {
                Button("추가")  { items.append(ColorItem.random()) }   // 삽입 애니메이션
                Button("섞기")  { items.shuffle() }                   // 이동 애니메이션
                Button("비우기") { items.removeAll() }                 // 삭제 애니메이션
            }
            DynamicCollectionView(sections)
        }
    }
}
```

---

## UIKit 에서 사용

SwiftUI 없이 엔진(`UIDynamicCollectionView`)을 ViewController 에서 직접 쓸 수 있습니다. 이때는 SwiftUI 측 프로토콜 대신 **`UICell` / `UICellConfigurableModel` / `UISection`** 을 구현합니다. 레이아웃은 `UISection.sectionLayout(...)` 에서 `NSCollectionLayoutSection` 을 직접 반환합니다.

### 셀 / 모델 / 섹션 정의

```swift
import UIKit
import DynamicCollectionView

// 1) 셀 — UICollectionViewCell + UICell
final class ColorCell: UICollectionViewCell, UICell {
    private let label = UILabel()

    override init(frame: CGRect) {
        super.init(frame: frame)
        contentView.layer.cornerRadius = 12
        contentView.clipsToBounds = true
        label.textColor = .white
        label.textAlignment = .center
        label.translatesAutoresizingMaskIntoConstraints = false
        contentView.addSubview(label)
        NSLayoutConstraint.activate([
            label.centerXAnchor.constraint(equalTo: contentView.centerXAnchor),
            label.centerYAnchor.constraint(equalTo: contentView.centerYAnchor)
        ])
    }
    required init?(coder: NSCoder) { fatalError() }

    func configure(model: ColorModel, at indexPath: IndexPath) {
        contentView.backgroundColor = model.color
        label.text = model.title
    }
}

// 2) 셀 모델 — UICellConfigurableModel (CellType 으로 위 셀과 매핑)
final class ColorModel: UICellConfigurableModel {
    typealias CellType = ColorCell

    let id: String
    let title: String
    let color: UIColor

    init(id: String, title: String, color: UIColor) {
        self.id = id
        self.title = title
        self.color = color
    }
}

// 3) 섹션 — UISection (레이아웃은 NSCollectionLayoutSection 직접 반환)
final class ColorSection: UISection {
    let id: String
    var items: [any UICellConfigurableModel]
    var reusableItems: [String: [any UIReusableViewConfigurableModel]] = [:]

    init(id: String, items: [ColorModel]) {
        self.id = id
        self.items = items
    }

    func sectionLayout(_ collectionView: UICollectionView?, sectionIndex: Int, environment: NSCollectionLayoutEnvironment) -> NSCollectionLayoutSection {
        let item = NSCollectionLayoutItem(layoutSize: .init(
            widthDimension: .fractionalWidth(1.0 / 3.0),
            heightDimension: .fractionalHeight(1.0)
        ))
        let group = NSCollectionLayoutGroup.horizontal(
            layoutSize: .init(widthDimension: .fractionalWidth(1.0), heightDimension: .absolute(110)),
            subitems: [item]
        )
        let section = NSCollectionLayoutSection(group: group)
        section.interGroupSpacing = 8
        section.contentInsets = .init(top: 8, leading: 8, bottom: 8, trailing: 8)
        return section
    }
}
```

### UIDynamicCollectionView 사용

```swift
final class FeedViewController: UIViewController {
    private let collectionView = UIDynamicCollectionView()

    override func viewDidLoad() {
        super.viewDidLoad()

        collectionView.translatesAutoresizingMaskIntoConstraints = false
        view.addSubview(collectionView)
        NSLayoutConstraint.activate([
            collectionView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
            collectionView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
            collectionView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
            collectionView.bottomAnchor.constraint(equalTo: view.bottomAnchor)
        ])

        let models = (0..<18).map { ColorModel(id: "\($0)", title: "#\($0)", color: .systemBlue) }
        collectionView.apply(sections: [ColorSection(id: "main", items: models)], animated: false)
    }
}
```

> 셀 컴포넌트의 `register` 는 `apply`/`append` 시 내부에서 자동 처리되므로 별도 등록 코드가 필요 없습니다.

### 증분 갱신 API

```swift
// 전체 적용 (DiffableDataSource 스냅샷)
collectionView.apply(sections: sections, animated: true)

// 섹션 / 아이템 증분 추가 (페이지네이션)
collectionView.append(sections: moreSections, animated: true)
collectionView.append(items: moreItems, at: "main", animated: true)

// 특정 섹션 reload
collectionView.reloadSection(["main"])
```

---

## 레이아웃 DSL 레퍼런스

> 레이아웃 DSL 은 SwiftUI 측 `SectionContext.layout` 에서 사용합니다. (UIKit `UISection` 은 `NSCollectionLayoutSection` 을 직접 반환)

| 타입 | 종류 | 설명 |
|---|---|---|
| `GridSectionLayout` | SectionLayout | 일반 그리드. `header` / `body` / `footer` 클로저, `interGroupSpacing`, `contentInsets`, `orthogonalScrollingBehavior`, `visibleItem` 지원 |
| `ListSectionLayout` | SectionLayout | `UICollectionLayoutListConfiguration` 기반 리스트. `contentInset` 지원 |
| `HGroupLayout` / `VGroupLayout` | GroupLayout | 가로 / 세로 그룹. `@ItemLayoutBuilder` 로 하위 아이템 구성 (그룹 중첩 가능) |
| `WaterFallGroupLayout` | GroupLayout | Pinterest 식 가변 높이 (`NSCollectionLayoutGroup.custom`) |
| `GridItemLayout` | ItemLayout | 단일 아이템 (width × height) |
| `ReusableItemLayout` | ReusableLayout | 헤더/푸터 경계 아이템 (`kind` + height) |

### `LayoutSize`

```swift
.fractionalWidth(0.5)    // 컨테이너 너비의 50%
.fractionalHeight(1.0)   // 컨테이너 높이의 100%
.estimated(120)          // 추정값 (콘텐츠에 따라 자동 조정)
.absolute(64)            // 64pt 고정
```

### `OrthogonalScrollingBehavior`

`.none` · `.continuous` · `.continuousGroupLeadingBoundary` · `.paging` · `.groupPaging` · `.groupPagingCentered`

---

## 라이선스

[MIT](LICENSE)
