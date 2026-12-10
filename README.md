<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="./assets/hero-mobile.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/hero.png">
  <source media="(max-width: 600px)" srcset="./assets/hero-mobile.gif">
  <img src="./assets/hero.gif" width="960" alt="Tohru — Software Engineering / Hardware Verification. Waseda University · Kimura Lab. Focus: digital design, verification, optimization.">
</picture>

# Hi, I'm Tohru.

I'm pursuing a master's degree at **Waseda University**'s Graduate School of Information, Production and Systems, following my studies in Software Engineering at **Xiamen University**.

My work spans Linux systems, backend engineering, and applied AI, with a focus on software reliability, rigorous testing, and reproducible evaluation. At Kimura Lab, I'm exploring LLM-assisted hardware verification.

**Connect:** [Email](mailto:suyanyu.cs@gmail.com) · [University email](mailto:yanyu.su@toki.waseda.jp) · [LinkedIn](https://www.linkedin.com/in/tohru-watanabe) · [DEV Community](https://dev.to/tohrusu) · [ORCID](https://orcid.org/0009-0002-5960-6106)

## Current focus

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/prompt.svg">
  <img src="./assets/prompt.gif" width="24" height="16" alt="">
</picture> <strong>Currently</strong>

My current research explores how RTL static analysis and large language models can support the generation of SystemVerilog Assertions (SVA) from structural information and independent design specifications.

I'm investigating how to evaluate generated assertions beyond syntactic correctness, with an emphasis on specification consistency and defect detection.

Alongside my research, I continue to work on Linux systems, developer tooling, and open-source software, emphasizing correctness, regression testing, and reproducibility.

## Experience

- **Rakuten Group · Software Engineering Intern** — Built search features and interfaces using Flask and React/TypeScript.
- **DENSO · Automotive SoC Intern** — Investigated system wake-up latency and performance using C.
- **TokiTech · Web Developer** — Developed web applications with Spring Boot, Vue.js, and relational databases.
- **BitMeta Technology (China) · Frontend Development Intern** — Contributed to website development and maintenance.
- **ADK Holdings · Data Science Camp** — Analyzed consumer data and developed a retail marketing strategy.

## Featured projects

- **[RoomShelf](https://github.com/TohruSu/roomshelf-catalog-explorer)** · React, Flask, SQLite — Full-stack furniture catalog with search, comparison, and favorites.
- **[Linux Wake-up Latency Benchmark](https://github.com/TohruSu/linux-wakeup-latency-benchmark)** · C/POSIX, Python — Measure Linux scheduling latency with reproducible benchmarks.
- **[RepoPort](https://github.com/TohruSu/RepoPort)** · Python, Git — Detect filename portability issues across operating systems.
- **[Jetson Multimodal Emergency Detection](https://github.com/TohruSu/jetson-multimodal-emergency-detection)** · Python, Jetson Nano — Combine pose, speech, and depth cues for emergency alerts.
- **[Autonomous Tractor Navigation](https://github.com/TohruSu/autonomous-tractor-navigation-sim)** · C#, .NET — Simulate and compare autonomous path-tracking controllers.

<details>
<summary>More projects (2)</summary>

- **[PathReplay](https://github.com/TohruSu/PathReplay)** · React, TypeScript — Visualize and replay 2D trajectories from CSV files.
- **[RunMatrix](https://github.com/TohruSu/RunMatrix)** · React, TypeScript — Compare JUnit test reports with an interactive status matrix.

</details>

## Open-source contributions

- **pyinfra** · [#2107](https://github.com/pyinfra-dev/pyinfra/pull/2107), [#2115](https://github.com/pyinfra-dev/pyinfra/pull/2115) — Fix APT package detection and eliminate unnecessary provider lookups for installed packages.
- **Commitizen** · [#2128](https://github.com/commitizen-tools/commitizen/pull/2128) — Respect Git's `core.eol` setting across version providers.
- **FluentMigrator** · [#2479](https://github.com/fluentmigrator/fluentmigrator/pull/2479) — Ensure consistent line endings in database descriptions across operating systems.
- **Pester** · [#3063](https://github.com/pester/Pester/pull/3063) — Resolve relative repository roots against the PowerShell session location.
- **Box** · [#363](https://github.com/cdgriffith/Box/pull/363) — Fix YAML parsing error handling when optional YAML dependencies are unavailable.
- **remoteStorage.js** · [#1453](https://github.com/remotestorage/remotestorage.js/pull/1453) — Prevent stale asynchronous Dropbox configuration results from corrupting connection state.
- **dotnet-outdated** · [#878](https://github.com/dotnet-outdated/dotnet-outdated/pull/878) — Fix central package file discovery when ancestor directories cannot be enumerated.
- **argcomplete** · [#579](https://github.com/kislyuk/argcomplete/pull/579) — Preserve tilde-prefixed directory completions.
- **flake8-bugbear** · [#619](https://github.com/PyCQA/flake8-bugbear/pull/619) — Improve exception-initializer analysis.
- **py_webauthn** · [#301](https://github.com/duo-labs/py_webauthn/pull/301) — Fix validation and exception handling for credential public keys with missing COSE members.

<details>
<summary>More contributions (15)</summary>

- **Pode** · [#1827](https://github.com/Badgerati/Pode/pull/1827) — Fix HTTP chunked request parsing when the body arrives after the headers.
- **diff_cover** · [#658](https://github.com/Bachmann1234/diff_cover/pull/658) — Fix changed-line numbering when Git marks a missing final newline.
- **jusText** · [#61](https://github.com/miso-belica/jusText/pull/61) — Fix browser-compatible HTML charset decoding.
- **bump-my-version** · [#465](https://github.com/callowayproject/bump-my-version/pull/465) — Preserve configuration file line endings during version bumps.
- **docformatter** · [#411](https://github.com/PyCQA/docformatter/pull/411) — Correct INI list-option parsing.
- **cog** · [#107](https://github.com/nedbat/cog/pull/107) — Fix creation of single-level output directories when using `-o`.
- **dunamai** · [#122](https://github.com/mtkennerly/dunamai/pull/122), [#120](https://github.com/mtkennerly/dunamai/pull/120) — Fix Git archive metadata discovery and tag parsing.
- **pyjson5** · [#167](https://github.com/dpranke/pyjson5/pull/167) — Fix empty `-c` CLI input handling.
- **pytest-order** · [#277](https://github.com/pytest-dev/pytest-order/pull/277) — Preserve ordering markers across repeated test collection.
- **toml-sort** · [#110](https://github.com/pappasam/toml-sort/pull/110) — Ensure case-sensitive TOML override matching across platforms.
- **Streams-API-Practices** · [#29](https://github.com/ZahidFKhan/Streams-API-Practices/pull/29) — Fix Windows-incompatible filenames and documentation links.
- **flake8-pyi** · [#561](https://github.com/PyCQA/flake8-pyi/pull/561) — Detect redundant negative integer literals in unions.
- **ConfigUpdater** · [#193](https://github.com/pyscaffold/configupdater/pull/193), [#188](https://github.com/pyscaffold/configupdater/pull/188) — Correct missing-section errors and detached-block handling.
- **setuptools-git-versioning** · [#169](https://github.com/dolfinus/setuptools-git-versioning/pull/169), [#168](https://github.com/dolfinus/setuptools-git-versioning/pull/168) — Fix Windows timestamps and hyphenated Git tag parsing.
- **Archy** · [#576](https://github.com/hslee16/Archy/pull/576) — Isolate Git signing settings in tests.

</details>

## Tools I use

### <img src="./assets/languages.svg" width="20" height="20" alt=""> Languages

**Most often:** Python · Java · JavaScript / TypeScript  
**Also:** C / C++ · C#

### <img src="./assets/web.svg" width="20" height="20" alt=""> Web development

Spring Boot · Flask · React · Vue.js  
MySQL · SQLite

### <img src="./assets/systems.svg" width="20" height="20" alt=""> Systems and tooling

Linux/POSIX · PowerShell · Git · GitHub Actions  
Performance measurement · Automated testing · Sanitizers

### <img src="./assets/applied.svg" width="20" height="20" alt=""> Other interests

Computer vision · Depth estimation · Multimodal sensing  
Reinforcement learning · Path-tracking simulation

## Outside of code

I play the piano, enjoy badminton, and occasionally lose track of time editing music videos.

I'm fond of Haruki Murakami's novels and the films of Christopher Nolan and Quentin Tarantino.

Thanks for stopping by! If anything catches your interest, feel free to explore my projects.
