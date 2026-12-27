---
layout: post
comments: true
title: "All the @attributes in Swift - Part 1: the language"
categories: article
tags: [swift, attributes, compiler, Concurrency]
excerpt_separator: <!--more-->
comments_id: 133

author:
- kyryl horbushko
- another world
- 🇺🇦 Ukraine 🇺🇦
---

Open any Swift file, and u will see `@` somewhere: `@State`, `@escaping`, `@MainActor`, `@objc`. We use them every day, but how many of them are there? And what do the others do? I decided to collect them all in one place. There are a lot of them, so it's a series.
<!--more-->

This part is about the attributes of the language itself. The next ones will be about attributes with an underscore (like `@_exported`), and about everything that comes from frameworks.

The plan:

1. **What is behind the @**
2. **API and its life**
3. **Build your own @**
4. **Closures**
5. **Concurrency**
6. **Libraries and performance**
7. **Objective-C, C and Interface Builder**
8. **Rare ones**
9. **Deprecated and not ready yet**
10. **Pitfalls**

> Everything here is checked with Swift 6.3.3 (Xcode with the iOS 26.5 SDK). If an attribute came with a proposal, I put the link next to it, together with the version of Swift.

## What is behind the @

One symbol, but 4 different things:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-28-swift-attributes-part-1/kinds.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-28-swift-attributes-part-1/kinds.png" alt="attribute, wrapper or builder, macro, global actor" width="750"/>
</a>
</div>
<br>
<br>

- **attribute** - a message for the compiler. It's built in, there is no Swift code behind it
- **property wrapper** or **result builder** - an ordinary type, somebody wrote it in Swift
- **macro** - a small program that adds code during the build
- **global actor** - an actor that protects everything marked with its name

How to know what is in front of u? Look at the first letter. Attributes usually start with a lowercase one: `@available`, `@escaping`. The other 3 are named like types: `@State`, `@Observable`, `@MainActor`. There are exceptions, of course: `@Sendable` and the old family of `@IB...` and `@NS...` are attributes too.

An attribute stands either before a declaration (`@objc func start()`), or before a type (`action: @escaping () -> Void`), and one of them stands before a `default`. We will meet it later.

## API and its life

### @available

Says where and when the API can be used. Most of us know only the first form, but there are more:

{% highlight swift %}
@available(iOS 17, macOS 14, *)
struct FancyMug {}

@available(*, deprecated, renamed: "brew(cups:)")
func makeCoffee(_ cups: Int) {
  brew(cups: cups)
}

@available(*, unavailable, message: "We don't do decaf here")
func brewDecaf() {}

@available(*, noasync, message: "It blocks the thread, use `await grind()`")
func grindAndWait() {}
{% endhighlight %}

- `deprecated` gives a warning, and with `renamed` the message also says what to use instead
- `unavailable` gives an error
- `noasync` gives an error only when u call the function from async code ([SE-0340](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0340-swift-noasync.md), Swift 5.7)

### @backDeployed

A new function in a library usually works only on the new OS. With this attribute, a copy of the function also goes into the app, and it's used when the OS is too old ([SE-0376](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0376-function-back-deployment.md), Swift 5.8):

{% highlight swift %}
@available(iOS 16, macOS 13, *)
@backDeployed(before: iOS 17, macOS 14)
public func label(for cups: Int) -> String {
  cups == 1 ? "1 cup" : "\(cups) cups"
}
{% endhighlight %}

It's for those who ship a library together with the OS, so mostly for Apple. But now u know why some "new" API works on an old iOS.

### @discardableResult

By default, the compiler warns when u ignore a result: `result of call to 'brew()' is unused`. This attribute says "it's ok" ([SE-0047](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0047-nonvoid-warn.md), Swift 3):

{% highlight swift %}
@discardableResult
func brew(cups: Int) -> Int {
  print("brewing \(cups)")
  return cups
}
{% endhighlight %}

