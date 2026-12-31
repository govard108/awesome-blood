<div align="center">
  <img src="media/banner.webp" width="100%" alt="Awesome Blood: projects, libraries, tools and guides for the language from the OpenCode team">
  <br>
  <br>
  <a href="https://awesome.re"><img src="https://awesome.re/badge-flat2.svg" alt="Awesome"></a>
  <a href="https://github.com/anomalyco/blood/releases"><img src="https://img.shields.io/github/v/release/anomalyco/blood?style=flat-square&label=blood&labelColor=1c0a0e&color=c8102e" alt="Latest Blood release"></a>
  <a href="contributing.md"><img src="https://img.shields.io/badge/PRs-welcome-c8102e?style=flat-square&labelColor=1c0a0e" alt="Pull requests welcome"></a>
  <br>
  <br>
  <a href="#quick-start"><b>Quick start</b></a> ·
  <a href="#learning"><b>Learn</b></a> ·
  <a href="#tooling"><b>Tools</b></a> ·
  <a href="#libraries"><b>Libraries</b></a> ·
  <a href="#applications"><b>Apps</b></a> ·
  <a href="#browser-games"><b>Games</b></a> ·
  <a href="https://github.com/govard108/awesome-blood/issues/new?template=suggest-a-project.yml"><b>Suggest a project</b></a>
  <br>
  <br>
</div>

> Projects, libraries, tools and learning material for **Blood**, the systems programming language from Anomaly, the team behind OpenCode.

Blood compiles to native code and WebAssembly. It checks ownership at compile time, without a garbage collector or lifetime parameters. Functions declare the services they use, such as the file system or the clock, so tests can replace them. The compiler is written in Blood and has been public since December 22, 2026.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/govard108/awesome-blood@main/media/awesome-blood-wide.mp4"><img src="media/tour.webp" width="100%" alt="Video: what people build in Blood. Six projects from this list with one figure each"></a>
  <br>
  <sub>▶ <a href="https://cdn.jsdelivr.net/gh/govard108/awesome-blood@main/media/awesome-blood-wide.mp4">Watch the 20-second video with sound</a></sub>
</p>

- **Platforms:** macOS 15+ on Apple silicon, Linux on x86-64 and ARM64. Windows is experimental.
- **Install:** one script, no build from source. See <a href="#quick-start">Quick start</a>.
- **Packages:** `blood pkg add` fetches them from Git. There is no central registry, but <a href="#package-directories">community directories</a> help you search.
- **License:** MIT.

> [!WARNING]
> Blood is an early pre-alpha and breaks compatibility between releases. Its ownership checker has <a href="https://github.com/anomalyco/blood/blob/HEAD/.github/SECURITY.md">known gaps</a>, and its cryptography and TLS are unaudited. Anomaly says not to use them in production, and that applies to everything below that builds on them.

