---
layout: post
comments: true
title: "One more cup - sync between iPhone and Apple Watch"
categories: article
tags: [iOS, watchOS, swift, SwiftUI, WatchConnectivity]
excerpt_separator: <!--more-->
comments_id: 135

author:
- kyryl horbushko
- another world
- 🇺🇦 Ukraine 🇺🇦
---

U drink a coffee and log it on the watch. Then u open the phone, and there is no coffee. For [Coffee Mania]({% post_url 2023-12-01-coffee-mania %}) this is the worst bug possible: the app has only one job, to count cups. So let's look at how to make 2 devices agree with each other.
<!--more-->

This is what we will get:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-31-sync-iphone-and-watch/demo.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-31-sync-iphone-and-watch/demo.gif" alt="a cup and a limit are changed on the phone and on the watch" width="500"/>
</a>
</div>
<br>
<br>

The plan:

1. **What we build**
2. **Which channel to choose?**
3. **Sync, step by step**
4. **In a real app**
5. **Testing**
6. **Pitfalls**

## What we build

First, why is there a problem at all? The app on the phone and the app on the watch look like one app, but they live on 2 different computers. An [App Group](https://developer.apple.com/documentation/xcode/configuring-app-groups) helps to share data between an app and its widget, but only on the same device. The `UserDefaults` of the watch know nothing about the `UserDefaults` of the phone.

Coffee Mania is too big for an example, so here is a tiny app with the same screen on both devices. It has only 2 controls:

- **stepper** - the limit of cups. If I change it from 4 to 5 and then to 6, nobody cares about 5. Only the last value is important. This is **state**
- **button** - one more cup. If I tap it 3 times, there must be 3 cups. Each tap is important. This is **event**

It looks like a small difference, but the whole sync depends on it. Before u send something, ask yourself: "what happens if the previous one is lost?". Nothing - it's a state. Something bad - it's an event.

## Which channel to choose?

The framework for this is [WatchConnectivity](https://developer.apple.com/documentation/watchconnectivity). It has one object, [`WCSession`](https://developer.apple.com/documentation/watchconnectivity/wcsession), and a few ways to send a dictionary:

| Method | When it arrives | What if I send 3? |
|---|---|---|
| [`sendMessage`](https://developer.apple.com/documentation/watchconnectivity/wcsession/sendmessage(_:replyhandler:errorhandler:)) | now, or never | 3, but only if the other app is reachable |
| [`updateApplicationContext`](https://developer.apple.com/documentation/watchconnectivity/wcsession/updateapplicationcontext(_:)) | later | the last one |
| [`transferUserInfo`](https://developer.apple.com/documentation/watchconnectivity/wcsession/transferuserinfo(_:)) | later | 3, in the same order |
| [`transferCurrentComplicationUserInfo`](https://developer.apple.com/documentation/watchconnectivity/wcsession/transfercurrentcomplicationuserinfo(_:)) | soon, phone to watch only | it has a budget: 50 per day |
| [`transferFile`](https://developer.apple.com/documentation/watchconnectivity/wcsession/transferfile(_:metadata:)) | later | the same queue, but for files |

The first 3 in a picture:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-31-sync-iphone-and-watch/channels.svg">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-31-sync-iphone-and-watch/channels.svg" alt="sendMessage sends now, the context keeps the last value, user info keeps all of them" width="600"/>
</a>
</div>
<br>
<br>

So the names almost speak for themselves: the state goes into the context, and events go into the queue. And `sendMessage` is a fast lane for both of them, for the moment when both apps are on the screen.

> There is one more option: don't send anything. If your data already lives in Apple Health or in CloudKit, the system will move it for u. More about this [below](#in-a-real-app).

## Sync, step by step

> As before, I added a few comments to the snippets. The real files have fewer of them.

### Step 1 - Message

`WCSession` works with `[String: Any]`. If this dictionary travels through the whole app, sooner or later somebody will write `"limt"` instead of `"limit"`, and the compiler will be happy. So the dictionary lives only at the border, and inside of the app there is a type:

{% highlight swift %}
enum SyncMessage: Equatable, Sendable {
  case limit(Int, changedAt: Date)
  case cup(id: UUID)
}
{% endhighlight %}

Why does a limit have a date, and a cup has an `id`? Both of them are here to resolve conflicts, we will use them in steps 5 and 6.

From the type to the dictionary:

{% highlight swift %}
var dictionary: [String: Any] {
  switch self {
    case let .limit(value, changedAt):
      [
        Key.kind: Kind.limit.rawValue,
        Key.value: value,
        Key.changedAt: changedAt.timeIntervalSinceReferenceDate
      ]
    case let .cup(id):
      [
        Key.kind: Kind.cup.rawValue,
        Key.id: id.uuidString
      ]
  }
}
{% endhighlight %}

And there is an `init?(dictionary:)` that does the opposite. It returns `nil` for everything that it doesn't know. It's not paranoia: the watch can have an older version of the app than the phone, and then they really speak different languages.

> Only [property list types](https://developer.apple.com/library/archive/documentation/General/Conceptual/DevPedia-CocoaCore/PropertyList.html) can travel: strings, numbers, dates, data, arrays and dictionaries. `UUID` is not one of them, so it goes as a string.

### Step 2 - Session

The session needs a delegate and an activation:

{% highlight swift %}
@MainActor
final class SyncSession: NSObject {
  private let store: SyncStore
  private var pendingMessages: [SyncMessage] = []

  init(store: SyncStore) {
    self.store = store
    super.init()

    activate()
  }

  private func activate() {
    guard WCSession.isSupported() else {
      return
    }

    WCSession.default.delegate = self
    WCSession.default.activate()
  }
}
{% endhighlight %}

[`isSupported`](https://developer.apple.com/documentation/watchconnectivity/wcsession/issupported()) is `false` on iPad, for example.

More important is **where** we create it. The first idea is `onAppear` of the main screen. But the system can launch the app in the background, only to deliver a message, and then there is no screen and no `onAppear`. So we do it in the `init` of the app, the same on both devices:

{% highlight swift %}
@main
struct PhoneApp: App {
  private let store: SyncStore
  private let session: SyncSession

  init() {
    store = SyncStore()
    session = SyncSession(store: store)
  }
  // ...
}
{% endhighlight %}

### Step 3 - Wait for the activation

`activate()` returns immediately, but the session isn't ready yet. If we send something at this moment, it's lost, and Apple calls this "a programmer error". The user doesn't know about it and taps the button right after the launch. So the messages have to wait:

{% highlight swift %}
func send(_ message: SyncMessage) {
  guard WCSession.isSupported() else {
    return
  }

  let session = WCSession.default
  guard session.activationState == .activated else {
    pendingMessages.append(message)
    // The activation at launch could have failed.
    if session.activationState == .notActivated {
      session.activate()
    }
    return
  }

  switch message {
    case .limit:
      sendState(message, in: session)
    case .cup:
      sendEvent(message, in: session)
  }
}
{% endhighlight %}

And when the session is ready, we send everything that was waiting:

{% highlight swift %}
nonisolated func session(
  _ session: WCSession,
  activationDidCompleteWith activationState: WCSessionActivationState,
  error: Error?
) {
  guard activationState == .activated else {
    return
  }

  // the state that came while we were sleeping
  receive(session.receivedApplicationContext)
  Task { @MainActor in
    sendPendingMessages()
  }
}
{% endhighlight %}

Note the [`receivedApplicationContext`](https://developer.apple.com/documentation/watchconnectivity/wcsession/receivedapplicationcontext). The last context is stored by the system, so we can apply it on each launch. It costs nothing, because an old one will be ignored (step 6).

### Step 4 - Send state

{% highlight swift %}
private func sendState(_ message: SyncMessage, in session: WCSession) {
  // for later: the system keeps only the last one
  try? session.updateApplicationContext(message.dictionary)
  // for now: if the other app is on the screen
  if session.isReachable {
    session.sendMessage(message.dictionary, replyHandler: nil)
  }
}
{% endhighlight %}

Why both? The context is reliable, but the system decides when to deliver it. The message is fast, but it needs a reachable app. Together they are fast **and** reliable. The price is that the same limit can come twice, and that's fine: the second one has the same date and changes nothing.

> For the same reason I don't handle the error of `sendMessage` here. The context is already on its way.

And why is the date inside of the context? For the conflicts, but not only. If u send the context that is equal to the previous one, nothing happens at all. No delivery, no error. I checked it on a pair of simulators: the second equal context doesn't even leave the phone. Usually it's good, but if u really want to repeat, something inside has to be different.

### Step 5 - Send event

With a cup we can't do the same. If we send it both ways, there will be 2 cups. So it's one **or** the other:

{% highlight swift %}
private func sendEvent(_ message: SyncMessage, in session: WCSession) {
  guard session.isReachable else {
    session.transferUserInfo(message.dictionary)
    return
  }

  // WatchConnectivity calls this closure on a background queue, so it can't belong to the main actor.
  session.sendMessage(message.dictionary, replyHandler: nil) { @Sendable _ in
    WCSession.default.transferUserInfo(message.dictionary)
  }
}
{% endhighlight %}

[`isReachable`](https://developer.apple.com/documentation/watchconnectivity/wcsession/isreachable) is not a promise. Between the check and the sending, the user can put the hand down, and the watch app is gone. So if the message fails, the cup goes to the queue.

But does an error always mean that nothing was delivered? I'm not sure, and I don't want to be. This is why each cup has an `id`. The receiver keeps them in a `Set`, and the same cup can arrive even 10 times:

{% highlight swift %}
private func saveCup(_ id: UUID) {
  cupIds.insert(id)
  defaults.set(cupIds.map(\.uuidString), forKey: Key.cupIds)
}
{% endhighlight %}

> Never send "now there are 5 cups" for such data. If I add a cup on the phone and one more on the watch while they don't see each other, both will say "5", and one coffee disappears. "Here is a cup with this id" works in any order and any number of times.

About `@Sendable` in the closure. `SyncSession` belongs to the main actor, so a closure inside of it by default does too. But `WCSession` calls it from its own queue. In Swift 6, this is checked at runtime, and the app crashes (yes, I tried). The compiler says nothing, because the old Objective-C API doesn't tell where the closure will be called. With `@Sendable` the closure doesn't belong to anyone.

### Step 6 - Receive

There are 3 ways to send, so there are 3 methods to receive. For us there is no difference, all of them do the same:

{% highlight swift %}
nonisolated func session(_ session: WCSession, didReceiveMessage message: [String: Any]) {
  receive(message)
}

nonisolated func session(_ session: WCSession, didReceiveUserInfo userInfo: [String: Any]) {
  receive(userInfo)
}

nonisolated func session(
  _ session: WCSession,
  didReceiveApplicationContext applicationContext: [String: Any]
) {
  receive(applicationContext)
}
{% endhighlight %}

They are called on a background thread, so they are `nonisolated`, and we go to the main actor by ourselves:

{% highlight swift %}
nonisolated private func receive(_ dictionary: [String: Any]) {
  guard let message = SyncMessage(dictionary: dictionary) else {
    return
  }

  Task { @MainActor in
    store.apply(message)
  }
}
{% endhighlight %}

And here the type from step 1 helps one more time. `[String: Any]` can't be moved to another actor, because nobody knows what is inside of this `Any`. `SyncMessage` is `Sendable`, so it can.

Now the most interesting part, the conflict. The limit was changed on both devices while they were apart. Who is right? The simplest rule is **the last one wins**, and this is why we need the date:

{% highlight swift %}
func apply(_ message: SyncMessage) {
  switch message {
    case let .limit(value, changedAt):
      // A saved date from the future means that the clock was moved back, so it can't be compared.
      let isSavedDateValid = limitChangedAt <= now()
      guard changedAt > limitChangedAt || !isSavedDateValid else {
        return
      }

      saveLimit(value, changedAt: changedAt)
    case let .cup(id):
      saveCup(id)
  }
}
{% endhighlight %}

What is this check about the future? Imagine that the user moved the clock one day ahead, changed the limit, and then returned the clock back. Now the saved date is "tomorrow", and all new changes are older than it. Without the check, the stepper is broken for the whole day.

By the way, I got a real conflict while I was testing. I set 5 on the phone, and before it came to the watch, I set 3 there. For a moment the devices disagreed, and then both showed 3.

> "The last one wins" is not a perfect rule, one of the changes is always lost. For a limit of coffee it's ok. For a text document it's not.

And one more detail: `apply` only saves. It doesn't send anything back, otherwise 2 devices will talk to each other forever.

### Step 7 - Background on the watch

When a context or a user info comes to a closed watch app, the system wakes it up for a moment. We need to say when we are done, and SwiftUI has a [modifier](https://developer.apple.com/documentation/swiftui/scene/backgroundtask(_:action:)) for this:

{% highlight swift %}
WindowGroup {
  CupView(store: store, session: session)
}
.backgroundTask(.watchConnectivity) {
  await session.waitForPendingContent()
}
{% endhighlight %}

When the closure returns, the system thinks that the work is finished and can suspend the app. An empty closure returns immediately, maybe even before the data comes. So we wait while [`hasContentPending`](https://developer.apple.com/documentation/watchconnectivity/wcsession/hascontentpending) is `true`:

{% highlight swift %}
let session = WCSession.default
let deadline = ContinuousClock.now + .seconds(10)
while session.activationState != .activated || session.hasContentPending,
      ContinuousClock.now < deadline {
  try? await Task.sleep(for: .milliseconds(200))
}
// The last message can still be on its way to the main actor.
try? await Task.sleep(for: .milliseconds(200))
{% endhighlight %}

The deadline is important. Background time is limited, and if the app uses all of it, the system kills the app.

> With `WKApplicationDelegate` it's the same idea, only the task is called [`WKWatchConnectivityRefreshBackgroundTask`](https://developer.apple.com/documentation/watchkit/wkwatchconnectivityrefreshbackgroundtask), and u complete it by hand. I wrote about background tasks on the phone [here]({% post_url 2025-10-09-do-job-silently %}).

On the phone we don't need anything like this. A message from the watch wakes up the phone app by itself.

### Step 8 - Use it

The store returns a message for each change, and the view passes it to the session:

{% highlight swift %}
Button("+1 cup", systemImage: "cup.and.saucer.fill") {
  session.send(store.addCup())
}
{% endhighlight %}

First we save, then we send. If there is no connection, no watch, or no luck, at least this device knows about the coffee.

## In a real app

The best sync code in Coffee Mania is the one that I didn't write:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-31-sync-iphone-and-watch/flow.svg">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-31-sync-iphone-and-watch/flow.svg" alt="drinks go through Apple Health, settings and refresh go through WatchConnectivity" width="600"/>
</a>
</div>
<br>
<br>

**Drinks are not sent.** Each drink is saved into Apple Health. The phone and the watch have their own Health stores, and [the system syncs them](https://developer.apple.com/documentation/healthkit/about-the-healthkit-framework). No ids, no queues, no conflicts. The app only listens for changes with [`HKObserverQuery`](https://developer.apple.com/documentation/healthkit/hkobserverquery).

**Then why WatchConnectivity?** Because Health is not in a hurry. With [background delivery](https://developer.apple.com/documentation/healthkit/hkhealthstore/enablebackgrounddelivery(for:frequency:withcompletion:)), Health can wake up the app, but on the watch, for most types (caffeine too) it's not more often than once per hour. An hour is a lot for a widget with caffeine. So after each drink the app also sends a tiny signal: "refresh". There is no data in it, the other side just reads Health again and reloads the widgets.

> The signal and the drink travel separately, so the signal can come first. Then the app reads the old data. It's not a disaster: when the drink comes, the observer tells about it.

**Same signals are not queued.** If the watch is away and I log 5 drinks, there is no sense in 5 "refresh" in the queue. One is enough. So before `transferUserInfo`, the app looks at [`outstandingUserInfoTransfers`](https://developer.apple.com/documentation/watchconnectivity/wcsession/outstandinguserinfotransfers), and if the same signal is already there, it does nothing. Don't do this with cups from our example, each of them is unique.

**Settings are a state.** Calculation mode, the speed of caffeine, bedtime, favorite drinks - all of them go together as one context, from the phone to the watch. One context for everything, because a new one replaces the previous one. If u send the bedtime alone, u erase the rest.

**Read right before sending.** I had this bug. The app read the settings, started an async task and sent them from there. The user changed 2 settings quickly, the tasks swapped, and the older settings were sent last. With a fresh date! So the watch believed them. Now the settings are read inside of the task, right before sending. Any order is fine, because each task sends the newest values. In our example this can't happen: the date is taken together with the change, and not when we send.

**The watch asks.** When the main screen of the watch opens, it sends "give me the settings", and the phone answers. Why? If the watch app isn't installed, `updateApplicationContext` throws an error, and nobody repeats it later. In our example it's easy to see: change the limit on the phone, then install the watch app, and it shows the default one. The question from the watch solves this.

**Drinks without a screen.** A drink can also be logged with Siri or Shortcuts, and in the beginning I forgot about the watch there. If u have more than one way to change the data, put the sync next to saving and not next to the button.

## Testing

Everything that can be wrong here is in `SyncMessage` and `SyncStore`, and they know nothing about `WCSession`. So the tests don't need a watch:

{% highlight swift %}
@Test func newerLimitWins() {
  let store = makeStore()

  store.apply(.limit(3, changedAt: now.addingTimeInterval(-10)))
  store.apply(.limit(8, changedAt: now.addingTimeInterval(-20)))

  #expect(store.limit == 3)
}

@Test func sameCupIsCountedOnce() {
  let store = makeStore()
  let message = store.addCup()

  store.apply(message)
  store.apply(.cup(id: UUID()))

  #expect(store.cupIds.count == 2)
}
{% endhighlight %}

`now` comes from outside, so we can also check the story with the clock without waiting for tomorrow.

For the rest u need 2 devices, or a pair of simulators:

{% highlight sh %}
xcrun simctl list devices
xcrun simctl pair <watch id> <phone id>
{% endhighlight %}

Simulators can do only a half of the work:

| | Simulator | Device |
|---|---|---|
| `sendMessage` | yes | yes |
| `updateApplicationContext` | yes | yes |
| `transferUserInfo` | **no** | yes |
| `transferCurrentComplicationUserInfo` | **no** | yes |
| `transferFile` | **no** | yes |

So if u close the watch app in the simulator and tap "+1 cup" on the phone, the cup will not come, and this is not your bug. I'm writing this here because it's easy to spend an evening on it.

> Another surprise: right after the start of the simulators my messages needed up to 30 seconds to arrive, and later less than a second. So before u look for a bug, wait a bit.

And don't forget to run the watch app from its icon and not only from Xcode. With the debugger, the system doesn't suspend the app, so the background part works differently.

## Pitfalls

1. **Reachable is different on each side.** For the phone, the watch app has to be running. For the watch, it's enough that the phone is near: the message will launch the phone app in the background. So "+1 cup" on the watch is almost always fast, and on the phone it often goes to the queue.
2. **Two watches.** The user can have more than one. On iOS implement [`sessionDidDeactivate`](https://developer.apple.com/documentation/watchconnectivity/wcsessiondelegate/sessiondiddeactivate(_:)) and call `activate()` again, otherwise after switching the app talks to nobody.
3. **One delegate.** `WCSession.default` is a singleton with one delegate. If 2 objects set it, the first one becomes silent.
4. **"Later" has no time.** The context and the queue can come in a second or in an hour. Don't build a UI that waits for them.
5. **The set grows.** In the example the ids stay forever. In a real app remove the old ones, for example after a few days, but not too soon: a cup can wait in the queue.
6. **Deleting is an event too.** Our example can't remove a cup. If u need it, send "this id is removed" and remember it, because the removal can come before the cup itself.

## Conclusions

The hardest part of the sync is not to send the data. It's to decide what happens when it comes late, twice, or in the wrong order. A date for a state and an `id` for an event solve almost everything.

And before u write any of this, check if the system can do it for u. The best message is the one u don't need to send.

Now my watch and my phone agree on how much coffee I drink. My doctor doesn't agree with both ;].

[download full source]({% link assets/posts/images/2026-12-31-sync-iphone-and-watch/source/CupSync.zip %})

## Related articles

* [Coffee Mania]({% post_url 2023-12-01-coffee-mania %}) - the app that needs this sync
* [Do job silently]({% post_url 2025-10-09-do-job-silently %}) - background tasks on iOS
* [BLE on Raspberry Pi Pico 2 W - from zero to hero]({% post_url 2026-12-20-ble-on-raspberry-pi-pico-2-w %}) - when the other device is not from Apple
* [All the @attributes in Swift - Part 1: the language]({% post_url 2026-12-28-swift-attributes-part-1 %}) - `@Sendable`, `@MainActor` and others

## Resources

* [WatchConnectivity](https://developer.apple.com/documentation/watchconnectivity)
* [Transferring data with Watch Connectivity](https://developer.apple.com/documentation/watchconnectivity/transferring-data-with-watch-connectivity)
* [Keeping your watchOS content up to date](https://developer.apple.com/documentation/watchos-apps/keeping-your-watchos-app-s-content-up-to-date)
* [WKWatchConnectivityRefreshBackgroundTask](https://developer.apple.com/documentation/watchkit/wkwatchconnectivityrefreshbackgroundtask)
* [About the HealthKit framework](https://developer.apple.com/documentation/healthkit/about-the-healthkit-framework)
