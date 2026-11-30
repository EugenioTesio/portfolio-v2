A user taps **Refresh** on a banking app. The screen shows a spinner, fetches recent transactions, and sorts them by date. On a small account, everything feels instant. On an account with ten years of history, the spinner stops moving just as the transactions arrive. The refresh method uses `await`. Why would it freeze there?

While the app waits for the network, Flutter can draw frames and respond to taps. Once the response arrives, decoding and sorting the transactions takes time on the main isolate. Follow one tap through the event loop to see where the spinner stalls.

## Follow one tap through the queues

Each Dart isolate has its own event loop. On Flutter’s main isolate, a tap handler, a timer callback, and the Dart work for a frame all need a turn. Once a synchronous callback starts running, it keeps control until it returns. When the current synchronous work finishes, Dart drains the **microtask queue** in the order callbacks were added. Then it can take **one event** from the event queue. After that event, it checks the microtasks again.

Try predicting the output of this little program. The event in `refresh` stands in for a response arriving later. You can paste the whole example into DartPad.

```dart
import 'dart:async';

Future<void> refresh() async {
  print('Refresh starts');
  await Future<void>(() => print('Response arrives'));
  print('Refresh resumes');
}

void main() {
  print('Tap received');
  unawaited(refresh());
  scheduleMicrotask(() => print('First microtask'));
  Future<void>.microtask(() => print('Second microtask'));
  print('Tap handler finishes');
}
```

```text
Tap received
Refresh starts
Tap handler finishes
First microtask
Second microtask
Response arrives
Refresh resumes
```

**Refresh starts** prints during the tap handler. Calling `refresh()` runs its body immediately until `await` encounters the pending response. The caller then queues both microtasks and prints its final line. Although the response event was scheduled first, both microtasks run before it. Completing the response future lets `refresh` resume.

![Animated step-through of the example. main() prints Tap received. refresh() prints Refresh starts, then pauses at await while the response waits in the event queue. main() queues two microtasks and finishes. Both microtasks run, then the response event runs and refresh() resumes.](/blog/flutter-futures-and-the-event-loop/event-loop-en.gif)

*The same program, one turn at a time. Synchronous code finishes, the microtask queue drains, and only then does the event queue get a turn.*

What if the first microtask schedules a third? It joins the back of the queue and runs after the second microtask, still ahead of the response event. If every microtask adds another, even tiny callbacks can keep the next tap or frame waiting indefinitely.

![Animation in two parts. First, a microtask schedules a third one, which joins the back of the microtask queue and still runs before the response event. Then every microtask schedules another, so the queue never empties and a tap and the next frame keep waiting in the event queue.](/blog/flutter-futures-and-the-event-loop/microtask-starvation-en.gif)

*A microtask scheduled from a microtask goes to the back of its queue, but still ahead of every event.*

## Future constructors and static methods

A `Future<T>` can be pending or complete with a value or an error. The table shows when each constructor runs its callback or produces a result, and how the static methods coordinate asynchronous work.

| API | Kind | What it does |
| --- | --- | --- |
| `Future(fn)` | Constructor | Schedules `fn` as a later event using a timer. |
| `Future.microtask(fn)` | Constructor | Queues `fn` as a microtask and gives you a future for its result or error. |
| `Future.sync(fn)` | Constructor | Calls `fn` immediately. A thrown exception becomes a future error. If `fn` returns a future, its outcome carries through. |
| `Future.value(value)` | Constructor | Wraps the supplied value. Dart evaluates the argument before calling the constructor. |
| `Future.error(error)` | Constructor | Produces a future that completes with the supplied error. |
| `Future.delayed(duration, fn)` | Constructor | Makes `fn` eligible to run after the delay. Even a zero-duration timer waits for pending microtasks. |
| `Future.wait(futures)` | Static method | Collects successful results in input order. By default, reports the first error after all inputs finish. |
| `Future.any(futures)` | Static method | Takes the first completion, including an error. The other operations can continue. |
| `Future.forEach(items, action)` | Static method | Processes items in order, awaiting each action before starting the next. An error stops the loop. |
| `Future.doWhile(action)` | Static method | Repeats while the action returns `true`, awaiting an asynchronous answer each time. |
| `Future.pause(duration)` | Static method | Returns a `Future<void>` that completes after the delay. The duration defaults to zero (Dart 3.13+). |