> [!NOTE]
> [jkindrix/blood](https://github.com/jkindrix/blood) is a different language with the same name. This list covers only Anomaly's Blood.

<h3>Built with Blood</h3>

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://nearbycoder.github.io/only-blood/"><img src="media/showcase/only-blood.webp" alt="Screenshot of only-blood"></a>
      <br><a href="https://github.com/nearbycoder/only-blood"><b>only-blood</b></a> · <a href="https://nearbycoder.github.io/only-blood/">Play</a>
      <br><sub>Climb out of a simulated human body.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://blood-patch-six.tino-works.workers.dev/"><img src="media/showcase/blood-patch-six.webp" alt="Screenshot of blood-patch-six"></a>
      <br><a href="https://github.com/zhabinskiy/blood-patch-six"><b>blood-patch-six</b></a> · <a href="https://blood-patch-six.tino-works.workers.dev/">Play</a>
      <br><sub>Cable puzzle where every connection adds music.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://dapple.wlkr.si"><img src="media/showcase/dapple.webp" alt="Screenshot of dapple"></a>
      <br><a href="https://github.com/wlkr-si/dapple"><b>dapple</b></a> · <a href="https://dapple.wlkr.si">Try</a>
      <br><sub>Words in glass that you light, drop and smash.</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/cyriltovena/leech"><img src="media/showcase/leech.webp" alt="Screenshot of leech"></a>
      <br><a href="https://github.com/cyriltovena/leech"><b>leech</b></a> · <a href="https://leech-mac.vercel.app/">Site</a>
      <br><sub>Disk explorer that finds what eats your space.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/UrosNikolic/bloodql"><img src="media/showcase/bloodql.webp" alt="Screenshot of bloodql"></a>
      <br><a href="https://github.com/UrosNikolic/bloodql"><b>bloodql</b></a> · <a href="https://bloodql.com">Site</a>
      <br><sub>Database GUI with dashboards.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/rassul-red/napkin-canvas"><img src="media/showcase/napkin-canvas.webp" alt="Screenshot of napkin-canvas"></a>
      <br><a href="https://github.com/rassul-red/napkin-canvas"><b>napkin-canvas</b></a>
      <br><sub>Shows the screens your coding agent makes.</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/osfv/basalt"><img src="media/showcase/basalt.webp" alt="Screenshot of basalt"></a>
      <br><a href="https://github.com/osfv/basalt"><b>basalt</b></a> · <a href="https://basalt.tersalabs.com/">Site</a>
      <br><sub>Terrain engine that renders on the CPU.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://eridervishi.github.io/blood-benchmark-crows/"><img src="media/showcase/crows.webp" alt="Screenshot of blood-benchmark-crows"></a>
      <br><a href="https://github.com/eridervishi/blood-benchmark-crows"><b>blood-benchmark-crows</b></a> · <a href="https://eridervishi.github.io/blood-benchmark-crows/">Try</a>
      <br><sub>One bird flock in Blood, Rust and JavaScript.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/erkamyaman/blood-native"><img src="media/showcase/blood-native.webp" alt="Screenshot of blood-native"></a>
      <br><a href="https://github.com/erkamyaman/blood-native"><b>blood-native</b></a>
      <br><sub>Native iOS and Android apps with hot reload.</sub>
    </td>
  </tr>
</table>

<p align="right"><sub>Screenshots come from the projects and <a href="media/showcase/README.md">belong to their authors</a>.</sub></p>

<h3>What it looks like</h3>

A function lists the services it `needs`. A test can `provide` a replacement, here an in-memory file system. The sample comes from the [official README](https://github.com/anomalyco/blood#replace-a-service-in-a-test).

```rust
fn page_size() -> u64 needs { std.sys.Fs } {
    let text = std.sys.Fs.read_text("page_size.txt") ?? ""
    std.num.parse_u64(text.trim()) ?? 25
}

test "read the page size from a file" {
    provide { std.sys.MemFs } {
        std.sys.write_text("page_size.txt", "50\n")?
        assert page_size() == 50
    }
}
```

<h3>Where to go first</h3>

<table>
  <tr><th align="left">You want to</th><th align="left">Start with</th></tr>
  <tr><td>Try the language</td><td><a href="#quick-start">Quick start</a>, then <a href="#books-and-courses">Books and courses</a></td></tr>
  <tr><td>Decide whether it is worth your time</td><td><a href="#articles">Articles</a> and <a href="#benchmarks">Benchmarks</a></td></tr>
  <tr><td>Set up your editor</td><td><a href="#editor-support">Editor Support</a></td></tr>
  <tr><td>Let a coding agent write Blood</td><td><a href="#skills-and-servers-for-coding-agents">Skills and servers for coding agents</a></td></tr>
  <tr><td>Find a package</td><td><a href="#official-packages">Official packages</a>, <a href="#libraries">Libraries</a> and <a href="#package-directories">Package directories</a></td></tr>
  <tr><td>Move existing code</td><td><a href="#porting-and-interop">Porting and interop</a></td></tr>
  <tr><td>See what people build</td><td><a href="#applications">Applications</a> and <a href="#browser-games">Browser games</a></td></tr>
</table>

**Legend:** 🎖️ Official, from Anomaly. 🔥 More than 100 stars when added.

## Contents

<details>
<summary>Show all sections</summary>

- [Official](#official)
  - [Repository and documentation](#repository-and-documentation)
  - [Command-line tools](#command-line-tools)
  - [Official packages](#official-packages)
  - [Projects from Anomaly](#projects-from-anomaly)
- [Getting Started](#getting-started)
  - [Quick start](#quick-start)
  - [Installation](#installation)
- [Learning](#learning)
  - [Books and courses](#books-and-courses)
  - [Documentation and examples](#documentation-and-examples)
  - [Articles](#articles)
  - [News coverage](#news-coverage)
  - [Videos and podcasts](#videos-and-podcasts)
  - [Discussions](#discussions)
- [Editor Support](#editor-support)
- [Tooling](#tooling)
  - [Code quality and testing](#code-quality-and-testing)
  - [Build and release](#build-and-release)
  - [Porting and interop](#porting-and-interop)
  - [Skills and servers for coding agents](#skills-and-servers-for-coding-agents)
- [Ports and Platforms](#ports-and-platforms)
- [Libraries](#libraries)
  - [Web frameworks and APIs](#web-frameworks-and-apis)
  - [Authentication](#authentication)
  - [HTML and templates](#html-and-templates)
  - [Networking and messaging](#networking-and-messaging)
  - [Cloud and service SDKs](#cloud-and-service-sdks)
  - [Databases and storage](#databases-and-storage)
  - [AI and agent libraries](#ai-and-agent-libraries)
  - [Data formats and text](#data-formats-and-text)
  - [JavaScript packages built with Blood](#javascript-packages-built-with-blood)
  - [Command line and terminal UI](#command-line-and-terminal-ui)
  - [Native and mobile UI](#native-and-mobile-ui)
  - [Graphics and physics](#graphics-and-physics)
  - [Game engines](#game-engines)
  - [Runtime, services and observability](#runtime-services-and-observability)
- [Applications](#applications)
  - [Browsers and web automation](#browsers-and-web-automation)
  - [Model inference](#model-inference)
  - [Coding agents and agent tools](#coding-agents-and-agent-tools)
  - [Databases and data engines](#databases-and-data-engines)
  - [Servers and self-hosting](#servers-and-self-hosting)
  - [Search, files and text](#search-files-and-text)
  - [Git and code review](#git-and-code-review)
  - [Security and system tools](#security-and-system-tools)
  - [Documents and publishing](#documents-and-publishing)
  - [Terminals](#terminals)
  - [Launchers and desktop utilities](#launchers-and-desktop-utilities)
  - [Disk and file managers](#disk-and-file-managers)
  - [Productivity and communication](#productivity-and-communication)
  - [Screen recording and video](#screen-recording-and-video)
  - [3D, design and engineering](#3d-design-and-engineering)
  - [Audio and music](#audio-and-music)
  - [Science](#science)
- [Games](#games)
  - [Browser games](#browser-games)
  - [Game ports and tools](#game-ports-and-tools)
- [Languages and Systems](#languages-and-systems)
  - [Languages and compilers](#languages-and-compilers)
  - [Operating systems and emulators](#operating-systems-and-emulators)
- [Benchmarks](#benchmarks)
- [Directories and Community](#directories-and-community)
  - [Package directories](#package-directories)
  - [Project directories](#project-directories)
  - [Community](#community)

</details>

## Official

_Everything Anomaly publishes about the language. The compiler, standard library, packages and tools share one repository._

### Repository and documentation

- [anomalyco/blood](https://github.com/anomalyco/blood) 🎖️ - Compiler, standard library, packages and tools in one repository.
- [blood-lang.org](https://blood-lang.org/) 🎖️ - Website with code samples and benchmark charts.
- [Guide](https://github.com/anomalyco/blood/blob/HEAD/docs/guide/README.md) 🎖️ - Short reference cards on the language, ownership, effects, testing and more, also built into the `blood guide` command.
- [Traps](https://github.com/anomalyco/blood/blob/HEAD/docs/guide/traps.md) 🎖️ - Common mistakes and features the language does not have yet.
- [Examples](https://github.com/anomalyco/blood/blob/HEAD/examples/README.md) 🎖️ - Starter programs, C interop, structured concurrency and a streaming proxy.
- [Compiler workflow](https://github.com/anomalyco/blood/blob/HEAD/docs/compiler-workflow.md) 🎖️ - How incremental checks and the cache work.
- [Targets](https://github.com/anomalyco/blood/blob/HEAD/docs/targets.md) 🎖️ - Supported platforms, processors and WebAssembly targets.
- [Windows guide](https://github.com/anomalyco/blood/blob/HEAD/docs/windows-bootstrap.md) 🎖️ - Setup for the experimental Windows build.
- [Ownership specification](https://github.com/anomalyco/blood/blob/HEAD/docs/features/ownership-spec.md) 🎖️ - Rules the ownership checker is meant to enforce.
- [Security policy](https://github.com/anomalyco/blood/blob/HEAD/.github/SECURITY.md) 🎖️ - What the language protects against and what it doesn't.
- [Agent skill](https://github.com/anomalyco/blood/blob/HEAD/skills/blood/SKILL.md) 🎖️ - Instructions and examples for coding agents.
- [Releases](https://github.com/anomalyco/blood/releases) 🎖️ - Prebuilt compilers with checksums and upgrade notes.

### Command-line tools

- [bgrep](https://github.com/anomalyco/blood/tree/HEAD/apps/bgrep) 🎖️ - Recursive search with output compatible with ripgrep.
- [bfd](https://github.com/anomalyco/blood/tree/HEAD/apps/bfd) 🎖️ - File finder with the interface of fd.
- [bdu](https://github.com/anomalyco/blood/tree/HEAD/apps/bdu) 🎖️ - Disk usage analyzer.
- [bjq](https://github.com/anomalyco/blood/tree/HEAD/apps/bjq) 🎖️ - JSON processor in the style of jq.
- [bawk2](https://github.com/anomalyco/blood/tree/HEAD/apps/bawk2) 🎖️ - POSIX awk interpreter.
- [bbat](https://github.com/anomalyco/blood/tree/HEAD/apps/bbat) 🎖️ - Syntax-highlighting `cat` with Git change marks.
- [bdiff](https://github.com/anomalyco/blood/tree/HEAD/apps/bdiff) 🎖️ - Diff and patch tool.
- [bsqlite](https://github.com/anomalyco/blood/tree/HEAD/apps/bsqlite) 🎖️ - Runs SQL scripts on SQLite files.
- [bterm](https://github.com/anomalyco/blood/tree/HEAD/apps/bterm) 🎖️ - Terminal application built on the official UI library.
- [All apps](https://github.com/anomalyco/blood/blob/HEAD/apps/README.md) 🎖️ - Full index with a sorter, a hasher, a benchmark runner and more.

### Official packages

_Add one with `blood pkg add`, for example `blood pkg add csv`._

- [Package index](https://github.com/anomalyco/blood/blob/HEAD/pkg/README.md) 🎖️ - Every official package by topic, with the least tested ones marked.
- [ui](https://github.com/anomalyco/blood/tree/HEAD/pkg/ui) 🎖️ - Native windows drawn on the GPU for desktop, mobile and the web.
- [tui](https://github.com/anomalyco/blood/tree/HEAD/pkg/tui) 🎖️ - Full-screen and inline terminal apps.
- [http](https://github.com/anomalyco/blood/tree/HEAD/pkg/http) 🎖️ - HTTP/1.1 and HTTP/2 clients and servers with routing and WebSockets.
- [grpc](https://github.com/anomalyco/blood/tree/HEAD/pkg/grpc) 🎖️ - Clients and servers for gRPC.
- [sql](https://github.com/anomalyco/blood/tree/HEAD/pkg/sql) 🎖️ - One interface for SQLite and PostgreSQL.
- [bsqlite (package)](https://github.com/anomalyco/blood/tree/HEAD/pkg/bsqlite) 🎖️ - SQLite implementation without C code.
- [pg](https://github.com/anomalyco/blood/tree/HEAD/pkg/pg) 🎖️ - PostgreSQL client.
- [mcp](https://github.com/anomalyco/blood/tree/HEAD/pkg/mcp) 🎖️ - Model Context Protocol server, early.
- [regex](https://github.com/anomalyco/blood/tree/HEAD/pkg/regex) 🎖️ - Regular expressions.
- [verify](https://github.com/anomalyco/blood/tree/HEAD/pkg/verify) 🎖️ - Property tests, model checking and simulation.

### Projects from Anomaly

- [Bloodshot](https://github.com/anomalyco/bloodshot) 🎖️ 🔥 - Film studio in code with 3D, motion graphics, editing and sound.
- [Psychoscript](https://github.com/anomalyco/psychoscript) 🎖️ 🔥 - Confined JavaScript interpreter for programs that call tools. ([Site](https://psychoscript.com))
- [Thorn](https://github.com/anomalyco/thorn) 🎖️ 🔥 - Package manager for command-line tools with recipes in JavaScript.
- [Thermite](https://github.com/anomalyco/thermite) 🎖️ - Infrastructure as code for agents.
- [bpack](https://github.com/anomalyco/bpack) 🎖️ - Builds Linux container images from Dockerfiles without Docker.
- [Casket](https://github.com/anomalyco/casket) 🎖️ - Runs a build in a fresh isolated workspace, prototype.
- [Blood Watch](https://github.com/anomalyco/blood-watch) 🎖️ - Counts public repositories and lines of code on GitHub. ([Site](https://blood-watch.kit-langton.workers.dev))
- [tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) 🎖️ - Tree-sitter grammar.
- [blood-web](https://github.com/anomalyco/blood-web) 🎖️ 🔥 - Web framework for static sites, server rendering and WebAssembly islands, experimental.
- [blood-discord-bot](https://github.com/anomalyco/blood-discord-bot) 🎖️ - MCP server that lets agents read and manage Discord servers, with three permission tiers.
- [Switchblade](https://github.com/anomalyco/switchblade) 🎖️ 🔥 - Keyboard launcher for macOS, Windows and Linux with file search and clipboard history. ([Site](https://anoma.ly/switchblade/))

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Getting Started

### Quick start

You need Clang 16 or newer on Linux, or Xcode Command Line Tools on macOS. Read the script before you run it.

```sh
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh
sh install.sh
export PATH="$HOME/.blood/bin:$PATH"

blood new hello && cd hello
blood test
blood run
```

Run `blood guide` for a one-screen introduction and `blood update` for the latest release.

### Installation

- [hemo (NovusEdge)](https://github.com/NovusEdge/hemo) - Terminal installer for the toolchain, written in Blood.
- [mise-blood](https://github.com/barelyhuman/mise-blood) - Plugin for the mise version manager that checks each download against the release checksums.
- [asdf-blood](https://github.com/eratio08/asdf-blood) - Plugin for the asdf version manager.
- [blood-nix (grisetio)](https://github.com/grisetio/blood-nix) - Nix packages, modules and templates with an offline builder for projects.
- [blood-nix (polyvariant)](https://github.com/polyvariant/blood-nix) - Nix packaging for applications together with their dependencies.
- [blood.nix](https://github.com/sakompella/blood.nix) - Nix packages for the compiler and a `buildBloodPackage` builder.
- [setup-blood](https://github.com/acifani/setup-blood) - GitHub Action that installs a pinned compiler version.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Learning

### Books and courses

- [The Blood Book](https://blood-lang-book.netlify.app/) - Covers the language from the first line to model checking, with examples that run in the browser.
- [bloodlings (mcncl)](https://github.com/mcncl/bloodlings) - Small broken programs to fix, online or on your machine, modeled on Ziglings and Rustlings. ([Site](https://bloodlings.dev))
- [bloodlings (matsilva)](https://github.com/matsilva/bloodlings) - Course of 117 exercises in 24 modules with a watch-mode runner.
- [learn-blood](https://github.com/quiet-ghost/learn-blood) - Course of 114 exercises in 30 topics that checks each file when you save it.
- [bloodbath](https://github.com/akshat-OwO/bloodbath) - Rustlings-style exercises checked by the compiler.
- [blood-by-example](https://github.com/Auhely/blood-by-example) - Forty runnable lessons with tests and challenges in English and Spanish.
- [tour-of-blood](https://github.com/fkdosilovic/tour-of-blood) - Online book that teaches the language by building a word counter, an HTTP checker and a small REST API.
- [bloodletter](https://github.com/aewing/bloodletter) - Lessons with an AI tutor whose answers are checked by the compiler, early work in progress.
- [blood-lang-skill](https://github.com/willbohn/blood-lang-skill) - Field guide with ten reproducible compiler errors and their repairs, also usable as an agent skill.
- [blood-seekho](https://github.com/TheAakashSingh/blood-seekho) - Fifteen lessons in Hindi with tested code and JavaScript comparisons. ([Site](https://blood-seekho.vercel.app))
- [Blood-Learn](https://github.com/hackpatato/Blood-Learn) - Language guides and four example projects in English and Turkish, partly written with AI. ([Site](https://hackpatato.github.io/Blood-Learn/en))

### Documentation and examples

- [blood-docs](https://github.com/dbettin/blood-docs) - Unofficial documentation with a standard library reference and 198 compiled examples.
- [blood-samples](https://github.com/closetheloop-dev/blood-samples) - Six small programs written three times, in TypeScript, Blood and Rust.
- [blood-lab](https://github.com/PaulFWatts/blood-lab) - Numbered standalone experiments, one package per topic.
- [blood-verify-patterns](https://github.com/santiberis/blood-verify-patterns) - Five state machines checked with the `verify` model checker, each with a deliberate bug it must catch.
- [first-blood](https://github.com/southpolesteve/first-blood) - Minimal example of a WebAssembly module running on Cloudflare Workers.
- [everyday-scripts-for-beginners](https://github.com/drunk-kraken/everyday-scripts-for-beginners?utm_source=govard108-awesome-blood&utm_medium=awesome-list&utm_campaign=blood-ene&utm_content=sub-01) - Beginner script templates for everyday tasks such as renaming photos, organizing downloads and counting words, checked with Blood 0.0.28.

### Articles

- [A deep dive into the Blood programming language](https://flaviocopes.com/blood/) - Memory safety without lifetimes, typed effects, verification and limits, by Flavio Copes.
- [A first hands-on look](https://www.bitdoze.com/blood-programming-language/) - Version 0.0.22 installed on Ubuntu, with tests, UI apps, WebAssembly and a race against ripgrep.
- [Six AI models, benchmarks and games](https://news.sulat.com/2026/12/23/blood-compiler/) - What six models managed to write in the language, including a B-tree port compared with Rust.
- [A Language For Nobody](https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/) - Armin Ronacher on languages that agents grow for themselves.
- [Does your coding agent need its own programming language?](https://ziverge.com/blog/does-your-coding-agent-need-its-own-programming-language/) - Whether the choice of language still matters when agents make rewriting cheap.
- [Blood against Goose and Rattle](https://dev.to/alexmikhalev/blood-against-goose-and-rattle-a-rust-speed-port-with-runtime-contracts-and-no-proofs-1g13) - One Rust program ported and compared with two verified languages.
- [Deep dive: memory, effects and AI agents](https://essamamdani.com/blog/blood-programming-language-deep-dive-2026) - Compilation from a code store, ownership, effects and trade-offs.
- [bgrep compared with Kizu (Japanese)](https://zenn.dev/soyukke/articles/blood-lang-bgrep-vs-kizu-kgrep) - Design and measurements next to the author's own language.

### News coverage

- [Anomaly opens Blood's compiler](https://runtimewire.com/article/anomaly-blood-compiler-public-release) - Short report on the first public release.
- [Blood 0.0.19: what it does, and the limits](https://techmeasured.com/repos/anomaly-blood-language-0-0-19-compiler-source-pre-alpha-what-it-does-limits) - Overview that separates Anomaly's claims from checked facts.
- [Blood ships its first program, bgrep](https://news.sulat.com/2026/12/11/blood-language/) - Test of bgrep and ripgrep on the Linux source tree.
- [Blood from the creators of OpenCode (Russian)](https://devfeed.tech/articles/blood-opencode-196587) - Overview of the language in Russian.

### Videos and podcasts

- [Why AI makes new programming languages possible again](https://ratcast.fm/episodes/kit-langton) - Podcast with Kit Langton, the language's creator, recorded before the release.
- [Seven takeaways from the Kit Langton interview](https://news.sulat.com/2026/12/24/kit-langton-blood-interview/) - Summary of a conversation with Joel Hooks.
- [Blood tested: 13x faster, or a tie?](https://www.youtube.com/watch?v=cGYjkdwOkx4) - Video review with benchmarks by Eigen Panda.
- [Blood language first look](https://www.youtube.com/watch?v=kSsBdt8bqr8) - Video introduction by WEBdoze.

### Discussions

- [Hacker News: The Blood programming language](https://news.ycombinator.com/item?id=51013015) - Launch thread with more than 300 comments.
- [Hacker News: Blood, a memory-safe systems language](https://news.ycombinator.com/item?id=50883381) - Earlier thread, from before the source was public.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Editor Support

_The official repository has [setup guides](https://github.com/anomalyco/blood/blob/HEAD/editors/README.md) for VS Code, Zed, Neovim and Sublime Text, and `blood lsp` is the official language server. The projects below are unofficial._

- [blood-analyzer](https://github.com/sharifhsn/blood-analyzer) - Compiler-backed language server for VS Code and Zed that shows ownership and borrowing on hover. ([Site](https://marketplace.visualstudio.com/items?itemName=sharifhsn.blood-analyzer))
- [blood-lsp](https://github.com/conikeec/blood-lsp) - Language server that extends the built-in `blood lsp`, with VS Code and Zed extensions.
- [blud](https://github.com/2na3k/blud) - Standalone language server with VS Code, Zed and Neovim integrations.
- [blood-vscode](https://github.com/sankalpmukim/blood-vscode) - VS Code extension that joins the official grammar with the official language server.
- [bloodier](https://github.com/onurceri/bloodier) - Formatter, Test Explorer and language support for VS Code.
- [blood-syntax](https://github.com/jaypatel1227/blood-syntax) - Syntax highlighting for VS Code and Cursor.
- [blood-zed](https://github.com/WillCraig/blood-zed) - Zed extension with highlighting, language server, tasks and runnable tests.
- [zed-blood](https://github.com/gerardlesan/zed-blood) - Zed extension built on the official tree-sitter grammar.
- [blood.nvim](https://github.com/shime/blood.nvim) - Neovim highlighting through the built-in tree-sitter support.
- [ij-blood](https://github.com/jonnyzzz/ij-blood) - Plugin for IntelliJ IDEA, Android Studio and other JetBrains IDEs.
- [idea-blood](https://github.com/mhartington/idea-blood) - Another plugin for JetBrains IDEs.
- [blood.el](https://github.com/paralin/blood.el) - Emacs major mode that runs tests at the cursor and jumps to compiler errors.
- [blood-ts-mode](https://github.com/GodJeam/blood-ts-mode) - Emacs tree-sitter mode with Eglot integration.
- [monaco-blood](https://github.com/aewing/monaco-blood) - Language support for the Monaco editor.
- [highlightjs-blood](https://github.com/blood-school/highlightjs-blood) - Highlight.js grammar for web pages. ([Site](https://blood.school/))
- [blood-quicklook](https://github.com/welshofer/blood-quicklook) - Highlighted Quick Look previews of source files on macOS.
- [blood-mono](https://github.com/robinbraemer/blood-mono) - Font that highlights code by itself, without JavaScript. ([Site](https://robinbraemer.github.io/blood-mono/))
- [Blood-Ide](https://github.com/anartz/Blood-Ide) - Fleam, a desktop editor that checks, tests, runs and debugs projects, written in Blood.
- [blood-textmate](https://github.com/anomalyco/blood-textmate) 🎖️ - TextMate grammar for VS Code and compatible highlighters.
- [blood-theme](https://github.com/orls0xF/blood-theme) - Color themes for editors, terminals and coding agents, unofficial.
- [vscode-blood](https://github.com/LegacyCodeHQ/vscode-blood) - VS Code extension with a standalone language server, quick fixes, Test Explorer and debugging.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Tooling

_The `blood` command already checks, lints, tests, benchmarks and profiles code. These projects fill the gaps._

### Code quality and testing

- [bandage](https://github.com/anveld-dev/bandage) - Finds dead code, unused dependencies, import cycles and repeated code.
- [bloodfmt](https://github.com/devalade/bloodfmt) - Source formatter.
- [blood-fmt](https://github.com/malaow3/blood-fmt) - Conservative formatter that editors can call on save, since the official toolchain has none yet.
- [bloodwork (gothammm)](https://github.com/gothammm/bloodwork) - Line coverage for tests.
- [blood-cov](https://github.com/jah2488/blood-cov) - Coverage of functions and branches that tests and programs never reached.
- [pathogen](https://github.com/drj613/pathogen) - Mutation testing that plants small bugs and checks that your tests fail.
- [blood-scanner](https://github.com/hashgraph-online/blood-scanner) - Security scanner for secrets and risky dependencies, with a GitHub Action.
- [reylo-blood](https://github.com/RockITFuel/reylo-blood) - Checks SQL queries in code against real PostgreSQL schemas and migrations.
- [dialysis](https://github.com/andcross-studio/dialysis) - Architecture rules that explain why each one matters, early.
- [blood-spec-conformance](https://github.com/Folch/blood-spec-conformance) - Runs the official ownership specification against the checker and publishes the result per release.
- [blood-testcontainers](https://github.com/jamesward/blood-testcontainers) - Starts Docker containers for tests and removes them afterwards.
- [blood-repl](https://github.com/MoviaQ/blood-repl) - Interactive prompt that evaluates code without a project.
- [hematoma](https://github.com/AhmetSIRIM/hematoma) - Finds memory leaks in Android heap dumps and prints reports like LeakCanary.
- [coagula](https://github.com/Siyfion/coagula) - API workbench for desktop, terminal, CLI and MCP with diffs and load tests. ([Site](https://coagula.dev))
- [bloodtest](https://github.com/steveyackey/bloodtest) - Runs only the tests a change can reach, in six languages.
- [blood-repl (sigmaSd)](https://github.com/sigmaSd/blood-repl) - Interactive prompt for the terminal and the browser, with undo and completion. ([Site](https://blood-repl.sigmasd.workers.dev))
- [biopsy (AhmetSIRIM)](https://github.com/AhmetSIRIM/biopsy) - Inspects Android APK files and reports what changed between two builds, without Java.
- [blood-in-the-browser](https://github.com/blood-school/blood-in-the-browser) - Checks and tests programs in a web page with the official compiler built as WebAssembly. ([Site](https://blood.school/try/))
- [blood-bdd](https://github.com/donvargax/blood-bdd) - Turns Gherkin feature files into ordinary tests, run in process and against the built program.
- [coag](https://github.com/elcoosp/coag) - Property-testing and fuzzing campaigns with a persistent corpus, parallel runs and replayable failures.
- [blood-fallow](https://github.com/fallow-rs/blood-fallow) - Reports unused code, duplication, namespace cycles and complex functions, pre-alpha.
- [bloodtest (Thimorrow)](https://github.com/Thimorrow/bloodtest) - JavaScript and TypeScript test runner built on JavaScriptCore, experimental.
- [limulus](https://github.com/hemocyte/limulus) - Port of ShellCheck that finds mistakes in shell scripts, usable as a program or a library.
- [Bloodforge](https://github.com/luciaans/Bloodforge) - HTTP/1.1 load tester for Windows with a live dashboard, history and pass or fail budgets for CI.
- [Breakbeat](https://github.com/butshouldwe/breakbeat) - Turns failing runs from the `verify` package into a web page that replays each step. ([Site](https://butshouldwe.com/breakbeat/))

### Build and release

- [rules_blood](https://github.com/agluszak/rules_blood) - Bazel 9 rules.
- [BloodyRelease](https://github.com/six-tech/BloodyRelease) - Publishes packages from CI through a release pull request, ported from release-plz. ([Site](https://six-tech.github.io/BloodyRelease/))
- [transfusion (cyriltovena)](https://github.com/cyriltovena/transfusion) - In-app updates for macOS apps through Homebrew and Sparkle.
- [BloodKit](https://github.com/z99wE/BloodKit) - Packages code as WebAssembly modules for npm and checks each release, with a GitHub Action.
- [BloodSugar](https://github.com/z99wE/BloodSugar) - Cross-builds releases from one Git tag and publishes them to npm, Homebrew, Scoop and checked installers.

### Porting and interop

- [blood-anything (vincentkoc)](https://github.com/vincentkoc/blood-anything) - Translates functions from Python, JavaScript, TypeScript, Ruby, Go and Rust, then compares both versions on the same inputs.
- [blood-anything (QromaDigital)](https://github.com/QromaDigital/blood-anything) - Ports code from a dozen languages piece by piece and checks each piece against the original.
- [blood-anything (0xCydral)](https://github.com/0xCydral/blood-anything) - Agent workflow for writing or porting one function and checking it on known answers and fresh inputs.
- [paint2blood](https://github.com/haalp/paint2blood) - Ports Python, Go, TypeScript and Rust functions with checks and benchmarks against the original. ([Site](https://paint2blood.dev))
- [blood-bindgen](https://github.com/DiegoCraft26/blood-bindgen) - Generates bindings from a C header and verifies them against C.
- [bopenapi](https://github.com/fahrradflucht/bopenapi) - Generates typed HTTP clients from OpenAPI 3.0 and 3.1 documents.
- [blood-ts-mapper](https://github.com/RockITFuel/blood-ts-mapper) - Imports API types straight into TypeScript without generated code.
- [transfusion (AfkaraLP)](https://github.com/AfkaraLP/transfusion) - Independent interpreter and compiler in Rust, written before the official source was public and pinned to version 0.0.2.
- [blood-anything (agnogad)](https://github.com/agnogad/blood-anything) - Replays recorded inputs against a port and shows where it differs from the original.
- [blood-anything (nazeeh111)](https://github.com/nazeeh111/blood-anything) - Translates code from seven languages without an AI account and checks the port against the original.
- [PyBlood](https://github.com/kkollsga/pyblood) - Builds, binds and packages libraries for Python, with typed bindings and wheels, pre-alpha.
- [winui.blood](https://github.com/shanselman/winui.blood) - Samples and reusable code for WinUI 3, WinRT, COM and Win32 apps on Windows.
- [bloodpact](https://github.com/MylesBorins/bloodpact) - Node-API bindings and a CLI for building, testing and publishing native Node.js extensions.
- [Bloodline (mjrusso)](https://github.com/mjrusso/bloodline) - Compiles and runs programs from Elixir in separate processes, with a terminal emulator.

### Skills and servers for coding agents

- [blood-mcp (AndreaGriffiths11)](https://github.com/AndreaGriffiths11/blood-mcp) - MCP server that gives agents compiler diagnostics, signatures, the language guide and test results.
- [blood-skills](https://github.com/build-on-blood/blood-skills) - Skills for writing, gating and verifying projects, with a list of known pitfalls.
- [blood-factory](https://github.com/build-on-blood/blood-factory) - Turns declarative specs into compiled, tested and reproducible tools.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Ports and Platforms

_Places the language runs beyond desktop and server programs._

- [blood-esp32](https://github.com/cardotrejos/blood-esp32) - Compiler fork with a freestanding target for the ESP32-S3 microcontroller.
- [blood-wasm](https://github.com/build-on-blood/blood-wasm) - WebAssembly starter templates and measurements of what each target supports.
- [artery (matthewp)](https://github.com/matthewp/artery) - Cloudflare Workers where routes are service operations. ([Site](https://artery.blood.gives/))
- [playdate-blood](https://github.com/kubukoz/playdate-blood) - Library with the full Playdate C API and an example game.
- [gdblood](https://github.com/Den1zzDev/gdblood) - Proof-of-concept GDExtension bindings for Godot. ([Site](https://git.cafe/den1zz/gdblood))
- [blood-kernels](https://github.com/atbender/blood-kernels) - Generates PTX and launches NVIDIA GPU kernels.
- [blood-metal](https://github.com/0xZKnw/blood-metal) - Apple Metal compute bindings, also usable from C, Python and Rust.
- [aorta](https://github.com/zombodb/aorta) - Framework for PostgreSQL extensions with functions, types and hooks.
- [blood-golem](https://github.com/golemcloud/blood-golem) - Durable actors for Golem that survive crashes and restarts.
- [blood-sdk](https://github.com/dagger/blood-sdk) - SDK for writing and calling Dagger modules.
- [blood-esp](https://github.com/nskier/blood-esp) - Bare-metal toolchain, hardware library and TCP/IP stack for the ESP32-C6 microcontroller.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Libraries

_Community packages. Look at the <a href="#official-packages">official ones</a> first: they cover many common needs._

### Web frameworks and APIs

- [hyper-blood](https://github.com/tunnckoCoreHQ/hyper-blood) - Framework that derives the server, OpenAPI, MCP tools, a CLI and typed clients from one API definition. ([Site](https://hyper-blood.wgw.lol))
- [artery (DavideCarvalho)](https://github.com/DavideCarvalho/artery) - Full-stack framework with an ORM, React, Vue or Svelte pages, jobs, cron and sessions. ([Site](https://davidecarvalho.github.io/artery/))
- [djugular](https://github.com/joshuadavidthomas/djugular) - Batteries-included framework in the spirit of Django.
- [blastro](https://github.com/phall1/blastro) - Pages as typed functions with interactive islands in WebAssembly. ([Site](https://blood.institute))
- [dreyri](https://github.com/aoprisan/dreyri) - Live web apps in the Elm style that run on the server, experimental.
- [plasma](https://github.com/plasmaframework/plasma) - Pre-alpha framework inspired by Remix, with a seven-lesson tutorial.
- [bloodyapi](https://github.com/onurceri/bloodyapi) - API framework where a function's signature is the contract. ([Site](https://onurceri.github.io/bloodyapi/))
- [fasttp](https://github.com/PhrolovaMoe/fasttp) - HTTPS server and small framework, experimental.
- [blood-rpc](https://github.com/kulterryan/blood-rpc) - Typed RPC with validation and OpenAPI, without generated code.
- [connect-blood](https://github.com/j4mesim/connect-blood) - Connect RPC clients and servers from Protobuf schemas.
- [graphql-blood](https://github.com/bl42/graphql-blood) - GraphQL server that runs the same operation in a test or over HTTP, experimental.
- [blood-inertia](https://github.com/logres-io/blood-inertia) - Inertia adapter for the official `http` package.
- [vein (psnwd)](https://github.com/psnwd/vein) - HTTP framework with typed inputs, middleware, sessions, WebSockets and HTTP/2.
- [Kardio](https://github.com/dzmitrys-dev/kardio) - Pre-alpha web framework with an HTTP server, app scaffolding, code generators and contract checks that suggest patches.
- [blust](https://github.com/amragaey/blust) - Small web framework with an API modeled on Express. ([Site](https://blust.dev))
- [Youngblood](https://github.com/withyoungblood/youngblood) - Full-stack framework that generates web pages, a JSON API, MCP tools and native apps.
- [Scarlit](https://github.com/RazanTandan/scarlit) - Turns a short source file into an interactive data app, inspired by Streamlit.
- [Platelix](https://github.com/kiranvm143/platelix) - Experimental UI framework for WebAssembly apps with components, forms, pages and offline support. ([Site](https://kiranvm143.github.io/platelix/))
- [pulse (simonepelosi)](https://github.com/simonepelosi/pulse) - HTTP web framework with typed errors, dependency injection, in-memory testing and optional OpenAPI documents. ([Site](https://simonepelosi.github.io/pulse/))
- [VeinJs](https://github.com/tsiresymila1/vein) - Full-stack framework with JSX, server actions and client components in WebAssembly, pre-alpha. ([Site](https://veinjs.vercel.app))

### Authentication

- [blood-oath (baronunread)](https://github.com/baronunread/blood-oath) - Accounts and sign-in in the spirit of Better Auth. ([Site](https://blood-oath.dev))
- [blood-authkit](https://github.com/amandamartin-dev/blood-authkit) - Hosted sign-in and sessions through WorkOS AuthKit.
- [blood-oauth](https://github.com/ericfode/blood-oauth) - OAuth 2.1 authorization server.
- [blood-passkey](https://github.com/ericfode/blood-passkey) - Passkey sign-in through WebAuthn.
- [blood-jwt](https://github.com/jamesward/blood-jwt) - JSON Web Tokens, key sets and remote key rotation.
- [cedar-blood](https://github.com/driftwright/cedar-blood) - Cedar policy parser, evaluator, schema validator and analyzer with a CLI and WebAssembly build.

### HTML and templates

- [blood-html](https://github.com/jamesward/blood-html) - Reads HTML like a browser and checks templates at compile time.
- [bsoup](https://github.com/dallas-ng/bsoup) - Beautiful Soup port that parses, searches and edits broken HTML and XML. ([Site](https://bsoup.dallasng.me/))
- [html-sanitizer.blood](https://github.com/distortriver/html-sanitizer.blood) - Cleans untrusted HTML against an allowlist to prevent script injection.
- [blood-html-template](https://github.com/grierj/blood-html-template) - Context-aware templates modeled on Go's `html/template`.
- [btmpl](https://github.com/Markgatcha/btmpl) - Jinja2-compatible templates as a library and a CLI.
- [daywalker](https://github.com/knorthfield/daywalker) - HTML template language with components and typed properties.
- [bleedability](https://github.com/v2nt/bleedability) - Extracts the main article from an HTML page as Markdown, text, HTML or JSON, ported from Mozilla Readability.

### Networking and messaging

- [blood-tls](https://github.com/0xMassi/blood-tls) - TLS 1.2, TLS 1.3 and HTTP/2 client written from scratch, unaudited.
- [blood-rtc](https://github.com/CapacityLove/blood-rtc) - WebRTC with data channels, an SFU and LiveKit signaling, unaudited.
- [blood-fetch](https://github.com/jamesward/blood-fetch) - Fetches untrusted URLs with SSRF checks and limits on size and time.
- [blood-feed](https://github.com/jamesward/blood-feed) - Reads RSS and Atom feeds into plain-text items.
- [mqtt.blood](https://github.com/infinitytmbots/mqtt.blood) - MQTT client. ([Site](https://mqtt.bloodpkgs.org/))
- [amqp.blood](https://github.com/infinitytmbots/amqp.blood) - RabbitMQ client. ([Site](https://amqp.bloodpkgs.org/))
- [blood-ssh](https://github.com/msalexms/blood-ssh) - SSH 2 client with terminals, commands, tunnels and jump hosts.
- [blood-sftp](https://github.com/msalexms/blood-sftp) - SFTP version 3 client and server over any connection.
- [btorrent](https://github.com/nexxeln/btorrent) - BitTorrent library that follows the design and tests of libtorrent.
- [capnp-blood](https://github.com/Hebilicious/capnp-blood) - Cap'n Proto messages and RPC without dependencies.
- [blood-snmp](https://github.com/wmclendon/blood-snmp) - Read-only SNMP client library with a small walk and get CLI.
- [blood-osc](https://github.com/TahvoDev/blood-osc) - Open Sound Control messages.
- [bloodrdp](https://github.com/orkuhh/bloodrdp) - Remote Desktop Protocol client library.
- [blood-inet](https://github.com/adonm/blood-inet) - Parsing and subnet math for IPv4 and IPv6 ranges.
- [blood-mail (simciudev)](https://github.com/simciudev/blood-mail) - Sends email through SMTP or the APIs of 15 providers, with an in-memory outbox for tests.
- [serial.blood](https://github.com/Wobi848/serial.blood) - Opens, configures, reads and lists serial ports on Linux without C code, pre-alpha.
- [blood-diameter](https://github.com/hyavari/blood-diameter) - Decodes, encodes and builds Diameter (RFC 6733) messages, with a C library, pre-alpha.

### Cloud and service SDKs

- [blood-aws (guizmaii-opensource)](https://github.com/guizmaii-opensource/blood-aws) - Client for every AWS service, generated from Smithy models on the AWS Common Runtime. ([Site](https://guizmaii-opensource.github.io/blood-aws/))
- [blood-aws (hsyntax)](https://github.com/hsyntax/blood-aws) - AWS SDK with libcurl, native and offline backends.
- [blood-aws (adonm)](https://github.com/adonm/blood-aws) - AWS request signing and S3 helpers without I/O of their own.
- [blood-objstore](https://github.com/seiflotfy/blood-objstore) - One interface with compare-and-swap for S3, Google Cloud Storage, Azure, R2, files and memory.
- [vessel (cabrinha)](https://github.com/cabrinha/vessel) - Kubernetes client.
- [s2-sdk-blood](https://github.com/s2-streamstore/s2-sdk-blood) - SDK for the S2 durable streams service. ([Site](https://s2.dev))
- [restate-sdk-blood](https://github.com/MohamedBassem/restate-sdk-blood) - Services, virtual objects and workflows for Restate.
- [sentry-blood](https://github.com/rahulchhabria/sentry-blood) - Error reporting to Sentry.
- [datadog-api-blood](https://github.com/jimmystridh/datadog-api-blood) - Datadog API client.
- [discord.blood](https://github.com/infinitytmbots/discord.blood) - Discord bot library with typed slash commands, sharding and offline tests. ([Site](https://discord.bloodpkgs.org/))
- [bloodycord](https://github.com/fishyrene/bloodycord) - Discord package where a function's name and parameters become the slash command.
- [telegram-bot.blood](https://github.com/distortriver/telegram-bot.blood) - All methods and types of the Telegram Bot API, with long polling and webhooks.
- [hemogram (AmanoTeam)](https://github.com/AmanoTeam/hemogram) - Telegram client library on MTProto, modeled on grammers, experimental.
- [inboxjot-blood](https://github.com/inboxjot/inboxjot-blood) - Official SDK of the Inboxjot email API. ([Site](https://inboxjot.com/docs))
- [Bloodcord](https://github.com/Logan9312/Bloodcord) - Discord library with typed slash commands, components and voice, early.
- [bloodgram](https://github.com/BlindMaster24/bloodgram) - Telegram Bot API framework modeled on aiogram, with a dispatcher, middleware and stored conversation state.
- [blood-solana](https://github.com/emberet/blood-solana) - Reads Solana accounts and trades and builds unsigned transactions, experimental and unaudited.
- [bloodmt](https://github.com/BlindMaster24/bloodmt) - Telegram MTProto client library with TCP and WebSocket transports, encrypted sessions and update handling.

### Databases and storage

- [spatter](https://github.com/rvcas/spatter) - Typed SQL query builder in the style of Drizzle. ([Site](https://spatter.rvcas.dev))
- [normie](https://github.com/fishyrene/normie) - ORM with typed relations and generated migrations.
- [clot (elcoosp)](https://github.com/elcoosp/clot) - ORM that starts from structs, for SQLite and PostgreSQL.
- [bloodborm](https://github.com/pabloprx/bloodborm) - SQLite migrations derived from changes to a struct, experimental.
- [mongo.blood](https://github.com/infinitytmbots/mongo.blood) - MongoDB driver with a connection pool that decodes into structs. ([Site](https://mongo.bloodpkgs.org/))
- [blood-mongo](https://github.com/tedin7/blood-mongo) - MongoDB client and BSON without C code.
- [bson.blood](https://github.com/infinitytmbots/bson.blood) - BSON and MongoDB Extended JSON. ([Site](https://bson.bloodpkgs.org/))
- [slaughterhouse](https://github.com/oorestisime/slaughterhouse) - ClickHouse client library and terminal client.
- [blood-etcd](https://github.com/wythe-ve/blood-etcd) - Client for etcd v3 with mutual TLS, transactions and an in-memory test backend.
- [blood-pgkit](https://github.com/ericfode/blood-pgkit) - PostgreSQL helpers for typed tables, schema checks and throwaway test databases.
- [hemo (syamilAbdillah)](https://github.com/syamilAbdillah/hemo) - Event-sourced aggregates and policies on FoundationDB.
- [czernina](https://github.com/immannino/czernina) - DuckDB adapter for the official `sql` package with typed rows, transactions and migrations.
- [linq](https://github.com/dzmitrys-dev/linq-blood-lang) - Pre-alpha query library with C# LINQ-style operators over lists and streams, and a typed SQL builder for SQLite and PostgreSQL.
- [Bloody Duck](https://github.com/crazy-treyn/bloody-duck) - Embeds DuckDB in native programs or the browser, with Arrow support, experimental.
- [blood-spark](https://github.com/com-vitthalmirji/blood-spark) - Apache Spark client that speaks Spark Connect over gRPC, with a command-line tool. ([Site](https://blood-spark.dev))
- [blood-mssql](https://github.com/culpritsql/blood-mssql) - SQL Server driver with parameterized queries, transactions and bulk copy over TDS 8.0.

### AI and agent libraries

- [type-o](https://github.com/oorestisime/type-o) - Library for calling language models in the style of the AI SDK.
- [dracula](https://github.com/danieljvdm/dracula) - Agents with typed tools and approval gates that resume from SQLite.
- [agent-fx-blood](https://github.com/jimmystridh/agent-fx-blood) - Library and server for agents with restartable workflows, MCP, Gemini, Claude and OpenAI.
- [bloodgraph](https://github.com/oieduardorabelo/bloodgraph) - Durable workflow graphs inspired by LangGraph.
- [BAdk](https://github.com/six-tech/BAdk) - Port of `adk-rust` as 51 packages for building agents. ([Site](https://six-tech.github.io/BAdk/))
- [blood-mcp (jamesward)](https://github.com/jamesward/blood-mcp) - MCP server and client library over stdio and HTTP.
- [mcp-blood-sdk](https://github.com/reality-tunnel/mcp-blood-sdk) - MCP SDK for the 2026-07-28 protocol revision.
- [acp-blood](https://github.com/phil65/acp-blood) - Agent Client Protocol types, clients, agents and proxies, experimental.
- [openai-blood](https://github.com/Varethic/openai-blood) - SDK for OpenAI-compatible APIs.
- [openrouter-blood-sdk](https://github.com/oieduardorabelo/openrouter-blood-sdk) - SDK for OpenRouter with chat, streaming, embeddings and media.
- [claude-agents-sdk-blood](https://github.com/jimmystridh/claude-agents-sdk-blood) - SDK for Claude Code agents, ported from the Python version.
- [codex-sdk-blood](https://github.com/jimmystridh/codex-sdk-blood) - SDK for the OpenAI Codex app server.
- [macml-blood](https://github.com/pottekkat/macml-blood) - Apple's on-device vision, speech, translation and language models on macOS.
- [bpe](https://github.com/superintelligenceco/bpe) - Tiktoken-compatible tokenizer.
- [bigatoken](https://github.com/bhavnicksm/bigatoken) - Byte-level BPE tokenizer, ported from GigaToken.
- [btok](https://github.com/Markgatcha/btok) - Tokenizer library and CLI compatible with Hugging Face files and GGUF vocabularies.
- [hnsw](https://github.com/superintelligenceco/hnsw) - Approximate nearest-neighbor index for embeddings.
- [BML](https://github.com/mozayed007/BML) - Machine learning, dataframes, statistics and deep learning with optional CUDA.
- [blood-cages](https://github.com/build-on-blood/blood-cages) - Input, spending, rate and tool-call checks as C libraries that have no system access.
- [marrow (codepawl)](https://github.com/codepawl/marrow) - Tensors, autograd, neural networks and tokenizers with a PyTorch-like API and `.pt2` loading.
- [hemera](https://github.com/aahmed-se/hemera) - Tensor and autograd engine with a Python API and optional GPU backends.
- [BloodSpark](https://github.com/gl00mt1t4n/bloodspark) - Tensors, autograd and neural networks with arena memory and AVX2 kernels.
- [blood-instructor](https://github.com/Zul-Qarnain/blood-instructor) - Structured extraction library that validates LLM JSON replies against a schema and retries with the exact validation errors.
- [trabecule](https://github.com/elcoosp/trabecule) - Approximate nearest-neighbour index with HNSW, IVF, product quantization and filtered search.
- [blood-mcp (ZeroSkere)](https://github.com/ZeroSkere/blood-mcp) - MCP client, policy router and test harness on top of the official `mcp` package.

### Data formats and text

- [jsonschema-blood](https://github.com/Hebilicious/jsonschema-blood) - JSON Schema validator for Draft 2020-12. ([Site](https://jsonschema-blood.hebilicious.workers.dev/))
- [bjsonpath](https://github.com/vedantdadhich21/bjsonpath) - JSONPath queries by RFC 9535.
- [blutwurst](https://github.com/fnumatic/blutwurst) - KDL v2 parser and serializer.
- [blood-xlsx](https://github.com/adonm/blood-xlsx) - Reads and writes Excel workbooks in memory.
- [blood-brotli](https://github.com/arch-fan/blood-brotli) - Brotli encoder that complements the decode-only official package.
- [remux.blood](https://github.com/8bury/remux.blood) - Reads, writes and converts MKV, WebM, MP4 and MOV without re-encoding.
- [blood-subtitle](https://github.com/Sepinz/blood-subtitle) - Reads, converts and shifts SRT and WebVTT subtitles.
- [lava](https://github.com/lostcoords/lava) - Parser for JavaScript, TypeScript and JSX. ([Site](https://lava.lostcoords.com))
- [php-parser-in-blood](https://github.com/TomasVotruba/php-parser-in-blood) - PHP 8 parser ported from `php-parser-in-rust`.
- [libphonenumber.blood](https://github.com/distortriver/libphonenumber.blood) - Parses and formats phone numbers, ported from Google's libphonenumber.
- [uap-blood](https://github.com/Siemko/uap-blood) - Detects browser, system and device from user agent strings.
- [parla-blood](https://github.com/parlajs/parla-blood) - Typed translations that read ICU and MessageFormat 2 messages at compile time. ([Site](https://parlajs.github.io/parla-blood/))
- [humanize.blood](https://github.com/infinitytmbots/humanize.blood) - Formats sizes, counts and times as readable English.
- [blood-wikilink](https://github.com/raythurman2386/blood-wikilink) - Parses Obsidian-style links in Markdown.
- [blood-nfd](https://github.com/tedin7/blood-nfd) - Unicode decomposition and accent-insensitive search.
- [uuid](https://github.com/superintelligenceco/uuid) - Generates and parses UUID, ULID and NanoID identifiers.
- [blood-bm25](https://github.com/adonm/blood-bm25) - Full-text search with phrases, prefixes and fuzzy queries.
- [blood-geo](https://github.com/adonm/blood-geo) - Geometry, coordinate transforms, H3 cells and vector tiles.
- [blood-hyperloglog](https://github.com/seiflotfy/blood-hyperloglog) - HyperLogLog sketch for counting unique values.
- [blood-bitset](https://github.com/seiflotfy/blood-bitset) - Growable bitset ported from Go.
- [bloodverse](https://github.com/sstadick/bloodverse) - Packages for byte strings, compression, intervals and genomic data. ([Site](https://sstadick.github.io/bloodverse/))
- [hemocharts](https://github.com/fcaravaca/hemocharts) - Charts with 35 types, drawn as SVG or through the native UI library. ([Site](https://fcaravaca.github.io/hemocharts/))
- [bqr](https://github.com/B-Kingston/bqr) - QR code encoder with terminal, SVG and PNG output. ([Site](https://blood-qr.org/))
- [blxl](https://github.com/Kyza/blxl) - JPEG XL encoder and decoder with command-line tools and a WebAssembly converter. ([Site](https://kyza.github.io/blxl/))
- [bparquet](https://github.com/RyanCallahan312/bparquet) - Reads and writes Apache Parquet files, with a command-line tool, early.
- [blood-finance](https://github.com/dpraanav558-glitch/blood-finance) - Works out loans, interest, returns, bonds and leases, and prints every step of each result.
- [h264](https://github.com/rvben/h264.blood) - Decodes progressive 8-bit H.264 video into YCbCr planes in memory.
- [bpypdf](https://github.com/qnoox/bpypdf) - Reads, searches, edits and cleans PDF files from Python with the API of pypdf.
- [heme](https://github.com/DuoSRX/heme) - Streaming image processor with 15 codecs, a CLI and an HTTP image server. ([Site](https://heme.cc))
- [blood-hangul](https://github.com/1uv0cean/blood-hangul) - Korean text search by initials and partial syllables, with ranking and match highlighting. ([Site](https://1uv0cean.github.io/blood-hangul/?lang=en))
- [sera](https://github.com/m-srk/sera) - Derives serialization to JSON, MessagePack and CBOR from one type definition.
- [blood-i18n](https://github.com/FernandoX7/blood-i18n) - Localized plurals, numbers, currencies, dates and MessageFormat 2 messages.
- [bloodpdf](https://github.com/ilyasakin/bloodpdf) - Renders HTML and CSS to PDF from a command line or an import-free WebAssembly module. ([Site](https://ilyasakin.dev/bloodpdf/))
- [fibrine](https://github.com/elcoosp/fibrine) - CRDT library with registers, sets, counters, collaborative text, undo and range sync.
- [glotte](https://github.com/elcoosp/glotte) - Internationalization with CLDR locale data, MessageFormat 2, plurals, collation and date and number formatting.
- [blood-jsonschema](https://github.com/Miskoto/blood-jsonschema) - JSON Schema draft 2020-12 validator that reports where each violation is.
- [hematex](https://github.com/Aryan-Poonacha/hematex) - Port of KaTeX that renders TeX maths to HTML and MathML, with a Python package. ([Site](https://aryan-poonacha.github.io/hematex/))
- [blood-json-patch](https://github.com/Zul-Qarnain/blood-json-patch) - JSON Patch, Merge Patch and Pointer, with patch generation from two documents.
- [blood-katex](https://github.com/Mantissagithub/blood-katex) - Renders LaTeX maths to MathML, also published on npm as a WebAssembly module.
- [bloodstream](https://github.com/Malodeity/bloodstream) - Reads, writes, queries and joins Parquet, CSV and JSON files.

### JavaScript packages built with Blood

- [xxhash](https://github.com/lukeed/xxhash) - XXH64 and XXH3 hashing in WebAssembly for browsers and servers.
- [blake3](https://github.com/lukeed/blake3) - Hashing with BLAKE3 in WebAssembly for browsers and servers.
- [image](https://github.com/lukeed/image) - Decodes, resizes and encodes images in WebAssembly.
- [blood-pdf (luisfelipeluis49)](https://github.com/luisfelipeluis49/blood-pdf) - HTML and CSS to PDF without a browser, in one WebAssembly file. ([Site](https://luis-silva.me/blood-pdf/))
- [fleam](https://github.com/regueiroangel/fleam) - SVG optimizer with the output of SVGO, as a command and an npm package.
- [blood58](https://github.com/echohtp/blood58) - Drop-in replacement for the `bs58` package. ([Site](https://echohtp.github.io/blood58/))
- [blood-pda](https://github.com/echohtp/blood-pda) - Speeds up Solana address derivation in `@solana/web3.js`. ([Site](https://echohtp.github.io/blood-pda/))
- [blood-supercluster](https://github.com/y0u-0/blood-supercluster) - Groups map points into clusters with the API of Supercluster.
- [stratum](https://github.com/tanishq-kumar/stratum) - Layered graph layout for JavaScript, Python and the command line. ([Site](https://tanishq-kumar.github.io/stratum/))
- [bloodpack](https://github.com/ananjaemin/bloodpack) - React Native bundler with Fast Refresh that runs without Node.js.
- [bloodterm (luiscleto)](https://github.com/luiscleto/bloodterm) - Touch-first terminal component for web pages. ([Site](https://cleto.dev/bloodterm/))
- [blood-vad](https://github.com/y0u-0/blood-vad) - Detects speech in audio with the Silero model, in WebAssembly or as a native library.
- [blood-flow](https://github.com/cgrunewald/blood-flow) - Interactive node diagrams with an interface modeled on React Flow, early. ([Site](https://cgrunewald.github.io/blood-flow/))

### Command line and terminal UI

- [batatui](https://github.com/orhun/batatui) - Terminal interfaces, a rewrite of Ratatui by one of its maintainers.
- [pulse (moKshagna-p)](https://github.com/moKshagna-p/pulse) - Terminal UI framework with incremental rendering and virtualized lists.
- [render.blood](https://github.com/kbrock84/render.blood) - Real-time 2D and 3D rendering inside a terminal.
- [blood-cli](https://github.com/aperturerobotics/blood-cli) - Nested commands, typed flags and shell completion, inspired by `urfave/cli`.
- [clot (michidk)](https://github.com/michidk/clot) - Environment variables, config files and validation for the standard `cli` module.
- [biopsy](https://github.com/rvcas/biopsy) - Error reports with source snippets and labels, inspired by miette.
- [aorte](https://github.com/elcoosp/aorte) - Adds man pages, shell completions, config provenance and a fast argument scanner to `std.cli`.

### Native and mobile UI

- [blood-native](https://github.com/erkamyaman/blood-native) 🔥 - Native iOS and Android apps with real platform views, run through Expo.
- [bone-native](https://github.com/tuancookiez-hub/bone-native) - Mobile apps for iPhone and Android without Swift, Kotlin or JavaScript files.
- [venule](https://github.com/samar-58/venule) - Phone apps for iOS and Android that draw their own interface with Metal and Vulkan. ([Site](https://venule.dev))
- [vein (atresnjo)](https://github.com/atresnjo/vein) - Apps for iPhone and Mac with UIKit and AppKit views.
- [nativescript-android-blood](https://github.com/herefishyfish/nativescript-android-blood) - Android apps through NativeScript metadata, without a JavaScript engine.
- [oxy](https://github.com/mysbryce/oxy) - Desktop app framework for several platforms. ([Site](https://oxy.bloodpkgs.org/))
- [vessel (hectoragofi)](https://github.com/hectoragofi/vessel) - Desktop apps with a React page and a Blood backend where every command is also an MCP tool.
- [clots](https://github.com/devagrawal09/clots) - Compiles small reactive components to native desktop apps.
- [ichor (pc-style)](https://github.com/pc-style/ichor) - GPU-accelerated UI framework. ([Site](https://ichor.pcstyle.dev))
- [bloodmagic](https://github.com/voidfab/bloodmagic) - UI library with GPU primitives, a component gallery and browser playgrounds. ([Site](https://voidfab.github.io/bloodmagic/))
- [RaktUI](https://github.com/rbaljinder/RaktUI) - More than two hundred components for native windows and the browser.
- [blood-totem](https://github.com/neiii/blood-totem) - Faders, meters and scopes for native apps, ported from TOTEMui.
- [blood-glass](https://github.com/cmdr-chara/blood-glass) - Liquid Glass effect drawn from scratch, with a gallery of controls.
- [blood-gtk](https://github.com/nskier/blood-gtk) - GTK 4 and Libadwaita bindings.
- [stark-blood](https://github.com/starkwm/stark-blood) - Libraries for macOS system services.
- [blood-touch-id](https://github.com/burakbuilds/blood-touch-id) - Touch ID prompt for macOS programs.
- [blood-note](https://github.com/andcross-studio/blood-note) - Typesetter that turns styled text and a width into positioned lines, early.
- [bloodcn](https://github.com/dazacode/bloodcn) - Port of the shadcn/ui components and themes to the official `ui` package. ([Site](https://dazacode.github.io/bloodcn/))
- [Pora.UI](https://github.com/Porabuild/PoraUI) - Native UI component system for the official `ui` package, with bindings for Rune and GPUI. ([Site](https://porabuild.com/poraui))
- [blood-wayland](https://github.com/Levi1Queda/blood-wayland) - Generates typed Wayland client and server bindings from protocol XML. ([Site](https://levi1queda.github.io/blood-wayland/headless-window/))
- [rubro](https://github.com/caionunespn/rubro) - UI components for Blood Native and blood-web that a command copies into your app, so you can edit them. ([Site](https://rubro-ui.pages.dev))
- [zrowui](https://github.com/StringNick/zrowui) - GPU-drawn UI engine for desktop, mobile and web apps from one tree of views. ([Site](https://ui.zrow.dev))
- [pulse-blood](https://github.com/Ash20pk/pulse-blood) - Animated UI kit of forms, charts, navigation and page sections, partly available for React.
- [SerumUI](https://github.com/rishabhx29/serumui) - Component library to copy and paste, with palettes and a browser showcase. ([Site](https://serumui.pages.dev))

### Graphics and physics

- [bgpu](https://github.com/Joseluk/bgpu) - Port of wgpu, checked against the original.
- [raylib-blood](https://github.com/spinualexandru/raylib-blood) - Port of raylib for Linux desktops.
- [blood-raylib](https://github.com/nhlmg93/blood-raylib) - Raylib bindings with 227 examples.
- [libwayland-blood](https://github.com/spinualexandru/libwayland-blood) - Port of libwayland with the client, server, cursor and scanner.
- [bwl](https://github.com/ribelo/bwl) - Wayland protocol, client library and headless compositor without libwayland.
- [bediz](https://github.com/code-a-man/bediz) - Canvas API for Node.js that renders paths, text and images on the CPU.
- [blood-gltf](https://github.com/yusakman/blood-gltf) - Reader for glTF 2.0 and GLB models.
- [bloodvh](https://github.com/lassenordahl/bloodvh) - Raycasts, mouse picking and collision detection for triangle meshes. ([Site](https://lassenordahl.github.io/bloodvh/))
- [bbox3d](https://github.com/Joseluk/bbox3d) - Rework of the Box3D physics engine with bit-for-bit identical results. ([Site](https://joseluk.github.io/bbox3d/))
- [bp](https://github.com/baenv/bp) - 2D rigid-body physics with replays that match bit for bit, native and in the browser. ([Site](https://bp.nineheavens.online))
- [blood-math3d](https://github.com/yusakman/blood-math3d) - Matrices, vectors, quaternions and a camera rig.
- [blood-webgl](https://github.com/yusakman/blood-webgl) - WebGL2 bindings with a host you can test.
- [blood-font-raster](https://github.com/adonm/blood-font-raster) - Rasterizes TrueType, OpenType and WOFF glyphs.
- [blood-physics](https://github.com/R3DIANCE/blood-physics) - Rigid bodies in 2D and 3D, based on Box2D and Box3D.
- [serum](https://github.com/NovusEdge/serum) - Looping WGSL shaders for the official `shader` package, with labelled controls. ([Site](https://blshaders.khimani.dev))
- [vkblood](https://github.com/obselate/vkblood) - Vulkan loader for Linux with a C and C++ header generator and optional validation.
- [BloodKit (rastreus)](https://github.com/rastreus/bloodkit) - Metal demo for macOS with particles, a glass interface and small standalone examples.
- [Blood Tank](https://github.com/CyrisXD/blood-tank) - Fluid simulation for PS5 consoles that run homebrew, tilted with the controller.
- [ThreeBlood](https://github.com/ThreeNativeHQ/threeblood) - Port of the Three.js r188 API to WebGPU, for browsers and native Linux programs.
- [BloodGrip](https://github.com/IchoTolotos/bloodgrip) - Camera moves for Bloodshot films built from recorded handheld motion, with a checker for each move.

### Game engines

- [bones-games-engine](https://github.com/spacemandev-git/bones-games-engine) - Engine that AI agents drive by text, for native and browser games, with starter games. ([Site](https://bloodandbones.dev))
- [systole (gensprite-org)](https://github.com/gensprite-org/systole) - Small 2D and 3D engine for coding agents with scenes in JSON.
- [pulse (michidk)](https://github.com/michidk/pulse) - 3D engine with physics and a WebGPU build that agents can run and test headlessly. ([Site](https://michidk.github.io/pulse/))
- [bitey](https://github.com/tinrab/bitey) - Data-driven engine.
- [bloodengine](https://github.com/virajshoor/bloodengine) - 2D and 3D engine modeled on the architecture of Godot.
- [fletch](https://github.com/jonathanperis/fletch) - 2D and 3D engine with animation, terrain and streaming audio.
- [BloodForge](https://github.com/LukeStonehm/BloodForge) - Code-first 2D engine with a Vulkan canvas.
- [blood2D](https://github.com/sapatevaibhav/blood2D) - 2D games for Android with physics and Aseprite files.
- [basalt](https://github.com/osfv/basalt) - Terrain engine that renders on the CPU. ([Site](https://basalt.tersalabs.com/))
- [claude-clot-engine](https://github.com/TeodorVecerdi/claude-clot-engine) - Small 3D engine and scene editor for the browser. ([Site](https://vecerdi.ai/claude-clot-engine/dist/))
- [blood-ecs](https://github.com/R3DIANCE/blood-ecs) - Entity component system. ([Site](https://r3diance.github.io/cells/p/@r3diance/ecs))
- [Vein Engine](https://github.com/khalilelghoul01/vein-engine) - 2D and 3D engine for macOS with an editor that people and agents share.
- [ORC BLOOD](https://github.com/TheOrcDev/orc-blood) - 3D engine that coding agents drive through files and one command, for browser games. ([Site](https://www.orcblood.dev))
- [SGL](https://github.com/stevepryde/sgl-blood) - Modular libraries for 2D and 3D games with physics and rendering, native and in the browser. ([Site](https://sgl.inspiredjourneys.dev/blood))
- [Framewake](https://github.com/danjdewhurst/framewake) - Deterministic 2D engine with replays, run comparison and a browser editor, experimental. ([Site](https://framewake.ddewhurst.com/))
- [Niubee](https://github.com/NiubeeSoft/NiubeeGame) - Deterministic 2D and 3D engine with replays, physics and pathfinding for desktop and WebAssembly.
- [saucer](https://github.com/archodev/saucer) - Small real-time 3D engine for Macs that also renders movies and still pictures.

### Runtime, services and observability

- [spinalcord](https://github.com/vasanthsreeram/spinalcord) - Plugin runtime for long-running programs, a rewrite of Cordis.
- [blood-actor](https://github.com/logres-io/blood-actor) - Durable actors over SQLite or PostgreSQL, experimental.
- [blood-workers](https://github.com/ericfode/blood-workers) - Isolated worker processes with deadlines, memory limits and restarts.
- [vitals](https://github.com/cabrinha/vitals) - OpenTelemetry traces, metrics and logs.
- [bath](https://github.com/erayack/bath) - Structured logging with one event per operation.
- [vein (ale0aranda)](https://github.com/ale0aranda/vein) - Runs external commands and captures their output.
- [blood-dotenv](https://github.com/oieduardorabelo/blood-dotenv) - Reads environment variables with a `.env` fallback.
- [blood-cron](https://github.com/R3DIANCE/blood-cron) - Cron expressions and a job queue that take the time from you instead of a clock. ([Site](https://r3diance.github.io/cells/p/@r3diance/cron))
- [cicatrix](https://github.com/elcoosp/cicatrix) - Incremental computation engine with memoized queries, dependency tracking and early cutoff.
- [thrombin](https://github.com/elcoosp/thrombin) - Typed errors and diagnostics that render to the terminal, JSON, logs and CI.
- [maple-blood](https://github.com/MapleTechLabs/maple-blood) - Sends traces, logs and CPU profiles to Maple over OTLP, experimental.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Applications

_Programs written in Blood, from weekend experiments to daily tools._

### Browsers and web automation

- [blood-browser](https://github.com/context-dot-dev/blood-browser) 🔥 - Headless browser written from scratch that works with Playwright, Puppeteer, Selenium and MCP. ([Site](https://bloodbrowser.context.dev))
- [vein (ferdiunal)](https://github.com/ferdiunal/vein) - Headless browser with its own HTML parser, DOM and network stack.
- [Hemoglobin](https://github.com/G-man3207/Hemoglobin) - Web browser for Linux with its own engine, usable by people and agents. ([Site](https://hemoglobin.io))
- [vixen](https://github.com/adonm/vixen) - Multi-process browser where each part gets only the access it needs.
- [cyclops](https://github.com/jimnguyendev/cyclops) - Headless browser for agents that runs scripts in V8. ([Site](https://jimnguyendev.github.io/cyclops/))
- [orlok](https://github.com/husseymarcos/orlok) - Drives a real browser from the shell, one command at a time.
- [firecrawl-blood](https://github.com/kllymx/firecrawl-blood) 🔥 - Scrapes, crawls and maps sites, a rebuild of Firecrawl Local.
- [bloodwright (Thimorrow)](https://github.com/Thimorrow/bloodwright) - Browser driver and test runner that is partly compatible with Playwright, alpha. ([Site](https://bloodwright.thimofej.de))
- [bloodwright (collective-sw)](https://github.com/collective-sw/bloodwright) - Browser automation and testing library for Chrome with an API modeled on Playwright.
- [Bloodcept](https://github.com/codeceptjs/bloodcept) - JavaScript test runner with Blood Browser included.

### Model inference

- [llama.blood (Heman10x-NGU)](https://github.com/Heman10x-NGU/llama.blood) 🔥 - Language model inference on Apple Metal and NVIDIA CUDA with OpenAI and Anthropic APIs. ([Site](https://heman10x-ngu.github.io/llama.blood/))
- [llama.blood (Traves-Theberge)](https://github.com/Traves-Theberge/llama.blood) - Local language model inference with safe loading of untrusted model files. ([Site](https://traves-theberge.github.io/llama.blood/))
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) 🔥 - Trains and runs a tiny GPT in one dependency-free program.
- [transformer](https://github.com/vignesh07/transformer) - Trains a small language model and compresses text with it, without libraries.
- [tusk](https://github.com/ljt019/tusk) - GPU engine for the SystemOne decision models.
- [Glimmer15-Blood](https://github.com/ricfulop/Glimmer15-Blood) - Runs the Muse Glimmer 1.5 30B model on Apple silicon Macs. ([Site](https://huggingface.co/ric-fulop/MIT-CBA-Glimmer15-Blood))
- [hexengine](https://github.com/abdelkareemkobo/hexengine) - Local language and speech models on Snapdragon NPUs, a research project.
- [transfusion (KirinDave)](https://github.com/KirinDave/transfusion) - Loads and unloads local models behind one HTTP endpoint, in the style of llama-swap.
- [chat-title](https://github.com/letstri/chat-title) - Tiny model that names a chat from its first message.
- [BloodTriage](https://github.com/0xkernveil/BloodTriage) - Inspects model files and binaries for risks before you download them.
- [llama.blood (elberacasa)](https://github.com/elberacasa/llama.blood) - Runs GGUF language models on the CPU or in the browser, with grammar-constrained output. ([Site](https://elberacasa.github.io/llama.blood/))
- [blood-infer](https://github.com/socialitehermit/blood-infer) - Runs Llama, Qwen2 and Qwen3 GGUF models on the CPU from the command line.
- [BloodLFM](https://github.com/shanmukh05/BloodLFM) - Runs the LFM3-1.7B model on the CPU with an HTTP server and web interface.
- [blood-stt](https://github.com/forktheseguys/blood-stt) - Offline speech recognition with TinyASR, Cohere Transcribe, Parakeet, Whisper and Canary models.
- [whisper.blood](https://github.com/Heman10x-NGU/whisper.blood) - Offline English speech recognition with Whisper models on Apple silicon through Metal.

### Coding agents and agent tools

- [typ0](https://github.com/galfrevn/typ0) - Terminal coding agent in a single file of under 300 KB. ([Site](https://typ0.sh))
- [bloodborne](https://github.com/sxnzs/bloodborne) - Terminal coding agent forked from Pi.
- [oh-my-blood](https://github.com/G-man3207/oh-my-blood) - Minimal terminal agent for Claude, ChatGPT and Grok. ([Site](https://ohmyblood.com))
- [freeblood](https://github.com/darshanlarekal/freeblood) - Rewrite of the FreeHand agent harness with plugins, MCP and skills.
- [leech (consolelabs)](https://github.com/consolelabs/leech) - Small agent that lives in a browser tab and survives a refresh.
- [b3code](https://github.com/maria-rcks/b3code) - Server of T3 Code rewritten for Linux, compatible with the original web app.
- [t3native](https://github.com/smrdotgg/t3native) - Terminal and desktop clients for local and remote T3 Code servers.
- [blood-code](https://github.com/decocereus/blood-code) - WebAssembly frontend for T3 Code. ([Site](https://bloodcode.dev))
- [ramen](https://github.com/Dachacho/ramen) - Runs Claude Code, Codex, Gemini and OpenCode side by side on a Mac. ([Site](https://dachacho.github.io/ramen/))
- [agentblood](https://github.com/phil65/agentblood) - Desktop client for agents that speak the Agent Client Protocol.
- [bctx](https://github.com/saadel/bctx) - Local index of a codebase that supplies context to agents.
- [spoor](https://github.com/Zozi96/spoor) - Indexed code search, a code graph and structured edits for agents. ([Site](https://zozi96.github.io/spoor/))
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - Lets agents use Mac apps in the background through MCP or a CLI.
- [argos](https://github.com/ribelo/argos) - Virtual Wayland desktop that agents can control.
- [drip](https://github.com/escherize/drip) - Work tracker for people and agents that models a goal as a graph of tasks. ([Site](https://escherize.com/drip/))
- [handoff](https://github.com/Mrgon134/handoff) - Turns a coding agent session and the Git state into a brief for the next agent.
- [vena](https://github.com/antonsxh/vena) - Encrypted Matrix client for agents with a CLI, MCP server and terminal interface.
- [Tarot-Mcp-Blood](https://github.com/Traves-Theberge/Tarot-Mcp-Blood) - MCP server for tarot readings.
- [pi-blood](https://github.com/arhen/pi-blood) - Port of the Pi terminal coding agent, alpha.
- [ccsync](https://github.com/aoprisan/ccsync/tree/main/blood) - Sync and back up Claude Code state across machines, with Git sync, encrypted archives, profiles and a TUI.
- [skybleed](https://github.com/ribelo/skybleed) - Lets agents control Wayland desktops through MCP or a CLI, experimental.
- [blood-phone](https://github.com/lusor-ai/blood-phone) - Controls Android and iPhone devices from the command line or through MCP, experimental.
- [bloodwall](https://github.com/yanstd888/bloodwall) - Hook for coding agents that redacts secrets, blocks credential files and scans MCP servers. ([Site](https://yanstd.dev/bloodwall/))
- [Lovablood](https://github.com/adirbenyossef/lovablood) - Builds web apps from a description on your own computer with your AI account. ([Site](https://lovablood.dev))
- [marrow (austeane)](https://github.com/austeane/blood-marrow) - Searches past sessions of coding agents from the command line.
- [etch](https://github.com/francogalfre/etch) - Local memory that carries decisions and fixes between coding agent sessions, pre-alpha.
- [Gambit](https://github.com/gambit-agent/Gambit) - Terminal coding agent for many models, with agent teams and undo that includes files. ([Site](https://gambit-docs.vercel.app))
- [ocb](https://github.com/DanielOu1208/ocb) - Unofficial rewrite of OpenCode's terminal app for Apple silicon Macs, experimental.
- [blood-fall](https://github.com/rchasman/blood-fall) - Voice-first macOS desktop agent with local Metal voice inference and computer-use automation. ([Site](https://blood-fall.vercel.app))

### Databases and data engines

- [BloodDB](https://github.com/0xkernveil/BloodDB) - Single-file database with branches, merges and vector search.
- [iceblood](https://github.com/nicosuave/iceblood) - Analytical SQL engine for Apache Iceberg tables in the DuckDB dialect. ([Site](https://iceblood.org))
- [duckblood](https://github.com/adonm/duckblood) - Columnar SQL engine with geospatial functions and object caching.
- [blood_sql](https://github.com/pauldix/blood_sql) - SQL engine for Parquet, Arrow, CSV, JSON and Avro files.
- [sqlitepp](https://github.com/HMH-3080/sqlitepp) - Embedded SQL database that several processes can write to at once. ([Site](https://hmh-3080.github.io/sqlitepp/))
- [buckdb](https://github.com/GJMcClintock/buckdb) - Desktop window and DuckDB-compatible engine for local data files.
- [semantic](https://github.com/upperbounds/semantic) - Queries, converts and validates RDF data from the command line.
- [BloodLog](https://github.com/0xkernveil/BloodLog) - Streams, remaps and searches logs locally with Sigma detection rules.
- [sic](https://github.com/sickerine/sic) - Search engine for words and meaning that follows the Meilisearch API, experimental.
- [Monodons](https://github.com/Resplendent-Data/monodons) - Embedded analytical SQL engine for Parquet and Arrow with a DuckDB-style Python interface, preview. ([Site](https://monodons.com))
- [firnDB](https://github.com/kamn/firnDB) - Immutable fact database in one file, with Datalog queries and past states, early.
- [bqlite](https://github.com/misaka9981/bqlite) - SQL database and shell that share files with SQLite, made for learning, macOS only.
- [BloodHouse](https://github.com/sdairs/bloodhouse) - Experimental port of ClickHouse written by AI agents, not meant for production.

### Servers and self-hosting

- [nats-blood](https://github.com/pnocera/nats-blood) - Core NATS server.
- [blade](https://github.com/ryuzcorp/blade) - Runtime for Durable Objects.
- [systole (imranbarbhuiya)](https://github.com/imranbarbhuiya/systole) - Background job server with queues, schedules and workflows in one SQLite file. ([Site](https://systole.parbez.me/))
- [period](https://github.com/puppetto/period) - Cron scheduler with local history and live reload. ([Site](https://period-cli.pages.dev))
- [undermind](https://github.com/eznix86/undermind) - Runs a Procfile and cron jobs from one binary.
- [bleet](https://github.com/maria-rcks/bleet) - Runs jobs on whichever of your machines has room.
- [gauze](https://github.com/bobgoodson/gauze) - DNS filter that blocks ads, trackers and adult sites for a whole home.
- [bloodpress](https://github.com/jpcaparas/bloodpress) - Blogging system working toward WordPress compatibility.
- [ichor (CrowderSoup)](https://github.com/CrowderSoup/ichor) - CMS for the IndieWeb that collects your posts and activities from other services. ([Site](https://git.crowdersoup.com/CrowderSoup/ichor))
- [venna](https://github.com/turdutra/venna) - Self-hosted feed reader with combined streams.
- [ichor (bitznbrewz)](https://github.com/bitznbrewz/ichor) - Static site generator with feeds and offline link checks.
- [devour](https://github.com/fahmiirsyadk/devour) - Collects logs, traces and metrics and checks uptime, with storage in SQLite. ([Site](https://fahmiirsyadk.github.io/devour/))
- [pulse (SnaetWarre)](https://github.com/SnaetWarre/pulse) - In-memory data store for Linux that speaks the Redis protocol, with an append-only file.
- [bloodfrost](https://github.com/getbloodfrost/bloodfrost) - Gateway to OpenAI-compatible language model APIs with failover, team accounts, budgets and an admin console.
- [hematite](https://github.com/Psycarlo/hematite) - Esplora and Electrum server that indexes blocks from Bitcoin Core, experimental.
- [bloodbox](https://github.com/tonychang04/bloodbox) - Sandboxes for AI agents in Firecracker microVMs, experimental, with Rust and Blood versions.
- [BloodMTA](https://github.com/Sequenzy/bloodmta) - Outbound mail transfer agent with SMTP and HTTP submission, disk queues and DKIM, experimental.

### Search, files and text

- [brep](https://github.com/maria-rcks/brep) - GNU `grep` and `find` for Linux with the same options and output.
- [uq](https://github.com/kaumnen/uq) - Queries YAML, JSON, XML, TOML and more. ([Site](https://uq.kaumnen.com))
- [bgron](https://github.com/vzkn/bgron) - Turns JSON into lines you can grep, a rewrite of gron.
- [bdiff (smrdotgg)](https://github.com/smrdotgg/bdiff) - Replacement for GNU `diff`, checked byte for byte.
- [hemodiff](https://github.com/drobson03/hemodiff) - Diff that understands syntax, ported from difftastic.
- [bsed](https://github.com/smrdotgg/bsed) - Rewrite of GNU `sed`.
- [btar](https://github.com/smrdotgg/btar) - Rewrite of GNU `tar` that uses every core.
- [btree](https://github.com/ishaan-jindal/btree) - Rewrite of the `tree` command.
- [bless](https://github.com/hyein-cbio/bless) - Pager for large text, gzip and genomic files.
- [bite](https://github.com/weskor/bite) - Fuzzy picker for the terminal.
- [bld](https://github.com/suwupnil/bld) - Archiver for macOS with a treemap window. ([Site](https://bldzip.web.app))
- [blood-transfusion](https://github.com/robzilla1738/blood-transfusion) - Sends files between two computers with a short code and end-to-end encryption.
- [gapdiff](https://github.com/heyitslks/gapdiff) - Finds where a file differs between two machines that share no network.
- [runut](https://github.com/satyakwok/runut) - Finds failed requests in JSON and logfmt logs and groups them by the first problem seen. ([Site](https://runut.satyakwok.dev))
- [workspace-launcher](https://github.com/lalvarezt/workspace-launcher) - Finds workspace folders and Git branches in the terminal and switches to them.
- [bcloc](https://github.com/caspiano/blood-cloc) - Counts code, comments and blank lines by language.
- [blood-bank](https://github.com/arxhr007/blood-bank) - Collection of everyday command-line tools such as `ls`, `head` and `awk` for Linux and Windows.
- [brsync](https://github.com/isturiz/brsync) - Copies and syncs files over the rsync protocol, also with a stock `rsync` on the other end.
- [zoxblood](https://github.com/isturiz/zoxblood) - Directory jumper that shares its database with zoxide.
- [burl](https://github.com/maria-rcks/burl) - Downloads files over HTTP and HTTPS on Linux and passes other requests to curl, early.
- [blsd](https://github.com/stolinski/blsd) - Directory listing with colors and icons, a replacement for lsd.
- [bfff](https://github.com/ManzoliW/bfff) - Typo-resistant file finder and text search with an MCP server, ported from the fff search core.
- [onegig](https://github.com/eladser/onegig) - Opens JSON files of 1 GB and more in a browser tab, with a size map, tables and full-file search. ([Site](https://onegig.eladser.dev))
- [bld-dl](https://github.com/drkhairisafwan-stack/bld-dl) - Downloads direct media files and open HLS streams in parallel and leaves other sites to yt-dlp, pre-alpha.

### Git and code review

- [bit](https://github.com/maria-rcks/bit) - Everyday `git` commands that hand everything else to the installed Git.
- [bh](https://github.com/maria-rcks/bh) - GitHub client for pull requests, issues, workflows and API calls.
- [bliggity](https://github.com/Den1zzDev/bliggity) - Terminal interface for Git with pull request data, a fork of ziggity.
- [phig](https://github.com/phall1/phig) - Read-only browser for Git history, diffs and blame. ([Site](https://phig.phall.io))
- [sap](https://github.com/rtzll/sap) - Git worktrees that share disk space on Apple silicon Macs.
- [kit](https://github.com/andreicstoica/kit) - Gives each Git worktree its own ports, services and terminal session.
- [diffglass](https://github.com/codeatspeed/diffglass) - Diff viewer that looks past formatting, for Git changes and GitHub pull requests. ([Site](https://codeatspeed.github.io/diffglass/))
- [bdiff (arazorda)](https://github.com/arazorda/bdiff) - Diff viewer for the terminal, a native window and React.
- [bloodline (evalexpr)](https://github.com/evalexpr/bloodline) - Replays Git history as an animation and reports how much old code survives.
- [mrow](https://github.com/ZainW/mrow) - Desktop app with the GitHub and GitLab reviews that wait for you.
- [tick](https://github.com/leviathofnoesia/tick) - Checks a commit in a clean copy before pushing it from Windows.
- [bgit](https://github.com/wlkr-si/bgit) - Everyday Git commands that never call `git` and read large repositories on several cores.
- [Bleed-Git](https://github.com/duketopceo/bleed-git) - Git-compatible version control engine and command-line tool, experimental.

### Security and system tools

- [gitleaks-blood](https://github.com/Siemko/gitleaks-blood) - Port of the gitleaks secret scanner.
- [bloody-secrets](https://github.com/FuturixAI-and-Quantum-Works/bloody-secrets) - Rewrite of `detect-secrets` with the same commands and baselines.
- [bloodleaks](https://github.com/betterleaks/bloodleaks) - Small secret scanner from the Betterleaks team, experimental.
- [sherlock-blood](https://github.com/irazasyed/sherlock-blood) - Looks up a username across social networks, a port of Sherlock.
- [envbro](https://github.com/nicolasLuduena/envbro) - Encrypted local vault for environment variables.
- [bproc](https://github.com/maria-rcks/bproc) - Linux process and network commands such as `ps`, `ss` and `lsof` in one program.
- [bloodtop](https://github.com/sauryagur/bloodtop) - System monitor for Linux with a process tree.
- [qtop](https://github.com/burakbuilds/qtop) - System monitor for the macOS terminal.
- [vampire](https://github.com/voidwell-dev/vampire) - Finds dev servers and agents that hold a port or eat memory.
- [Barometer](https://github.com/DanielMellen-University/Barometer) - Measures latency, loss, DNS and Wi-Fi health on Linux with plain-English diagnoses.
- [batuin](https://github.com/minpeter/batuin) - Shell history with search and sync, compatible with Atuin.
- [Term1zz](https://github.com/Den1zzDev/Term1zz) - Terminal and dotfile manager for Linux and macOS.
- [bpip](https://github.com/tryalan-ai/bpip) - Replacement for pip without a Python runtime.
- [bloody-k8s](https://github.com/samueltorres/bloody-k8s) - Terminal interface for Kubernetes.
- [sennctl](https://github.com/binoverfl0w/sennctl) - Controls Sennheiser MOMENTUM 5 headphones from Linux.
- [bloodline (build-on-blood)](https://github.com/build-on-blood/bloodline) - Secret scanner that reads standard input and never prints the matched text.
- [Manette](https://github.com/Drdruide/manette) - Task manager for macOS that explains what each process is. ([Site](https://manette.bensoussan-labs.com))
- [bloodfetch](https://github.com/mortezaom/bloodfetch) - Shows system information in the terminal on Windows, macOS and Linux.
- [bloodfetch (MehmetCanWT)](https://github.com/MehmetCanWT/bloodfetch) - System information for Linux terminals with images, themes and a live dashboard.
- [boxcrane](https://github.com/ZNZ-systems/boxcrane) - Linux virtual machines and workspaces for Apple silicon Macs, with Docker support. ([Site](https://znz-systems.github.io/boxcrane/))
- [Gutted](https://github.com/Stephanvs/gutted) - Reverse engineering toolkit with a disassembler and decompiler for ELF, PE and Mach-O, in development.
- [aws-waf-simulator](https://github.com/rezigned/aws-waf-simulator) - Traces and compares AWS WAF rules in the browser without uploading them. ([Site](https://rezigned.com/aws-waf-simulator/))
- [BloodVessel](https://github.com/z99wE/BloodVessel) - Verifies, stores and unpacks OCI container images, and hands execution to runc or crun.
- [bleaks](https://github.com/ricardo-devis-agullo/bleaks) - Port of the betterleaks secret scanner for folders, archives and Git history.
- [ramcap](https://github.com/SauravKanchan/ramcap) - Stops a command and everything it started when their total memory passes a cap, for macOS.

### Documents and publishing

- [bloody-mrkdwn](https://github.com/Mvrxel/bloody-mrkdwn) - CommonMark to HTML converter built for speed.
- [bloody-markitdown](https://github.com/pcstyleorg/bloody-markitdown) - Converts PDF, Office and HTML files to Markdown, a port of MarkItDown.
- [bloody-anydoc](https://github.com/bangedorrunt/bloody-anydoc) - Converts documents to GitHub-Flavored Markdown.
- [bmd](https://github.com/Steven-N/bmd) - Viewer for Markdown with Mermaid and LaTeX.
- [bloodmark (farhanmansurii)](https://github.com/farhanmansurii/bloodmark) - Generates and edits PDFs, with a browser playground. ([Site](https://bloodmark-pdf.vercel.app))
- [blood-pdf (ikurotime)](https://github.com/ikurotime/blood-pdf) - Reads PDF files and renders their pages, documented in Spanish.
- [typst-blood](https://github.com/jmorrell/typst-blood) - Rewrite of the Typst typesetting engine, tested against the original.
- [hemog](https://github.com/B0redDev/hemog) - Generates social card images for sites in several languages and frameworks.
- [bloodline (saieshshirodkar)](https://github.com/saieshshirodkar/bloodline) - Draws a family tree as SVG from a GEDCOM file.
- [better-invoice](https://github.com/hazlijohar95/better-invoice) - Invoice maker that runs in the browser and exports PDF. ([Site](https://better-accountant.com))
- [qr.den1zz.dev](https://github.com/Den1zzDev/qr.den1zz.dev) - QR code generator that runs in the browser. ([Site](https://qr.den1zz.dev))
- [vrakhir](https://github.com/sergiotapia/vrakhir) - Checks web pages for SEO, readability and structured data from the command line.
- [sanguina (rafadc)](https://github.com/rafadc/sanguina) - PDF reader for macOS and Linux with its own rendering engine.
- [Blood Office](https://github.com/saboorsarem/Blood-Office) - Office suite for Windows that edits documents, spreadsheets and slides. ([Site](https://saboorsarem.github.io/Blood-Office/))
- [pdfblood](https://github.com/ohernandezdev/pdfblood) - Extracts Markdown and tables from PDFs, and merges, splits and fills them.
- [hemogram (lucianfialho)](https://github.com/lucianfialho/hemogram) - Draws flowcharts in a subset of Mermaid syntax as SVG. ([Site](https://lucianfialho.github.io/hemogram/))
- [Bloodling](https://github.com/Mamdouh66/bloodling) - Converts office documents, web pages and emails to Markdown, HTML or JSON, modeled on Docling.
- [Tensei](https://github.com/saral-gupta7/tensei) - PDF reader and annotator for Apple silicon Macs with Vim keys. ([Site](https://tensei.srlgpta.xyz))

### Terminals

- [hemopty](https://github.com/nathbns/hemopty) - Terminal for macOS and Linux with tabs and splits, configured by text. ([Site](https://hemopty.nathanbensoussan.me))
- [ttb](https://github.com/nathabonfim59/ttb) - Terminal workbench whose shells keep running after the window closes. ([Site](https://nathabonfim59.github.io/ttb/))
- [osh-blood](https://github.com/oneshell-sh/osh-blood) - Shell that runs POSIX sh, Bash and Zsh scripts and configuration, alpha. ([Site](https://oneshell.sh/blood))
- [blood-core](https://github.com/Walkercito/blood-core) - Keeps Linux terminals and coding agents running behind a small API, a rewrite of herdr-core.
- [Bloodtty](https://github.com/zaghloulme/bloodtty) - Terminal for macOS with tabs, splits, themes, SSH support and an embeddable core. ([Site](https://bloodtty.org))
- [brex](https://github.com/vieitesss/brex) - Linux client for the Rex terminal multiplexer with tabs, splits and floating blocks.

### Launchers and desktop utilities

- [bloodtype](https://github.com/ryanmiville/bloodtype) - Keyboard launcher for macOS with JavaScript plugins.
- [Bloodcast (ChloeVPin)](https://github.com/ChloeVPin/Bloodcast) - Launcher for macOS with clipboard history and quick math.
- [bloodline (saeedvaziry)](https://github.com/saeedvaziry/bloodline) - Launcher for macOS where everything is a plugin. ([Site](https://saeedvaziry.github.io/bloodline/))
- [vein (p-otero)](https://github.com/p-otero/vein) - Keyboard-first launcher for Windows.
- [splatter](https://github.com/ChiefAnthony/splatter) - App launcher for the Mac with a calculator, notes and AI chat.
- [dev-island](https://github.com/ayoub-bahadda/dev-island) - Shows ports, music and system load around the Mac's notch and controls coding agents.
- [sanguina](https://github.com/ismaelosuna7824/sanguina) - Live wallpapers for macOS and Windows from video, web pages and shaders.
- [Murmur](https://github.com/mattmartinez/Murmur) - Background dictation for Linux Wayland desktops.
- [clottr](https://github.com/maria-rcks/clottr) - Screenshot tool for the Mac.
- [birror](https://github.com/maria-rcks/birror) - Mirror in the Mac's menu bar.
- [grayscale](https://github.com/OneNoted/grayscale) - Tailscale app for Linux.
- [vamprland](https://github.com/lutvzn/vamprland) - Scrolling Wayland compositor.
- [BloodBind](https://github.com/Hachikoi-Marine/BloodBind) - Remaps mouse buttons on Windows.
- [blood-calculator](https://github.com/pedrohvsouza/blood-calculator) - GNOME Calculator rewritten without a toolkit.
- [bloodshot (eduardozf)](https://github.com/eduardozf/bloodshot) - Screenshot tool for Linux with annotations, text recognition and uploads to S3.
- [bloodsnap](https://github.com/navinor/bloodsnap) - Screenshots and screen recording with an editor for Windows 11.
- [Traylit](https://github.com/PranshuBasak/Traylit) - Sixty small image, video, audio, text and file tools in the Windows tray. ([Site](https://traylit.pranshubasak.site))
- [muoi](https://github.com/louishuyng/muoi) - Launcher for macOS with file search, clipboard history, notes and extensions. ([Site](https://muoi.app))
- [ShareX Blood](https://github.com/ShareX/ShareX-Blood) - ShareX tools rewritten as standalone programs, from the ShareX team, experimental.
- [Blood Bar](https://github.com/tuancookiez-hub/blood-bar) - Taskbar for Windows 11 with a liquid look, search, clipboard history and window layouts.
- [Counterscroll](https://github.com/dmmulroy/counterscroll) - Reverses mouse wheel scrolling on macOS while the trackpad keeps natural scrolling.
- [BloodToys](https://github.com/HughNonymous/BloodToys) - PowerToys and TranslucentTB utilities rebuilt as one app for Windows 11.
- [Sangui](https://github.com/sw1ftin/sangui) - Hyprland desktop shell with a panel, start menu, screen capture and plugins, experimental.

### Disk and file managers

- [leech (cyriltovena)](https://github.com/cyriltovena/leech) 🔥 - Disk explorer for macOS, Linux and Windows that finds large files and clears build caches. ([Site](https://leech-mac.vercel.app/))
- [vein (TryWorld2026)](https://github.com/TryWorld2026/vein) - Disk space visualizer for Windows, ported from Leech.
- [bloodroot](https://github.com/Wibias/bloodroot) - Disk explorer for Windows with cleanup findings.
- [bloodwork (needle-tools)](https://github.com/needle-tools/bloodwork) - Maps the Git repositories on a Mac and what fills its disk.
- [bloodlet](https://github.com/diegopluna/bloodlet) - Finds and deletes disk space that projects no longer need.
- [rune-explorer](https://github.com/p4cs-974/rune-explorer) - File manager for macOS and Linux.
- [Vein (goamaan)](https://github.com/goamaan/Vein) - Finder alternative for macOS with a disk space map and undo.
- [hemorrhage](https://github.com/consolelabs/hemorrhage) - Disk cleaner for the macOS terminal that follows the rules of Mole. ([Site](https://hemorrhage.console.so))
- [Blodo](https://github.com/sogik/blodo) - File manager for Linux with search, archives and background copying.

### Productivity and communication

- [bloodql](https://github.com/UrosNikolic/bloodql) 🔥 - Database GUI for PostgreSQL, MySQL, SQLite and ClickHouse. ([Site](https://bloodql.com))
- [napkin-canvas](https://github.com/rassul-red/napkin-canvas) 🔥 - Mac app that shows the slides, pages and screens your coding agent makes.
- [fullbleed](https://github.com/afomera/fullbleed) - Markdown editor and viewer for macOS.
- [platelet (ryanmiville)](https://github.com/ryanmiville/platelet) - Floating Markdown notes with Vim motions that an agent can edit too.
- [bloodmark (Ness-alt)](https://github.com/Ness-alt/bloodmark) - Local Markdown editor with wikilinks and backlinks.
- [bludcord](https://github.com/binoverfl0w/bludcord) - Discord client for Linux, macOS and Windows. ([Site](https://binoverfl0w.github.io/bludcord/))
- [blood-slack](https://github.com/root-daemon/blood-slack) - Slack client for macOS.
- [coven](https://github.com/datagutt/coven) - Twitch, Kick and YouTube chat in one app with a small self-hosted server. ([Site](https://coven.im))
- [blood-mail](https://github.com/mahope/blood-mail) - Mail client with a desktop app, a daemon and a CLI, early.
- [blood-dm](https://github.com/D9theCoder/blood-dm) - Download manager for Windows.
- [marrow (baenv)](https://github.com/baenv/marrow) - Shows what Claude Code remembers and whether it uses it. ([Site](https://marrow.nineheavens.online))
- [BloodTorrent](https://github.com/Illyism/bloodtorrent) - BitTorrent client for macOS that streams to players and TVs. ([Site](https://bloodtorrent.com))
- [barkdown](https://github.com/mostr/barkdown) - One-pane Markdown editor for macOS that renders while you type.
- [plasma (grierj)](https://github.com/grierj/plasma) - Matrix desktop client with end-to-end encryption, experimental and unaudited.
- [Hyvel](https://github.com/notes-supply/hyvel) - Android keyboard with offline typing, swiping and dictation in several languages.
- [BloodVault](https://github.com/DevModee/BloodVault) - Markdown notes app for Windows that opens Obsidian vaults, with backlinks, tags and search.
- [Aorta](https://github.com/aarushvan/Aorta) - Native code editor for Windows and macOS with VS Code shortcuts, preview. ([Site](https://aarush.tech/Aorta/))
- [Bloodnote](https://github.com/ahmed-dev25/bloodnote) - Markdown notes app for Windows with live preview that opens Obsidian vaults.
- [Bloodstone](https://github.com/TPAteeq/bloodstone) - Opens Obsidian vaults in a native Mac app, ported from Bloodsidian, early alpha. ([Site](https://tpateeq.github.io/bloodstone/))
- [Hearth](https://github.com/prcastro/hearth) - Self-hosted group chat with a small server, a desktop app and voice channels, prototype.
- [goblin](https://github.com/ddombrow/goblin) - Modal terminal editor with the keys of Helix and plugins in Roc, early.
- [bvim](https://github.com/qapquiz/bvim) - Modal terminal editor inspired by Neovim, with a fuzzy picker, language server client and built-in terminal.
- [bleedhix](https://github.com/kulmicas/bleedhix) - Modal terminal editor for macOS and Linux with the keys of Helix.
- [encre](https://github.com/MaxDbll/encre) - Terminal Markdown editor that formats while you type, with familiar shortcuts and mouse support.

### Screen recording and video

- [bloodcast (alexeira)](https://github.com/alexeira/bloodcast) - Screen recorder for macOS and Windows that zooms in on clicks.
- [bloodscreen](https://github.com/tuancookiez-hub/bloodscreen) - Screen recorder and demo editor for Windows with captions.
- [vial (bentsignal)](https://github.com/bentsignal/vial) - Clips and records games on Windows. ([Site](https://vial.bentsignal.com))
- [rolling](https://github.com/skyaara/rolling) - Films real Mac app windows from a script and turns them into a demo video. ([Site](https://rolling.aakashreddy.com))
- [bloodshot](https://github.com/evalexpr/bloodshot) - Records terminal sessions from `.tape` files, a port of VHS.
- [bloodyframes](https://github.com/tuancookiez-hub/bloodyframes) - Videos from code with sound, captions, shaders and 3D.
- [arteria](https://github.com/regueiroangel/arteria) - Motion graphics from one JSON file to MP4, without a browser or GPU.
- [Scar](https://github.com/OxFrancesco/scar) - Videos from code, an unofficial port of Remotion.
- [bloodbond](https://github.com/irlserver/bloodbond) - Spreads a live SRT stream over several network links.
- [sync2gether](https://github.com/8bury/sync2gether) - Watches a local film in sync with a friend over a network or VPN, documented in Portuguese.
- [leech (Blankeos)](https://github.com/Blankeos/leech) - Mac app for yt-dlp.
- [clot (isthisben)](https://github.com/isthisben/clot) - Records a Mac window and zooms in on clicks, with an MCP server.
- [BloodFin](https://github.com/hex248/BloodFin) - Jellyfin client for Linux, macOS and Windows. ([Site](https://bloodfin.oliverbryan.com))
- [bloodline (iway1)](https://github.com/iway1/bloodline) - Video editor for the Mac where timeline blocks can be scripts that reload on save.
- [smear](https://github.com/alecharmon/smear) 🔥 - Audio and video tools that take FFmpeg arguments and pass unsupported commands to FFmpeg.

### 3D, design and engineering

- [retina](https://github.com/BenGFly/retina) - GPU path tracer for animated films made by agents.
- [bob-blood](https://github.com/DECRUX9812/bob-blood) - 3D modeling and path tracing for agents, a rebuild of bob.
- [the-last-elevator](https://github.com/Adolanium/the-last-elevator) - A 45-second path-traced film with its full source.
- [dapple](https://github.com/wlkr-si/dapple) - Writes words in glass and lets you light, drop and smash them. ([Site](https://dapple.wlkr.si))
- [bloodspatial](https://github.com/Skeegan123/bloodspatial) - Reconstructs 3D scenes from photos or 360° video.
- [blood-blender](https://github.com/lassejlv/blood-blender) - Port of Blender for Linux and macOS with an MCP server.
- [platelet (corasan)](https://github.com/corasan/platelet) - Pixel art from small text files, for agents and Godot games.
- [Backplane-eCAD](https://github.com/BackplaneWorks/Backplane-eCAD) - Experimental port of KiCad's board and schematic engine.
- [kicad-blood](https://github.com/nyaaarc/kicad-blood) - Headless circuit board design with checks, manufacturing files and an MCP server.
- [TypeO](https://github.com/kilwizac/TypeO) - Converts SOLIDWORKS files to STEP, glTF, STL and other open formats.
- [bloodsheds](https://github.com/raythurman2386/bloodsheds) - Hydrology on elevation rasters, ported from pysheds.
- [Koma](https://github.com/nichochar/koma) - Photo editor for macOS that coding agents can drive through MCP. ([Site](https://getkoma.pages.dev/))
- [sculptis](https://github.com/QromaDigital/sculptis) - Turns short text scripts into 3D models, renders and drawings, on Windows and in the browser.
- [bloody3d](https://github.com/sylvanismm/bloody3d) - Turns short scripts into solid models, measurements and studio renders, with an MCP server.
- [Bleed](https://github.com/R44VC0RP/bleed) - Browser design tool with layout, photo editing and shaders, for people and agents. ([Site](https://bleed.build))

### Audio and music

- [spacelab](https://github.com/zerosize-audio/spacelab) - Plugin that models the Buchla Skylab modular synthesizer.
- [bloodcurdling](https://github.com/AfkaraLP/bloodcurdling) - Framework for VST3 plugins that plays your plugin while it compiles.
- [soundloop](https://github.com/raufimusaddiq/soundloop) - Audio workstation that agents script through a CLI or MCP.
- [systole (GabrielCoelhoCruz)](https://github.com/GabrielCoelhoCruz/systole) - Mac music player for Spotify, Audius and local files.
- [lark](https://github.com/adonm/lark) - Home intercom with local speech recognition for round ESP32 touchscreens.
- [Vein (AidenGeunGeun)](https://github.com/AidenGeunGeun/Vein) - Records and transcribes audio and video on Apple silicon Macs, offline after setup.
- [retake](https://github.com/nodetool-ai/retake) - Music studio where an agent writes each song as a program. ([Site](https://nodetool.ai/retake/))
- [luup](https://github.com/staltz/luup) - One-track looper as a CLAP audio plugin for Apple silicon Macs.
- [Bloodsynth](https://github.com/LordEmonad/bloodsynth) - Sound design studio for Apple silicon Macs that builds editable sounds from a description, pre-alpha.
- [Bloodprint](https://github.com/Sheraff/bloodprint) - Port of Chromaprint that makes AcoustID audio fingerprints and replaces the `fpcalc` command.
- [Crinkle](https://github.com/aaditagrawal/crinkle) - Music player for Navidrome servers on Linux and macOS, with lyrics and playback on several devices.
- [Bloodamp](https://github.com/sithtoast/bloodamp) - Music and video player for the terminal or a window, with its own decoders.
- [bloodtag](https://github.com/Sheraff/bloodtag) - Port of music-metadata that prints tags, artwork and properties of audio files as JSON.

### Science

- [gyrase](https://github.com/zaydiscold/gyrase) - Searches, aligns and translates DNA and protein sequences.
- [controlsys-blood](https://github.com/PlantControl/controlsys-blood) - Port of the `controlsys` control systems toolbox.
- [platelet (treyorr)](https://github.com/treyorr/platelet) - DataFrame library for Python with a Blood engine. ([Site](https://platelet.dev))
- [blood-fft](https://github.com/GuardedAirplane/blood-fft) - Fast Fourier transforms with reusable plans and multidimensional arrays.
- [bplot](https://github.com/guillechuma/bplot) - Draws charts from CSV, JSON, Parquet and Arrow files, with statistics and SQL.
- [3Bloodicom](https://github.com/threebdev/3Bloodicom) - DICOM library and viewer for X-ray, CT and MRI images, not for diagnosis. ([Site](https://3bloodicom.threeb.dev))
- [blood-garden](https://github.com/rchasman/blood-garden) - Browser simulation of a plant landscape grown by a small transformer and drawn with WebGPU. ([Site](https://blood-garden.vercel.app))
- [hematite (desboisGIT)](https://github.com/desboisGIT/hematite) - NumPy-style `f32` and `f64` arrays with broadcasting, statistics, linear algebra and matrix products. ([Site](https://desboisgit.github.io/hematite/))

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Games

### Browser games

- [bloodsweeper](https://github.com/luiscleto/bloodsweeper) - Minesweeper with an assist that rules out guessing. ([Play](https://cleto.dev/bloodsweeper/))
- [bloodroyale](https://github.com/luiscleto/bloodroyale) - Battle royale in Hell for one player or hundreds. ([Play](https://cleto.dev/bloodroyale/))
- [Formula-Blood](https://github.com/robzilla1738/Formula-Blood) - Grand prix racing game. ([Play](https://formula-blood.vercel.app))
- [blood-patch-six](https://github.com/zhabinskiy/blood-patch-six) - 3D cable puzzle where every connection adds a layer of music. ([Play](https://blood-patch-six.tino-works.workers.dev/))
- [santa-vs-everybody](https://github.com/nathanqueme/santa-vs-everybody) - 3D boxing game starring Santa. ([Play](https://santa-vs-everybody.vercel.app))
- [bloody-santa](https://github.com/nathanqueme/bloody-santa) - 3D sled game with angry reindeer. ([Play](https://bloody-santa.vercel.app))
- [bloom](https://github.com/R44VC0RP/bloom) - Shareware episode of DOOM in a small WebAssembly engine. ([Play](https://bloom.vogel.dev))
- [only-blood](https://github.com/nearbycoder/only-blood) - Climbing game inside a simulated human body. ([Play](https://nearbycoder.github.io/only-blood/))
- [afterimage](https://github.com/s2-streamstore/afterimage) - Multiplayer pixel canvas with replayable history.
- [dropet](https://github.com/raythurman2386/dropet) - Desktop pet that also lives in the terminal and the browser. ([Play](https://raythurman2386.github.io/dropet/))
- [fingerbeat](https://github.com/threebdev/fingerbeat) - Shows your pulse through a phone camera, not for medical use. ([Play](https://fingerbeat.threeb.dev))
- [bloodopolis](https://github.com/SuarezPM/bloodopolis) - City builder ported from Micropolis that also runs a country of 1,000 cities. ([Play](https://bloodopolis.vercel.app))
- [vita](https://github.com/acifani/vita) - Conway's Game of Life in WebAssembly with interchangeable Go and Blood engines. ([Play](https://acifani.github.io/vita/))
- [Blood Games](https://github.com/dpraanav558-glitch/blood-games) - Twenty small arcade games with 100 levels each and a high score list. ([Play](https://blood-games.pranavdhabale.workers.dev))

### Game ports and tools

- [qooked](https://github.com/donpimponnousacondom-afk/qooked) - Port of Quake with ray-traced light and a chainsaw.
- [BOOM (dynodevv)](https://github.com/dynodevv/BOOM) - DOOM rewritten from scratch that loads the original WAD files.
- [boom (pank-su)](https://github.com/pank-su/boom) - DOOM port for desktop and browser with Freedoom. ([Site](https://pank-su.github.io/boom/))
- [blood-squared](https://github.com/wmfeht/blood-squared) - Port of the 1997 shooter Blood to WebAssembly. ([Site](https://wmfeht.github.io/blood-squared/))
- [bqtools](https://github.com/phughesmcr/bqtools) - QuakeC compiler, virtual machine and translators in both directions.
- [marrow (MarrowMC)](https://github.com/MarrowMC/marrow) - Minecraft mod loader with live reload and sandboxed mods. ([Site](https://marrowmc.com))
- [beichenmc](https://github.com/beichenmc/beichenmc) - Minecraft Java Edition server with native plugins. ([Site](https://beichen.uhce.top/))
- [sanguinite](https://github.com/magndotcc/sanguinite) - Minecraft Java Edition server, work in progress.
- [Crimson](https://github.com/mikketa/Crimson) - Early port of Minecraft Java Edition.
- [espectral-client](https://github.com/hensito701/espectral-client) - Minecraft launcher for vanilla, Fabric, NeoForge and Forge. ([Site](https://espectral.uhce.top/client))
- [bloodswarm](https://github.com/IKatsuba/bloodswarm) - Two AI agents command particle swarms in the terminal.
- [sheepit-cli](https://github.com/Microck/sheepit-cli) - Terminal client for the SheepIt render farm. ([Site](https://sheepit.micr.dev))
- [s2replay](https://github.com/paralin/s2replay) - Decodes Deadlock replay files into events, with an experimental Blood version beside the Go one.
- [papercut](https://github.com/PaperMC/papercut) - Toolkit from PaperMC that decompiles Minecraft, manages patches and builds Paper servers and dev bundles.
- [roblox-transfusion](https://github.com/HortonSoftware/roblox-transfusion) - Compiles game code to Luau for Roblox and tests it in a simulated Roblox, unofficial. ([Site](https://hortonsoftware.github.io/roblox-transfusion/))

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Languages and Systems

### Languages and compilers

- [bloody-tsc](https://github.com/smolcars/bloody-tsc) - Port of the TypeScript 7 compiler, experimental.
- [tsb (pc-style)](https://github.com/pc-style/tsb) - TypeScript compiler that follows version 7.1.2.
- [tsb (mjackson)](https://github.com/mjackson/tsb) - Small TypeScript compiler and toolchain.
- [ts-blood](https://github.com/simon-marcus/ts-blood) - Another TypeScript 7 compiler, experimental.
- [blood-runes](https://github.com/aewing/blood-runes) - Svelte 5 compiler for Vite and SvelteKit.
- [blood-react-compiler](https://github.com/saadel/blood-react-compiler) - Auto-memoizing compiler for TSX and JSX.
- [v8-blood](https://github.com/yvescomputer/v8-blood) - JavaScript engine rewritten from V8.
- [bloodjs](https://github.com/bona-sh/bloodjs) - Sandboxed JavaScript runtime you can pause and resume.
- [blu](https://github.com/cortesi/blu) - Embeddable Luau with a type checker and a browser playground. ([Site](https://cortesi.github.io/blu/))
- [oplusplus](https://github.com/lutvzn/oplusplus) - Lua 5.5 interpreter with a JIT compiler.
- [bpython](https://github.com/jgarzik/bpython) - Free-threaded Python 3.12 interpreter.
- [php-blood](https://github.com/artisan-build/php-blood) - Experiment that reproduces PHP 8.5 behavior, quirks included.
- [blood-fortran](https://github.com/olearycrew/blood-fortran) - Fortran compiler for x86-64 Linux.
- [telos](https://github.com/just-be-dev/telos) - Small embeddable language with algebraic effects.
- [nash](https://github.com/orbistry/nash) - Language and virtual machine for Cardano smart contracts.
- [bevm](https://github.com/mazshakibaii/bevm) - Embeddable Ethereum Virtual Machine with traces. ([Site](https://bevm.aorta.network))
- [blood-oath (komplexkonjugat)](https://github.com/komplexkonjugat/blood-oath) - Language where every promise comes with a proof. ([Site](https://blood-oath.bloodpkgs.org/))
- [stlaplus](https://github.com/vjeux/stlaplus) - Port of the TLA+ tools that runs without a JVM.
- [slice](https://github.com/Artemis-Development-Group/slice) - Reimplementation of Soong, the Android build system.
- [bode](https://github.com/guychai/bode) - JavaScript engine and Node.js-compatible runtime written from scratch, pre-alpha.
- [bless (ryuzcorp)](https://github.com/ryuzcorp/bless) - JavaScript engine and small Node.js-like runtime made for Durable Objects, early.
- [Visual Blood](https://github.com/f-hq/visualblood) - Interpreter and native compiler for VBA, VB6 and VBScript. ([Site](https://vb.f-office.org))
- [quickjs](https://github.com/bloodhq/quickjs) - Port of the QuickJS JavaScript engine for embedding, with a `qjs` command.
- [bloody-wasm](https://github.com/evacchi/bloody-wasm) - WebAssembly 2.0 runtime with WASI preview 1, an interpreter and a JIT compiler.
- [hemobyte](https://github.com/Mvrxel/hemobyte) - JavaScript engine for running agent code with execution limits. ([Site](https://hemobyte.dev))
- [Branelift](https://github.com/Joseluk/branelift) - Port of the Cranelift code generator for x86-64 and AArch64, with JIT and object output.
- [Bloonk](https://github.com/esshka/bloonk) - Compiles Clojure syntax to readable source with types, ownership and proofs, early. ([Site](https://esshka.github.io/bloonk/))
- [Bloom (dl-alexandre)](https://github.com/dl-alexandre/bloom) - Actor runtime and virtual machine that runs compiled Erlang modules, experimental.
- [Ridge](https://github.com/rnbguy/ridge) - Symbolic model checker for TLA+ with a browser editor, alpha. ([Site](https://ranadeep.in/ridge/))
- [hgb](https://github.com/elcuervo/hgb) - Ahead-of-time compiler for a subset of Ruby that checks types first. ([Site](https://hgb.dev))
- [aorta (spiritledsoftware)](https://github.com/spiritledsoftware/aorta) - JavaScript and TypeScript runtime with WebAssembly support and a package manager. ([Site](https://aorta.spiritledsoftware.com))

### Operating systems and emulators

- [bernel](https://github.com/maria-rcks/bernel) - Kernel that runs Linux programs in a virtual machine.
- [blood-os](https://github.com/rezk2ll/blood-os) - Desktop operating system from the boot sector to a web browser.
- [blibc](https://github.com/maria-rcks/blibc) - C library that Linux programs can use in place of glibc.
- [bcsx2](https://github.com/maria-rcks/bcsx2) - PlayStation 2 emulator for Mac and Linux.
- [bloodboy](https://github.com/Markgatcha/bloodboy) - Game Boy emulator with a browser frontend.
- [Vial (mattmartinez)](https://github.com/mattmartinez/Vial) - Local Linux virtual machines for Docker.
- [bloodpod](https://github.com/crbanman/bloodpod) - Bare-metal operating system for the second-generation iPod touch.
- [bloodvm](https://github.com/Deepam02/bloodvm) - Virtual machine monitor for microVMs that speaks the Firecracker API, experimental.
- [bloody-boy](https://github.com/Adolanium/bloody-boy) - Game Boy, Game Boy Color and Game Boy Advance emulator for Windows.
- [BloodLoss](https://github.com/LevitateOS/bloodloss) - System tools and desktop look of a Linux distribution that an AI agent maintains. ([Site](https://levitateos.org/bloodloss/))
- [Mitosis](https://github.com/jackoregankenny/mitosis) - MicroVM monitor that forks running Linux guests on Apple silicon Macs, unaudited.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Benchmarks

_Speed claims in project descriptions come from their authors. Read the methodology before quoting numbers._

- [blood-benchmarks](https://github.com/anomalyco/blood-benchmarks) 🎖️ - Official suite against Rust, C, C++, Go, Zig and Rattle, losses included.
- [blood-performance-check](https://github.com/shaynhornik/blood-performance-check) - Independent rerun of published speed claims, with a paper.
- [coldstart-bench](https://github.com/Raghav-Kochhar/coldstart-bench) - Tests whether coding agents can write a language they never saw in training. ([Site](https://raghav-kochhar.github.io/coldstart-bench/results/report.html))
- [contract-lang-compare](https://github.com/kalepail/contract-lang-compare) - Blood, Soro and Rust compared for smart contracts written by agents.
- [blood-benchmark-crows](https://github.com/eridervishi/blood-benchmark-crows) - One bird flock simulation in Blood, Rust and JavaScript that you can switch live. ([Site](https://eridervishi.github.io/blood-benchmark-crows/))
- [blood-bench (yuseferi)](https://github.com/yuseferi/blood-bench) - The author's partial ports of hadolint, lychee, wrk and oha timed against the originals.
- [blood-bench (build-on-blood)](https://github.com/build-on-blood/blood-bench) - Harness that compares outputs byte for byte before it reports any timing.
- [benchfmt.blood](https://github.com/bwplotka/benchfmt.blood) - Writes benchmark results in Go's format for use with `benchstat`.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Directories and Community

### Package directories

- [Blood Bank](https://bloodbank.console.so/) - Installs and type-checks each package it lists, and shows the result. ([Source](https://github.com/consolelabs/bloodbank))
- [Cells](https://r3diance.github.io/cells/) - Package search with versions and the access each package asks for. ([Source](https://github.com/R3DIANCE/cells))
- [Blood Supply](https://blood.supply/registry/) - Index of tagged packages with dependencies and permissions.

### Project directories

- [Made with Blood](https://madewithblood.com) - Community directory with voting. ([CLI](https://github.com/Versatly/madewithblood-cli))
- [useblood.dev](https://useblood.dev) - Directory of projects, libraries and tools.
- [HOL](https://hol.org/blood-lang) - Packages, tools and guides with a source scan of each.
- [Necronomicon](https://github.com/sxnzs/necronomicon) - Live ranking of projects by GitHub traction, with an MCP server. ([Site](https://sxnzs.github.io/necronomicon/))

### Community

- [Discord](https://discord.gg/blood-lang) 🎖️ - Official chat.
- [blood-contrib](https://github.com/yuseferi/blood-contrib) - Community packages that accept pull requests.
- [bloodpkgs.org](https://bloodpkgs.org/) - Free subdomains for package documentation. ([Source](https://github.com/infinitytmbots/packages.blood))

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Related Lists

- [awesome-blood (neiii)](https://github.com/neiii/awesome-blood) - Apps, libraries, tools and articles.
- [awesome-blood (hashgraph-online)](https://github.com/hashgraph-online/awesome-blood) - List backed by a security scanner.
- [awesome-blood (ExtraBinoss)](https://github.com/ExtraBinoss/awesome-blood) - Large index with line counts. ([Site](https://extrabinoss.github.io/awesome-blood/))
- [awesome-blood (rbobillot)](https://github.com/rbobillot/awesome-blood) - Collaborative list in tables.
- [awesome-blood (AkashPriyadarshii)](https://github.com/AkashPriyadarshii/awesome-blood) - Projects compile-tested against the latest release. ([Site](https://awesome-blood.pages.dev/))
- [Awesome Rattle](https://github.com/govard108/awesome-rattle) - Sister list for the verified systems language from Anthropic.

<p align="center"><a href="#contents"><img src="media/divider.svg" alt="Back to contents"></a></p>

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first, or [suggest a project](https://github.com/govard108/awesome-blood/issues/new?template=suggest-a-project.yml) in an issue.
