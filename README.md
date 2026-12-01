# Awesome Unkernel [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Projects, tools and demos built on unkernel, a real Linux kernel compiled to WebAssembly.

unkernel boots Linux to a shell in under a second, in a browser tab or from Node. People use it for playgrounds, agent sandboxes, labs, whole desktops, and Linux inside Go, Rust and Cloudflare Durable Objects. This list collects the best of it.

## Contents

- [Official](#official)
- [Agents and sandboxes](#agents-and-sandboxes)
- [Containers and Kubernetes](#containers-and-kubernetes)
- [Operating systems and desktops](#operating-systems-and-desktops)
- [Apps in the browser](#apps-in-the-browser)
- [Playgrounds and interactive docs](#playgrounds-and-interactive-docs)
- [Learning](#learning)
- [Networks and labs](#networks-and-labs)
- [Servers and the edge](#servers-and-the-edge)
- [Mobile](#mobile)
- [Libraries and runtimes](#libraries-and-runtimes)
- [Kernels, images and GPU](#kernels-images-and-gpu)
- [Forks](#forks)
- [Personal sites](#personal-sites)
- [Articles](#articles)
- [Related](#related)
- [Finding new projects](#finding-new-projects)

## Official

- [unkernel](https://github.com/pithings/unkernel) - A real Linux kernel compiled to WebAssembly that boots to a shell in under a second ([try it](https://unkernel.dev/)).
- [unkernel on npm](https://www.npmjs.com/package/unkernel) - The JavaScript SDK, with `unkernel/web` and `unkernel/node` entry points.
- [wland](https://github.com/pithings/wland) - Wayland apps composited in the browser by a compositor in WebAssembly, from the same authors ([demo](https://wland.vercel.app)).

## Agents and sandboxes

- [Airlock](https://github.com/onequbitaway/airlock) - Checks each package before npm, pip, cargo or another package manager installs it, inside a throwaway unkernel machine.
- [Antigravity Play Code](https://github.com/playcodelatam/agy-playcode) - Debian with the Antigravity CLI and a Three.js preview ([demo](https://agy-playcode.vercel.app/)).
- [armory](https://github.com/meillaya/armory) - Snapshot one kernel and restore many ready Linux machines in milliseconds, in Node or the browser.
- [bocal](https://github.com/benoitpetit/bocal) - Disposable Alpine workspaces on unkernel, driven from a CLI or any MCP client.
- [compute-backend-unkernel](https://github.com/egao1980/compute-backend-unkernel) - A fallback sandbox backend for compute-protocol that runs SBCL in unkernel under Node.
- [do-linux-agent](https://github.com/ChakshuGautam/do-linux-agent) - A Claude coding agent and its own Linux VM, together in one Cloudflare Durable Object.
- [durable-linux-code-mode](https://github.com/DaveDushi/durable-linux-code-mode) - Pi Durable's code mode with a whole unkernel Alpine VM as its sandbox.
- [hermes-unkernel-plugin](https://github.com/khayyamsaleem/hermes-unkernel-plugin) - An unkernel terminal backend for Hermes Agent.
- [HermitUI](https://github.com/moooff/HermitUI) - A private, single-file LLM chat in the browser whose agent runs commands in a Linux guest.
- [LEONES](https://github.com/robertosantosx2/LEONES) - An open agent stack whose research notes cover an unkernel inference bridge.
- [Loaner](https://github.com/escalay/loaner) - Disposable Linux machines for AI agents on your own server, with REST, MCP, a TypeScript SDK and an unkernel driver.
- [peerd](https://github.com/NotASithLord/peerd) - A browser-native agent harness that drives your tabs and runs its WebAssembly Linux VMs on unkernel ([site](https://peerd.ai/)).
- [rs-agent-sandbox](https://github.com/edgflow/rs-agent-sandbox) - An agent sandbox in Rust with a DNS allowlist, limits and an audit log, built one lesson per Git tag.
- [seed](https://github.com/vivekhaldar/seed) - The smallest starting point an agent can grow from, runnable in a browser tab with nothing installed.
- [SUSI Builder](https://github.com/susiai/susi_builder_web) - A browser workstation for agentic coding with local models, with a console on an unkernel Debian guest.
- [tablins](https://github.com/baronunread/tablins) - A team of bots living in a browser tab, each with its own files and shell.
- [uncontainer](https://github.com/iddar/uncontainer) - Ephemeral Linux environments for CI, or one per Git worktree for coding agents ([site](https://uncontainer.dev/)).
- [wasmcode](https://github.com/northcutted/wasmcode) - Claude Code and Codex in a Linux VM in a browser tab ([demo](https://northcutted.github.io/wasmcode/)).

## Containers and Kubernetes

- [gr8s](https://github.com/atgreen/gr8s) - Kubernetes in Common Lisp, with browser tabs as nodes.
- [kubewasm](https://github.com/k5njm/kubewasm) - Multi-VM Kubernetes and a KWOK simulator, with a TUI.
- [tabc](https://github.com/fzakaria/tabc) - An OCI runtime that runs each container in its own browser tab.
- [tabernetes](https://github.com/fzakaria/tabernetes) - A Kubernetes cluster whose nodes are browser tabs.
- [timmy](https://github.com/adrianliechti/timmy) - Build and run Linux containers on macOS, Windows and Linux from one executable, with BuildKit and the guest embedded.
- [undocker](https://github.com/taeold/undocker) - Runs unmodified `linux/arm64` Docker and OCI images in a browser tab ([demo](https://undocker.web.app/)).
- [unkernel-compose](https://github.com/pirate/unkernel-compose) - Docker and Docker Compose in one unkernel VM shared across browser tabs.
- [unkernel-docker](https://github.com/luisdavim/unkernel-docker) - A Lima-style VM manager for Docker in unkernel, inside Termux on Android, with no root or KVM.

## Operating systems and desktops

- [Android on WebAssembly](https://github.com/codefather-labs/android-wasm) - AOSP running in the browser on the unkernel kernel, with agent control.
- [Arch Linux in the browser](https://github.com/JeremySu0818/arch.jeremysu0818.github.io) - Runs x86-64 Arch Linux with pacman, networking, SMP and storage that persists between visits ([demo](https://arch.jeremytw.qzz.io/)).
- [devOS](https://github.com/dev1lsconf/devos) - A browser-first Linux desktop.
- [EVE-OS in a tab](https://github.com/zededa/eve-browser) - An EVE-OS edge node in a browser tab, managed by ZEDEDA's orchestration service.
- [Nerves in the browser](https://github.com/SteffenDE/nerves_system_unkernel) - An Elixir Nerves system for unkernel ([demo](https://steffende.github.io/nerves_system_unkernel/)).
- [Neurodesktop Web](https://github.com/neurodesk/neurodesktop.wasm) - An experimental static Neurodesktop: arm64 Debian with LXDE on unkernel's virtio-gpu display.
- [Omarchy in a tab](https://github.com/bjarneo/omarchy-web) - Omarchy (Arch Linux ARM with Hyprland) on virtio-gpu over WebGL2.
- [online-linux](https://github.com/Ember2819/online-linux) - A Debian i3 desktop with Omarchy keybindings that boots instantly in the browser.
- [Raspberry Pi OS for unkernel](https://github.com/gbraad-raspi/rpos-unkernel) - Raspberry Pi OS built to run on unkernel.
- [StrataOS](https://github.com/Maor-404/StrataOS) - A web OS with persistent ext4 storage and a WebAssembly package manager.
- [tabdroid](https://github.com/zxyty/tabdroid) - Android 12 booting in a browser tab, with an AI agent that operates it.
- [trynix](https://github.com/fzakaria/trynix) - Boot anything nixpkgs has ever shipped in your browser, GUI apps included ([site](https://trynix.dev/)).
- [undroid](https://github.com/amersh-io/undroid) - Android 13 in a browser tab through Waydroid on unkernel (README in Korean).
- [Undroid](https://undroid.dev/) - Android 13 (LineageOS 20) in a browser tab that installs arm64 APKs dropped onto it, with WebGL 2 rendering, separate from the undroid above.
- [unkernelos](https://github.com/TheSamLePirate/unkernelos) - A graphical Linux desktop and AI coding studio.
- [vibeOS](https://github.com/caffeinum/vibeOS) - An AI-native desktop where every window is written on demand, with an experimental unkernel engine.
- [WibWob-DOS](https://github.com/j-greig/wibandwob-dos-tvision) - A Turbo Vision "symbient" OS that boots as unkernel's user space.

## Apps in the browser

- [cc-compiler](https://github.com/TheDyXer/cc-compiler) - Real GCC and GDB in a browser tab, with breakpoints, watches and a console.
- [embed-ide](https://github.com/bernoussama/embed-ide) - An embedded development IDE that reaches boards over Web Serial and WebUSB.
- [Emacs in the browser](https://github.com/gudzpoz/emacs.v86.js) - Emacs 31 on a custom Alpine image built with unkernel's guest tooling ([demo](https://play.emacsen.de/)).
- [Flatfish](https://flatfish-ocr.vercel.app/) - A document intelligence workspace that runs OCR inference in a Debian ARM64 guest.
- [FlopaLab](https://github.com/aifadetri/FlopaLab) - Flipper One in the browser, with FlipCTL, KDE Plasma and an isolated virtual network lab.
- [Hyprland Inspector](https://github.com/itpropro/hyprland-inspector) - Inspect a Hyprland config with Hyprland itself running in the browser.
- [lamassu-dashboard](https://github.com/lamassuiot/lamassu-dashboard) - An IoT PKI dashboard with an experimental browser terminal for EST enrollment.
- [Locksmith](https://github.com/orf/locksmith) - A PostgreSQL migration lock inspector whose web version runs PostgreSQL 13–18 client-side in a Web Worker.
- [lp in the browser](https://github.com/johnmilley/lp-in-the-browser) - An unmodified PyQt5 desktop music player, on unkernel and wland.
- [minecode](https://github.com/chendesheng/minecode) - A native aarch64 TUI editor on a pty, with Ghostty as the terminal ([demo](https://chendesheng.github.io/minecode/)).
- [RIDE for Dyalog APL](https://github.com/abrudz/ride-dyalog) - Dyalog's IDE, with the APL interpreter running in your browser.
- [sh](https://github.com/banou26/sh) - A lightweight browser shell with Ghostty and WebVPN.
- [Shiraz](https://github.com/spectre-oss/shiraz) - Runs Android apps without an Android image, with an in-browser APK runner ([demo](https://shiraz.foo/)).
- [sidebyside](https://github.com/michidk/sidebyside) - Opens one URL in Firefox, Chromium, Epiphany and more at once, each a real browser in its own VM ([demo](https://michidk.github.io/sidebyside/)).
- [tab-lab](https://github.com/vitaliiznak/tab-lab) - Linux in a tab with CUDA over WebGPU and an offline Rust toolchain ([demo](https://vitaliiznak.github.io/tab-lab/)).
- [unaws](https://github.com/englishcompiler/unaws) - An AWS emulator in a browser tab, with working RDS and ElastiCache.
- [unkernel-inception](https://github.com/pirate/unkernel-inception) - Runs unkernel inside Chromium inside unkernel, recursively, just for fun.
- [unkernel-nvim](https://github.com/VOD-Studio/unkernel-nvim) - Fullscreen Neovim in the browser.
- [unkernel-tailcat](https://github.com/oaleynik/unkernel-tailcat) - Debian 13 with Ghostty and WireGuard networking, on Cloudflare Workers and R2.
- [unslidev](https://github.com/yuvalkarif/unslidev) - An online Slidev editor running the real Slidev dev server.
- [unsteam](https://github.com/gipapa/unsteam) - Glimmer Meadow and 2048, played in Alpine Linux in your browser.
- [webrobot](https://github.com/ailab-kr/webrobot) - Drive LeRobot SO-101 arms from a browser tab with Linux, Python and LeRobot over Web Serial.
- [XPilot](https://github.com/xpilot-org/xpilot-play) - Classic XPilot 4.5.5 in the browser.

## Playgrounds and interactive docs

- [A Tour of Nix](https://github.com/nixcloud/tour_of_nix) - The interactive Nix tutorial, now evaluating every exercise with a real `nix-instantiate` ([site](https://nixcloud.io/tour/)).
- [FinalCommander](https://github.com/matteobaccan/FinalCommander) - A Norton Commander-style file manager whose try-it page runs the real binary ([demo](https://matteobaccan.github.io/FinalCommander/)).
- [heph](https://github.com/hephbuild/hephbuild.github.io) - The heph build tool's site, with a playground VM on unkernel ([site](https://hephbuild.github.io/)).
- [Jovial](https://github.com/zthxxx/jovial) - A zsh theme whose playground is a real zsh on Alpine in your browser ([playground](https://jovial.zthxxx.me/)).
- [Node-RED web preview](https://github.com/Steve-Mcl/node-red-web-preview) - Demo Node-RED feature branches in the browser.
- [ordo](https://github.com/vrwarp/ordo) - A GitHub Pages demo that runs the real hub unmodified, resumed from a build-time snapshot.
- [rustel-unkernel](https://github.com/tzfm/rustel-unkernel) - Runs rustel studio in a micro Linux VM ([demo](https://rustel-unkernel.vercel.app/)).
- [Traefik docs playground](https://github.com/traefik-workshops/traefik-docs-playground) - Try Traefik's File, Docker and Kubernetes providers in the browser.
- [try-pixi](https://github.com/benmoss/try-pixi) - Try conda-forge packages through pixi in a browser VM.
- [unkernel-node-red](https://github.com/utaani/unkernel-node-red) - Node-RED in your browser, with backup and restore for flows and installed nodes ([demo](https://utaani.github.io/unkernel-node-red/)).
- [x18n.nvim playground](https://github.com/kvoon3/x18n-nvim-playground) - A playground for a Neovim plugin.

## Learning

- [Archive Zero](https://github.com/favzqn/archive-zero) - An interactive computing museum of five working Linux exhibits, with COBOL, SQL and X11.
- [Browser-Linux-Lab](https://github.com/weepwood/Browser-Linux-Lab) - A Linux development environment and computer science lab, in Chinese ([site](https://weepwood.github.io/Browser-Linux-Lab/)).
- [Edorax](https://github.com/devweekends/Edorax) - Project-based learning with shell labs in the browser ([site](https://www.edorax.com/)).
- [Keating](https://github.com/Diogenesoftoronto/keating) - An autoteaching platform whose systems lessons, like file descriptors and page tables, run in a guest ([site](https://keating.help/)).
- [learn-linux](https://github.com/GRCEngClub/learn-linux) - Learn Linux by collecting audit evidence, with hands-on drills ([site](https://grcengclub.github.io/learn-linux/)).
- [lec-bash-lab](https://github.com/lec-org/lec-bash-lab) - 30 Bash exercises in a real in-browser shell, in Chinese ([site](https://lec-org.github.io/lec-bash-lab/)).
- [Linux in the browser (Hebrew)](https://github.com/iftach-instinct/linux-in-browser) - A Linux terminal demo in Hebrew.
- [LLM API exercises](https://github.com/workszop/linux-in-browser) - Beginner exercises on calling a language model API with curl and jq.
- [ops-drill](https://github.com/fishandsheep/ops-drill) - Daily drills on real Linux production incidents, in Chinese.
- [Python Workbench](https://github.com/johnmilley/python-workbench) - Real Python 3 on Linux in the browser, for a first programming course.
- [unkernel-lab](https://github.com/johnmilley/unkernel-lab) - A browser Linux lab for the terminal, programming, operating systems, networking and graphics.

## Networks and labs

- [tabboard](https://github.com/zxyty/tabboard) - A bench of wired-together development boards: unkernel nodes, QEMU machines and microcontrollers.
- [unkernel-demo](https://github.com/Mike5153/unkernel-demo) - A multi-node Raft cluster with a visual chaos-engineering lab.
- [unLAB](https://github.com/gregbell/unlab) - A network lab of several wired-together Linux machines in one tab ([site](http://unlab.run/)).

## Servers and the edge

- [computerplease.dev](https://github.com/southpolesteve/computerplease) - SSH into a persistent Alpine VM keyed to your SSH key, running in a Cloudflare Durable Object.
- [dbsandbox](https://github.com/tsirysndr/dbsandbox) - Isolated PostgreSQL and MariaDB sandboxes with instant ZFS branches.
- [DOOM on Durable Objects](https://github.com/ahmadaccino/doom-on-do) - DOOM on Cloudflare Durable Objects without a container.
- [Durable tmux](https://github.com/TerseAI/Browser-tmux) - A tmux session whose panes are Linux boxes running in Durable Actors.
- [kernbox](https://github.com/patattzel/kernbox) - Multi-user personal Linux playgrounds for Cloudron.
- [linux-please](https://github.com/allthingssecurity/linux-please) - A Linux machine in a Durable Object, with Alpine, a SQLite disk and outbound networking.
- [spore](https://github.com/acoyfellow/spore) - Linux booting in about 21 ms inside a Cloudflare Durable Object.
- [unkernel-for-multiuser](https://github.com/kimws/unkernel-for-multiuser) - Browser-hosted desktops with user accounts and persistent Linux disks.
- [unkernel-rabbitmq](https://github.com/Nsttt/unkernel-rabbitmq) - RabbitMQ 4.3 in a Cloudflare Worker, one broker per Durable Object.
- [unkernel-rust-workers](https://github.com/oscartbeaumont/unkernel-rust-workers) - A Rust and Axum service in Linux on Cloudflare Workers ([demo](https://unkernel-rust-workers.oscartbeaumont.workers.dev/)).
- [unkernel-worker](https://github.com/ivarvong/unkernel-worker) - Linux in Durable Objects with save-and-resume jobs and a small CI service.

## Mobile

- [InkShell](https://github.com/InkDOSHub/InkShell) - An offline Alpine terminal built for Safari on iPad and iPhone.
- [Moshi sandbox](https://github.com/rjyo/moshi-sandbox) - The page, kernel and distro image behind the Moshi iOS app's on-device Linux sandbox.
- [PocketLinux](https://github.com/ksc98/pocketlinux) - A 4-core ARM64 Linux VM app for iPhone and iPad.
- [unk](https://github.com/scientific-cooperative-endfield/unk) - A lightweight Termux-first CLI sandbox manager.
- [UnkernelDebian](https://github.com/SbinFZ/app-os-vm) - A native Debian 13 desktop VM for iOS and iPadOS, compiled with wasm2c, with no WebView or JIT.

## Libraries and runtimes

- [cryosleep](https://github.com/lukeed/cryosleep) - Freezes a running machine into an encrypted link and resumes it elsewhere, with device moves, shared sessions over WebRTC and a GitHub Action that gives each pull request a running machine ([demo](https://cryosleep.dev/)).
- [Jaunt](https://github.com/jauntsh/jaunt) - Checkpoint a running machine and resume it from a link in another tab, on another device or in the cloud ([demo](https://www.jaunt.sh/)).
- [omarchy-canvas](https://github.com/CJavierSaldana/omarchy-canvas) - A reusable unkernel display component, shown running the Omarchy desktop.
- [Roomette](https://github.com/adrianliechti/roomette) - Runs a Linux guest inside a Go process with no cgo, hypervisor or helper process (formerly go-unkernel).
- [unkernel_beam](https://github.com/benoitc/unkernel_beam) - Boots unkernel on erlang_wasm, the BEAM's WebAssembly runtime, with a terminal.
- [unkernel-linux-react](https://github.com/sunwu51/unkernel-linux-react) - Linux as a React component, with OPFS persistence and Wisp networking.
- [unkernel_native](https://github.com/arizkami/unkernel_native) - Runs the kernel natively on Windows with an SDL3 display.
- [unkernel-rs](https://github.com/NJannasch/unkernel-rs) - A native Rust and Wasmtime host library, CLI, Python SDK and MCP server with CoW branching, port forwarding and VMI TLS inspection, with no Node, JSPI or KVM ([PyPI](https://pypi.org/project/unkernel-rs/), [crates.io](https://crates.io/crates/unkernel-rs)).
- [Unkernel Shell SDK](https://github.com/r33drichards/unkernel-shell-sdk) - A Rust and UniFFI SDK for snapshotable Bash sessions.

## Kernels, images and GPU

- [Akuma](https://github.com/netoneko/akuma) - A separate kernel in WebAssembly that runs unmodified aarch64 Alpine on kwemu, unkernel's AArch64 emulator.
- [eve-unkernel](https://github.com/zededa/eve-unkernel) - The unkernel kernel with EVE-K's config, for EVE-OS in the browser.
- [freebsd-unkernel](https://github.com/stass/freebsd-unkernel) - The FreeBSD kernel in WebAssembly, running FreeBSD/arm64 user space on kwemu.
- [linux-wasm-unk8s](https://github.com/gregbell/linux-wasm-unk8s) - A kernel with container cgroup controllers, for unk8s.
- [pisco](https://github.com/Yhozen/pisco) - Runs amd64 containers in the browser through a binary lifter, on unkernel's user-mode network stack ([site](https://yhozen.github.io/pisco/)).
- [unkernel-assets](https://github.com/tsirysndr/unkernel-assets) - Nightly wasm64 kernel builds (Linux with ZFS, NetBSD, FreeBSD, OpenBSD), each boot-tested.
- [unkernel-kernels](https://github.com/johnhenry/unkernel-kernels) - Kernels rebuilt with bridge networking, BPF, cgroup controllers and netfilter, with the build recipe.
- [venus-webgpu](https://github.com/Octember/venus-webgpu) - Vulkan (Venus) on WebGPU, with an unkernel GPU transport.
- [wisp-wt](https://github.com/Octember/wisp-wt) - Wisp over WebTransport, with a Rust relay, an unkernel adapter and a head-of-line blocking benchmark.

## Forks

- [ArnoChenFx/unkernel](https://github.com/ArnoChenFx/unkernel) - Runs the kernel in a local Bun backend, with prebuilt Windows releases and a daily upstream sync.
- [bin01/unkernel](https://github.com/bin01/unkernel) - Bigger kwemu code caches and line-precise `IC IVAU` for HotSpot.
- [JeremySu0818/unkernel](https://github.com/JeremySu0818/unkernel/tree/x64-main) - A native x86-64 and i386 frontend for kwemu with direct x86-to-Wasm JIT.
- [MatiasHiltunen/unkernel](https://github.com/MatiasHiltunen/unkernel) - An Android-focused fork.
- [semistrict/unkernel](https://github.com/semistrict/unkernel) - JIT and paravirtualization optimization branches.

## Personal sites

- [akash.is](https://github.com/skywalker212/bash-portfolio) - A portfolio that runs as a real Linux terminal.
- [tsiry-sandratraina.com](https://github.com/tsirysndr/me) - A personal site with a terminal in the browser.

## Articles

- [Browser tabs as a container runtime](https://fzakaria.com/2026/11/25/browser-tabs-as-a-container-runtime) - How tabc and tabernetes turn browser tabs into container hosts.

## Related

- [9tab](https://github.com/burk3/9tab) - The 9front kernel in WebAssembly, where each browser tab is a Plan 9 node.
- [awesome-sandbox](https://github.com/tonguesking/awesome-sandbox) - A wider list of sandboxing tools.
- [waarm64](https://github.com/gbl08ma/waarm64) - A whole 64-bit ARM computer in a browser tab, with a comparison against unkernel ([site](https://waarm64.com/)).

## Finding new projects

New projects show up every day. These [GitHub CLI](https://cli.github.com/) searches find most of them:

```sh
# Repositories that mention unkernel in their README or description, by stars
gh api -X GET search/repositories -f q='unkernel in:readme,description' -f per_page=100 \
  --jq '.items[] | "\(.stargazers_count)\t\(.full_name)\t\(.description // "")"' | sort -rn

# Code that links to the unkernel repository
gh api -X GET search/code -f q='"pithings/unkernel" -repo:pithings/unkernel' -f per_page=100 \
  --jq '.items[].repository.full_name' | sort -u

# Packages that depend on unkernel
gh api -X GET search/code -f q='unkernel filename:package.json' -f per_page=100 \
  --jq '.items[].repository.full_name' | sort -u

# Issues and pull requests about unkernel in other repositories
gh api -X GET search/issues -f q='unkernel -repo:pithings/unkernel' -f per_page=100 \
  --jq '.items[] | "\(.repository_url | sub(".*/repos/"; ""))\t\(.title)"'
```

Found one that isn't here? See [Contributing](#contributing).

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.

This list started from the survey [pi0x](https://github.com/pi0x) compiled in [pithings/unkernel#63](https://github.com/pithings/unkernel/issues/63).
