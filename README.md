<h1 align="center">Open Workshop</h1>
<p align="center"><b>Nine apps I built this year, free and open source.</b><br>Mac apps, an iPhone app and a VS Code extension. MIT licensed. No accounts, no telemetry.</p>
<p align="center"><a href="https://parthmudgal.com/open">parthmudgal.com/open</a> · <a href="#install">Install</a> · <a href="#contribute">Contribute</a></p>

---

| | App | What it does | Platform | Get it ([trust the tap first](#install)) |
|---|---|---|---|---|
| 1 | **[LocalVoice](https://github.com/Parthmudgal15105/localvoice)** | Offline dictation that understands Hinglish, Hindi and English, and can learn your voice on-device | macOS (Apple Silicon) | Build from source (models are ~7 GB) |
| 2 | **[LoopStudio](https://github.com/Parthmudgal15105/loopstudio)** | Press R, loop it, layer it, export stems that line up in your DAW | macOS · iOS · web | Build from source |
| 3 | **[Context Gatherer](https://github.com/Parthmudgal15105/contextgatherer)** | ⌘⇧7 turns your screen into AI-ready context (OCR + Accessibility) on your clipboard | macOS 14+ | `brew install --cask parthmudgal15105/tap/contextgatherer` |
| 4 | **[LocalJudge](https://github.com/Parthmudgal15105/localjudge)** | One click imports Codeforces / AtCoder / CodeChef / CSES samples into VS Code and judges locally | VS Code + Chrome | VS Code Marketplace · Chrome zip in Releases |
| 5 | **[Gym Journal](https://github.com/Parthmudgal15105/gym)** | A private workout log: one SwiftUI codebase for native iPhone and Mac apps, with Siri | iOS 17+ · macOS 14+ | `brew install --cask parthmudgal15105/tap/gym` (Mac) |
| 6 | **[Threadmark](https://github.com/Parthmudgal15105/threadmark)** | See every project in your code folder at a glance, read-only | macOS 14+ | `brew install --cask parthmudgal15105/tap/threadmark` |
| 7 | **[Focus](https://github.com/Parthmudgal15105/focus)** | A Pomodoro timer in a 144 KB executable, with an alarm that survives sleep | macOS 13+ | `brew install --cask parthmudgal15105/tap/focus` |
| 8 | **[Closer](https://github.com/Parthmudgal15105/closer)** | Quit a batch of apps safely: it never force-quits | macOS | `brew install --cask parthmudgal15105/tap/closer` |
| 9 | **[Appcycle](https://github.com/Parthmudgal15105/appcycle)** | An offline prompt library with ordered workflows for building apps with AI agents | macOS 13+ | `brew install --cask parthmudgal15105/tap/appcycle` |

## Install
```sh
brew tap parthmudgal15105/tap
brew trust parthmudgal15105/tap      # Homebrew 7+ asks once for any third-party tap
brew install --cask parthmudgal15105/tap/contextgatherer parthmudgal15105/tap/gym \
  parthmudgal15105/tap/threadmark parthmudgal15105/tap/focus \
  parthmudgal15105/tap/closer parthmudgal15105/tap/appcycle
```
Every DMG is signed with a Developer ID, notarized and stapled, and also available from each repo's Releases. Each repo's README also has build-from-source steps.

## Contribute
Every repo has issues labelled [`good first issue`](https://github.com/search?q=user%3AParthmudgal15105+label%3A%22good+first+issue%22+state%3Aopen&type=issues), each with the files to look at and a clear finish line. Pick one, comment that you're on it, and open a PR. Ideas and questions go in [Discussions](https://github.com/Parthmudgal15105/open-workshop/discussions).

## Why
My projects folder had 30 things in it. I kept a few as products, archived the rest, and cleaned these nine up properly, with READMEs, tests, CI and signed builds, so they can be useful to someone instead of sitting in a folder.

**What's next?** Vote in [Discussions](https://github.com/Parthmudgal15105/open-workshop/discussions) on which project gets opened next.

<sub>Built by <a href="https://parthmudgal.com">Parth Mudgal</a>. Each project has its own MIT license.</sub>
