# rustlab

Local-first Rust learning workspace, driven by a small CLI and Claude Code as a tutor.

## Roadmap

![Rust learning roadmap: Rust foundations, async Rust, low-level concurrency, capstone, going further](assets/roadmap.svg)

## Quick start

```bash
git clone https://github.com/tzzed/rustlab.git
cd rustlab
bin/rustlab setup        # once, needs network (~5 min)
ln -s "$PWD/bin/rustlab" /usr/local/bin/rustlab   # optional, use it from anywhere
rustlab status
```

After `setup`, everything works offline.

## Commands

| Command | What it does |
|---|---|
| `rustlab setup` | Install toolchain + components, rustlings, mdbook; clone references; build local books |
| `rustlab update` | Update toolchain and references, rebuild books |
| `rustlab doctor` | Check what is installed |
| `rustlab book [N]` | Open the Rust Book offline (chapter N) |
| `rustlab std [item]` | Open std docs offline, e.g. `rustlab std std::sync::Arc` |
| `rustlab rbe` | Open Rust By Example offline |
| `rustlab ex` | Run Rustlings |
| `rustlab tokio [book\|server\|src]` | Tokio tutorial, mini-redis server, or its source path |
| `rustlab atomics` | Rust Atomics and Locks material |
| `rustlab new <name> [--lib]` | New cargo project in `projects/` |
| `rustlab status` / `done <id>` / `undo <id>` | Progress checklist |

## With Claude Code

Open Claude Code in this folder. `CLAUDE.md` sets it up as a tutor (hints, not solutions).

- `/next` — what to study next, based on `progress.txt`
- `/hint [exercise]` — progressive hint on a compiler error or exercise
- `/review [path]` — idiomatic Rust review without rewriting your code

## Not local

- *Rust Atomics and Locks* text is free but online only: https://marabos.nl/atomics/
  (code examples are cloned in `repos/atomics-examples`).
- *Rust for Rustaceans* is a paid book; it is only tracked in the checklist.

## Make it yours

Describe your background and preferred language in `CLAUDE.local.md` to adapt the tutor.
That file, `progress.txt`, `rustlings/` and your code in `projects/` are ignored by git.

## Credits

Learning materials, including [Rustlings](https://github.com/rust-lang/rustlings), are
downloaded by `setup` and are not redistributed here.

## License

[MIT](LICENSE)
