---
id: "2026-12-21-async-await-vs-promises"
title: "Async/Await vs Promises: Picking the Right Async Style"
slug: "async-await-vs-promises"
url: "https://blackstudy.pages.dev/articles/async-await-vs-promises"
author: "Tarun Dilwal | AgenticEngr"
authorUsername: "EngrTarunDilwal"
summary: "Choose the right async style for your project size and team skill level, and learn how to refactor legacy callback code for clarity and efficiency."
tags: ["async-await-vs-promises", "promise-chains", "asynchronous-javascript", "refactor-callbacks", "performance-overhead"]
seoTitle: "Async/Await vs Promises: When Each Keeps Your Code Readable"
metaDescription: "Learn when to use async/await or promise chains, how they differ, and how to refactor legacy callbacks for clearer, maintainable JavaScript code."
canonical: "https://blackstudy.pages.dev/articles/async-await-vs-promises"
cover: "https://blackstudy.pages.dev/api/og?title=Async%2Fawait%20vs%20Promises%3A%20When%20Each%20Keeps%20Your%20Code%20Readable&subtitle=By%20the%20end%2C%20you%E2%80%99ll%20know%20when%20to%20use%20async%2Fawait%20for%20clarity%2C%20when%20plain%20promises%20are%20more%20efficient%2C%20and%20how%20to%20refactor%20legacy%20callback%20code&eyebrow=ENGR%20TARUN"
createdAt: "2026-12-21T14:33:25.541Z"
publishedAt: "2026-12-21T14:33:25.541Z"
updatedAt: "2026-12-21T14:33:25.541Z"
---

## What is a Promise and how does it work?

By the end of this guide you’ll know when to use async/await versus plain promises and how to refactor legacy callbacks. A Promise is an object representing the eventual completion or failure of an asynchronous operation. It starts in a *pending* state, then moves to *fulfilled* or *rejected* once the operation settles. "A Promise is an object representing the eventual completion or failure of an asynchronous operation." "First, a promise can be in one of three states: pending: The initial state. The operation has not yet completed (succeeded or failed). fulfilled: The operation succeeded. This is when the promise's.then() handler is called. rejected: The operation failed."

When you attach a callback with `then()`, the callback runs after the current JavaScript event loop turn finishes. "Callbacks added with then() will never be invoked before the completion of the current run of the JavaScript event loop." This guarantees that the callback never blocks the current turn, preserving UI responsiveness.

The `then()` method returns a new promise that represents the original promise plus whatever the callback returns. "the then() function returns a new promise, different from the original" and "then() itself returns a new promise that is fulfilled with the return value of the callback function (provided the function runs successfully)." If the callback starts another promise but does not return it, that inner promise becomes *floating* and later handlers receive `undefined`. "If the previous handler started a promise but did not return it, there's no way to track its settlement anymore, and the promise is said to be "floating"."

A practical way to visualise these relationships is a chain diagram: each `then()` creates a new node linked to its predecessor. This makes it easy to see where a missing `return` would break the flow.