Consider `Future.value(parseTransactions(body))`. Dart runs the parser while evaluating the argument, so a parsing error can escape before the caller receives a future. `Future.sync(() => parseTransactions(body))` also parses immediately, but delivers a thrown error through the returned future. That lets the repository’s callers handle parsing and network errors in the same `try`/`catch` around `await`.

Both microtask APIs use the same queue. Choose `Future.microtask` when the caller needs the result or error. The standalone `scheduleMicrotask` returns `void`. Keep either callback short because the next frame waits for the queue to drain.

## Which Future method fits the job?

On an account screen, checking and savings balances can load independently. Saving edits in order is a different problem. Choose the method by asking what must finish before the app moves on.

### Two balances, one wait

```dart
final balances = await Future.wait([
  fetchBalance(checkingId),
  fetchBalance(savingsId),
]);
```

Each `fetchBalance` call starts a request as Dart builds the list. A 400 ms request can overlap a 600 ms request, so the screen waits roughly 600 ms in total. If savings finishes first, `balances[0]` still holds checking.

![Timeline animation. With Future.wait, a 600 ms checking request and a 400 ms savings request run at the same time. Savings finishes first and fills slot 1, checking then fills slot 0, and the wait ends at about 600 ms. Awaiting one call after the other takes about 1000 ms.](/blog/flutter-futures-and-the-event-loop/future-wait-en.gif)

*Results keep the input order, whichever request finishes first.*

For writes, the telling detail is where you put the “Saved” message. With `items.forEach((item) async { await save(item); })`, the surrounding method can announce success while writes are still pending. `Iterable.forEach` discards the futures returned by its callbacks. With `await Future.forEach(items, save)`, the next line only runs after every save succeeds.

![Timeline animation. Iterable.forEach starts three saves at once and the Saved message appears at 0 ms with all three still pending. Future.forEach runs the saves one after another, and Saved appears at 1200 ms, after all three succeed.](/blog/flutter-futures-and-the-event-loop/foreach-en.gif)

*Iterable.forEach can’t wait for async callbacks. Future.forEach does.*

### When a payment times out

A balance lookup and a payment submission can both exceed a five-second deadline. The balance screen can offer a refresh. On the payment screen, the timeout tells you only that the app stopped waiting. The server may already have accepted the payment. Check its status before offering to submit it again.

![Timeline animation. The app stops waiting at a five-second timeout and gets a TimeoutException, but the server keeps processing and accepts the payment at 6.2 seconds. Submitting again could charge twice. Checking the status first shows the payment was accepted.](/blog/flutter-futures-and-the-event-loop/payment-timeout-en.gif)

*A timeout ends the wait, not the operation. The timings are illustrative.*

## Back to the frozen spinner

Measure the network wait separately from the time spent turning bytes into rows. Moving the parser into `Future(() => parseTransactions(body))` gives it a later turn on the same isolate. Once it starts, the next frame still waits for parsing to finish.

On native Flutter platforms, `Isolate.run` or Flutter’s `compute` can move CPU-heavy parsing to a worker isolate. On Flutter web, `compute` uses the current event loop.

![Three timelines of the same refresh. Frames keep arriving during the network wait in every case. Parsing right after the await, or inside Future(), blocks frames on the main isolate and freezes the spinner. With Isolate.run, parsing runs on a worker isolate, frames keep arriving, and the spinner keeps moving.](/blog/flutter-futures-and-the-event-loop/frozen-spinner-en.gif)

*Future() changes when parsing starts. Isolate.run changes where it runs.*

For the frozen spinner, start profiling at the first line **after** the network `await`. That’s where the app starts turning ten years of transactions into something the user can see.

### Further reading

- [Dart’s event loop and concurrency model](https://dart.dev/language/concurrency)
- [Dart Future API](https://api.dart.dev/dart-async/Future-class.html)
- [Microtask scheduling and queue starvation](https://api.dart.dev/dart-async/scheduleMicrotask.html)
- [Flutter’s guide to concurrency and isolates](https://docs.flutter.dev/perf/isolates)
