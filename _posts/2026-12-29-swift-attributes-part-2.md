---
layout: post
comments: true
title: "All the @attributes in Swift - Part 2: the underscore"
categories: article
tags: [swift, attributes, compiler, swiftc]
excerpt_separator: <!--more-->
comments_id: 133

author:
- kyryl horbushko
- another world
- 🇺🇦 Ukraine 🇺🇦
---

In [the first part]({% post_url 2026-12-28-swift-attributes-part-1 %}) we looked at the official attributes. But if u open the interface of SwiftUI, u will see others: `@_disfavoredOverload`, `@_alwaysEmitIntoClient`, `@_originallyDefinedIn`. They work, but the Swift book says nothing about them. Welcome to the dark side.
<!--more-->

The plan:

1. **What does the underscore mean?**
2. **Who uses them**
3. **Modules**
4. **Overloads and protocols**
5. **Symbols and replacement**
6. **Closures and concurrency**
7. **Optimizer**
8. **They became official**
9. **All the others**
10. **Pitfalls**

> Everything here is checked with Swift 6.3.3. With official attributes this is only a detail, but here it's important: the next version can change any of them.

## What does the underscore mean?

It means "this is not for u". Such attributes are made for the standard library, for Apple frameworks, and for experiments. They didn't pass Swift Evolution, so nobody promised that they will work tomorrow.

