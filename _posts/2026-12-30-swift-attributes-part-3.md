---
layout: post
comments: true
title: "All the @attributes in Swift - Part 3: the frameworks"
categories: article
tags: [swift, attributes, SwiftUI, SwiftData, macros, AppIntents]
excerpt_separator: <!--more-->
comments_id: 134

author:
- kyryl horbushko
- another world
- 🇺🇦 Ukraine 🇺🇦
---

In [the first part]({% post_url 2026-12-28-swift-attributes-part-1 %}) we looked at the attributes of the language, in [the second]({% post_url 2026-12-29-swift-attributes-part-2 %}) - at the ones with an underscore. But the `@` that we write most often is not from the compiler at all. `@State`, `@Observable`, `@Model`, `@Test` - they all come from frameworks.
<!--more-->

The plan:

1. **Who is who**
2. **Wrappers**
3. **Builders**
4. **Macros**
5. **Actors**
6. **What replaced what**
7. **Pitfalls**

> The names are collected from the public interfaces of the iOS 26.5 SDK, plus a few from macOS, watchOS and visionOS. The code is checked with Swift 6.3.3. I left out everything with an underscore, and third-party libraries.

## Who is who

An `@` from a framework is always one of these 4 things:

| Kind | Example | What it does |
|---|---|---|
| property wrapper | `@State` | keeps your value inside another type |
| result builder | `@ViewBuilder` | collects lines of a closure into one value |
| macro | `@Observable` | writes code for u |
| global actor | `@MainActor` | says where the code runs |

How to build each of them is in [part 1]({% post_url 2026-12-28-swift-attributes-part-1 %}). To find out which one is in front of u, use Jump to Definition in Xcode: u will see `@propertyWrapper`, `@resultBuilder`, `macro` or `@globalActor`. For a macro there is also Expand Macro in the same menu, and it shows the generated code.