Use it only when the result is really optional for the caller. An ignored error code is not such a case.

### @warn_unqualified_access

A long name for a small thing. If a method has the same name as a global function, it's easy to call the wrong one:

{% highlight swift %}
struct Order {
  let prices: [Int]

  @warn_unqualified_access
  func max() -> Int {
    prices.max() ?? 0
  }
}
{% endhighlight %}

Now `max()` inside of `Order` gives a warning, and `self.max()` doesn't.

### @main

The entry point of the program ([SE-0281](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0281-main-attribute.md), Swift 5.3). The type must have a static `main()`, and for `App` in SwiftUI it's already there:

{% highlight swift %}
@main
struct Demo {
  static func main() async {
    // ...
  }
}
{% endhighlight %}

I wrote more about it in [the article about the entry point]({% post_url 2021-01-21-entry-point %}).

## Build your own @

These attributes create new things. Some of them even create a new `@`.

### @propertyWrapper

Hides the logic of a property in a separate type ([SE-0258](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0258-property-wrappers.md), Swift 5.1). `@State` and `@Published` are made with it:

{% highlight swift %}
@propertyWrapper
struct Clamped {
  private let range: ClosedRange<Int>
  private var value: Int

  var wrappedValue: Int {
    get {
      value
    }
    set {
      value = min(max(newValue, range.lowerBound), range.upperBound)
    }
  }

  init(wrappedValue: Int, _ range: ClosedRange<Int>) {
    self.range = range
    self.value = min(max(wrappedValue, range.lowerBound), range.upperBound)
  }
}

struct Espresso {
  @Clamped(1...3) var shots = 1
}
{% endhighlight %}

Put 10 into `shots`, and u get 3. No triple triple espresso.

### @resultBuilder

Collects separate lines into one value ([SE-0289](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0289-result-builders.md), Swift 5.4). This is how `body` in SwiftUI works:

{% highlight swift %}
@resultBuilder
enum MenuBuilder {
  static func buildBlock(_ items: String...) -> [String] {
    items
  }
}

@MenuBuilder
func menu() -> [String] {
  "espresso"
  "latte"
  "flat white"
}
{% endhighlight %}

No commas, no brackets, no `return`. For `if` and `for` u have to add more functions, like `buildOptional` and `buildArray`.

### @dynamicMemberLookup and @dynamicCallable

The first one turns `value.name` into a subscript ([SE-0195](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0195-dynamic-member-lookup.md), Swift 4.2). The second one lets u call a value like a function ([SE-0216](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0216-dynamic-callable.md), Swift 5):

{% highlight swift %}
@dynamicMemberLookup
struct Settings {
  let values: [String: String]

  subscript(dynamicMember name: String) -> String? {
    values[name]
  }
}

@dynamicCallable
struct Barista {
  func dynamicallyCall(withArguments drinks: [String]) -> String {
    "making " + drinks.joined(separator: " and ")
  }
}

let settings = Settings(values: ["milk": "oat"])
settings.milk // "oat"

let barista = Barista()
barista("latte", "espresso") // "making latte and espresso"
{% endhighlight %}

Both have [a separate article]({% post_url 2021-03-22-dynamic-swift-dynamic-member-lookup %}).

### @globalActor

Makes an actor that can be used as an attribute ([SE-0316](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0316-global-actors.md), Swift 5.5). `@MainActor` is the most famous one, but u can have your own:

{% highlight swift %}
@globalActor
actor KitchenActor {
  static let shared = KitchenActor()
}

@KitchenActor
final class Kitchen {
  var orders: [String] = []
}
{% endhighlight %}

Useful when a few types should share the same protection. If it's only one type, a simple `actor` is enough.

### @freestanding and @attached

Both declare a macro. The first is for macros with `#` ([SE-0382](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0382-expression-macros.md), Swift 5.9), the second is for macros with `@` ([SE-0389](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0389-attached-macros.md), Swift 5.9):

