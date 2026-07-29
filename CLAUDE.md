# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

A Khmer romanization keyboard: the user types Latin characters ("jg") and gets Khmer word suggestions ("ជាង", "ចង់", "ចឹង").

The repo contains **two halves that are not yet connected**:

1. **`transliterator-core` / `transliterator-cli`** — Kotlin/JVM, Gradle. The working suggestion engine plus a CLI harness for exercising it.
2. **`ios-keyboard`** — Swift/SwiftUI, Xcode, built on [KeyboardKit](https://github.com/KeyboardKit/KeyboardKit) 9.7.2 (SPM). Currently a stock KeyboardKit setup.

There is no bridge between them. The iOS extension does not call the Kotlin engine, and the engine has no iOS/native target — it is JVM-only (`kotlin("jvm")`, toolchain 21). Connecting the two (Kotlin Multiplatform / Kotlin/Native, or reimplementing the trie in Swift) is unresolved design work, so don't assume a mechanism exists.

## Commands

Gradle (from repo root; wrapper pins Gradle 9.0.0, JVM toolchain 21):

```bash
./gradlew build                                   # compile + test everything
./gradlew :transliterator-core:test               # run core tests
./gradlew :transliterator-core:test --tests "*TrieTest*"                          # single test class
./gradlew :transliterator-core:test --tests "*TrieTest.insert and searchExact*"   # single test
./gradlew :transliterator-core:run                # scratch main (transliterator/Main.kt)
```

CLI harness — **prefix with a UTF-8 locale or Khmer output prints as `?`**:

```bash
LANG=C.UTF-8 LC_ALL=C.UTF-8 ./gradlew :transliterator-cli:run --args="jg ban slah"
LANG=C.UTF-8 LC_ALL=C.UTF-8 ./gradlew :transliterator-cli:run   # demo mode (fixed test inputs)
```

Passing `--args` runs those inputs and exits; with no args under Gradle it falls into a hardcoded demo mode, since the interactive REPL doesn't get a usable stdin through Gradle.

There is no linter or formatter configured.

iOS: no CLI build is possible here (needs macOS + Xcode). Open `ios-keyboard/ios-keyboard.xcodeproj`. Targets are `SingKhmer Keyboard` (host app), `SingKhmerKeyboardExtension` (the keyboard, `com.apple.keyboard-service`), `ios-keyboardTests`, `ios-keyboardUITests`. Deployment target iOS 18.2, Swift 5.0.

## Engine architecture

**`Trie.kt`** is where the real logic lives. `Transliterator` is a thin facade over it plus dataset loading.

Each `TrieNode` holds `children: Map<Char, TrieNode>` and `words: Map<String, Int>` — Khmer word → frequency. Frequency is the ranking signal throughout: every search sorts by it descending.

Three search modes, with different cost profiles:
- `searchExact` — walk the path, return that node's words. Cheap.
- `searchPrefix` — walk to the prefix node, then recursively collect the **entire subtree**, summing frequencies for words that appear under multiple keys. Cost grows sharply as the prefix shortens.
- `searchFuzzy` — **enumerates every romanization key in the trie** and computes full Levenshtein distance against each, then filters by `maxDistance` (default 1). This is a linear scan over ~thousands of keys per call, not a trie-guided walk. It is the dominant cost in any code path that reaches it.

`suggestTop3` cascades exact → prefix → fuzzy, stopping as soon as it has 3 unique words. So fuzzy only runs on sparse inputs — but when it runs, it's expensive.

`incrementFrequency(roman, khmer)` is the learning hook: it bumps the count for a word **only at that exact romanization node**, and silently no-ops if the word isn't already there. It never inserts.

**Frequency changes are in-memory only.** The trie is rebuilt from `dataset.txt` in the `Transliterator` constructor every time, so all learning is lost when the instance dies. Any real persistence layer still needs to be designed.

## Dataset

`transliterator-core/src/main/resources/dataset.txt`, ~18k lines, format `Khmer word: roman1, roman2, ...`.

The file is Khmer-keyed but `loadDataset()` **inverts it** into `romanization → [khmer words]` — that inversion is the reason one romanization can map to many Khmer words. Romanizations are lowercased; malformed lines (no `:`, empty side) are skipped silently.

Note that lines legitimately repeat a romanization (e.g. `ទេ: te, tae, te, te, tae`). Each occurrence calls `trie.insert` again, and insert *adds* to the existing count — so repetition in the source file acts as an initial frequency weight. That's load-bearing for ranking; don't dedupe it without checking test expectations.

Tests assert against specific real dataset entries (`ban` → `បាន`, `jg` → `ជាង`/`ចង់`), so editing early lines of the dataset can break tests.

## Known state / gotchas

- **One test fails on checkout** and it is not your change: `TransliteratorSearchTest.suggestTop3 should handle single character input efficiently` asserts 100 single-char searches finish in under 100ms. It's a wall-clock benchmark with no warmup and lands around ~110ms here. Treat it as environment-sensitive; confirm against a clean tree before chasing it.
- Tests are written against JUnit 5 (`org.junit.jupiter`) except `TransliteratorTest.kt`, which uses `kotlin.test` and asserts nothing — it only prints.
- Tests `println` heavily by design, as a running trace of engine behavior.
- `transliterator-core/src/main/kotlin/.../Main.kt` is a scratch main for manual poking, not a product entry point.
- On the iOS side, `CustomActionHandler` (intercepting the emoji key) and `CustomEmojiKeyboard` are **defined but never wired up** — `KeyboardViewController` uses default KeyboardKit services. The emoji interception is aspirational, not active.
- `KeyboardApp.keyboardKitDemo` is still KeyboardKit's demo configuration — named `"KeyboardKit"`, with `.keyboardKitSupported` locales rather than Khmer, and no app group configured. It needs replacing before the extension can share data with the host app.
