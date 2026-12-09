A mechanical engineer who builds web and phone apps in Rust. Right now I'm maintaining [ECQTA](https://ecqta.com), a traceability and quality system for welding.

## Projects

- [OxIsle](https://github.com/wdceng/oxisle): a ready base for server-rendered websites that move like an app without being one, plus their cross-platform apps (iOS, Android, Windows, macOS, Linux) from the same code. Loco, Leptos islands, htmx, Alpine and Tauri. It grows with my client projects and is tested at every level.
- [leptos-islands-htmx](https://github.com/wdceng/leptos-islands-htmx): a small example of Leptos islands that keep working when htmx swaps the page.

## Contributions

Open-source projects I'm a contributor to, with my merged fixes:

- [Tauri](https://github.com/tauri-apps/tauri), cross-platform apps (Windows, macOS, Linux, iOS, Android) from one web codebase: [#16548](https://github.com/tauri-apps/tauri/pull/16548), Android's back button goes back a page instead of closing the app.
- [wry](https://github.com/tauri-apps/wry), the cross-platform web view under Tauri: [#1936](https://github.com/tauri-apps/wry/pull/1936), the other half of the same back-button fix.
- [Leptos](https://github.com/leptos-rs/leptos), a Rust web framework: [#4953](https://github.com/leptos-rs/leptos/pull/4953), pages no longer leak memory as you move between them.
- [wasm-split](https://github.com/WorldSEnder/wasm-split-prototype), splits a Rust web app into smaller downloads: [#80](https://github.com/WorldSEnder/wasm-split-prototype/pull/80), the same code builds the same files every time.

In review:

- htmx [#4198](https://github.com/bigskysoftware/htmx/pull/4198): Back and Forward keep what other scripts saved for a page.
- Loco [#1903](https://github.com/loco-rs/loco/pull/1903): a docs example that didn't work as written.

## Bugs reported

Found while building apps for clients, since fixed by the maintainers:

- htmx [#4147](https://github.com/bigskysoftware/htmx/issues/4147): a Chrome change broke parts of pages loaded on the fly.
- htmx [#4170](https://github.com/bigskysoftware/htmx/issues/4170): extensions loaded late missed the first page.
- Leptos [#5024](https://github.com/leptos-rs/leptos/issues/5024): one piece of a page failing to load stopped the rest of the page.
- Leptos [#4959](https://github.com/leptos-rs/leptos/issues/4959): pages never came to life in older Chrome on a busy computer.
- cargo-leptos [#690](https://github.com/leptos-rs/cargo-leptos/issues/690): after an update, browsers kept loading the old version.

Background: an MSc, then Harvard's CS50x, where C led me to Rust. Three years in it now.

You can reach me at info@wdcit.hr.

---

Drafted with Claude under my instructions, reviewed and edited by me.