{% highlight swift %}
@freestanding(expression)
macro stringify<T>(_ value: T) -> (T, String) =
  #externalMacro(module: "DemoMacros", type: "StringifyMacro")

@attached(member, names: named(init))
macro AutoInit() =
  #externalMacro(module: "DemoMacros", type: "AutoInitMacro")
{% endhighlight %}

In the brackets is the role, so what the macro is allowed to do:

| Attribute | Role | What it does |
|---|---|---|
| `@freestanding` | `expression` | becomes a value |
| `@freestanding` | `declaration` | becomes a declaration |
| `@attached` | `member` | adds members to a type |
| `@attached` | `memberAttribute` | adds attributes to members |
| `@attached` | `peer` | adds something next to the declaration |
| `@attached` | `accessor` | adds `get`, `set` and others to a property |
| `@attached` | `extension` | adds an extension |
| `@attached` | `body` | writes the body of a function |

> This is only the declaration. The macro itself lives in a separate target and uses `swift-syntax`. It's a topic for another article.

## Closures

### @escaping

The closure will live longer than the function call. Usually it means that we store it, or call it later:

{% highlight swift %}
final class BrewTimer {
  private var actions: [() -> Void] = []

  func onFinish(_ action: @escaping () -> Void) {
    actions.append(action)
  }
}
{% endhighlight %}

Closures are non-escaping by default ([SE-0103](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0103-make-noescape-default.md), Swift 3), and without `@escaping` this code doesn't compile. It's also a hint for the reader: look at what u capture, there may be a retain cycle.

> An optional closure (`(() -> Void)?`) is always escaping, and u can't write `@escaping` there.

### @autoclosure

Wraps an argument into a closure, so it's calculated only when it's needed:

{% highlight swift %}
func log(_ message: @autoclosure () -> String, isEnabled: Bool) {
  guard isEnabled else {
    return
  }

  print(message())
}

log("state: \(heavyDescription())", isEnabled: false)
{% endhighlight %}

Here `heavyDescription()` is never called. `assert`, `??` and `&&` work in the same way. The catch: at the call site nobody sees that it's a closure, so don't surprise people with it.

### @convention

Says how to call the function on a low level: `swift` (default), `block` for Objective-C blocks, and `c` for C functions:

{% highlight swift %}
typealias Comparator = @convention(c) (Int32, Int32) -> Int32

let ascending: Comparator = { left, right in
  left - right
}
{% endhighlight %}

A C function is only an address, it has no place for captured values. So a closure with `@convention(c)` can't capture anything.

## Concurrency

### @Sendable

The function can be safely called from another thread ([SE-0302](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0302-concurrent-value-and-concurrent-closures.md)):

{% highlight swift %}
func inBackground(_ work: @escaping @Sendable () -> Void) {
  DispatchQueue.global().async(execute: work)
}
{% endhighlight %}

Try to change a local `var` inside of such a closure, and the compiler stops u: `mutation of captured var 'n' in concurrently-executing code`.

> `Sendable` is a protocol for types, and `@Sendable` is an attribute for functions. A function can't conform to a protocol, that's why we need both.

### @unchecked

"Trust me, it's safe". The compiler doesn't check the type, so now it's your job:

{% highlight swift %}
final class Cache: @unchecked Sendable {
  private let lock = NSLock()
  private var values: [String: Int] = [:]

  func set(_ value: Int, for key: String) {
    lock.withLock {
      values[key] = value
    }
  }
}
{% endhighlight %}

More about it is [here]({% post_url 2025-05-01-unchecked-sendable %}).

### @preconcurrency

For code that was written before the concurrency checks ([SE-0337](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0337-support-incremental-migration-to-concurrency-checking.md), Swift 5.6). The most common place is an import:

{% highlight swift %}
@preconcurrency import OldFramework
{% endhighlight %}