The name alone is not enough. [`@Query`](https://developer.apple.com/documentation/swiftdata/query()) looks like a sister of `@FetchRequest`, but it's a macro. And `@Parameter` is a wrapper in App Intents and a macro in TipKit.

## Wrappers

### SwiftUI

I already wrote [about most of them]({% post_url 2020-12-10-swiftUIpropertyWrappers %}) in 2020, with examples, so here is only the map:

| Wrapper | iOS | What it's for |
|---|---|---|
| `@State` | 13 | value that belongs to the view |
| `@Binding` | 13 | read and write a value of someone else |
| `@Bindable` | 17 | bindings to an `@Observable` object |
| `@StateObject` | 14 | `ObservableObject` that belongs to the view |
| `@ObservedObject` | 13 | `ObservableObject` that came from outside |
| `@EnvironmentObject` | 13 | `ObservableObject` from the environment |
| `@Environment` | 13 | value from the environment |
| `@AppStorage` | 14 | value in `UserDefaults` |
| `@SceneStorage` | 14 | value that is restored with the scene |
| `@FocusState` | 15 | which field has the focus |
| `@AccessibilityFocusState` | 15 | which element has the focus of VoiceOver |
| `@FocusedValue` | 14 | value from the focused view |
| `@FocusedBinding` | 14 | the same, but as a binding |
| `@FocusedObject` | 16 | the same, but `ObservableObject` |
| `@GestureState` | 13 | value that resets when the gesture ends |
| `@Namespace` | 14 | id for `matchedGeometryEffect` |
| `@ScaledMetric` | 14 | number that grows with Dynamic Type |
| `@FetchRequest` | 13 | Core Data objects |
| `@SectionedFetchRequest` | 15 | Core Data objects in sections |
| `@UIApplicationDelegateAdaptor` | 14 | good old AppDelegate |

Other platforms have their own: `@NSApplicationDelegateAdaptor` on macOS, `@WKApplicationDelegateAdaptor` and `@WKExtensionDelegateAdaptor` on watchOS, `@PhysicalMetric` on visionOS (a size in real units, like centimeters).

In 2020 some of them didn't exist yet, so let's look at the new ones.

### @Bindable

[`@Bindable`](https://developer.apple.com/documentation/swiftui/bindable) gives u the `$` for an `@Observable` object:

{% highlight swift %}
struct MachineEditor: View {
  @Bindable var machine: Machine

  var body: some View {
    Stepper("Water: \(machine.water)", value: $machine.water)
  }
}
{% endhighlight %}

If u only read the object, u don't need any wrapper: a simple `let machine: Machine` is enough. And if the object is stored in `@State`, `$` already works.

### @FocusState and @AccessibilityFocusState

[`@FocusState`](https://developer.apple.com/documentation/swiftui/focusstate) works in both directions: u can read which field is active, and u can move the focus. [`@AccessibilityFocusState`](https://developer.apple.com/documentation/swiftui/accessibilityfocusstate) does the same for VoiceOver.

{% highlight swift %}
struct OrderForm: View {
  enum Field: Hashable {
    case name
    case comment
  }

  @State private var name = ""
  @State private var comment = ""
  @FocusState private var focus: Field?
  @AccessibilityFocusState private var isNameSpoken: Bool

  var body: some View {
    Form {
      TextField("Name", text: $name)
        .focused($focus, equals: .name)
        .accessibilityFocused($isNameSpoken)
      TextField("Comment", text: $comment)
        .focused($focus, equals: .comment)
      Button("Order") {
        if name.isEmpty {
          focus = .name
          isNameSpoken = true
        }
      }
    }
  }
}
{% endhighlight %}

The value must be `Bool` or an optional: `nil` means "nobody has the focus".

### @FocusedObject

[`@FocusedObject`](https://developer.apple.com/documentation/swiftui/focusedobject) is for menus on the Mac and iPad. The menu doesn't know which window is active, so the window tells it:

{% highlight swift %}
struct RecipeEditor: View {
  @StateObject private var recipe = Recipe()

  var body: some View {
    TextField("Title", text: $recipe.title)
      .focusedSceneObject(recipe)
  }
}

struct RecipeCommands: Commands {
  @FocusedObject private var recipe: Recipe?

  var body: some Commands {
    CommandMenu("Recipe") {
      Button("Clear title") {
        recipe?.title = ""
      }
      .disabled(recipe == nil)
    }
  }
}
{% endhighlight %}

### @SectionedFetchRequest

The same `@FetchRequest`, but [the result is already split](https://developer.apple.com/documentation/swiftui/sectionedfetchrequest) into sections:

{% highlight swift %}
struct OrdersList: View {
  @SectionedFetchRequest(
    sectionIdentifier: \.size,
    sortDescriptors: [SortDescriptor(\.size), SortDescriptor(\.name)]
  )
  private var sections: SectionedFetchResults<String?, CoffeeOrder>

  var body: some View {
    List(sections) { section in
      Section(section.id ?? "No size") {
        ForEach(section) { order in
          Text(order.name ?? "")
        }
      }
    }
  }
}
{% endhighlight %}

The first sort must be by the same key as the section, otherwise the sections will be mixed.

### UIKit

Yes, UIKit has wrappers too, and not many people know about them. [`@Invalidating`](https://developer.apple.com/documentation/uikit/uiview/invalidating) (iOS 15) replaces the `didSet` with `setNeedsDisplay()` that we all wrote a hundred times:

{% highlight swift %}
final class CupView: UIView {
  @Invalidating(.display)
  var level: CGFloat = 0

  @Invalidating(.layout, .intrinsicContentSize)
  var padding: CGFloat = 8
}
{% endhighlight %}

And [`@ViewLoading`](https://developer.apple.com/documentation/uikit/uiviewcontroller/viewloading) (iOS 16.4) removes the `!` from properties that are created in `viewDidLoad`. If someone reads the property earlier, the wrapper loads the view first:

{% highlight swift %}
final class CupViewController: UIViewController {
  @ViewLoading private var cupView: CupView

  override func viewDidLoad() {
    super.viewDidLoad()

    cupView = CupView(frame: view.bounds)
    view.addSubview(cupView)
  }
}
{% endhighlight %}

AppKit has the same two, and one more: `@WindowLoading` for `NSWindowController`.

### @Published

[`@Published`](https://developer.apple.com/documentation/combine/published) from Combine makes a publisher from a property. There is one detail that surprises everyone at least once:

{% highlight swift %}
final class OldMachine: ObservableObject {
  @Published var water = 100
}

func showPublished() {
  let machine = OldMachine()
  let subscription = machine.$water
    .dropFirst()
    .sink { newValue in
      print("published: new \(newValue), property \(machine.water)")
    }
  machine.water = 80
  subscription.cancel()
}
{% endhighlight %}

{% highlight text %}
published: new 80, property 100
{% endhighlight %}

The value is sent in `willSet`, so the property is still old. Use the value from the closure, not from the object.

### @CodableConfiguration

[`@CodableConfiguration`](https://developer.apple.com/documentation/foundation/codableconfiguration) (iOS 15) is for types that can't be encoded without additional information. Foundation uses it for `AttributedString`, but u can do the same. Here the price is `Int` in cents, and the JSON has euros:

{% highlight swift %}
enum Euros: EncodingConfigurationProviding, DecodingConfigurationProviding {
  static let encodingConfiguration = PriceFormat(inEuros: true)
  static let decodingConfiguration = PriceFormat(inEuros: true)
}

struct Receipt: Codable {
  @CodableConfiguration(from: Euros.self)
  var total = Price(cents: 0)
}
{% endhighlight %}

`Price` itself conforms to `EncodableWithConfiguration` and `DecodableWithConfiguration`, the code is in the sources. For 350 cents the result is `{"total":3.5}`.

### App Intents

Here the names in the code and in the interface are different, because of typealiases:

| U write | Real type | iOS | What it's for |
|---|---|---|---|
| `@Parameter` | `IntentParameter` | 16 | input of an intent |
| `@Property` | `EntityProperty` | 16 | property of an entity that Shortcuts can see |
| `@Dependency` | `AppDependency` | 16 | object from your app |
| `@IntentParameterDependency` | the same | 17 | other parameters, for a list of options |

{% highlight swift %}
struct BrewIntent: AppIntent {
  static let title: LocalizedStringResource = "Brew a coffee"

  @Parameter(title: "Size", default: .small)
  var size: CupSize

  @Dependency
  private var machine: CoffeeMachine

  func perform() async throws -> some IntentResult {
    machine.brew(size)
    return .result()
  }
}
{% endhighlight %}

The system creates the intent, not u, so u can't pass anything to `init`. That's why [`@Dependency`](https://developer.apple.com/documentation/appintents/appdependency) exists. Register the object as early as possible, for example in the `init` of the app:

{% highlight swift %}
AppDependencyManager.shared.add(dependency: CoffeeMachine())
{% endhighlight %}

[`@IntentParameterDependency`](https://developer.apple.com/documentation/appintents/intentparameterdependency) helps when one parameter depends on another. No milk for espresso:

{% highlight swift %}
struct MilkOptions: DynamicOptionsProvider {
  @IntentParameterDependency<OrderIntent>(\.$drink)
  var intent

  func results() async throws -> [String] {
    intent?.drink.id == "latte" ? ["Oat", "Cow"] : ["No milk"]
  }
}
{% endhighlight %}

## Builders

We use builders all the time, but rarely write their names, because the framework has already put them on its parameters. The exception is [`@ViewBuilder`](https://developer.apple.com/documentation/swiftui/viewbuilder). There are two places for it: a closure of your container and a property with `if` inside.

{% highlight swift %}
struct Card<Content: View>: View {
  private let content: Content

  init(@ViewBuilder content: () -> Content) {
    self.content = content()
  }

  var body: some View {
    VStack(alignment: .leading) {
      content
    }
    .padding()
  }
}
{% endhighlight %}

{% highlight swift %}
@ViewBuilder
private var footer: some View {
  if hasMilk {
    Text("Contains milk")
  } else {
    Image(systemName: "leaf")
  }
}
{% endhighlight %}

Without `@ViewBuilder` the second one doesn't compile: two branches have different types. `body` doesn't need it, because the `View` protocol already has it there.

All the others work in the same way, only the result is different. I counted 67 builders in the iOS SDK:

| Framework | Builders |
|---|---|
| SwiftUI, app and scenes | `@SceneBuilder`, `@CommandsBuilder`, `@ToolbarContentBuilder`, `@TabContentBuilder` |
| SwiftUI, content | `@ViewBuilder`, `@TableColumnBuilder`, `@TableRowBuilder`, `@SliderTickBuilder`, `@AccessibilityRotorContentBuilder`, `@AttributedTextFormatting.DefinitionBuilder` |
| SwiftUI, animation | `@KeyframesBuilder`, `@KeyframeTrackContentBuilder` |
| SwiftUI, immersive spaces (macOS and visionOS) | `@ImmersiveSpaceContentBuilder`, `@CompositorContentBuilder` |
| SwiftUI and WidgetKit, widgets | `@WidgetBundleBuilder`, `@ControlWidgetConfigurationBuilder`, `@ControlWidgetTemplateBuilder`, `@DynamicIslandExpandedContentBuilder` |
| Previews | `@PreviewTimelineBuilder`, `@PreviewActivityBuilder`, `@PreviewRelevanceEntryBuilder`, `@PreviewBodyBuilder`, `@PreviewMacroBodyBuilder`, `@PreviewCameraBuilder`, `@LibraryContentBuilder` |
| Swift Charts | `@ChartContentBuilder`, `@Chart3DContentBuilder`, `@AxisContentBuilder`, `@AxisMarkBuilder` |
| MapKit, StoreKit, Device Activity | `@MapContentBuilder`, `@StoreContentBuilder`, `@DeviceActivityReportBuilder` |
| TipKit | `@Tips.RuleBuilder`, `@Tips.ActionBuilder`, `@Tips.OptionsBuilder`, `@Tips.GroupBuilder` |
| App Intents, shortcuts and parameters | `@AppShortcutsBuilder`, `@AppShortcutOptionsCollectionSpecificationBuilder`, `@ParameterSummaryBuilder`, `@ParameterSummaryCaseBuilder`, `@IntentParameterSummary.ParameterKeyPathsBuilder`, `@IntentPredictionsBuilder`, `@ResolverSpecificationBuilder` |
| App Intents, queries and lists | `@EntityQueryPropertiesBuilder`, `@EntityQueryComparatorsBuilder`, `@EntityQuerySortingOptionsBuilder`, `@IntentItem.Builder`, `@IntentItemSection.Builder` |
| FoundationModels | `@InstructionsBuilder`, `@PromptBuilder` |
| RegexBuilder | `@RegexComponentBuilder`, `@AlternationBuilder` |
| CoreTransferable, Network | `@TransferRepresentationBuilder`, `@ProtocolStackBuilder`, `@ProtocolMetadataBuilder` |
| Extensions | `@AppExtensionSceneBuilder`, `@AppExtensionPoint.Definition`, `@AppExtensionPoint.Bind`, `@AppExtensionPoint.Builder` |
| Speech and ML | `@SFCustomLanguageModelData.DataInsertableBuilder`, `@SFCustomLanguageModelData.TemplateInsertableBuilder`, `@AugmentationBuilder` |
| Security, documents, accessories | `@ProcessConstraintBuilder`, `@LaunchConstraintBuilder`, `@OnDiskConstraintBuilder`, `@IdentityDocumentRequestSceneBuilder`, `@AccessoryMessage.Builder` |

And `@AttachmentContentBuilder` from RealityKit, only on visionOS.

When do u need them? When a part of your code becomes too big and u want to move it out. `toolbar` with ten buttons → a function with `@ToolbarContentBuilder`. A complicated chart → a function with `@ChartContentBuilder`.

## Macros

The youngest kind, and the one that grows fastest.

### Observation

[`@Observable`](https://developer.apple.com/documentation/observation/observable()) (iOS 17) makes a class observable, without `ObservableObject` and `@Published`:

{% highlight swift %}
@MainActor
@Observable
public final class Machine {
  public var water = 100
  public var beans = 50

  @ObservationIgnored
  public var serviceLog: [String] = []

  public init() { }

  public func brew() {
    water -= 20
    beans -= 10
    serviceLog.append("brew")
  }
}
{% endhighlight %}

The main difference: a view is updated only if it read the property that has changed. We can see this without any view:

{% highlight swift %}
let machine = Machine()
withObservationTracking {
  _ = machine.water
} onChange: {
  print("observation: water will change")
}
machine.beans = 40
print("observation: beans changed")
machine.water = 80
machine.water = 60
{% endhighlight %}

{% highlight text %}
observation: beans changed
observation: water will change
{% endhighlight %}

`beans` didn't trigger anything, because nobody read it. And `water` has changed twice, but `onChange` was called once: that's how `withObservationTracking` works, SwiftUI subscribes again on each update.

- `@ObservationIgnored` - don't track this property
- `@ObservationTracked` - the macro adds it to all the others. U will see it in the expanded code, but don't need to write it

### SwiftUI

[`@Entry`](https://developer.apple.com/documentation/swiftui/entry()) replaces the `EnvironmentKey` with all its boilerplate:

{% highlight swift %}
extension EnvironmentValues {
  @Entry public var cupSize = 250
  @Entry public var barista = Barista()
}
{% endhighlight %}

It works also for `Transaction`, `ContainerValues` and `FocusedValues`. But there is a trap in the second line. `Barista` is a class, so let's compare two reads of the default value:

{% highlight swift %}
let values = EnvironmentValues()
let first = values.barista
let second = values.barista
print("entry: size \(values.cupSize), same barista \(first === second)")
{% endhighlight %}

{% highlight text %}
entry: size 250, same barista false
{% endhighlight %}

Expand the macro, and u will see why: the default value is a getter, so each read creates a new object. For a class, keep the default in a `static let`, or make the entry optional.

[`@Animatable`](https://developer.apple.com/documentation/swiftui/animatable()) writes `animatableData` for u. Before it, two animated values meant `AnimatablePair`, and three - a pair inside a pair:

{% highlight swift %}
@Animatable
struct CoffeeLevel: Shape {
  var level: Double
  var waveHeight: Double

  @AnimatableIgnored
  var isHot: Bool

  func path(in rect: CGRect) -> Path {
    let top = rect.maxY - rect.height * level - (isHot ? waveHeight : 0)
    return Path(CGRect(x: rect.minX, y: top, width: rect.width, height: rect.maxY - top))
  }
}
{% endhighlight %}

`Bool` can't be animated, so it's marked with `@AnimatableIgnored`. The macro came with Xcode 26, but it works from iOS 13. How it looks by hand, u can see in [the article about animation]({% post_url 2020-12-23-swiftUI-animation %}).

[`@Previewable`](https://developer.apple.com/documentation/swiftui/previewable()) (iOS 17) allows `@State` right in the preview, without a wrapper view:

{% highlight swift %}
#Preview {
  @Previewable @State var level = 0.5

  VStack {
    CoffeeLevel(level: level, waveHeight: 4, isHot: true)
    Slider(value: $level)
  }
}
{% endhighlight %}

### SwiftData

All of them are from iOS 17:

| Macro | What it's for |
|---|---|
| [`@Model`](https://developer.apple.com/documentation/swiftdata/model()) | makes a class a stored model |
| `@Attribute` | options of a property: unique, encrypted, external storage, old name |
| `@Relationship` | delete rule and inverse side |
| `@Transient` | don't store this property |
| `@ModelActor` | actor with its own `modelContext` |
| `@Query` | objects for a view, updated automatically |

{% highlight swift %}
@Model
public final class Bean {
  @Attribute(.unique)
  public var name: String
  public var grams: Int

  @Relationship(deleteRule: .cascade, inverse: \Review.bean)
  public var reviews: [Review] = []

  @Transient
  public var isSelected = false

  public init(name: String, grams: Int) {
    self.name = name
    self.grams = grams
  }
}

@ModelActor
public actor BeanStore {
  public func add(name: String, grams: Int) throws {
    modelContext.insert(Bean(name: name, grams: grams))
    try modelContext.save()
  }

  public func grams(of name: String) throws -> [Int] {
    let descriptor = FetchDescriptor<Bean>(predicate: #Predicate { $0.name == name })
    return try modelContext.fetch(descriptor).map(\.grams)
  }
}
{% endhighlight %}

What will happen if we add "Arabica" twice, with 250 and 1000 grams?

{% highlight text %}
swift data: [1000]
{% endhighlight %}

No error and no second object: `.unique` means "update the existing one". Good for sync, not so good if u expected an error.

In a view it's even shorter:

{% highlight swift %}
struct BeansList: View {
  @Query(filter: #Predicate<Bean> { $0.grams > 0 }, sort: \Bean.name)
  private var beans: [Bean]

  var body: some View {
    List(beans) { bean in
      Text(bean.name)
    }
  }
}
{% endhighlight %}

### Standard library

[`@TaskLocal`](https://developer.apple.com/documentation/swift/tasklocal) is a value that lives inside a task and everything it starts. Good for ids in logs:

{% highlight swift %}
enum Trace {
  @TaskLocal static var orderID = "none"
}

func showTaskLocal() async {
  await Trace.$orderID.withValue("A-1") {
    await Task {
      print("task local: child \(Trace.orderID)")
    }.value
    await Task.detached {
      print("task local: detached \(Trace.orderID)")
    }.value
  }
  print("task local: outside \(Trace.orderID)")
}
{% endhighlight %}

{% highlight text %}
task local: child A-1
task local: detached none
task local: outside none
{% endhighlight %}

`Task` copies the value, `Task.detached` doesn't.

[`@DebugDescription`](https://developer.apple.com/documentation/swift/debugdescription()) makes a summary for LLDB from your `debugDescription`. The variables view in Xcode will show the text, without running your code:

{% highlight swift %}
@DebugDescription
struct Order: CustomDebugStringConvertible {
  let name: String
  let cups: Int

  var debugDescription: String {
    "\(name) x \(cups)"
  }
}
{% endhighlight %}

Keep it simple: only a string with stored properties, no `if` and no function calls.

The last one, [`@Resolvable`](https://developer.apple.com/documentation/distributed/resolvable()), is for distributed actors. It creates a type that can find a remote actor when u know only its protocol.

### App Intents

| Macro | iOS | What it's for |
|---|---|---|
| `@AppIntent(schema:)` | 16 | intent of a known kind, that Siri understands |
| `@AppEntity(schema:)` | 16 | the same for an entity |
| `@AppEnum(schema:)` | 16 | the same for an enum |
| `@ComputedProperty` | 26 | property of an entity without storage |
| `@DeferredProperty` | 26 | property that is loaded only when someone asks |
| `@UnionValue` | 18 | parameter that can have one of several types |

Don't mix `@AppIntent` with the protocol `AppIntent`. The protocol is for your own actions. The macro is for actions from Apple's list, and it adds the protocol itself:

{% highlight swift %}
@AppIntent(schema: .system.search)
struct SearchDrinksIntent {
  static let searchScopes: [StringSearchScope] = [.general]

  var criteria: StringSearchCriteria

  func perform() async throws -> some IntentResult {
    .result()
  }
}
{% endhighlight %}

Look, `criteria` has no `@Parameter`, and there is no `title`. The macro knows the schema and adds everything.

The properties for an entity:

{% highlight swift %}
@Property(title: "Name")
var name: String

@ComputedProperty(title: "Short name")
var shortName: String {
  String(name.prefix(3))
}

@DeferredProperty(title: "Rating")
var rating: Int {
  get async throws {
    try await RatingService.rating(for: id)
  }
}
{% endhighlight %}

And the union:

{% highlight swift %}
@UnionValue
enum OrderItem {
  case drink(DrinkEntity)
  case note(String)
}
{% endhighlight %}

### FoundationModels

[`@Generable`](https://developer.apple.com/documentation/foundationmodels/generable) (iOS 26) lets the model on the device return your type instead of a text. `@Guide` explains or limits a property:

{% highlight swift %}
@Generable(description: "A coffee recipe")
struct GeneratedRecipe {
  @Guide(description: "Short name of the drink")
  var name: String

  @Guide(description: "Amount of milk in ml", .range(0...300))
  var milk: Int

  @Guide(.count(3))
  var steps: [String]
}

func makeRecipe() async throws -> GeneratedRecipe {
  let session = LanguageModelSession {
    "You are a barista"
  }
  let response = try await session.respond(
    to: "Something with oat milk",
    generating: GeneratedRecipe.self
  )
  return response.content
}
{% endhighlight %}

The closure of the session is `@InstructionsBuilder`, one more builder that we use without noticing.

### Swift Testing

[Swift Testing](https://developer.apple.com/documentation/testing) has three: `@Test` for a test, `@Suite` for a group, `@Tag` for your own label.

{% highlight swift %}
extension Tag {
  @Tag static var brewing: Self
}

@Suite("Coffee machine")
@MainActor
struct MachineTests {
  private let machine = Machine()

  @Test("Brewing takes water", .tags(.brewing), arguments: [1, 2, 3])
  func brewing(cups: Int) {
    for _ in 0..<cups {
      machine.brew()
    }

    #expect(machine.water == 100 - cups * 20)
  }
}
{% endhighlight %}

`@Suite` is optional: a type with `@Test` inside is already a suite. U need it only for a name or traits. And each test (and each argument) gets a new instance of the struct, so `machine` is always full.

### TipKit

`@Parameter` here is a value that decides when to show the tip. When it changes, TipKit checks the rules again:

{% highlight swift %}
struct GrindTip: Tip {
  @Parameter
  static var hasBeans: Bool = false

  var title: Text {
    Text("Grind it fresh")
  }

  var rules: [Rule] {
    #Rule(Self.$hasBeans) {
      $0 == true
    }
  }
}
{% endhighlight %}

### And what about #?

`#Preview`, `#Predicate`, `#Expression`, `#Index`, `#Unique`, `#Rule`, `#bundle`, `#expect` and `#require` are macros too, but freestanding: they are not attached to a declaration, they stand on their own. So they have `#` instead of `@`, and they are a story for another article.

## Actors

After all these tables it's nice to have a list with one item. The SDK has a single public global actor: [`@MainActor`](https://developer.apple.com/documentation/swift/mainactor).

U can put it on a type, a function, a property or a closure, and this code will run on the main thread. From the outside, u need `await`.

Since Swift 6.2 u may have it without writing it. [SE-0466](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0466-control-default-actor-isolation.md) added a setting: the whole module is on `@MainActor` by default. In Xcode it's "Default Actor Isolation", in a package:

{% highlight swift %}
.target(
  name: "CoffeeUI",
  swiftSettings: [
    .defaultIsolation(MainActor.self)
  ]
)
{% endhighlight %}

With it, this code compiles. Without it, Swift 6 says that `shared` is not concurrency-safe:

{% highlight swift %}
final class Counter {
  var value = 0
}

let shared = Counter()
{% endhighlight %}

To leave the main actor, use `nonisolated` or [`@concurrent`]({% post_url 2026-12-28-swift-attributes-part-1 %}). And if u need your own actor, `@globalActor` is in part 1.

## What replaced what

If your project is older than a few years, here is the short list:

| Before | Now | From |
|---|---|---|
| `ObservableObject` + `@Published` | `@Observable` | iOS 17 |
| `@StateObject` | `@State` | iOS 17 |
| `@ObservedObject` | nothing, or `@Bindable` for `$` | iOS 17 |
| `@EnvironmentObject` | `@Environment(Machine.self)` | iOS 17 |
| `EnvironmentKey` | `@Entry` | any |
| `AnimatablePair` | `@Animatable` | any |
| `@FetchRequest` | `@Query`, if u move to SwiftData | iOS 17 |
| wrapper view for a preview | `@Previewable` | iOS 17 |
| `@AssistantIntent`, `@AssistantEntity`, `@AssistantEnum` | `@AppIntent`, `@AppEntity`, `@AppEnum` | any |

"Any" means that u need only a new Xcode, not a new iOS (App Intents itself starts from iOS 16).

Only the last line is really deprecated. The others still work, so there is no need to rewrite everything on Monday.

## Pitfalls

1. **`@State` is not `@StateObject`.** `@StateObject` creates the object once. `@State` with an `@Observable` class runs the `init` each time the view struct is created, and then throws the extra object away. I checked: two views, two `init`. So no heavy work in the `init` of a model.
2. **Wrappers inside `@Observable`.** `@AppStorage` in such a class gives `invalid redeclaration of synthesized property`, and `lazy` has a similar problem. Add `@ObservationIgnored`, but then nobody will be notified about the change.
3. **`@Observable` is only for classes.** With a struct u get `'@Observable' cannot be applied to struct type`.
4. **`@ObservedObject` with `@Observable`.** Doesn't compile, because there is no `ObservableObject` anymore. Remove the wrapper, that's all.
5. **`@Entry` with a class.** A new object on each read of the default value.
6. **`@Transient` without a default value.** `requires non-optional property to have a default value`: SwiftData must put something there when it loads the object.
7. **Same names.** `@Parameter` from App Intents and from TipKit, `@Attribute` from SwiftData and the attributes from this article. If the error is strange, check the import.

## Conclusions

Three articles, a lot of tables, and one small symbol. If u remember only one thing from the whole series, let it be this: `@` says nothing about what is behind it. It can be an order to the compiler, a struct around your value, a program that writes code, or an actor. Jump to Definition answers this in a second.

And the direction is clear. The first years gave us wrappers, now almost everything new is a macro: we write less, and more is hidden. So Expand Macro is worth knowing as well as breakpoints.

U don't need to know all of them. But now, when u meet a strange one, u know where to look.

[download full source]({% link assets/posts/images/2026-12-30-swift-attributes-part-3/source/FrameworksDemo.zip %})

> The UIKit examples are in the `iOSOnly` folder, because the package runs on the Mac. The examples for the default isolation are only in the article.

## Related articles

* [All the @attributes in Swift - Part 1: the language]({% post_url 2026-12-28-swift-attributes-part-1 %}) - the official ones
* [All the @attributes in Swift - Part 2: the underscore]({% post_url 2026-12-29-swift-attributes-part-2 %}) - the dark side
* [SwiftUI property wrappers]({% post_url 2020-12-10-swiftUIpropertyWrappers %}) - most of the SwiftUI wrappers, with examples
* [Introduction into SwiftUI animations]({% post_url 2020-12-23-swiftUI-animation %}) - `animatableData` by hand

## Resources

* [Observation](https://developer.apple.com/documentation/observation)
* [Migrating from the Observable Object protocol to the Observable macro](https://developer.apple.com/documentation/swiftui/migrating-from-the-observable-object-protocol-to-the-observable-macro)
* [SwiftData](https://developer.apple.com/documentation/swiftdata)
* [App Intents](https://developer.apple.com/documentation/appintents)
* [Foundation Models](https://developer.apple.com/documentation/foundationmodels)
* [SE-0395: Observability](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0395-observability.md)