The compiler team even has [a document](https://github.com/swiftlang/swift/blob/main/docs/ReferenceGuides/UnderscoredAttributes.md) about them, and it starts with a warning: using them outside of the Swift project is strongly discouraged.

So why to read about them?

- u will meet them in the interfaces of Apple, in open source and on Stack Overflow
- some of them solve a problem that has no other solution
- many of them are the future. `@c`, `@backDeployed` and `@resultBuilder` started with an underscore

## Who uses them

Apple does, a lot. I counted them in the public interfaces of the iOS 26.5 SDK (240 files):

| Attribute | Times |
|---|---|
| `@_originallyDefinedIn` | 7039 |
| `@_alwaysEmitIntoClient` | 6534 |
| `@_transparent` | 4642 |
| `@_disfavoredOverload` | 1253 |
| `@_semantics` | 642 |
| `@_hasMissingDesignatedInitializers` | 387 |
| `@_opaqueReturnTypeOf` | 379 |
| `@_effects` | 246 |
| `@_exported` | 226 |
| `@_implements` | 208 |

> U can check it too: these interfaces are text files with the `.swiftinterface` extension, inside of the SDK. One of the best places to see how Apple writes Swift.

There is no `@_spi` in the table, because the compiler removes such things from public interfaces. That's the whole idea of it.

Now let's look at the ones that u can really meet.

## Modules

### @_exported

Who imports my module, also gets the module that I import:

{% highlight swift %}
// module Coffee
@_exported import CoffeeCore
{% endhighlight %}

{% highlight swift %}
// the app, there is no import of CoffeeCore
import Coffee

let bean = Bean(name: "arabica") // Bean lives in CoffeeCore
{% endhighlight %}

That's why u can write only `import SwiftUI` and use things that live in SwiftUICore. Popular in packages with many small modules.

The catch: now `CoffeeCore` is a part of your public API. Remove it, and somebody's code doesn't compile.

### @_spi

`public`, but only for those who know the password:

{% highlight swift %}
public final class Machine {
  public private(set) var cups = 0

  @_spi(Service)
  public func resetCounter() {
    cups = 0
  }
}
{% endhighlight %}

{% highlight swift %}
@_spi(Service) import Coffee

machine.resetCounter()
{% endhighlight %}

SPI is a System Programming Interface. With a simple `import Coffee`, the compiler doesn't let u call this method. It's not a protection, anybody can write the same import. But nobody does this by accident, and it's easy to find with a search.

> If all your modules are in one package, look at `package` first. It's an official access level, and often it's enough.

### @_private

Even more brutal - opens `private` things of one file:

{% highlight swift %}
@_private(sourceFile: "Machine.swift") import Coffee
{% endhighlight %}

The other module must be built with `-Xfrontend -enable-private-imports`. I tried it, and it works, a `private` function was called from another module. Please, don't.

### @_implementationOnly

"I use this module inside, don't show it to my clients". Since Swift 6 we have a normal way to say it ([SE-0409](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0409-access-level-on-imports.md)):

{% highlight swift %}
// before
@_implementationOnly import CoffeeCore

// now
internal import CoffeeCore
{% endhighlight %}

And without library evolution the old one gives a warning, that it may be unstable.

### @_originallyDefinedIn

The winner of our table. It lets u move a type to another module, while the apps that are already built still find it:

{% highlight swift %}
// now it lives in CoffeeCore
@available(macOS 13, *)
@_originallyDefinedIn(module: "CoffeeKit", macOS 14)
public struct Toast {
  public init() {}
}
{% endhighlight %}

The name of the module is a part of the symbol. I built it as `CoffeeCore` and looked with `nm`: the symbol is `CoffeeKit.Toast.init()`, like nothing has moved.

This is how Apple cut SwiftUI into SwiftUI and SwiftUICore: 5548 of those 7039 say `module: "SwiftUI"`. If u don't ship a binary framework, u don't need it.

## Overloads and protocols

### @_disfavoredOverload

If there are 2 functions to choose from, take the other one:

{% highlight swift %}
struct Key: ExpressibleByStringLiteral {
  let value: String

  init(stringLiteral value: String) {
    self.value = value
  }
}

func title(_ key: Key) -> String {
  "localized \(key.value)"
}

@_disfavoredOverload
func title<Text: StringProtocol>(_ text: Text) -> String {
  "plain \(text)"
}

title("menu") // "localized menu"

let text = "menu"
title(text) // "plain menu"
{% endhighlight %}

Looks familiar? It's `Text` from SwiftUI. That's why `Text("menu")` is localized, and `Text(text)` is not. Usually Swift prefers `String` for a literal, and this attribute changes the winner.

But it's not magic. In my first version, the second function took a simple `String` instead of a generic, and `title("menu")` still returned "plain menu". So write a test for it, don't just believe.

### @_implements

2 protocols want a function with the same name, but u need 2 different ones:

{% highlight swift %}
protocol Drinkable {
  func prepare() -> String
}

protocol Washable {
  func prepare() -> String
}

struct Mug: Drinkable, Washable {
  @_implements(Drinkable, prepare())
  func prepareDrink() -> String {
    "pour"
  }

  @_implements(Washable, prepare())
  func prepareWashing() -> String {
    "rinse"
  }
}
{% endhighlight %}

As a `Drinkable`, the mug returns "pour", and as a `Washable` - "rinse". I really want this one to become official.

### @_marker

A protocol that exists only during the build:

{% highlight swift %}
@_marker
protocol Tasty {}
{% endhighlight %}

It can't have requirements (`marker protocol 'Tasty' cannot have any requirements`), and `value is any Tasty` doesn't compile, because at runtime there is nothing to check. `Sendable` is made in this way.

### @_typeEraser

Says which type should hide any implementation of a protocol:

{% highlight swift %}
@_typeEraser(AnyDrink)
protocol Drink {
  var name: String { get }
}

struct AnyDrink: Drink {
  let name: String

  init<Value: Drink>(erasing drink: Value) {
    name = drink.name
  }
}
{% endhighlight %}

It was made for `dynamic` functions that return `some Drink`: the replacement can return another type, so the compiler wraps the result into `AnyDrink`. `View` has it too, with `AnyView`.

## Symbols and replacement

### @_silgen_name

Gives a function an exact name in the binary. And the other way around: call a function by this name, even without an import:

{% highlight swift %}
// module CoffeeCore
@_silgen_name("coffee_secret")
public func secretTemperature() -> Int {
  93
}
{% endhighlight %}

{% highlight swift %}
// the app
@_silgen_name("coffee_secret")
func borrowedSecret() -> Int

borrowedSecret() // 93
{% endhighlight %}

There is no body, the linker finds it. And nobody checks the types: write `-> String` here, and it still compiles, but what happens at runtime is a lottery.

Don't use it for C functions, it works with the Swift calling convention. For C there is `@_extern(c)` (needs the experimental `Extern` feature), or even better, a simple header.

### @_dynamicReplacement

Swizzling for pure Swift, without Objective-C:

{% highlight swift %}
struct Barista {
  dynamic func greet() -> String {
    "hello"
  }
}

extension Barista {
  @_dynamicReplacement(for: greet())
  func politeGreet() -> String {
    greet() + ", how are you?"
  }
}

Barista().greet() // "hello, how are you?"
{% endhighlight %}

Inside of the replacement, `greet()` calls the original one, so there is no endless loop. It happens at the start of the program, u can't turn it on later. And the original must be `dynamic`, otherwise there is an error.

I wrote about it a bit more in [Do that instead of this]({% post_url 2021-01-11-do-that-instead-of-this %}).

## Closures and concurrency

### @_implicitSelfCapture

Do u know why we don't write `self.` inside of a `Task`? Because of this:

{% highlight swift %}
func perform(@_implicitSelfCapture _ work: @escaping () -> Void) {
  work()
}

final class Counter {
  private(set) var value = 0

  func increment() {
    value += 1
  }

  func start() {
    perform {
      increment()
    }
  }
}
{% endhighlight %}

Without the attribute, `increment()` gives an error about explicit `self`. But this error is useful, it reminds us about retain cycles. So hide it only if the closure is released soon.

### @_inheritActorContext

One more secret of `Task`. The closure runs on the same actor where it was created:

{% highlight swift %}
func launch(@_inheritActorContext _ work: @escaping @Sendable () async -> Void) {
  Task(operation: work)
}

@MainActor
final class Screen {
  private(set) var title = ""

  func load() {
    launch {
      self.title = "ready"
    }
  }
}
{% endhighlight %}

`title` belongs to the main actor, and we change it without `await`. For an actor instance (not a global actor) it works only if the closure captures this actor.

### @_unavailableFromAsync

{% highlight swift %}
@_unavailableFromAsync(message: "It blocks the thread")
func waitForever() {}
{% endhighlight %}

An old version of `@available(*, noasync)`. Use the new one.

## Optimizer

> The same advice as in the first part: measure first. The compiler believes everything u say here, even if u are wrong.

### @_alwaysEmitIntoClient and @_transparent

Both give the body of a function to another module, but in different ways:

{% highlight swift %}
@_alwaysEmitIntoClient
public func double(_ cups: Int) -> Int {
  cups * 2
}

@_transparent
public func half(_ cups: Int) -> Int {
  cups / 2
}
{% endhighlight %}

I built it in Debug and looked at the object files of the app:

- `double` is there. The app has its own copy, and calls it
- `half` is not there. Its body was put right into the place of the call, even in Debug

This is why Apple likes the first one so much: a function goes together with the app, so it works on an old iOS too. And the second one is for tiny things like `+` for `Int`, where a function call costs more than the work itself.

### @_optimize

The optimization level for one function:

{% highlight swift %}
@_optimize(none)
func easyToDebug(_ value: Int) -> Int {
  let doubled = value * 2
  return doubled + 1
}

@_optimize(size)
func rarelyUsed(_ value: Int) -> Int {
  value + 1
}
{% endhighlight %}

`none` is the most useful thing in this section. A bug happens only in Release, and the debugger shows nothing, because all variables are optimized out? Put it on the function, find the bug, remove it.

### @_specialize

The old version of `@specialized`:

{% highlight swift %}
@_specialize(where Element == Int)
func sum<Element: Numeric>(_ values: [Element]) -> Element {
  values.reduce(.zero, +)
}
{% endhighlight %}

### @_noLocks and @_noAllocation

My favourite ones. They don't change the code, they check it:

{% highlight swift %}
@_noLocks
func mix(_ left: Int, _ right: Int) -> Int {
  left &* 31 &+ right
}

@_noAllocation
func makeCup() -> Cup { // Cup is a class
  Cup()
}
{% endhighlight %}

The first function is fine. The second one doesn't compile: `Using type 'Cup' can cause metadata allocation or locks`. Perfect for audio code, where one lock in a wrong place is a click in the headphones.

### @_assemblyVision

Shows what the compiler really did with your function:

{% highlight swift %}
@_assemblyVision
public func make() -> Cup {
  let cup = Cup()
  cup.size = 2
  return cup
}
{% endhighlight %}

Build it with `-O`, and u get remarks right in the code:

```
remark: heap allocated ref of type 'Cup'
remark: begin exclusive access to value of type 'Int'
remark: end exclusive access to value of type 'Int'
```

Each remark is a place where u pay. It's a tool for looking, so remove it when u are done.

### @_effects and @_semantics

{% highlight swift %}
@_effects(readnone)
func square(_ value: Int) -> Int {
  value * value
}
{% endhighlight %}

This is a promise for the optimizer: "the function changes nothing and depends only on its arguments". So 2 same calls can become one. `@_semantics` is similar, but it says "this is the append of an array", and the optimizer knows what to do with it.

Break the promise, and it's undefined behavior. Leave them to the standard library.

### @_alignment

{% highlight swift %}
@_alignment(16)
struct Pixel {
  var red: Float = 0
  var green: Float = 0
}
{% endhighlight %}

`MemoryLayout<Pixel>.alignment` is 16 now, while `SIMD2<Float>` with the same 2 numbers has 8. Useful when u share memory with a GPU.

## They became official

Good news: many of them grew up. If u still have the left column in your code, it's time to change it:

| Before | Now |
|---|---|
| `@_cdecl` | `@c` ([SE-0495](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0495-cdecl.md), Swift 6.3) |
| `@_alwaysEmitIntoClient` | `@export(implementation)` ([SE-0497](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0497-definition-visibility.md), Swift 6.3) |
| `@_neverEmitIntoClient` | `@export(interface)` ([SE-0497](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0497-definition-visibility.md), Swift 6.3) |
| `@_specialize` | `@specialized` ([SE-0460](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0460-specialized.md), Swift 6.3) |
| `@_section`, `@_used` | `@section`, `@used` ([SE-0492](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0492-section-control.md), Swift 6.3) |
| `@inline(__always)` | `@inline(always)` ([SE-0496](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0496-inline-always.md), Swift 6.3) |
| `@_nonEscapable` | `~Escapable` ([SE-0446](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0446-non-escapable.md), Swift 6.2) |
| `@_objcImplementation` | `@implementation` ([SE-0436](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0436-objc-implementation.md), Swift 6.1) |
| `@_implementationOnly import` | `internal import` ([SE-0409](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0409-access-level-on-imports.md), Swift 6) |
| `@_unsafeInheritExecutor` | a parameter `isolation: isolated (any Actor)? = #isolation` ([SE-0420](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0420-inheritance-of-actor-isolation.md), Swift 6) |
| `@_moveOnly` | `~Copyable` ([SE-0390](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0390-noncopyable-structs-and-enums.md), Swift 5.9) |
| `@_backDeploy` | `@backDeployed` ([SE-0376](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0376-function-back-deployment.md), Swift 5.8) |
| `@_unavailableFromAsync` | `@available(*, noasync)` ([SE-0340](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0340-swift-noasync.md), Swift 5.7) |
| `@_unsafeSendable`, `@_unsafeMainActor` | `@preconcurrency` ([SE-0337](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0337-support-incremental-migration-to-concurrency-checking.md), Swift 5.6) |
| `@_functionBuilder` | `@resultBuilder` ([SE-0289](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0289-result-builders.md), Swift 5.4) |
| `@_frozen` | `@frozen` ([SE-0260](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0260-library-evolution.md), Swift 5.1) |

> Not every pair is a simple rename. For example, `@c` allows only types that C can understand, and `@implementation` turns some warnings into errors. Read the proposal before "replace all".

## All the others

The ones that u most likely will never write yourself.

For interfaces, usually written by the compiler:

| Attribute | What it does |
|---|---|
| `@_hasStorage`, `@_hasInitialValue` | the property is stored, or has an initial value |
| `@_hasMissingDesignatedInitializers` | the class has an `init` that u can't see |
| `@_inheritsConvenienceInitializers` | the class takes convenience `init`s from its superclass |
| `@_show_in_interface` | show an underscored protocol of the standard library in the interface |
| `@_nonSendable` | the opposite of `@Sendable` for types from C headers |

For libraries and their binaries:

| Attribute | What it does |
|---|---|
| `@_fixed_layout` | like `@frozen`, but works for classes too |
| `@_weakLinked` | the symbol may be missing at runtime |
| `@_alwaysEmitConformanceMetadata` | don't remove information about conformances |
| `@_preInverseGenerics` | keep the old symbol name after adding `~Copyable` |
| `@_specializeExtension` | extend an internal type of another module, to add specializations |
| `@_spiOnly` | an import that can be used only in SPI |
| `@_spi_available` | `@available`, but for SPI |
| `@_expose`, `@_extern` | show a function to C++ or WebAssembly, or take one from C or WebAssembly |
| `@_documentation` | hide or show a declaration in the docs |
| `@_nonoverride` | this is not an override, even if it looks like one |

For Objective-C:

| Attribute | What it does |
|---|---|
| `@_objc_non_lazy_realization` | prepare the class at the start, not on the first use |
| `@_staticInitializeObjCMetadata` | register the class when the binary is loaded |

For memory and ownership:

| Attribute | What it does |
|---|---|
| `@_nonEphemeral` | a warning if u pass a pointer that dies right after the call |
| `@_rawLayout` | a type that is only raw memory, for locks and atomics. Experimental |
| `@_eagerMove`, `@_noEagerMove` | the value can (or can't) be released earlier |
| `@_lexicalLifetimes` | keep lifetimes until the end of the scope, function by function |
| `@_noImplicitCopy` | only explicit copies |
| `@_borrowed` | read the property without a copy |

And some that are in the compiler, but not in its document: `@_noRuntime`, `@_noExistentials`, `@_noObjCBridging`, `@_noMetadata`, `@_noManualOwnership`, `@_nonescapable`, `@_unsafeNonescapableResult`, `@_unsafeSelfDependentResult`, `@_addressableSelf`, `@_addressableForDependencies`, `@_staticExclusiveOnly`, `@_projectedValueProperty`, `@_objcRuntimeName`, `@_swift_native_objc_runtime_base`, `@_allowFeatureSuppression`, `@_lifetime`, `@_opaqueReturnTypeOf`. If even the authors didn't describe them, I won't guess.

## Pitfalls

1. **They disappear.** `@_moveOnly` is already an error, and `@_unsafeSendable` does nothing except a warning. Each new Xcode can add something to this list.
2. **Documentation lives in another time.** The document in the main branch is about the future compiler. For example, it describes `@_owned`, and my Swift 6.3.3 says `unknown attribute`. Open the branch of your version, like `release/6.3`.
3. **Libraries.** In your app it's your risk. In a library it's the risk of everyone who uses it.
4. **Silent mistakes.** `@_silgen_name` with a wrong type or `@_effects` with a wrong promise compile without a word, and break something later.
5. **Hide them.** If u really need one, keep it in one place, with a comment about why. Then it's one file to fix after an update, not fifty.

## Conclusions

The underscore is not a ban, it's a price tag. For debugging (`@_optimize(none)`, `@_assemblyVision`, `@_noLocks`) the price is almost zero: use it and remove it. `@_exported` and `@_spi` live in many big projects for years. And from the rest it's better to stay away, until they lose the underscore.

And if u use one of them, look at the "became official" table from time to time. Maybe your attribute has already grown up.

In the next part - everything that comes from frameworks: wrappers, builders and macros.

[download full source]({% link assets/posts/images/2026-12-29-swift-attributes-part-2/source/UnderscoredDemo.zip %})

> `@_private`, `@_typeEraser`, `@_originallyDefinedIn`, `@_assemblyVision` and the examples with errors are only in the article.

## Related articles

* [All the @attributes in Swift - Part 1: the language]({% post_url 2026-12-28-swift-attributes-part-1 %}) - the official ones
* [Do that instead of this]({% post_url 2021-01-11-do-that-instead-of-this %}) - swizzling and `@_dynamicReplacement`
* [Understanding _VariadicView]({% post_url 2025-01-02-_VariadicView %}) - one more thing with an underscore
* [Watch u'r language]({% post_url 2021-09-05-watch-your-language %}) - SIL and what the compiler does with our code

## Resources

* [Underscored Attributes Reference](https://github.com/swiftlang/swift/blob/main/docs/ReferenceGuides/UnderscoredAttributes.md)
* [DeclAttr.def](https://github.com/swiftlang/swift/blob/release/6.3/include/swift/AST/DeclAttr.def) - all declaration attributes in the source of the compiler
* [Dynamic method replacement](https://forums.swift.org/t/dynamic-method-replacement/16619)
* [Swift Evolution](https://www.swift.org/swift-evolution/)