Errors about `Sendable` for types from this module become softer or disappear. Also has [its own article]({% post_url 2024-11-29-preconcurrency_swift %}).

### @concurrent

The async function always leaves the actor of the caller ([SE-0461](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0461-async-function-isolation.md), Swift 6.2):

{% highlight swift %}
@MainActor
final class MenuLoader {
  private(set) var items: [String] = []

  func load(_ data: Data) async {
    items = await parse(data)
  }

  @concurrent
  private nonisolated func parse(_ data: Data) async -> [String] {
    // not on the main thread
  }
}
{% endhighlight %}

Why do we need it, if `nonisolated` async functions already did this? Because of the new `NonisolatedNonsendingByDefault` feature. With it, such functions stay on the actor of the caller, and `@concurrent` is the way to say "no, go away from here".

### @isolated(any)

The function value remembers its actor, and u can ask for it ([SE-0431](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0431-isolated-any-functions.md), Swift 6):

{% highlight swift %}
func whereAmI(_ work: @Sendable @isolated(any) () async -> Void) async {
  print(work.isolation == nil ? "nowhere" : "on an actor")
  await work()
}

await whereAmI {} // nowhere
await whereAmI { @MainActor in } // on an actor
{% endhighlight %}

`Task` uses it to start the work on the right actor at once. In an app u will hardly need it.

## Libraries and performance

If your code lives in one app target, u can skip most of this section. These attributes matter when there is a border between modules.

### @inlinable and @usableFromInline

Usually another module sees only the signature of a function. `@inlinable` also shows the body, so the compiler can optimize the call ([SE-0193](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0193-cross-module-inlining-and-specialization.md), Swift 4.2):

{% highlight swift %}
@inlinable
public func double(_ value: Int) -> Int {
  multiply(value, by: 2)
}

@usableFromInline
func multiply(_ value: Int, by factor: Int) -> Int {
  value * factor
}
{% endhighlight %}

The body is visible to everyone, so it can't use internal things. `@usableFromInline` opens a door for them, and they still can't be called directly from outside.

The price: apps that are already built keep the old body until they are built again.

### @frozen

A promise that the enum or struct will never change ([SE-0260](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0260-library-evolution.md), Swift 5.1):

{% highlight swift %}
@frozen
public enum Side {
  case left
  case right
}
{% endhighlight %}

It makes sense only for libraries with library evolution turned on (like in an [XCFramework]({% post_url 2024-11-29-xcframework %})). The compiler can work faster with such a type, and a `switch` doesn't need `@unknown default`.

### @inline

{% highlight swift %}
@inline(never)
public func logFailure(_ message: String) {
  print("failure: \(message)")
}

@inline(always)
func square(_ value: Double) -> Double {
  value * value
}
{% endhighlight %}

`never` keeps the function separate. `always` came in Swift 6.3 ([SE-0496](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0496-inline-always.md)), and before we had only the unofficial `@inline(__always)`. The difference is that the new one is a guarantee, and gives an error if it's not possible.