![Diagram showing a promise chain with then handlers and returned promises](https://thumb.wikimedia.org/wikipedia/commons/thumb/8/87/Registration_desk_at_LibrePlanet_2015.JPG/1280px-Registration_desk_at_LibrePlanet_2015.JPG "Diagram showing a promise chain with then handlers and returned promises. Image: CC BY-SA 4.0, via Wikimedia Commons.")

*The guidance is based on MDN documentation and a 2018 study; no large‑scale empirical comparison of readability was performed.*

## How does async/await map to promise chains?

`async` functions are just syntactic sugar over promises. Declaring a function `async` makes it return a promise automatically. "A promise is an object returned by an asynchronous function, which represents the current state of the operation." The value you `return` from the async function becomes the resolved value of that promise.

Inside an async function, `await` pauses the function's execution until the awaited promise settles, but it does not block the whole program. "await within one async function does not stop the entire program, only the parts that depend on its value, so other async jobs can still run while the await is pending." This mirrors attaching a `then()` handler that returns the resolved value.

Because `await` is essentially a `then()` that returns the result, the underlying promise chain remains unchanged. The `then()` method still creates a new promise, and if you forget to `return` a promise from a `then()` callback you get the same floating‑promise problem described earlier. "If the previous handler started a promise but did not return it, there's no way to track its settlement anymore, and the promise is said to be "floating"."

When converting a chain to async/await, each `then()` becomes a separate `await` line, preserving the order while removing nesting. Errors that would require a `.catch()` on each link can now be handled with a single `try/catch` block, simplifying error propagation.

![Illustration of async function syntax with await keyword and returned promise](https://upload.wikimedia.org/wikipedia/commons/d/dd/Computer_virus_code%2C_x86-specific%2C_ASM.png "Illustration of async function syntax with await keyword and returned promise. Image: Public domain, via Wikimedia Commons.")

## When is async/await clearer than plain promises?

For a single API call, async/await lets you write code that reads top‑to‑bottom, avoiding the visual nesting that `then()` chains introduce. The linear flow makes it obvious which line fetches data and which line processes it, which is especially helpful for newcomers.

In contrast, a complex data pipeline with many dependent steps can benefit from explicit promise chains. Grouping related steps into separate `then()` blocks keeps each transformation isolated and makes error handling explicit. "Using promises, programmers can avoid common pitfalls of event‑driven programming such as event races and the deeply nested counterintuitive control ow referred to as “callback hell”."

However, research notes that promise‑based code can be hard to understand. "Unfortunately, promises have complex semantics and the intricate control– and data- ow present in promise-based code hinders program comprehension and can easily lead to bugs." When a team struggles with reading promise chains, async/await often reduces cognitive load.

A concrete example: fetching user data, then their posts, then comments. With promises you would nest three `then()` calls; with async/await the same logic becomes three sequential `await` statements, each on its own line, making the temporal order crystal clear.

## What about performance and micro‑optimisations?

Both async/await and plain promises rely on the same underlying promise implementation, so the overhead difference is tiny. "await within one async function does not stop the entire program, only the parts that depend on its value, so other async jobs can still run while the await is pending." The extra stack frame introduced by `await` rarely matters in typical web apps.

Micro‑optimisations matter more than the choice of syntax. Avoiding unnecessary `then()` calls saves a few allocations, and using `Promise.all` for parallel work can cut total latency. "the then() function returns a new promise, different from the original" means each extra `then()` creates a new object; pruning them reduces garbage collection pressure.

For most projects the performance gap is negligible, so readability and maintainability should drive the decision. Only in tight loops or latency‑critical sections does the slight cost of extra promise objects become worth considering.

## How to decide which style to use?

1. **Readability first** – If the task is a simple fetch or a short sequence, prefer async/await for its linear appearance. "A Promise is an object representing the eventual completion or failure of an asynchronous operation."
2. **Control over concurrency** – When you need to orchestrate many parallel operations, fine‑grained `then()` chains or `Promise.all` give you explicit control. "Using async/await syntax does not change the concurrency semantics of promises; awaiting inside an async function does not block the entire program."
3. **Legacy code** – Existing callback‑heavy code can be refactored by wrapping callbacks in `new Promise` and then chaining. This eliminates callback hell while preserving the original flow. "Using promises, programmers can avoid common pitfalls of event‑driven programming such as event races and the deeply nested counterintuitive control ow referred to as “callback hell”."
4. **Team skill level** – New graduates often find async/await easier to pick up, while seasoned developers may prefer promise chains for precise performance tuning. "A Promise is an object representing the eventual completion or failure of an asynchronous operation."

I’m probably the only person who still writes promise chains for fun.

| Scenario | Preferred Style | Key Consideration |
|---|---|---|
| Simple API call | async/await | Readability |
| Complex data pipeline | Promise chain | Control flow clarity |
| Legacy callback code | Promises with refactoring | Avoid callback hell |
| Performance critical section | Promise chain | Micro‑optimisations |
| Team with mixed skill levels | async/await | Ease of onboarding |

## Do this today
- Convert one small fetch in your project to async/await and compare the line count.
- Identify a callback‑based function and wrap it in a Promise, then replace it with a `then()` chain.
- Add a `Promise.all` to any parallel API calls you already have and measure the response time.

## Frequently asked questions

**When should I use async/await instead of promises?**
Use async/await for clearer, linear code in small to medium tasks and when onboarding new developers. The syntax removes nesting and makes error handling look like ordinary `try/catch` blocks, which aligns with typical learning curves.

**Can async/await hurt performance?**
The overhead is minimal; performance differences are usually negligible for typical web projects. Both styles share the same promise engine, and any extra stack frame from `await` rarely impacts latency in real‑world apps.

**How do I refactor callback code to promises?**
Wrap callbacks in `new Promise` constructors, resolve or reject inside the original callback, and then chain `then()` handlers. This converts legacy functions into promise‑returning ones without relying on undocumented utilities.

## Sources

- [developer.mozilla.org — Using promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)
- [developer.mozilla.org — Promises](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS/Promises)
- [DOI 10.1145/3276532](https://doi.org/10.1145/3276532)