> The compiler is good at this without us. Measure first, and see [Watch u'r language]({% post_url 2021-09-05-watch-your-language %}) for how to look at the result.

### @specialized

Generic code is slower when the compiler doesn't know the real type. Here we ask to prepare fast versions for the types we care about ([SE-0460](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0460-specialized.md), Swift 6.3):

{% highlight swift %}
@specialized(where Element == Int)
@specialized(where Element == Double)
public func total<Element: Numeric>(_ values: [Element]) -> Element {
  values.reduce(.zero, +)
}
{% endhighlight %}

It works for all other types too, only without the bonus.

### @export

Controls what exactly the library gives to others ([SE-0497](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0497-definition-visibility.md), Swift 6.3):

{% highlight swift %}
@export(implementation)
public func half(_ value: Double) -> Double {
  value / 2
}

@export(interface)
public func secretFormula(_ value: Double) -> Double {
  value * 1.618
}
{% endhighlight %}

- `implementation` - clients get the body and compile it into themselves
- `interface` - clients get only the signature, the body stays inside

### @abi

Lets u rename a function without breaking apps that are already built ([SE-0476](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0476-abi-attr.md), Swift 6.2):

{% highlight swift %}
@abi(func order(_ cups: Int) -> String)
public func order(cups: Int) -> String {
  "ordered \(label(for: cups))"
}
{% endhighlight %}

In the code it's `order(cups:)`, and in the binary it still has the old name. I checked it with `nm`, and the symbol there is `order(_:)`.

### @exclusivity

Swift checks that nobody reads a variable while somebody else changes it. Sometimes this check happens at runtime, and it costs a bit. `@exclusivity(unchecked)` turns it off for one variable:

{% highlight swift %}
@exclusivity(unchecked)
private var value = 0
{% endhighlight %}

If u are wrong, it's undefined behavior. I have never needed it, and hope u won't too.

## Objective-C, C and Interface Builder

### @objc, @objcMembers and @nonobjc

`@objc` shows a declaration to Objective-C, and can give it another name. `@objcMembers` does the same for all members of a class, and `@nonobjc` hides one of them:

{% highlight swift %}
final class Machine: NSObject {
  @objc(startWithCups:)
  func start(cups: Int) {}

  @nonobjc
  func start(drink: String) {}
}

@objcMembers
final class Bean: NSObject {
  dynamic var name = "arabica"
  var weight = 18
}
{% endhighlight %}

We still need it for `#selector`, KVO and KVC. Before Swift 4 a lot of things became `@objc` automatically, and [SE-0160](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0160-objc-inference.md) stopped this.

### @implementation

Write the implementation of an Objective-C class in Swift ([SE-0436](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0436-objc-implementation.md), Swift 6.1). The header stays as it was:

{% highlight objc %}
@interface Grinder : NSObject
- (void)grindWithGrams:(NSInteger)grams;
@end
{% endhighlight %}

And instead of the `.m` file:

{% highlight swift %}
@objc @implementation
extension Grinder {
  func grind(withGrams grams: Int) {
    print("grinding \(grams)")
  }
}
{% endhighlight %}

A very nice way to move an old project to Swift class by class. Nobody outside will notice.

### @c

The same idea, but for C ([SE-0495](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0495-cdecl.md), Swift 6.3). Now C code can call our function as `coffee_add`:

{% highlight swift %}
@c(coffee_add)
public func add(_ left: Int32, _ right: Int32) -> Int32 {
  left + right
}
{% endhighlight %}

Before, it was `@_cdecl`, and many projects used it, underscore or not.

### @NSManaged and @NSCopying

`@NSManaged` is for Core Data: the property has no storage here, Core Data gives it at runtime. `@NSCopying` makes a copy of the new value in a setter, like `copy` in Objective-C:

{% highlight swift %}
@objc(MugEntity)
final class MugEntity: NSManagedObject {
  @NSManaged var name: String?
}

final class Card: NSObject {
  @NSCopying var title = NSAttributedString(string: "")
}
{% endhighlight %}

> `@NSCopying` works only in the setter. The value that u assign in `init` is not copied.

### Interface Builder and GameplayKit

{% highlight swift %}
@IBDesignable
final class BadgeView: UIView {
  @IBInspectable var cornerRadius: CGFloat = 0
}

final class MenuViewController: UIViewController {
  @IBOutlet private weak var titleLabel: UILabel?

  @IBAction private func orderTapped(_ sender: UIButton) {}

  @IBSegueAction private func showDetails(_ coder: NSCoder) -> UIViewController? {
    UIViewController(coder: coder)
  }
}

final class SpeedComponent: GKComponent {
  @GKInspectable var speed: Float = 1
}
{% endhighlight %}

| Attribute | What it does |
|---|---|
| `@IBOutlet` | connects a property with an element |
| `@IBAction` | connects a method with an event |
| `@IBSegueAction` | creates the next controller for a segue, so u can use your own `init` |
| `@IBInspectable` | shows a property in the inspector |
| `@IBDesignable` | draws the view right in Interface Builder |
| `@GKInspectable` | shows a property of a component in the SpriteKit scene editor |

## Rare ones

### @testable

Opens `internal` things of a module for tests. `private` ones are still closed:

{% highlight swift %}
@testable import CoffeeMania
{% endhighlight %}

The module must be built with testing enabled. In Xcode it's on for Debug and off for Release, so tests may suddenly stop compiling there.

### @unknown

The only attribute for a `switch` ([SE-0192](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0192-non-exhaustive-enums.md), Swift 5):

{% highlight swift %}
func title(for state: ProcessInfo.ThermalState) -> String {
  switch state {
    case .nominal, .fair:
      return "ok"
    case .serious, .critical:
      return "hot"
    @unknown default:
      return "no idea"
  }
}
{% endhighlight %}

What is the difference from a simple `default`? When Apple adds a new case, `@unknown default` gives a warning, and `default` silently eats it.

### @retroactive

U add a protocol that is not yours to a type that is not yours ([SE-0364](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0364-retroactive-conformance-warning.md), Swift 6):

{% highlight swift %}
extension URL: @retroactive Identifiable {
  public var id: String {
    absoluteString
  }
}
{% endhighlight %}

Without the attribute there is a warning. And it's a fair one: if Foundation adds the same conformance tomorrow, nobody knows which one will work. The attribute doesn't solve this, it only says "I know".

### @safe and @unsafe

A part of the strict memory safety mode ([SE-0458](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0458-strict-memory-safety.md), Swift 6.2). `@unsafe` marks a dangerous API, and `@safe` says that everything dangerous is handled inside:

{% highlight swift %}
@unsafe
func firstByte(of pointer: UnsafeRawPointer) -> UInt8 {
  unsafe pointer.load(as: UInt8.self)
}

@safe
func firstByte(of bytes: [UInt8]) -> UInt8? {
  bytes.withUnsafeBytes { buffer in
    unsafe buffer.first
  }
}
{% endhighlight %}

With `-strict-memory-safety` each call of the first function without the word `unsafe` gives a warning. Without this flag, nothing changes.

### @storageRestrictions

Allows a computed property to initialize a stored one ([SE-0400](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0400-init-accessors.md), Swift 5.9):

{% highlight swift %}
struct Temperature {
  var celsius: Double

  var fahrenheit: Double {
    @storageRestrictions(initializes: celsius)
    init(newValue) {
      celsius = (newValue - 32) / 1.8
    }
    get {
      celsius * 1.8 + 32
    }
    set {
      celsius = (newValue - 32) / 1.8
    }
  }

  init(fahrenheit: Double) {
    self.fahrenheit = fahrenheit
  }
}
{% endhighlight %}

Looks strange, but `@Observable` can't live without it: it turns your stored properties into computed ones, and your `init` still has to work.

### @section and @used

Put a global value into a chosen section of the binary, and don't let the compiler remove it ([SE-0492](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0492-section-control.md), Swift 6.3):

{% highlight swift %}
@section("__DATA,__coffee")
@used
let magicNumber: Int = 42
{% endhighlight %}

Then `otool -s __DATA __coffee` shows `2a`, which is our 42. This is for tools that look for data in the binary, and for firmware.

### @requires_stored_property_inits

Each stored property of the class must have a default value, even if `init` sets it:

{% highlight swift %}
@requires_stored_property_inits
final class Defaults {
  var name = "coffee"
}
{% endhighlight %}

I have never seen it in a real project. If u have, write me ;].

### @differentiable and friends

`@differentiable`, `@derivative`, `@transpose` and `@noDerivative` are for automatic differentiation, so the compiler calculates derivatives of your functions. They need the `_Differentiation` module, and the toolchain from my Xcode doesn't have it for macOS. So there is no snippet, I don't want to show code that I didn't run.

## Deprecated and not ready yet

| Attribute | State |
|---|---|
| `@UIApplicationMain`, `@NSApplicationMain` | deprecated ([SE-0383](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0383-deprecate-uiapplicationmain-and-nsapplicationmain.md)), and an error in the Swift 6 mode. Use `@main` |
| `@nonexhaustive` | works. The opposite of `@frozen`: "new cases may come" ([SE-0487](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0487-extensible-enums.md), Swift 6.2.3) |
| `@const` | needs the experimental `CompileTimeValues` feature, the value must be known during the build |
| `@lifetime` | not ready, the compiler itself suggests `@_lifetime`, which is experimental too |
| `@sensitive`, `@extractConstantsFromMembers` | known to the compiler, but closed by experimental features |
| `@LLDBDebuggerFunction` | only for the debugger |

`@nonexhaustive` is here only because it's so new. This is how it looks:

{% highlight swift %}
@nonexhaustive
public enum Drink {
  case coffee
}
{% endhighlight %}

## Pitfalls

1. **An attribute that hides a problem.** `@unchecked`, `@preconcurrency`, `@retroactive` and `@exclusivity(unchecked)` don't fix anything. They only make the compiler quiet. Leave a comment about why it's safe.
2. **`@inlinable` everywhere.** It looks like free speed, but the body becomes a part of your public API. Inside of one module it gives nothing.
3. **`@Sendable` vs `Sendable`.** The attribute is for functions, the protocol is for types.
4. **`@escaping` and `self`.** The attribute says that the closure may live long. It doesn't say who will break the cycle.
5. **Version of Swift.** `@c`, `@export`, `@specialized`, `@section` and `@inline(always)` need Swift 6.3. If your CI has an older Xcode, u will see `unknown attribute`.

## Conclusions

Most of us need about 10 of these attributes: `@available`, `@main`, `@escaping`, `@discardableResult`, `@Sendable`, `@objc` and a few more. The rest are for people who write libraries, for old code, or for very special cases.

But it's good to know that they exist. Next time u see a strange `@` in somebody's code, u know where to look.

In the next part we go to the dark side - attributes with an underscore.

[download full source]({% link assets/posts/images/2026-12-28-swift-attributes-part-1/source/AttributesDemo.zip %})

> `@implementation`, macros, `@testable` and experimental attributes need a separate target or flags, so they are only in the article.

## Related articles

* [SwiftUI property wrappers]({% post_url 2020-12-10-swiftUIpropertyWrappers %}) - `@State`, `@Binding` and the others
* [Dynamic swift - Part 2: @dynamicMemberLookup/@dynamicCallable]({% post_url 2021-03-22-dynamic-swift-dynamic-member-lookup %}) - both attributes in detail
* [Dynamic swift - Part 3: static Callable]({% post_url 2021-03-25-dynamic-swift-callable %}) - `callAsFunction`
* [Understanding @preconcurrency in Swift]({% post_url 2024-11-29-preconcurrency_swift %}) - old code and new checks
* [Exploring @unchecked Sendable in Swift Concurrency]({% post_url 2025-05-01-unchecked-sendable %}) - when it's ok to say "trust me"
* [Watch u'r language]({% post_url 2021-09-05-watch-your-language %}) - what the compiler does with our code

## Resources

* [Attributes, The Swift Programming Language](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/attributes/)
* [Swift Evolution](https://www.swift.org/swift-evolution/)
* [DeclAttr.def](https://github.com/swiftlang/swift/blob/release/6.3/include/swift/AST/DeclAttr.def) - all declaration attributes in the source of the compiler
* [TypeAttr.def](https://github.com/swiftlang/swift/blob/release/6.3/include/swift/AST/TypeAttr.def) - the same for types
